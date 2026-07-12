# 04-policy-sandbox · cx（从 journal 重建）

> 本文件由 workflow 结果重建（该 agent 完成了分析但漏写盘）。

## 核心结论

Codex 用"四层正交安全模型"实现策略与沙箱：AskForApproval 三态审批 + PermissionProfile 文件系统/网络策略 + execpolicy(Starlark) 命令级 allow/prompt/forbidden + 平台内核沙箱(macOS Seatbelt SBPL / Linux bubblewrap+seccomp / Windows Restricted Token)，由 orchestrator 串成"审批→选沙箱→跑→被拒升级重试"的闭环。

## 关键文件

- `protocol/src/protocol.rs:914 (AskForApproval 三态)`
- `protocol/src/protocol.rs:1001 (SandboxPolicy 老类型)`
- `protocol/src/models.rs:409 (PermissionProfile 新类型)`
- `protocol/src/permissions.rs:217 (FileSystemSandboxPolicy)`
- `protocol/src/permissions.rs:701 (resolve_access_with_cwd 权限判定核心)`
- `protocol/src/permissions.rs:23 (protected metadata .git/.codex/.agents)`
- `execpolicy/src/decision.rs:9 (Decision allow/prompt/forbidden)`
- `execpolicy/src/policy.rs:268 (规则匹配)`
- `core/src/exec_policy.rs:269 (Decision→ExecApprovalRequirement)`
- `core/src/exec_policy.rs:634 (未命中启发式)`
- `shell-command/src/command_safety/is_safe_command.rs:67 (安全命令白名单)`
- `shell-command/src/command_safety/is_dangerous_command.rs:145 (危险命令表)`
- `sandboxing/src/manager.rs:321 (SandboxManager::transform)`
- `sandboxing/src/seatbelt.rs:623 (Seatbelt 生成)`
- `sandboxing/src/seatbelt_base_policy.sbpl (SBPL 基础策略)`
- `sandboxing/src/landlock.rs:169 (seccomp 过滤器)`
- `linux-sandbox/src/linux_run_main.rs:147 (Linux 沙箱入口 run_main)`
- `linux-sandbox/src/bwrap.rs:234 (bubblewrap 生成)`
- `linux-sandbox/src/linux_run_main.rs:549 (protected-create inotify 监控)`
- `core/src/tools/orchestrator.rs:137 (总调度 审批+沙箱+重试)`
- `core/src/tools/sandboxing.rs:199 (default_exec_approval_requirement)`
- `core/src/tools/sandboxing.rs:280 (unsandboxed_execution_allowed)`
- `core/src/tools/approvals.rs:180 (resolve_tool_apporval 审批路由)`
- `sandboxing/src/denial.rs:6 (is_likely_sandbox_denied)`
- `core/src/safety.rs:32 (assess_patch_safety)`
- `core/src/guardian/mod.rs:47 (Guardian LLM 审批器)`
- `core/src/spawn.rs:20 (CODEX_SANDBOX 自检 env)`

## 详细发现

## 权限判定在哪、三态如何实现

Codex 的安全是**四条正交机制**：审批策略、沙箱策略、命令级 execpolicy、平台内核沙箱。它们的关键词都是"三态"但含义不同。

**审批三态（最外层）** `protocol/src/protocol.rs:914` `enum AskForApproval`：`UnlessTrusted`(总问，只有已知安全只读命令自动放行) / `OnRequest`(模型自决，默认) / `Granular(5个布尔开关)` / `Never`(永不问用户)。Granular 把审批拆成 `sandbox_approval/rules/skill_approval/request_permissions/mcp_elicitations`，每个 false = 该类请求直接自动拒绝。

**命令三态（execpolicy）** `execpolicy/src/decision.rs:9` `enum Decision { Allow, Prompt, Forbidden }` —— 这是最直接的 allow/ask/deny。多命令聚合取最严(`policy.rs:366` `.max()`，Ord: Allow<Prompt<Forbidden)。映射到 orchestrator 用的 `ExecApprovalRequirement` 在 `core/src/exec_policy.rs:326`：Forbidden→Forbidden，Prompt→(Never/Granular关开关时)Forbidden否则NeedsApproval，**Allow→Skip{bypass_sandbox}**(每段命令都被显式Allow规则命中才 bypass_sandbox=true，即第一次就完全不套沙箱)。

**文件系统权限判定核心** `protocol/src/permissions.rs:701 resolve_access_with_cwd`：对每个 entry 做**前缀匹配**，用 `resolved_entry_precedence`(`:1446` = (路径组件数, access)) 选最具体的赢，默认 Deny。`FileSystemAccessMode`(`:118`) 冲突优先级 `Deny>Write>Read`。

## 沙箱技术栈

`SandboxType`(`sandboxing/src/manager.rs:35`)四种：None/MacosSeatbelt/LinuxSeccomp/WindowsRestrictedToken，`get_platform_sandbox`(`:60`)按编译目标选。

- **macOS = Seatbelt(SBPL)**：调硬编码的 `/usr/bin/sandbox-exec`(防PATH注入)，策略=3个.sbpl文件(`seatbelt_base_policy.sbpl` 以 `(deny default)` 闭合起步)+动态生成。写策略逐可写根 `(allow file-write* (subpath...))` 配 `(require-not...)` 排除只读子路径。生成器 `seatbelt.rs:623`。
- **Linux = bubblewrap + seccomp(+Landlock遗留)**：独立子进程 `codex-linux-sandbox`，通过 arg0 变身(`arg0/src/lib.rs:93`)。入口 `linux_run_main.rs:147`。**两段式**：先 bwrap 建文件系统视图(`--unshare-user/pid/net --ro-bind / / --bind <root>`)，再 arg0 重入自己(`--apply-seccomp-then-exec`)装 seccomp，最后 execvp——因为 no_new_privs(seccomp前置)会禁 setuid 而 bwrap 依赖 setuid。seccomp(`landlock.rs:169`)无条件拦 `ptrace/process_vm_*/io_uring三件套`，无网模式拦 `connect/bind/listen/socket(非AF_UNIX)` 等，返回 EPERM。Landlock 已基本废弃(注释明说"reference/fallback")。
- **容器/子进程**：bubblewrap 就是容器化方案(user namespace + tmpfs + bind mounts)；优先系统 bwrap，否则用打包内置(带SHA256校验)。WSL1 不支持。
- **Windows = Restricted Token + WFP防火墙**：默认关(`WindowsSandboxLevel::Disabled`)，最年轻的路径。

## 文件系统/网络/shell 分别如何限制

- **文件系统**：`FileSystemSandboxPolicy`(`permissions.rs:217`)的 entries 表，特殊路径 token `:root/:minimal/:workspace_roots/:tmpdir/:slash_tmp`。三个受保护 metadata 目录 `.git/.agents/.codex`(`:23`)即使父目录可写也默认只读(防改 .git/hooks 提权)，连尚不存在的目录都用 inotify 线程监控(`linux_run_main.rs:549`)防首次创建绕过。
- **网络**：`NetworkSandboxPolicy`(Restricted/Enabled)+execpolicy 的 `NetworkRule{host,protocol,decision}`。受限网络可走 managed proxy 模式(bwrap `--unshare-net`+命名空间内 TCP 桥)。代理环境变量表 `PROXY_URL_ENV_KEYS`(`network-proxy/src/proxy.rs:396`)14+个。
- **shell**：命令先过 execpolicy 规则→未命中走启发式(`exec_policy.rs:634`)：安全白名单(`is_safe_command.rs:67`: cat/ls/grep/git 等，带 find/rg/base64 参数校验)→危险检测(`is_dangerous_command.rs:145` **只硬编码 rm -f/-rf + sudo 透传**)→按策略定 allow/prompt。

## 策略如何配置

`sandbox_mode`(read-only/workspace-write/danger-full-access)+新的 `[permissions]` 表(`config/src/permissions_toml.rs:23`，profile 支持 extends 继承，filesystem={path:access}，network={enabled,domains,...})+execpolicy `.rules`(Starlark，`$CODEX_HOME/rules/*.rules` 按 config layer 叠加，热修改 `append_amendment_and_update`)。

## 沙箱启动完整流程

`orchestrator.rs:137 ToolOrchestrator::run`：①审批(default_exec_approval_requirement:Never不问/OnRequest仅Restricted问/UnlessTrusted总问，Hook→Guardian→User三来源)②第一次选沙箱(`sandbox_override_for_first_attempt`:execpolicy信任或RequireEscalated则bypass，但**含deny-read绝不bypass**)③跑 SandboxAttempt④被 `SandboxErr::Denied` 拒(`is_likely_sandbox_denied` 靠7个stderr关键词+SIGSYS判断)→二次审批→升级重试(裸跑或保沙箱)。Guardian 是用 LLM 审批高危操作(policy.md 5类风险分级，90s超时，每turn最多3次连续拒绝熔断)。

## 关键代码片段


```
// protocol/src/protocol.rs:914 — 审批三态(+Granular+Never)
pub enum AskForApproval {
    #[serde(rename = "untrusted")]
    UnlessTrusted,          // 总问，只有已知安全只读自动放行
    #[serde(alias = "on-failure")]
    #[default]
    OnRequest,              // 模型自决
    Granular(GranularApprovalConfig), // 5个布尔开关，false=自动拒
    Never,                  // 永不问用户，失败直接回模型
}
```


```
// execpolicy/src/decision.rs:9 — 命令级 allow/ask/deny 三态
pub enum Decision {
    Allow,      // 无需审批直接跑
    Prompt,     // 请求批准；approval_policy=Never 时直接拒
    Forbidden,  // 直接封杀
}
```


```
// protocol/src/permissions.rs:701 — 文件系统权限判定核心(前缀匹配+最具体者赢+默认Deny)
pub fn resolve_access_with_cwd(&self, path: &Path, cwd: &Path) -> FileSystemAccessMode {
    match self.kind {
        Unrestricted | ExternalSandbox => return FileSystemAccessMode::Write,
        Restricted => {}
    }
    let Some(path) = resolve_candidate_path(path, cwd) else { return Deny; };
    self.resolved_entries_with_cwd(cwd).into_iter()
        .filter(|entry| path.as_path().starts_with(entry.path.as_path()))
        .max_by_key(resolved_entry_precedence)  // (路径组件数, access)
        .map(|entry| entry.access)
        .unwrap_or(FileSystemAccessMode::Deny)
}
```


```
// protocol/src/permissions.rs:28 — 三个受保护 metadata 目录(逃逸面防御)
pub const PROTECTED_METADATA_PATH_NAMES: &[&str] = &[
    ".git",     // 尤其 .git/hooks 能提权
    ".agents",
    ".codex",
];
```


```
// sandboxing/src/landlock.rs:179 — seccomp 无条件拦截的危险 syscall
deny_syscall(&mut rules, libc::SYS_ptrace);
deny_syscall(&mut rules, libc::SYS_process_vm_readv);
deny_syscall(&mut rules, libc::SYS_process_vm_writev);
deny_syscall(&mut rules, libc::SYS_io_uring_setup);   // io_uring 能绕过 seccomp
deny_syscall(&mut rules, libc::SYS_io_uring_enter);
deny_syscall(&mut rules, libc::SYS_io_uring_register);
```


```
// shell-command/src/command_safety/is_dangerous_command.rs:145 — 危险命令表(故意很轻)
fn is_dangerous_to_call_with_exec(command: &[String]) -> bool {
    match command.first().map(String::as_str) {
        Some("rm") => matches!(command.get(1).map(String::as_str), Some("-f" | "-rf")),
        Some("sudo") => is_dangerous_to_call_with_exec(&command[1..]),
        _ => false,   // 其余全靠沙箱兜底
    }
}
```


```
// core/src/tools/sandboxing.rs:280 — 含 deny-read 绝不允许裸跑逃逸
pub(crate) fn unsandboxed_execution_allowed(fs_policy: &FileSystemSandboxPolicy) -> bool {
    // deny-read 只在沙箱内生效，裸跑会静默泄露被拒文件
    !fs_policy.has_denied_read_restrictions()
}
```


```
// linux-sandbox/src/linux_run_main.rs:176 — 两段式:bwrap先(需setuid),再重入装seccomp
if apply_seccomp_then_exec {
    // 内层:bwrap 已建好文件系统视图后才装 seccomp/no_new_privs
    apply_permission_profile_to_current_thread(&permission_profile, &sandbox_policy_cwd,
        /*apply_landlock_fs*/ false, allow_network_for_proxy, proxy_routing_active)?;
    exec_or_panic(command);
}
```

## 值得学习 / 出乎意料

1. **Landlock 名存实亡**：文件 `linux-sandbox/src/landlock.rs` 和 CLI 类型名 `LandlockCommand` 都还叫 Landlock，但注释明说"bubblewrap is now the default filesystem sandbox and Landlock is the legacy fallback"，实际文件系统隔离全靠 bwrap，Landlock 只当 reference。命名是历史遗留。2. **两段式 arg0 重入**很精巧：同一个二进制先当外层跑 bwrap(依赖 setuid)，再把自己(current_exe)作为内层命令用 `--apply-seccomp-then-exec` 重入，在沙箱视图内才装 no_new_privs+seccomp——因为 no_new_privs 会破坏 setuid。3. **inotify 防"首次创建绕过"**：对尚不存在的 .codex/.git，bwrap 建不了 bind mount，于是起一个 inotify 线程实时监控父目录 IN_CREATE，agent 一旦创建就删掉并把退出码改成 1(`ProtectedCreateMonitor`)。4. **含 deny-read 就禁止一切裸跑逃逸**(`unsandboxed_execution_allowed`)——即使命令被 execpolicy allow 或模型显式 require_escalated，只要策略含 deny-read 就强制保沙箱，因为 deny-read 只在沙箱内生效。5. **Guardian = 用 LLM 当审批员**：`core/src/guardian/policy.md` 是给审批 LLM 的完整风险分级 prompt(数据外泄/凭据探测/持久安全削弱/破坏性操作/低风险 5 类)，90s 超时 + 每 turn 3 次连拒熔断。6. **SBPL 抄 Chrome**：seatbelt_base_policy.sbpl 注释直接指向 Chromium 的 common.sb 源码。7. **execpolicy 用 Starlark**：规则文件是真正的 Starlark(Python 方言)，match/not_match 是加载期就跑的单元测试。8. 函数名拼错 `resolve_tool_apporval` 是公共 API。

## 没做的事 / 缺口

1. **危险命令黑名单极其单薄**：`is_dangerous_to_call_with_exec` 只硬编码识别 `rm -f`/`rm -rf` 和 `sudo` 透传，`dd`/`mkfs`/`chmod 777`/`curl|sh`/`:(){ :|:& };:` 等经典危险命令一概不识别。设计哲学是"不靠黑名单靠沙箱兜底"，但在 `AskForApproval::Never` + 沙箱显式 Disabled/External 时会直接 Allow 未识别的危险命令(exec_policy.rs:691)。2. **沙箱拒绝检测靠字符串启发式**：`is_likely_sandbox_denied` 只匹配 7 个 stderr 关键词(operation not permitted / permission denied / seccomp / landlock 等)+ Linux SIGSYS 退出码，可能误判(命令本身报 permission denied)或漏判。3. **docs/sandbox.md 与 docs/execpolicy.md 几乎是空壳**——只有一行链接到 developers.openai.com，仓库内没有沙箱架构文档，所有细节只能读源码。4. **Windows 沙箱默认完全关闭**(WindowsSandboxLevel::Disabled)，且当 Windows 无沙箱后端而策略又是 managed restricted 时只是"策略形状"没有真正 enforcement(safety 里做了保守兜底)。5. **deny-read glob 在非 macOS 靠 ripgrep 预展开**成具体路径，上限 MAX_UNREADABLE_GLOB_MATCHES=8192，超出或运行时新建文件的 bwrap mount 层可能盖不全(靠 core 侧读时逐条 pattern 兜底)。6. **exec-server 新架构**(独立执行/文件系统 server + noise 加密通道)与老的直接 spawn 路径并存，是重构中间态，两条路径都活着。
