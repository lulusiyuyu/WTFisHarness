# Q8 · 沙箱是怎么跑起来的？（ClaudeCode vs Codex）

> 两个项目对"给模型执行的 shell 命令套一层 OS 级沙箱"这件事，走了**完全不同的工程路线**：
> - **ClaudeCode**：沙箱真身在外部 npm 包 `@anthropic-ai/sandbox-runtime` 里，仓库内只有**决策层 + 适配层**（把 CC 的 settings 翻译成 runtime config，再把命令字符串包一层）。
> - **Codex**：沙箱**全部实现都在仓库内**（`sandboxing/` + `linux-sandbox/` 两个 crate），能逐行读到 Seatbelt SBPL 策略、seccomp BPF 规则、bubblewrap 命令行。
>
> 结论先行：**技术栈几乎一致**（macOS 走 Seatbelt/`sandbox-exec`，Linux 走 bubblewrap + seccomp BPF），但**可见度、拦截层次、降级策略差异巨大**。下面分项目细讲。

---

## 一、ClaudeCode（JS/TS）

### 1.1 三个文件构成整条链路

| 层 | 文件 | 职责 |
|---|---|---|
| 决策点 | `src/tools/BashTool/shouldUseSandbox.ts`（153 行） | 判断**某条 bash 命令是否走沙箱** |
| 适配层 | `src/utils/sandbox/sandbox-adapter.ts`（985 行） | 包 `@anthropic-ai/sandbox-runtime` 的 `SandboxManager`，把 CC settings 翻成 `SandboxRuntimeConfig` |
| 执行点 | `src/utils/Shell.ts`（`wrapWithSandbox` 调用 @ **260**） | 真正把命令字符串包成沙箱命令再 spawn |

真正干活的类是从外部包 import 的（`sandbox-adapter.ts:18-22`）：

```ts
import {
  SandboxManager as BaseSandboxManager,
  SandboxRuntimeConfigSchema,
  SandboxViolationStore,
} from '@anthropic-ai/sandbox-runtime'
```

**所以：seccomp BPF 的具体 syscall 名单、bwrap 具体 flag、Seatbelt SBPL 文本，都在这个包里，本仓库看不到。** 本仓库能确定的是：底座技术栈、接线方式、决策/降级逻辑。

### 1.2 技术栈：从依赖检查代码反推

`src/components/sandbox/SandboxDependenciesTab.tsx:85` 明确列出 Linux 依赖三件套：

```tsx
// Linux 依赖检查 UI（非 mac 分支）
bubblewrap (bwrap): apt install bubblewrap
socat:              apt install socat
seccomp filter:     (required to block unix domain sockets)
                    npm install -g @anthropic-ai/sandbox-runtime
                    或 copy vendor/seccomp/* 并设置
                    sandbox.seccomp.bpfPath 和 applyPath
```

- **Linux**：`bubblewrap`（文件系统 + namespace 隔离）+ `socat`（网络代理转发，把沙箱内流量导到 host 的代理）+ `seccomp` BPF（拦截 unix domain socket 等 syscall）。
- **macOS**：`sandbox-exec`（Seatbelt），依赖检查里 macOS 分支不需要装东西（系统自带），提示 `run /sandbox or /doctor`（`sandbox-adapter.ts:585`）。

### 1.3 支持平台与降级

平台判定分两处。CC 自己的 `src/utils/platform.ts:9` 里 `SUPPORTED_PLATFORMS = ['macos', 'wsl']`，而真正的门槛由外部包的 `isSupportedPlatform()` 给出（`sandbox-adapter.ts:491`），注释写明：

```ts
/**
 * Supports: macOS, Linux, and WSL2+ (WSL1 is not supported)
 */
const isSupportedPlatform = memoize((): boolean => {
  return BaseSandboxManager.isSupportedPlatform()
})
```

**`isSandboxingEnabled()`（`sandbox-adapter.ts:532`）是总闸**，四个条件全过才算开：

```ts
function isSandboxingEnabled(): boolean {
  if (!isSupportedPlatform()) return false           // 平台不支持
  if (checkDependencies().errors.length > 0) return false  // bwrap/socat 缺失
  if (!isPlatformInEnabledList()) return false        // 不在 enabledPlatforms 白名单
  return getSandboxEnabledSetting()                   // settings.sandbox.enabled
}
```

**降级路径**：只要上面任一条不满足，`isSandboxingEnabled()` 返回 `false` → `shouldUseSandbox()` 直接 `return false`（`shouldUseSandbox.ts:131-133`）→ 命令**不加沙箱、明文执行**（回落到普通 Bash + 权限询问）。

但静默降级是个安全坑，所以有两层补救：
- `getSandboxUnavailableReason()`（`sandbox-adapter.ts:562`）：用户**显式**开了 `sandbox.enabled` 但跑不起来时，返回人类可读原因（"WSL1 not supported"、"dependencies are missing: … apt install bubblewrap socat"），启动时打印。注释直言这是 `#34044` 的修复——静默 false 让用户以为有防护其实没有，是"security footgun"。
- `isSandboxRequired()`（`sandbox-adapter.ts:479`）：当 `sandbox.failIfUnavailable=true`（默认 `false`），沙箱不可用直接**拒绝启动**：
  ```ts
  // REPL.tsx:2352 / print.ts:603
  if (SandboxManager.isSandboxRequired()) {
    process.stderr.write(`\nError: sandbox required but unavailable: ${reason}\n`
      + `  sandbox.failIfUnavailable is set — refusing to start without a working sandbox.\n`)
  }
  ```

### 1.4 允许/禁止哪些路径与网络（config 翻译）

核心是 `convertToSandboxRuntimeConfig()`（`sandbox-adapter.ts:172`），把 CC 的 settings + 权限规则翻译成 runtime 的 fs/network 配置：

**文件系统默认值**（`sandbox-adapter.ts:225-280`）：
```ts
const allowWrite: string[] = ['.', getClaudeTempDir()]   // 默认可写：cwd + Claude 临时目录
// 默认拒写（防沙箱逃逸）：
denyWrite.push(...settingsPaths)                  // 所有 settings.json（写它=改权限=逃逸）
denyWrite.push(getManagedSettingsDropInDir())
denyWrite.push(resolve(originalCwd, '.claude', 'skills'))  // skills 与 command 同权限级别
// 防"伪造裸 git 仓库逃逸"（#29316）：HEAD/objects/refs/hooks/config
const bareGitRepoFiles = ['HEAD', 'objects', 'refs', 'hooks', 'config']
```
注释里的攻击模型很精彩（`sandbox-adapter.ts:257-266`）：攻击者在 cwd 放 `HEAD+objects+refs` 让 git 把 cwd 当裸仓库，配合 `core.fsmonitor` 在 CC 的**非沙箱 git** 里执行任意命令逃逸。CC 的对策是：文件已存在就 `denyWrite`（原地 ro-bind），不存在就在命令跑完后 `scrubBareGitRepoFiles()`（`:404`）清掉。

**网络**（`sandbox-adapter.ts:359-380`）：允许/拒绝域名从 `WebFetch(domain:...)` 权限规则里抽取（`:201-208`），加上 `sandbox.network.allowedDomains`。还支持 `allowUnixSockets` / `allowLocalBinding` / `httpProxyPort` / `socksProxyPort`（socat 代理端口）。`allowManagedDomainsOnly=true` 时只认 policySettings 里的域名（企业策略锁定）。

### 1.5 决策点：哪些命令进沙箱

`shouldUseSandbox()`（`shouldUseSandbox.ts:130`）：
```ts
export function shouldUseSandbox(input: Partial<SandboxInput>): boolean {
  if (!SandboxManager.isSandboxingEnabled()) return false
  // 显式 dangerouslyDisableSandbox 且策略允许非沙箱命令 → 不沙箱
  if (input.dangerouslyDisableSandbox && SandboxManager.areUnsandboxedCommandsAllowed())
    return false
  if (!input.command) return false
  if (containsExcludedCommand(input.command)) return false  // 用户配的 excludedCommands
  return true
}
```
注意 `containsExcludedCommand`（`:21`）的注释强调：**excludedCommands 只是便利功能，不是安全边界**——它把复合命令 `docker ps && curl evil.com` 拆开逐段匹配（`splitCommand_DEPRECATED`），还做 env 前缀/wrapper 剥离的不动点迭代（`FOO=bar timeout 30 bazel run` 也能匹配 `bazel:*`）。

### 1.6 沙箱 = 自动放行的关键设计

CC 的沙箱和权限系统是**耦合**的：命令一旦被沙箱包起来，就可以**免弹窗自动放行**。`bashPermissions.ts:1831`：
```ts
if (SandboxManager.isSandboxingEnabled() &&
    SandboxManager.isAutoAllowBashIfSandboxedEnabled() &&   // 默认 true
    shouldUseSandbox(input)) {
  const sandboxAutoAllowResult = checkSandboxAutoAllow(...)
  // → behavior: 'allow', reason: 'Auto-allowed with sandbox (autoAllowBashIfSandboxed enabled)'
}
```
`isAutoAllowBashIfSandboxedEnabled()` 默认返回 `true`（`sandbox-adapter.ts:471`）。逻辑是：既然命令被 OS 级沙箱关住（不能写工作区外、不能连非白名单网络），就不必再问用户——**用沙箱换掉审批摩擦**。

### 1.7 真正执行

`Shell.ts:259`：
```ts
if (shouldUseSandbox) {
  commandString = await SandboxManager.wrapWithSandbox(commandString, sandboxBinShell, ...)
  // wrapWithSandbox 硬编码 `<binShell> -c '<cmd>'`；PowerShell 特殊处理用 /bin/sh
  await fs.mkdir(sandboxTmpDir, { mode: 0o700 })  // 沙箱专用临时目录
}
```
`wrapWithSandbox`（`sandbox-adapter.ts:704`）返回一个**已经包好沙箱的命令字符串**，交给普通 spawn。命令跑完 `cleanupAfterCommand()`（`:963`）会调 `scrubBareGitRepoFiles()`。stderr 里的沙箱违规会被 `annotateStderrWithSandboxFailures()` 标注（`BashTool.tsx:710`）。

**小结 ClaudeCode**：拦截在**外部包**里（bwrap+socat+seccomp / sandbox-exec），仓库只负责"要不要沙箱 + 沙箱允许什么 + 沙箱=自动放行"。命令字符串级包裹，非进程级 API。降级=静默回落明文执行（可选 `failIfUnavailable` 硬失败）。

---

## 二、Codex（Rust，实现全在仓库内）

Codex 的沙箱**全链路可读**，是这道题的主菜。两个 crate：
- `codex-rs/sandboxing/`：跨平台选择 + 策略生成（Seatbelt SBPL / bwrap argv / seccomp 规则的构造入口）。
- `codex-rs/linux-sandbox/`：Linux 沙箱**子进程本体**（codex 二进制通过 arg0 变身 `codex-linux-sandbox` 执行）。

### 2.1 沙箱类型与平台选择

`sandboxing/src/manager.rs:34`：
```rust
pub enum SandboxType {
    None,
    MacosSeatbelt,
    LinuxSeccomp,
    WindowsRestrictedToken,
}
```
`manager.rs:60` 平台映射（**这就是降级逻辑**）：
```rust
pub fn get_platform_sandbox(windows_sandbox_enabled: bool) -> Option<SandboxType> {
    if cfg!(target_os = "macos") {           Some(SandboxType::MacosSeatbelt) }
    else if cfg!(target_os = "linux") {      Some(SandboxType::LinuxSeccomp) }
    else if cfg!(target_os = "windows") {
        if windows_sandbox_enabled { Some(SandboxType::WindowsRestrictedToken) } else { None }
    } else { None }   // 其它平台 → None → 不沙箱
}
```
**降级**：不支持的平台返回 `None`，`select_initial()`（`manager.rs:280`）把它落成 `SandboxType::None`，命令明文执行。Windows 必须显式开启（`WindowsSandboxLevel != Disabled`），否则也 `None`。

### 2.2 策略类型（发给模型也用来生成沙箱）

`protocol/src/protocol.rs:1001` `SandboxPolicy`：
```rust
pub enum SandboxPolicy {
    DangerFullAccess,                        // 无限制
    ReadOnly { network_access: bool },       // 只读，默认断网
    ExternalSandbox { network_access },      // 已在外部沙箱内
    WorkspaceWrite {
        writable_roots: Vec<AbsolutePathBuf>,
        network_access: bool,                // 默认 false
        exclude_tmpdir_env_var: bool,
        exclude_slash_tmp: bool,
    },
}
```
配置侧 `config_types.rs:86` `SandboxMode` 默认 `ReadOnly`：
```rust
pub enum SandboxMode {
    #[default] ReadOnly,     // read-only
    WorkspaceWrite,          // workspace-write
    DangerFullAccess,        // danger-full-access
}
```
审批策略 `protocol.rs:914` `AskForApproval`：`UnlessTrusted` / `OnRequest`(默认) / `Granular{...}` / `Never`。

**"要不要平台沙箱"** 由 `should_require_platform_sandbox()`（`policy_transforms.rs:509`）决定：
```rust
pub fn should_require_platform_sandbox(fs_policy, network_policy, has_managed_network) -> bool {
    if has_managed_network { return true; }              // 托管网络必沙箱
    if !network_policy.is_enabled() {                    // 断网
        return !matches!(fs_policy.kind, ExternalSandbox);
    }
    match fs_policy.kind {                                // 有网
        Restricted => !fs_policy.has_full_disk_write_access(),
        Unrestricted | ExternalSandbox => false,         // DangerFullAccess+网络 → 不沙箱
    }
}
```

### 2.3 macOS：Seatbelt / `sandbox-exec`

入口 `sandboxing/src/seatbelt.rs:623` `create_seatbelt_command_args()`，产出的 argv：
```
/usr/bin/sandbox-exec -p <完整SBPL策略> -D READABLE_ROOT_0=<path> -D WRITABLE_ROOT_0=<path> ... -- <原命令>
```
可执行路径**硬编码** `/usr/bin/sandbox-exec`（`seatbelt.rs:30`），注释：防攻击者在 PATH 注入恶意 sandbox-exec。

策略由多段拼接（`seatbelt.rs:741-752`）：
```rust
let mut policy_sections = vec![
    MACOS_SEATBELT_BASE_POLICY.to_string(),   // seatbelt_base_policy.sbpl
    file_read_policy,                          // 动态：可读根
    file_write_policy,                         // 动态：可写根
    deny_read_policy,                          // deny-read glob → 正则拒绝
    network_policy,                            // 动态网络
];
if include_platform_defaults { policy_sections.push(MACOS_RESTRICTED_READ_ONLY_PLATFORM_DEFAULTS); }
```

**基础策略 `seatbelt_base_policy.sbpl`（closed-by-default，抄 Chrome 沙箱）**：
```lisp
(version 1)
(deny default)                         ; 默认全拒
(allow process-exec)                   ; 子进程继承策略
(allow process-fork)
(allow signal (target same-sandbox))
(allow file-write-data (require-all (path "/dev/null") (vnode-type CHARACTER-DEVICE)))
(allow sysctl-read (sysctl-name "hw.ncpu") ...)   ; 一长串 CPU/内核只读 sysctl
(allow iokit-open (iokit-registry-entry-class "RootDomainUserClient"))
(allow mach-lookup (global-name "com.apple.system.opendirectoryd.libinfo"))
(allow ipc-posix-sem)                  ; Python multiprocessing 的 SemLock
(allow pseudo-tty)                     ; openpty() → 交互式 shell 能检测到 TTY
(allow user-preference-read)
```

**文件读写**（`seatbelt.rs:640-727`）：
- 全盘可写 `(allow file-write* (regex #"^/"))`；否则对每个 writable root 生成 `(subpath (param "WRITABLE_ROOT_i"))`，并用 `(require-not (subpath ...))` 把 `.git`/`.codex` 等**受保护子路径挖回只读**。
- 只读同理，`(allow file-read*)` 或按可读根授予。
- deny-read glob（`build_seatbelt_unreadable_glob_policy` @ `:441`）把 gitignore 式通配翻成锚定正则，生成 `(deny file-read* (regex ...))` + `(deny file-write-unlink (regex ...))`，防止通过删除探测被拒路径。

**网络**（`dynamic_network_policy_for_network` @ `:274`）：
- 断网 → **不加任何网络 allow**（`deny default` 自然全拦）。
- 有网无代理 → `(allow network-outbound)(allow network-inbound)` + `seatbelt_network_policy.sbpl`。
- 代理模式 → 只放 `localhost:<proxy_port>` 出站 + DNS：
  ```lisp
  (allow network-outbound (remote ip "localhost:{port}"))
  (allow network-outbound (remote ip "*:53"))     ; 仅 allow_local_binding 时
  ```
- unix socket：`AllowAll` 或按 subpath 白名单（`unix_socket_policy` @ `:225`）。

`seatbelt_network_policy.sbpl` 额外放行 AF_SYSTEM(protocol 2)、TLS 相关 mach 服务（SecurityServer/ocspd/trustd）、DNS 配置读取。

### 2.4 Linux：bubblewrap（文件系统）+ seccomp BPF（网络/syscall），双层

Linux 沙箱是**独立子进程**：codex 通过 arg0 dispatch 把自己当成 `codex-linux-sandbox` 再执行（`landlock.rs:6` `CODEX_LINUX_SANDBOX_ARG0 = "codex-linux-sandbox"`）。`manager.rs:397` 生成的 argv：
```
codex-linux-sandbox --sandbox-policy-cwd <cwd> --command-cwd <cwd> \
  --permission-profile <JSON> [--use-legacy-landlock] [--allow-network-for-proxy] -- <原命令>
```

**(a) 文件系统：bubblewrap**（`linux-sandbox/src/bwrap.rs`）

基础 flag（`bwrap.rs:296-342` `create_bwrap_flags`）：
```rust
args.push("--new-session");        // 新会话，防 TTY 注入
args.push("--die-with-parent");    // 父死子死
args.extend(filesystem_args);      // 见下
args.push("--unshare-user");       // 新 user namespace（root 也不需 CAP_SYS_ADMIN）
args.push("--unshare-pid");
if network_mode.should_unshare_network() { args.push("--unshare-net"); }  // 断网 = 拆网络 ns
if mount_proc { args.push("--proc"); args.push("/proc"); }
if cwd 是符号链接别名 { args.push("--chdir"); args.push(canonical_cwd); }
```

文件系统挂载（`bwrap.rs:440-512` `create_filesystem_args`）：
```rust
let args = if fs_policy.has_full_disk_read_access() {
    vec!["--ro-bind", "/", "/", "--dev", "/dev"]     // 全盘只读 + 最小 /dev
} else {
    // 从空文件系统起步，只挂白名单
    let mut args = vec!["--tmpfs", "/", "--dev", "/dev"];
    // 平台默认只读根：
    // LINUX_PLATFORM_DEFAULT_READ_ROOTS = /bin /sbin /usr /etc /lib /lib64 /nix/store /run/current-system/sw
    for root in readable_roots { args.push("--ro-bind"); args.push(root); args.push(root); }
    args
};
// 可写根随后用 --bind 重新以可写方式挂上；.git/.codex 再 --ro-bind 挖回只读
```
全盘可写且无 deny-read glob 时**直接跳过 bwrap**（`bwrap.rs:245`），除非需要网络隔离（`create_bwrap_flags_full_filesystem` @ `:267`：`--bind / /` + `--unshare-*`）。

**(b) 网络/进程：seccomp BPF**（`linux-sandbox/src/landlock.rs:169` `install_network_seccomp_filter_on_current_thread`）

先 `PR_SET_NO_NEW_PRIVS`（`:121`，seccomp 前提），再装过滤器。**默认动作 Allow，命中规则返回 `EPERM`**（`:250-253`）：
```rust
// 无条件禁掉（两种模式都禁）：
deny_syscall(ptrace); deny_syscall(process_vm_readv); deny_syscall(process_vm_writev);
deny_syscall(io_uring_setup); deny_syscall(io_uring_enter); deny_syscall(io_uring_register);
```
Restricted 模式（`:187-216`，纯断网）额外禁网络 syscall：
```rust
deny: connect, accept, accept4, bind, listen, getpeername, getsockname,
      shutdown, sendto, sendmmsg, recvmmsg, getsockopt, setsockopt
// 注意：recvfrom 故意放行 —— 让 `cargo clippy` 的 socketpair+子进程能跑
// socket()/socketpair() 只允许 AF_UNIX（domain==AF_UNIX 才放行，否则 EPERM）
```
ProxyRouted 模式（`:218-247`，托管代理）：`socket()` 只允许 `AF_INET`/`AF_INET6`（连本地 TCP 桥），`socketpair()` 只允许 `AF_UNIX`（进程内 IPC）。

架构判定 `x86_64` / `aarch64`，其它 `unimplemented!()`（`:254-260`）。

**何时装 seccomp**（`landlock.rs:96-117`）：`!network.is_enabled() || allow_network_for_proxy`。即断网必装；托管代理即使策略给了全网也要装（fail-closed，测试 `managed_network_enforces_seccomp_even_for_full_network_policy`）；纯"有网无代理"不装。

**(c) 遗留 Landlock 后备**（`sandboxing/src/landlock.rs` 与 `linux-sandbox/src/landlock.rs:137`）：`AccessFs` ABI::V5，读全盘、写仅限 writable_roots + /dev/null，`BestEffort` 兼容级。注释明说"currently unused，文件系统由 bubblewrap 做，保留作 fallback"。仅 `--use-legacy-landlock` 时启用。

### 2.5 网络怎么断（三种机制叠加）

1. **Linux 命名空间**：`--unshare-net` 直接把网络 namespace 拆掉，沙箱内根本没网卡（`bwrap.rs:325`）。
2. **Linux seccomp**：即使有 socket 也被 `connect/bind/...` 的 EPERM 拦住（`landlock.rs:187`）。
3. **macOS Seatbelt**：`(deny default)` + 不加任何 `network-outbound` allow（`seatbelt.rs:333` 返回空串），内核层拒绝。
4. **代理模式**：三平台都只放行 loopback 代理端口，把流量导给受控代理（`ManagedNetworkSandboxContext`）。

### 2.6 沙箱内自检环境变量

`core/src/spawn.rs:20-25`：
```rust
pub const CODEX_SANDBOX_NETWORK_DISABLED_ENV_VAR: &str = "CODEX_SANDBOX_NETWORK_DISABLED";
pub const CODEX_SANDBOX_ENV_VAR: &str = "CODEX_SANDBOX";  // mac 上值为 "seatbelt"
```
沙箱内的工具/测试可读这俩变量判断自己是否被关着、网络是否被断（Codex 自己的测试就用它跳过需要网络的用例）。

### 2.7 降级、探测与告警

- **WSL1**：bubblewrap 需要 user namespace，WSL1 建不了 → `Wsl1UnsupportedForBubblewrap` 错误（`manager.rs:663` `ensure_linux_bubblewrap_is_supported`，`bwrap.rs:25` `WSL1_BWRAP_WARNING`）。
- **bwrap 缺失**：`bwrap.rs:16` `MISSING_BWRAP_WARNING` 提示装 bubblewrap，并**回落到 bundled bwrap**（`bundled_bwrap.rs`）。
- **user namespace 无权限**：探针 `system_bwrap_has_user_namespace_access`（`bwrap.rs:74`）实跑一次 `bwrap --unshare-user --unshare-net --ro-bind / / /bin/true`，超时 `SYSTEM_BWRAP_PROBE_TIMEOUT = 500ms`（`bwrap.rs:36`），轮询 `50ms`，stderr 上限 `64*1024`；命中 `USER_NAMESPACE_FAILURES`（4 条已知报错）就告警。
- **系统 bwrap 优先**：`find_system_bwrap_in_path()`（`bwrap.rs:168`）在 PATH 找 `bwrap`，但排除落在 cwd 下的（防投毒）。

### 2.8 拦截层里的审批与"失败后升级重试"

Codex 沙箱和审批也耦合，但方向和 CC 相反——它默认沙箱，**沙箱被拒时才升级问用户**。

`default_exec_approval_requirement`（`core/src/tools/sandboxing.rs:199`）：
```rust
// Never → 不问; OnRequest/Granular → 文件系统 Restricted 才问; UnlessTrusted → 总是问
```

`ToolOrchestrator::run()`（`core/src/tools/orchestrator.rs:137`）的重试语义（文件头注释 `:4-6`："retry with an escalated sandbox strategy on denial"）：
1. 第一次带沙箱跑。
2. 命中 `SandboxErr::Denied`（`is_likely_sandbox_denied` @ `denial.rs:6` 判定：stderr 含 `operation not permitted`/`permission denied`/`read-only file system`/`seccomp`/`sandbox`/`landlock`/`failed to write file`，或 Linux 退出码 `128+SIGSYS`）。
3. `OnRequest`/`Never` 下**不重试**（`orchestrator.rs:333`）；否则弹审批 → 用户同意后**不带沙箱重跑**（`retry_attempt`，`orchestrator.rs:415-461`）。
4. `bypass_sandbox=true`（execpolicy 完全信任）时第一次就跳沙箱（`sandboxing.rs:257`）。

### 2.9 讲给模型听的沙箱说明

`prompts/templates/permissions/sandbox_mode/*.md` 三份，注入到 system prompt：
```
read_only.md:        The sandbox only permits reading files. Network access is {{network_access}}.
workspace_write.md:  permits reading files, and editing files in `cwd` and `writable_roots`.
                     Editing files in other directories requires approval. Network access is {{network_access}}.
danger_full_access.md: No filesystem sandboxing - all commands are permitted.
```

**小结 Codex**：拦截在**进程 spawn 边界**，全部原生实现。macOS = `sandbox-exec -p SBPL`；Linux = `codex-linux-sandbox`（自 re-exec）→ bubblewrap 管文件系统 + seccomp BPF 管网络/危险 syscall + PR_SET_NO_NEW_PRIVS。默认 `read-only` + `OnRequest`。降级=平台不支持返 `None` 明文跑；WSL1/缺 bwrap 有明确错误与 bundled 回落。

---

## 三、对比：取舍差异在哪，为什么

| 维度 | ClaudeCode | Codex |
|---|---|---|
| **代码归属** | 沙箱真身在 npm 包 `@anthropic-ai/sandbox-runtime`，仓库仅适配层 | 全在仓库内（`sandboxing/`+`linux-sandbox/`），逐行可读 |
| **技术栈** | Linux: bwrap+**socat**+seccomp；mac: sandbox-exec | Linux: bwrap+seccomp（代理用内建 network-proxy，非 socat）；mac: sandbox-exec |
| **拦截层次** | 命令**字符串**级包裹（`wrapWithSandbox` 返回新命令串再 spawn） | 进程 spawn 边界（构造 argv + arg0 re-exec，或 mac 直接 `sandbox-exec --`） |
| **默认姿态** | 沙箱**默认关**（`sandbox.enabled` 默认 `false`）；开了就"沙箱=自动放行" | 沙箱**默认开**（`SandboxMode::ReadOnly` 默认）；`OnRequest` 审批 |
| **沙箱 × 权限关系** | 沙箱作为**审批的替代**：进沙箱 → `autoAllowBashIfSandboxed`(默认 true) 免弹窗 | 沙箱作为**审批的前置**：默认沙箱，被拒才升级问用户重试 |
| **网络断法** | 交给外部包（socat 代理 + seccomp 拦 unix socket） | ns `--unshare-net` + seccomp `connect/bind` EPERM + Seatbelt deny，三层叠加，代码可见 |
| **可见 syscall 名单** | 看不到（在包里） | 明确：ptrace/process_vm_*/io_uring 恒禁；断网禁 connect/accept/bind/listen/sendto…；recvfrom 故意留 |
| **平台支持** | macOS / Linux / WSL2（WSL1 不支持） | macOS / Linux / Windows(RestrictedToken，需显式开) / WSL2 |
| **降级** | 静默回落明文（可选 `failIfUnavailable` 硬失败）；显式开启则打印原因 | 不支持平台返 `None` 明文跑；WSL1/缺 bwrap 明确报错 + bundled bwrap 回落 |
| **自检 env** | 无（外部包内部处理） | `CODEX_SANDBOX`/`CODEX_SANDBOX_NETWORK_DISABLED` 暴露给沙箱内进程 |
| **防逃逸细节** | 裸 git 仓库投毒 scrub、deny settings.json/.claude/skills | `.git`/`.codex`/`.agents` 受保护子路径挖回只读、`sandbox-exec` 硬编码路径、PATH 内 bwrap 投毒排除 |

**为什么会这样分岔**：

1. **闭源包 vs 全开源**。CC 把沙箱抽成独立 npm 包（`@anthropic-ai/sandbox-runtime`），CLI 只做集成，好处是沙箱可独立版本化/复用（甚至能 `argv0='rg' dispatch` 内嵌 ripgrep），代价是本仓库读不到底层。Codex 把一切放进 Cargo workspace，好处是可审计、可测（`seatbelt_tests.rs` 52KB、`bwrap_tests.rs`），代价是 crate 数量爆炸。

2. **默认哲学相反**。CC 默认**不**沙箱、靠"规则+LLM 分类器+弹窗"三层权限当主防线，沙箱是可选增强，一旦开启就用它**换掉**审批摩擦（`autoAllowBashIfSandboxed`）。Codex 默认**就**沙箱（`read-only`），把沙箱当**主防线**，审批是沙箱不够用时的**升级出口**（denial → 问用户 → 免沙箱重试）。前者优化"少打扰、渐进增强"，后者优化"默认安全、失败再放宽"。

3. **网络实现路线**。CC 用 socat 把沙箱内流量转发到 host 代理（外部包实现）；Codex 自建 `network-proxy` crate + 三层（namespace/seccomp/seatbelt）纵深防御，且把"托管网络"做成即使 DangerFullAccess 也 fail-closed 的强制项——更偏企业/受控网络场景。

4. **拦截粒度**。CC 命令字符串级包裹足够简单（复用现有 spawn），但意味着沙箱边界依赖包如何解释那个字符串；Codex 进程级 argv + arg0 re-exec，把沙箱做成一个可独立调用的 `codex-linux-sandbox` 二进制，边界更硬、更接近内核。

**共同点**：底层内核机制其实一样（Seatbelt / bubblewrap+seccomp），都用 closed-by-default，都把 `.git`/settings 类元数据挖成只读防提权逃逸，都在网络上支持"代理白名单"模式。差异主要在**工程封装、默认策略、沙箱与审批的耦合方向**这三处。
