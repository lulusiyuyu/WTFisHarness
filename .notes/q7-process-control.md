# Q7 · 过程管控（进程/子进程管理）— ClaudeCode vs Codex 深挖笔记

> 主题：bash 命令怎么执行、超时怎么杀、后台任务怎么管、Ctrl+C 怎么传、僵尸怎么回收、输出怎么流式捕获。
> 两个项目都读了真实源码，所有结论带 `文件:行号` 与确切常量值。

---

## 一、总览：两套截然不同的执行模型

| 维度 | ClaudeCode (Node/TS) | Codex (Rust) |
|---|---|---|
| 底层原语 | `child_process.spawn`（无 PTY） | `tokio::process::Command`（一次性）+ `portable_pty`（持久 PTY） |
| shell 持久化 | **每条命令新起一个 shell**（`bash -c`），cwd 靠临时文件回写模拟持久 | **两条路**：一次性 `bash -c`（legacy）；`unified_exec` 持久 PTY 会话（新模型默认） |
| 默认超时 | **120s**（2 分钟），上限 600s（10 分钟） | **10s**（一次性 exec）；持久终端 300s（5 分钟） |
| 杀进程 | `tree-kill` 包，始终 `SIGKILL`，走进程树 | `killpg` 进程组，SIGTERM→50ms→SIGKILL 升级 |
| 进程组 | `spawn({detached:true})`（新 pgid） | `pre_exec` 里 `setsid()`/`setpgid(0,0)` |
| stdout/stderr | **合并**进同一个文件 fd（O_APPEND 原子交错） | **分离**两条 pipe + 额外合成 aggregated |
| 中断语义 | abort reason=`'interrupt'` 时**不杀，转后台** | `cancellation_token.cancel()` → SIGTERM 优雅升级 |
| 后台任务 | `LocalShellTask` 任务框架，写盘 + 完成通知 | `unified_exec` 进程池（最多 64 个），或 `write_stdin` 复用 |

核心哲学差异：**ClaudeCode 把每条命令当"一次性、写盘、可转后台的任务"**；**Codex 默认极短超时（10s）逼模型用持久 PTY 会话（unified_exec）来跑长命令**。

---

## 二、ClaudeCode 的过程管控

### 2.1 执行入口：每命令新起 shell

`BashTool.tsx` 调 `exec(command, abortController.signal, 'bash', {...})`（`src/tools/BashTool/BashTool.tsx:881`），实现在 `src/utils/Shell.ts:181`。函数头注释写得很直白：

```ts
// src/utils/Shell.ts:177-180
/**
 * Execute a shell command using the environment snapshot
 * Creates a new shell process for each command execution
 */
export async function exec(command, abortSignal, shellType, options?)
```

**没有常驻 shell**。每条命令 `child_process.spawn` 一个新的 bash。`getShellConfig` 只 memoize 了 shell **路径探测**（`Shell.ts:146`），不是进程本身。

spawn 的确切参数（`Shell.ts:316-337`）：

```ts
const childProcess = spawn(spawnBinary, shellArgs, {
  env: { ...subprocessEnv(), SHELL: binShell, GIT_EDITOR: 'true', CLAUDECODE: '1', ...envOverrides, ... },
  cwd,
  stdio: usePipeMode
    ? ['pipe', 'pipe', 'pipe']                    // hooks 用：三条独立流
    : ['pipe', outputHandle?.fd, outputHandle?.fd], // bash 用：stdout+stderr 同一个文件 fd
  // Don't pass the signal - we'll handle termination ourselves with tree-kill
  detached: provider.detached,                     // bash provider = true → 新进程组
  windowsHide: true,
})
```

`shellArgs` 由 provider 给：`['-c', ...(skipLoginShell?[]:['-l']), commandString]`（`bashProvider.ts:200-206`）—— 有环境快照就 `-c`，否则 `-lc` 走登录 shell 初始化。

### 2.2 "伪持久化"：cwd 靠临时文件回写

每条命令末尾都被拼上 `pwd -P >| $cwdFilePath`（`bashProvider.ts:186`）。命令结束后主进程 `readFileSync` 这个文件、和上次 cwd 比对、`setCwd`（`Shell.ts:395-410`）。这就是为什么 `cd foo` 能"记住"——不是 shell 常驻，而是每次把最终 cwd 写盘再读回。env 变量则靠 session 快照 `source`（`bashProvider.ts:161-173`）。

### 2.3 超时的确切数值

- `Shell.ts:44`：`DEFAULT_TIMEOUT = 30 * 60 * 1000`（30 分钟）—— 这是 `exec()` 的兜底默认，给非 BashTool 调用方用的。
- BashTool 实际传的是 `getDefaultTimeoutMs()`（`BashTool.tsx:860`），最终落到 `src/utils/timeouts.ts`：

```ts
// src/utils/timeouts.ts:2-3
const DEFAULT_TIMEOUT_MS = 120_000 // 2 minutes
const MAX_TIMEOUT_MS = 600_000     // 10 minutes
```

可用 `BASH_DEFAULT_TIMEOUT_MS` / `BASH_MAX_TIMEOUT_MS` 环境变量覆盖（`timeouts.ts:12-38`）。模型可在 `timeout` 参数里指定，上限即 `getMaxTimeoutMs()`（`BashTool.tsx:229`）。

### 2.4 杀进程：tree-kill + SIGKILL

超时/中断的核心在 `src/utils/ShellCommand.ts`。定时器在构造时装好：

```ts
// ShellCommand.ts:275-279
this.#timeoutId = setTimeout(ShellCommandImpl.#handleTimeout, this.#timeout, this)
```

超时回调（`ShellCommand.ts:135-141`）：可自动转后台就转，否则 `#doKill(SIGTERM)`。而 `#doKill` **不管传什么 code，实际都用 tree-kill 发 SIGKILL**：

```ts
// ShellCommand.ts:337-343
#doKill(code?: number): void {
  this.#status = 'killed'
  if (this.#childProcess.pid) {
    treeKill(this.#childProcess.pid, 'SIGKILL')   // 走进程树，杀所有子孙
  }
  this.#resolveExitCode(code ?? SIGKILL)
}
```

`tree-kill` 是 npm 包（`package.json:82` 声明 `"tree-kill": "*"`），POSIX 下用 `ps` 递归找子进程 PID 再逐个 kill。之所以不用进程组 kill，是因为退出码要区分场景。退出码常量（`ShellCommand.ts:49-50`）：`SIGKILL = 137`、`SIGTERM = 143`（即 128+9、128+15）。其它退出码：spawn 失败 126（`Shell.ts:438`）、SIGTERM 正常退出 144（`ShellCommand.ts:200`）、执行前中止 145（`ShellCommand.ts:420`）。

### 2.5 用 `exit` 而不是 `close`——避免等孙进程

```ts
// ShellCommand.ts:269-272
// Use 'exit' not 'close': 'close' waits for stdio to close, which includes
// grandchild processes that inherit file descriptors (e.g. `sleep 30 &`).
// 'exit' fires when the shell itself exits, returning control immediately.
this.#childProcess.once('exit', this.#exitHandler.bind(this))
```

这是关键的僵尸/挂起规避：`sleep 30 &` 之类会继承 fd 的孙进程不会拖住主循环。

### 2.6 输出捕获：合并进单文件 + 轮询 tail

file 模式下 stdout 和 stderr 都指向**同一个文件 fd**，靠 POSIX `O_APPEND` 让每次写原子（seek-to-end+write），从而按时间顺序天然交错、不撕裂（`Shell.ts:289-298` 的长注释）。打开文件用 `O_WRONLY|O_CREAT|O_APPEND|O_NOFOLLOW`（`O_NOFOLLOW` 防沙箱符号链接攻击）。进度不是读流，而是**轮询文件尾部**（`TaskOutput` + `onProgress`）。

给模型的输出有字符上限（`src/utils/shell/outputLimits.ts`）：

```ts
export const BASH_MAX_OUTPUT_UPPER_LIMIT = 150_000
export const BASH_MAX_OUTPUT_DEFAULT = 30_000   // 可用 BASH_MAX_OUTPUT_LENGTH 覆盖
```

磁盘上的输出文件另有硬上限（`src/utils/task/diskOutput.ts:30-31`）：`MAX_TASK_OUTPUT_BYTES = 5 * 1024³`（**5GB**），超了写 `[output truncated: exceeded 5GB disk cap]`。

### 2.7 后台任务：LocalShellTask 框架

三种进后台的方式：
1. **模型显式** `run_in_background: true` → 立刻 `spawnBackgroundTask()`，同步返回 taskId（`BashTool.tsx:989-1003`）。
2. **超时自动转后台**（非 sleep 等命令）：`shellCommand.onTimeout(...)` → `startBackgrounding(...)`（`BashTool.tsx:966-971`）。
3. **assistant/KAIROS 模式** 15 秒预算强制转后台：

```ts
// BashTool.tsx:57
const ASSISTANT_BLOCKING_BUDGET_MS = 15_000;
// BashTool.tsx:610
`Command exceeded the assistant-mode blocking budget (${ASSISTANT_BLOCKING_BUDGET_MS/1000}s) and was moved to the background...`
```

转后台后（`ShellCommand.ts:349-366`）：file 模式子进程继续直写文件 fd（**无 JS 参与**），前台超时被清掉，于是启动**磁盘大小看门狗**每 5 秒 stat 一次，超 5GB 就 SIGKILL：

```ts
// ShellCommand.ts:54
const SIZE_WATCHDOG_INTERVAL_MS = 5_000
// ShellCommand.ts:355-358 注释
// File mode: child writes directly to the fd with no JS involvement.
// ... watch file size to prevent a stuck append loop from filling the disk (768GB incident).
```

`LocalShellTask.tsx` 还有**卡死看门狗**（`STALL_CHECK_INTERVAL_MS = 5_000`、`STALL_THRESHOLD_MS = 45_000`、`STALL_TAIL_BYTES = 1024`，行 24-26）：后台任务 45 秒不长输出、且尾部像交互式提示（`(y/n)`、`Press Enter` 等，`PROMPT_PATTERNS` 行 32-38）就发通知让模型"这命令卡在交互提示了，用 `echo y | cmd` 重跑"。

完成时 `enqueueShellNotification`（`LocalShellTask.tsx:105`）把 `<task-notification>` XML 塞进消息队列通知模型。

### 2.8 中断（Ctrl+C）传播

Ctrl+C / 用户新消息 → `abortController.abort('interrupt')`（`REPL.tsx:4150`、`print.ts:1861`）。**关键区别**：abort 的 reason 是 `'interrupt'` 时，shell **不杀而是保留**，好让模型看到部分输出：

```ts
// ShellCommand.ts:186-193
#abortHandler(): void {
  // On 'interrupt' (user submitted a new message), don't kill — let the
  // caller background the process so the model can see partial output.
  if (this.#abortSignal.reason === 'interrupt') {
    return
  }
  this.kill()
}
```

BashTool 据此判断（`BashTool.tsx:684`）`isInterrupt = result.interrupted && signal.reason === 'interrupt'`。其它 abort 原因（真正取消）才走 `kill()` → tree-kill SIGKILL。

### 2.9 僵尸回收 / 孤儿清理

- 主进程退出时用 `registerCleanup`（`LocalShellTask.tsx:200`）注册 `killTask`。
- **子代理退出**时 `killShellTasksForAgent`（`killShellTasks.ts:53`）杀掉该 agent 起的所有后台 bash——注释直言防"10-day fake-logs.sh zombies"和"prevents 10-day ... zombies"。
- `killTask`（`killShellTasks.ts:16`）调 `shellCommand.kill()` + `cleanup()`，清定时器、解绑 abort 监听、`evictTaskOutput` 删盘上文件。

---

## 三、Codex 的过程管控

### 3.1 两套执行路径

`build_tool_router` 里按模型能力选 shell 工具（`core/src/tools/spec_plan.rs:654-679`）：
- `ConfigShellToolType::UnifiedExec` → 注册 `unified_exec`（持久 PTY），legacy shell 仅作 dispatch-only 保留；
- `Default / Local / ShellCommand` → 注册 legacy `ShellCommandHandler`（一次性 exec）。

新模型（models.json 的 `tool_mode`）走 unified_exec，老路径走一次性 exec。

### 3.2 一次性 exec：spawn 的确切姿势

`spawn_child_async`（`core/src/spawn.rs:51`）用 `tokio::process::Command`：

```rust
// spawn.rs:75-125
cmd.env_clear();                          // 清空环境，只留白名单
cmd.envs(env);
if !network_sandbox_policy.is_enabled() {
    cmd.env(CODEX_SANDBOX_NETWORK_DISABLED_ENV_VAR, "1");
}
#[cfg(unix)] unsafe {
    let detach_from_tty = matches!(stdio_policy, StdioPolicy::RedirectForShellTool);
    #[cfg(target_os = "linux")] let parent_pid = libc::getpid();
    cmd.pre_exec(move || {
        if detach_from_tty { codex_utils_pty::process_group::detach_from_tty()?; }  // setsid()
        #[cfg(target_os = "linux")]
        { codex_utils_pty::process_group::set_parent_death_signal(parent_pid)?; }   // prctl PDEATHSIG
        Ok(())
    });
}
match stdio_policy {
    StdioPolicy::RedirectForShellTool => {
        cmd.stdin(Stdio::null());                              // 防 ripgrep 等死等 stdin
        cmd.stdout(Stdio::piped()).stderr(Stdio::piped());     // stdout/stderr 分离
    }
    ...
}
cmd.kill_on_drop(true).spawn()                                 // Child 被 drop 就 kill
```

三个进程管控要点：
1. **`stdin = Stdio::null()`**——和 ClaudeCode 给命令加 `< /dev/null` 是同一个动机（ripgrep 无参会死等 stdin，注释直接贴了 ripgrep 源码链接，`spawn.rs:110-113`）。
2. **`kill_on_drop(true)`**——tokio 语义：`Child` 句柄一旦 drop 就自动 SIGKILL。
3. **`pre_exec`**：`detach_from_tty()`（`setsid()`）脱离控制终端；Linux 上 `set_parent_death_signal` 用 `prctl(PR_SET_PDEATHSIG, SIGTERM)`，即"父进程一死就给我发 SIGTERM"，这是防孤儿的硬保证。

shell 命令怎么拼（`core/src/shell.rs:22-31`）：`derive_exec_args` 产出 `["/bin/bash", "-c", cmd]`（登录用 `-lc`）。所以 legacy 路径也是**每命令新起 shell**，和 ClaudeCode 一样。

### 3.3 超时与信号常量

```rust
// core/src/exec.rs:58-89
pub const DEFAULT_EXEC_COMMAND_TIMEOUT_MS: u64 = 10_000;   // 一次性 shell 默认 10 秒！
const SIGKILL_CODE: i32 = 9;
const TIMEOUT_CODE: i32 = 64;
const EXIT_CODE_SIGNAL_BASE: i32 = 128;                    // 128 + signal
const EXEC_TIMEOUT_EXIT_CODE: i32 = 124;                   // 约定的 timeout 退出码
const CANCELLATION_TERMINATION_GRACE_PERIOD: Duration = Duration::from_millis(50);
const EXEC_OUTPUT_MAX_BYTES: usize = DEFAULT_OUTPUT_BYTES_CAP;   // = 1 MiB
pub const IO_DRAIN_TIMEOUT_MS: u64 = 2_000;                // 杀掉子进程后再排空 pipe 2 秒
```

模型看到的 `timeout_ms` 参数描述（`shell_spec.rs:169-172`）："Maximum command runtime. **Defaults to 10000 ms.**" —— 与常量吻合。这个 10 秒极短的默认是 Codex 设计上的"逼你别用 shell 跑长任务"。

### 3.4 杀进程：进程组 + 三段升级

核心 `select!` 在 `consume_output`（`core/src/exec.rs:1004-1059`）三路竞速：子进程退出 / 到期（超时或取消）/ Ctrl+C。

```rust
// exec.rs:1009-1058
Some(ExecExpirationOutcome::TimedOut) => {           // 超时：直接杀进程组
    kill_child_process_group(&mut child)?;           // killpg(pgid, SIGKILL)
    child.start_kill()?;
    (synthetic_exit_status(EXIT_CODE_SIGNAL_BASE + TIMEOUT_CODE), true)
}
Some(ExecExpirationOutcome::Cancelled) => {          // 用户取消：优雅升级
    let process_group_id = child.id();
    let should_escalate = terminate_process_group(pgid)?;             // 先 SIGTERM
    match tokio::time::timeout(CANCELLATION_TERMINATION_GRACE_PERIOD, // 等 50ms
                               child.wait()).await {
        Ok(_) => { if should_escalate { kill_process_group(pgid)?; } }// 收尸后补 SIGKILL 清残余
        Err(_) => { kill_child_process_group(&mut child)?; child.start_kill()?; } // 超 50ms 强杀
    }
}
_ = tokio::signal::ctrl_c() => {                      // Ctrl+C：立即强杀
    kill_child_process_group(&mut child)?;
    child.start_kill()?;
}
```

进程组操作实现在 `utils/pty/src/process_group.rs`：

```rust
// process_group.rs — 全是 libc 直调
setsid()                                     // detach_from_tty，失败(EPERM)退回 setpgid(0,0)
setpgid(0, 0)                                // set_process_group：子进程成组长
getpgid(pid) → killpg(pgid, SIGKILL)         // kill_process_group_by_pid：杀整组
killpg(pgid, SIGTERM)                         // terminate_process_group
killpg(pgid, SIGINT)                          // interrupt_process_group（PTY Ctrl+C）
prctl(PR_SET_PDEATHSIG, SIGTERM) + getppid() 复查竞态  // set_parent_death_signal（Linux）
```

对比 ClaudeCode 的 tree-kill（用户态 ps 遍历）：Codex 走**内核进程组** `killpg`，一个系统调用干掉整棵树，更干净可靠。

### 3.5 输出捕获：分离 + 合成，字节封顶

`consume_output`（`exec.rs:983-994`）为 stdout / stderr 各起一个 `tokio::spawn(read_output(...))`。`read_output`（`exec.rs:1100`）循环读 8KB 块，边读边发 `ExecCommandOutputDelta` 事件给 UI 做流式（上限 `MAX_EXEC_OUTPUT_DELTAS_PER_CALL = 10_000` 次，`exec.rs:80`），并用 `append_capped` 封顶到 `max_bytes`：

```rust
// exec.rs:69-80
const READ_CHUNK_SIZE: usize = 8192;
const AGGREGATE_BUFFER_INITIAL_CAPACITY: usize = 8 * 1024;
pub(crate) const MAX_EXEC_OUTPUT_DELTAS_PER_CALL: usize = 10_000;
```

和 ClaudeCode 最大不同：Codex **保留 stdout / stderr 分离**，同时另建一个 `aggregated_output`。合并策略在争用时按比例分配（`exec.rs:872-880`）：

```rust
// Under contention, reserve 1/3 for stdout and 2/3 for stderr; rebalance unused stderr to stdout.
let want_stdout = stdout.text.len().min(max_bytes / 3);
```

杀掉子进程后，还要给读任务 2 秒 (`IO_DRAIN_TIMEOUT_MS`) 排空 pipe，否则 abort（`exec.rs:1064-1088` 的 `await_output`），注释解释：杀直连子进程后孙进程可能仍持有 pipe 写端。

### 3.6 持久 PTY：unified_exec 进程池

`unified_exec/mod.rs` 是 Codex 的"持久 shell"能力，常量（`mod.rs:64-73`）：

```rust
pub(crate) const MIN_YIELD_TIME_MS: u64 = 250;                     // 至少等 250ms 收输出
pub(crate) const MIN_EMPTY_YIELD_TIME_MS: u64 = 5_000;            // 空 write_stdin 至少 5s
pub(crate) const MAX_YIELD_TIME_MS: u64 = 30_000;                // 单次最多等 30s
pub(crate) const DEFAULT_MAX_BACKGROUND_TERMINAL_TIMEOUT_MS: u64 = 300_000;  // 后台终端 5 分钟
pub(crate) const DEFAULT_MAX_OUTPUT_TOKENS: usize = 10_000;
pub(crate) const UNIFIED_EXEC_OUTPUT_MAX_BYTES: usize = 1024 * 1024;         // 1 MiB
pub(crate) const MAX_UNIFIED_EXEC_PROCESSES: usize = 64;          // 进程池上限 64 个
```

模型拿到一个 `process_id`，后续用 `write_stdin` 往同一个 PTY 会话喂输入（`WriteStdinRequest`，`mod.rs:113`）。这才是真正的"持久 shell/交互式会话"：REPL、`ssh`、`python -i` 都靠它。进程存在 `ProcessStore`（`HashMap<i32, ProcessEntry>`，`mod.rs:122`），带 `last_used` 做 LRU。

PTY 底层 `utils/pty/src/pty.rs`：spawn 时 `pre_exec` 里 `setsid()`（`pty.rs:336`），记录 `process_group_id`（`pty.rs:355`）；终止用 `RawPidTerminator`（`pty.rs:419`）→ SIGINT/SIGKILL 打进程组。`ProcessHandle` 实现了 `Drop`（`utils/pty/src/process.rs:267-269`），drop 即 `terminate()`，天然防孤儿。terminate 语义分两级：`request_terminate()`（`process.rs:221`）杀子进程但保留读写任务；`terminate()`（`process.rs:241`）杀子进程+abort 辅助任务。中断用 `signal(ProcessSignal::Interrupt)`（`process.rs:229`）→ SIGINT 打进程组，即模型能对持久会话发"Ctrl+C"。

### 3.7 中断（Ctrl+C）传播：任务级取消

Codex 是双通道（submission queue / event queue）。`Op::Interrupt` 在 `submission_loop`（`core/src/session/handlers.rs:726-727`）→ `interrupt(&sess)` → `sess.interrupt_task()`（`session/mod.rs:3950`）→ `abort_all_tasks(TurnAbortReason::Interrupted)`（`mod.rs:3953`）。

`abort_all_tasks`（`tasks/mod.rs:492`）→ `handle_task_abort` 里的关键升级（`tasks/mod.rs:840-855`）：

```rust
// tasks/mod.rs:841-855
task.cancellation_token.cancel();            // 触发 exec 的 Cancelled 路径（SIGTERM→50ms→SIGKILL）
task.turn_context.turn_metadata_state.cancel_git_enrichment_task();
select! {
    _ = task.done.notified() => {},          // 任务优雅收尾
    _ = tokio::time::sleep(Duration::from_millis(GRACEFULL_INTERRUPTION_TIMEOUT_MS)) => {  // 100ms
        warn!("task {sub_id} didn't complete gracefully after {}ms", ...);
    }
}
task.handle.abort();                         // 兜底 abort tokio 任务
```

`GRACEFULL_INTERRUPTION_TIMEOUT_MS = 100`（`tasks/mod.rs:67`）。所以中断链是：**cancel token → 命令层 SIGTERM/50ms 宽限/SIGKILL 进程组 → 任务层 100ms 宽限 → 强制 abort**。CancellationToken 是 tokio 的协作式取消，比 ClaudeCode 的 AbortSignal 语义更强（能贯穿整棵 future 树）。

### 3.8 exec-server：更新的重构方向

`codex-rs/exec-server/`（`local_process.rs` 47KB 等）把"进程执行/文件系统"抽成独立 server（含 `process_sandbox.rs`），与直接 spawn 并存。属较新路径，默认路径仍是上面的 core 直 spawn，此处不展开。

---

## 四、对比与取舍

### 4.1 shell 模型：伪持久 vs 双模式
- **ClaudeCode**：坚持"每命令新 shell + cwd/env 快照回写"。好处是简单、无状态泄漏、崩溃不留残留会话；代价是无法做真交互（REPL/`python -i` 得靠单独的 tmux 集成，见 `bashProvider.ts` 的 tmux socket 隔离）。
- **Codex**：老模型一次性 exec，新模型上 `unified_exec` 真 PTY 池（64 个）。真交互能力更强（能 `write_stdin`、能对会话发 SIGINT），代价是要管进程生命周期、LRU、64 上限。

### 4.2 超时哲学：宽松 vs 极紧
- ClaudeCode 默认 **120s**、上限 600s，超时优先"转后台不打断"。它把长命令当正常事，靠后台任务 + 完成通知消化。
- Codex 默认 **10s**，短到近乎苛刻——设计意图是"短命令用 shell，长命令请用持久终端或后台"。超时直接判 `EXEC_TIMEOUT_EXIT_CODE=124` 报错回模型。

### 4.3 杀进程：用户态 vs 内核态
- ClaudeCode 用 `tree-kill`（ps 遍历进程树）+ 始终 SIGKILL，简单粗暴、跨平台。
- Codex 用 `killpg` 进程组 + **SIGTERM→50ms→SIGKILL 三段升级**，给 TERM-aware 进程留清理窗口，更"礼貌"、更可靠（内核一次 syscall 覆盖整组），还叠了 `PR_SET_PDEATHSIG` + `kill_on_drop` 双保险。

### 4.4 输出：合并 vs 分离
- ClaudeCode 把 stdout+stderr 合并进**同一文件 fd**（O_APPEND 原子交错），既省内存又天然按时间序，但丢失了流来源信息；进度靠**轮询文件尾**。
- Codex **分离** stdout/stderr（两 pipe 两 task），额外合成 aggregated，并**实时发 delta 事件**流式给 UI。更精细，代价是更多任务/内存管理。

### 4.5 中断语义
- ClaudeCode：abort reason=`'interrupt'` 时**故意不杀**，转后台保留部分输出让模型继续看——很"agent 友好"。
- Codex：中断即取消，走优雅 SIGTERM 升级；协作式 CancellationToken 贯穿整个 turn。语义更"系统化"。

### 4.6 共同点（趋同的工程智慧）
1. 都把 **stdin 关掉/重定向** 防 ripgrep 类命令死等（CC `< /dev/null`；Codex `Stdio::null()`）。
2. 都用**新进程组/新 session**（CC `detached:true`；Codex `setsid`/`setpgid`）以便整组回收。
3. 都有**输出封顶**（CC 5GB 盘 + 30k 字符给模型；Codex 1MiB）。
4. 都特意**不等孙进程**（CC 用 `exit` 非 `close`；Codex 杀后限时 2s 排空 pipe 再放手）。
5. 都用**独立进程死亡通知/句柄 drop** 兜底防僵尸（CC registerCleanup + killShellTasksForAgent；Codex PR_SET_PDEATHSIG + kill_on_drop + Drop impl）。

---

## 附：关键常量速查表

**ClaudeCode**
| 常量 | 值 | 位置 |
|---|---|---|
| exec 兜底超时 | 30 min | `Shell.ts:44` |
| bash 默认超时 | 120s | `timeouts.ts:2` |
| bash 上限超时 | 600s | `timeouts.ts:3` |
| assistant 阻塞预算 | 15s | `BashTool.tsx:57` |
| 进度阈值 | 2s | `BashTool.tsx:55` |
| 大小看门狗间隔 | 5s | `ShellCommand.ts:54` |
| 卡死检查间隔/阈值 | 5s / 45s | `LocalShellTask.tsx:24-25` |
| 输出盘上限 | 5GB | `diskOutput.ts:30` |
| 给模型字符上限 | 30k / 150k | `outputLimits.ts:3-4` |
| kill 信号 | 始终 SIGKILL（tree-kill） | `ShellCommand.ts:340` |

**Codex**
| 常量 | 值 | 位置 |
|---|---|---|
| 一次性 exec 默认超时 | 10s | `exec.rs:58` |
| 取消 SIGTERM→KILL 宽限 | 50ms | `exec.rs:66` |
| 杀后排空 pipe | 2s | `exec.rs:89` |
| timeout 退出码 | 124 | `exec.rs:65` |
| 输出字节上限 | 1 MiB | `pty/lib.rs:12` |
| 读块大小 | 8192 B | `exec.rs:69` |
| delta 事件上限 | 10_000 | `exec.rs:80` |
| 任务中断宽限 | 100ms | `tasks/mod.rs:67` |
| 持久终端超时 | 300s | `unified_exec/mod.rs:69` |
| 持久 yield 范围 | 250ms–30s | `unified_exec/mod.rs:64,68` |
| 持久进程池上限 | 64 | `unified_exec/mod.rs:73` |
