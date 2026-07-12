# Q3 · 超长 bash 输出怎么处理？（ClaudeCode vs Codex 深挖）

> 命题：shell/bash 工具返回几十万字符时，两个 harness 分别怎么截断？从头/尾/中间？阈值（字符/行/token）？截断提示语原文？有没有"写文件让模型按需读"？有没有流式/增量？
>
> 一句话结论：**ClaudeCode = 保留开头（head-keep）+ 全量落盘 + 给模型文件路径按需读**；**Codex = 中间省略（keep head+tail, drop middle）+ 不落盘 + 让模型自己重跑/加预算**。两者阈值都很小（30k 字符 vs 10k 字节），但取舍方向相反。

---

## 一、ClaudeCode（JS/TS）

ClaudeCode 的 bash 输出处理是**四层结构**，从底到顶：内存累加器 → 持久 shell 落盘 → BashTool 复制文件 → 面向模型的 `<persisted-output>` 消息。核心策略是 **head-keep（保留最前面 N 个字符，丢弃尾部）**，单位是**字符数**，并且**全量输出永远写到磁盘**，模型拿到的是"截断预览 + 磁盘文件路径"。

### 1. 阈值常量（字符数，可用环境变量覆盖）

`src/utils/shell/outputLimits.ts:1-14`：

```ts
export const BASH_MAX_OUTPUT_UPPER_LIMIT = 150_000
export const BASH_MAX_OUTPUT_DEFAULT = 30_000

export function getMaxOutputLength(): number {
  const result = validateBoundedIntEnvVar(
    'BASH_MAX_OUTPUT_LENGTH',
    process.env.BASH_MAX_OUTPUT_LENGTH,
    BASH_MAX_OUTPUT_DEFAULT,   // 默认 30_000 字符
    BASH_MAX_OUTPUT_UPPER_LIMIT, // 上限 150_000 字符
  )
  return result.effective
}
```

- **默认 30,000 字符**，**上限 150,000 字符**，环境变量 `BASH_MAX_OUTPUT_LENGTH` 可调（clamp 到 [默认, 上限]）。这是操作员级别的旋钮，不是模型能改的参数。
- 这个环境变量在 `src/utils/managedEnvConstants.ts:133` 被登记为受管理变量，也出现在 `/doctor` 面板（`src/screens/Doctor.tsx:145-147`）。

### 2. head-keep 截断的原始实现

`src/tools/BashTool/utils.ts:133-165` 的 `formatOutput()`（注意：这个函数主要给 notebook 用，见下方"实际主路径"说明，但它最直白地展示了 head-keep 逻辑）：

```ts
export function formatOutput(content: string): { totalLines; truncatedContent; isImage? } {
  const isImage = isImageOutput(content)
  if (isImage) { return { totalLines: 1, truncatedContent: content, isImage } } // 图片不截断

  const maxOutputLength = getMaxOutputLength()          // 30_000
  if (content.length <= maxOutputLength) {              // 没超 → 原样返回
    return { totalLines: countCharInString(content, '\n') + 1, truncatedContent: content, isImage }
  }

  const truncatedPart = content.slice(0, maxOutputLength)   // ★ 只取开头 30k
  const remainingLines = countCharInString(content, '\n', maxOutputLength) + 1
  const truncated = `${truncatedPart}\n\n... [${remainingLines} lines truncated] ...`  // ★ 提示语
  return { totalLines: countCharInString(content, '\n') + 1, truncatedContent: truncated, isImage }
}
```

- **截断方向：HEAD**（`slice(0, maxOutputLength)` 保留最前面）。
- **提示语原文**：`\n\n... [<剩余行数> lines truncated] ...`
- **图片旁路**：`isImageOutput` 命中（`data:image/...;base64,`）直接不截断，交给图像缩放逻辑。

### 3. 内存累加器（安全网，head-keep，~32 MiB）

BashTool 实际执行时用 `EndTruncatingAccumulator` 兜底，`src/utils/stringUtils.ts:140-220`：

```ts
const MAX_STRING_LENGTH = 2 ** 25   // = 33,554,432 ≈ 32 MiB (stringUtils.ts:88)

export class EndTruncatingAccumulator {
  constructor(private readonly maxSize: number = MAX_STRING_LENGTH) {}
  append(data) {
    // 满了就丢弃后续（head-keep）
    if (this.content.length + str.length > this.maxSize) {
      const remainingSpace = this.maxSize - this.content.length
      if (remainingSpace > 0) this.content += str.slice(0, remainingSpace)
      this.isTruncated = true
    } else { this.content += str }
  }
  toString() {
    if (!this.isTruncated) return this.content
    const truncatedKB = Math.round((this.totalBytesReceived - this.maxSize) / 1024)
    return this.content + `\n... [output truncated - ${truncatedKB}KB removed]`  // ★ 另一种提示语
  }
}
```

- BashTool.tsx:636 `const stdoutAccumulator = new EndTruncatingAccumulator()` 用**默认 32 MiB**。这是防 OOM 的内存上限，不是给模型看的 30k 预览。
- 名字叫 "EndTruncating"，语义是"截断掉末尾"，同样是 head-keep，提示语 `\n... [output truncated - NKB removed]`。

### 4. 持久 shell：全量落盘 + 只读回开头 30k

真正的截断+落盘在持久 shell 的输出对象 `src/utils/task/TaskOutput.ts`：

```ts
// TaskOutput.ts:297-311  从磁盘 output 文件只读回前 getMaxOutputLength() 字节
async #readStdoutFromFile(): Promise<string> {
  const maxBytes = getMaxOutputLength()               // 30_000
  const result = await readFileRange(this.path, 0, maxBytes)   // ★ 只读开头
  ...
  this.#outputFileSize = bytesTotal
  this.#outputFileRedundant = bytesTotal <= bytesRead // 全读完了 → 文件可删
  return content
}

// TaskOutput.ts:286-293  pipe 模式（hooks）：给最后 5 行 + 通知
const recent = this.#recentLines.getRecent(5)
const notice = `\nOutput truncated (${sizeKB}KB total). Full output saved to: ${this.path}`
return tail ? tail + notice : notice.trimStart()
```

关键点：**完整输出先落到磁盘文件 `this.path`**，然后只把**前 30k 字节**读回内存给模型。`#readStdoutFromFile` 走 head（`readFileRange(path, 0, maxBytes)`），pipe 模式走 tail（最后 5 行）。

### 5. BashTool 把落盘文件复制到 tool-results 目录

`src/tools/BashTool/BashTool.tsx:728-753`：

```ts
// Large output: the file on disk has more than getMaxOutputLength() bytes.
// stdout already contains the first chunk (from getStdout()). Copy the
// output file to the tool-results dir so the model can read it via FileRead.
// If > 64 MB, truncate after copying.
const MAX_PERSISTED_SIZE = 64 * 1024 * 1024;   // ★ 64 MiB 硬顶
if (result.outputFilePath && result.outputTaskId) {
  const fileStat = await fsStat(result.outputFilePath);
  persistedOutputSize = fileStat.size;
  const dest = getToolResultPath(result.outputTaskId, false);
  if (fileStat.size > MAX_PERSISTED_SIZE) {
    await fsTruncate(result.outputFilePath, MAX_PERSISTED_SIZE);  // 超 64MB 才砍
  }
  try { await link(result.outputFilePath, dest); }   // 优先硬链接
  catch { await copyFile(result.outputFilePath, dest); }  // 失败退化为复制
  persistedOutputPath = dest;
}
```

- **`MAX_PERSISTED_SIZE = 64 * 1024 * 1024` = 64 MiB**：给模型保留的磁盘全量输出上限；超过才截断磁盘文件。
- 优先 `link()`（硬链接，零拷贝），失败退化 `copyFile()`。

### 6. 面向模型的 `<persisted-output>` 消息（含 2KB 预览）

`mapToolResultToToolResultBlockParam`（BashTool.tsx:591-599）在有 `persistedOutputPath` 时改写 tool_result：

```ts
if (persistedOutputPath) {
  const preview = generatePreview(processedStdout, PREVIEW_SIZE_BYTES)  // 2000 字节
  processedStdout = buildLargeToolResultMessage({
    filepath: persistedOutputPath,
    originalSize: persistedOutputSize ?? 0,
    isJson: false,
    preview: preview.preview,
    hasMore: preview.hasMore,
  })
}
```

消息模板 `src/utils/toolResultStorage.ts:189-199`（**这就是给模型的完整原文**）：

```ts
export const PERSISTED_OUTPUT_TAG = '<persisted-output>'         // :30
export const PREVIEW_SIZE_BYTES = 2000                          // :109

export function buildLargeToolResultMessage(result): string {
  let message = `${PERSISTED_OUTPUT_TAG}\n`
  message += `Output too large (${formatFileSize(result.originalSize)}). Full output saved to: ${result.filepath}\n\n`
  message += `Preview (first ${formatFileSize(PREVIEW_SIZE_BYTES)}):\n`
  message += result.preview
  message += result.hasMore ? '\n...\n' : '\n'
  message += PERSISTED_OUTPUT_CLOSING_TAG   // '</persisted-output>'
  return message
}
```

渲染给模型的样子：
```
<persisted-output>
Output too large (1.2MB). Full output saved to: /…/tool-results/<taskId>

Preview (first 2.0KB):
<前 2000 字节内容>
...
</persisted-output>
```

- **预览取开头 2000 字节**（`generatePreview(processedStdout, PREVIEW_SIZE_BYTES)`，仍是 head）。
- 明确告诉模型完整输出的**文件路径**，模型可以用 FileRead / `tail` 去按需读。AgentTool 的提示语也印证这点：`AgentTool.tsx:1329` "you can check progress before completion by using FileRead or Bash tail on the output file"。

### 7. 通用工具结果持久化层（对所有工具生效）

除了 bash 专属逻辑，还有一层与工具无关的 `getPersistenceThreshold`（`toolResultStorage.ts:55-78`）：

```ts
export const DEFAULT_MAX_RESULT_SIZE_CHARS = 50_000   // src/constants/toolLimits.ts:13
// BashTool 声明 maxResultSizeChars: 30_000 (BashTool.tsx:424)

export function getPersistenceThreshold(toolName, declaredMaxResultSizeChars): number {
  if (!Number.isFinite(declaredMaxResultSizeChars)) return declaredMaxResultSizeChars  // Infinity=opt-out(Read)
  const override = overrides?.[toolName]  // GrowthBook flag 'tengu_satin_quoll' 可按工具覆盖
  if (typeof override === 'number' && Number.isFinite(override) && override > 0) return override
  return Math.min(declaredMaxResultSizeChars, DEFAULT_MAX_RESULT_SIZE_CHARS)  // 取 min
}
```

- **全局默认 `DEFAULT_MAX_RESULT_SIZE_CHARS = 50_000`**，BashTool 自己声明 `maxResultSizeChars: 30_000`，有效值 = `min(30_000, 50_000) = 30_000`。
- 超过这个阈值的任何工具结果都会被 `maybePersistLargeToolResult` 落盘并换成 `<persisted-output>` 消息。`Read` 工具用 `Infinity` 明确 opt-out（自己就是读文件的，再落盘循环了）。
- 运行时可用 GrowthBook flag `tengu_satin_quoll` 按工具名覆盖阈值。

### 8. 流式 / 增量 / 后台

- **UI 增量**：`call()` 带 `onProgress` 回调（BashTool.tsx:624, 663-666），共享轮询器把进行中的输出推给 UI（不是推给模型）。
- **后台任务**：命令超过阻塞预算会自动转后台（`assistantAutoBackgrounded`），tool_result 里塞 `backgroundInfo`（BashTool.tsx:606-615）："Command running in background with ID: … Output is being written to: <path>"，输出持续写文件，模型被通知后自己去读。`run_in_background` 参数可主动后台化。

**ClaudeCode 小结**：字符单位、head-keep、默认 30k、上限 150k、内存兜底 32MiB、磁盘全量 64MiB；模型拿到"前 2KB 预览 + 完整文件路径"，可按需 FileRead/tail。核心哲学是**不丢数据（全量落盘）+ 显式让模型二次读取**。

---

## 二、Codex（Rust）

Codex 的策略与 ClaudeCode 几乎正相反：**中间省略（keep head + tail, drop middle）**，单位默认是**字节**（策略可切 token），阈值小（默认 10,000 字节），**不落盘给模型读**，靠模型自己"加预算重取"或"重跑命令加 head/tail"。

### 1. 截断策略类型：字节 or token

`codex-rs/protocol/src/protocol.rs:3282-3317`：

```rust
#[serde(tag = "mode", content = "limit", rename_all = "snake_case")]
pub enum TruncationPolicy {
    Bytes(usize),
    Tokens(usize),
}
impl TruncationPolicy {
    pub fn token_budget(&self) -> usize {   // Bytes→tokens 用 ÷4
        match self {
            TruncationPolicy::Bytes(bytes) => approx_tokens_from_byte_count(*bytes) as usize,
            TruncationPolicy::Tokens(tokens) => *tokens,
        }
    }
    pub fn byte_budget(&self) -> usize {    // Tokens→bytes 用 ×4
        match self {
            TruncationPolicy::Bytes(bytes) => *bytes,
            TruncationPolicy::Tokens(tokens) => approx_bytes_for_tokens(*tokens),
        }
    }
}
```

**默认值**由 `models.json` 每个模型下发，`codex-rs/models-manager/models.json:15-18`（每个模型条目都是同一份）：

```json
"truncation_policy": { "mode": "bytes", "limit": 10000 }
```

即**默认 `Bytes(10_000)` = 10 KB**（约 2500 token，按 4 字节/token）。硬编码兜底在 `models-manager/src/model_info.rs:148`：`truncation_policy: TruncationPolicyConfig::bytes(/*limit*/ 10_000)`。**服务端可以按模型下发覆盖**（甚至切成 `Tokens` 模式），这点比 ClaudeCode 的静态环境变量更动态。

token↔byte 换算常量 `codex-rs/utils/string/src/truncate.rs:4`：`const APPROX_BYTES_PER_TOKEN: usize = 4;`

### 2. 中间省略的实现（keep head + tail）

`codex-rs/utils/string/src/truncate.rs:38-153`：

```rust
fn truncate_with_byte_estimate(s, max_bytes, use_tokens) -> String {
    if s.len() <= max_bytes { return s.to_string(); }
    let (left_budget, right_budget) = split_budget(max_bytes);      // ★ 对半分
    let (removed_chars, left, right) = split_string(s, left_budget, right_budget);
    let marker = format_truncation_marker(use_tokens, removed_units(...));
    assemble_truncated_output(left, right, &marker)                // left + marker + right
}

fn split_budget(budget: usize) -> (usize, usize) {   // :126
    let left = budget / 2;
    (left, budget - left)                             // 头一半、尾一半
}

fn format_truncation_marker(use_tokens: bool, removed_count: u64) -> String {   // :131
    if use_tokens { format!("…{removed_count} tokens truncated…") }
    else          { format!("…{removed_count} chars truncated…") }
}

fn assemble_truncated_output(prefix, suffix, marker) -> String {   // :147
    // prefix(头) + marker(中间标记) + suffix(尾)
}
```

- **截断方向：MIDDLE**。`split_budget` 把预算对半分给头和尾，`split_string`（:86）按字符边界保留前 `left` 字节 + 后 `right` 字节，中间挖掉。
- **中间插入的标记原文**：`…<被删数量> chars truncated…`（字节模式）或 `…<N> tokens truncated…`（token 模式）。注意是中文省略号风格的 `…`。

### 3. 顶层格式化：带 Warning 头

`codex-rs/utils/output-truncation/src/lib.rs:12-30`：

```rust
pub fn formatted_truncate_text(content: &str, policy: TruncationPolicy) -> String {
    if content.len() <= policy.byte_budget() { return content.to_string(); }
    let original_token_count = approx_token_count(content);
    let total_lines = content.lines().count();
    let result = truncate_text(content, policy);
    format!(
        "Warning: truncated output (original token count: {original_token_count})\n\
         Total output lines: {total_lines}\n\n{result}"
    )
}

pub fn truncate_text(content: &str, policy: TruncationPolicy) -> String {
    match policy {
        TruncationPolicy::Bytes(bytes)   => truncate_middle_chars(content, bytes),
        TruncationPolicy::Tokens(tokens) => truncate_middle_with_token_budget(content, tokens).0,
    }
}
```

**给模型的完整原文样式**（头 + 中间 marker + 尾）：
```
Warning: truncated output (original token count: 41234)
Total output lines: 8021

<前半部分内容>…37000 chars truncated…<后半部分内容>
```

### 4. 接到 shell 工具的位置

`codex-rs/core/src/tools/mod.rs:80-117` 两个入口：

```rust
// :82 结构化版本：额外拼 Exit code / Wall time / Total output lines
pub fn format_exec_output_for_model(exec_output, truncation_policy) -> String {
    let content = build_content_with_timeout(exec_output);
    let total_lines = content.lines().count();
    let formatted_output = truncate_text(&content, truncation_policy);
    let mut sections = Vec::new();
    sections.push(format!("Exit code: {}", exec_output.exit_code));
    sections.push(format!("Wall time: {duration_seconds} seconds"));
    if total_lines != formatted_output.lines().count() {
        sections.push(format!("Total output lines: {total_lines}"));   // 只有截断了才加这行
    }
    sections.push("Output:".to_string());
    sections.push(formatted_output);
    sections.join("\n")
}

// :109 字符串版本（走 formatted_truncate_text 的 Warning 头）
pub fn format_exec_output_str(exec_output, truncation_policy) -> String {
    let content = build_content_with_timeout(exec_output);
    formatted_truncate_text(&content, truncation_policy)
}
```

- 经典 shell handler `codex-rs/core/src/tools/handlers/shell.rs:232` 调用：
  `format_exec_output_str(output, turn.model_info.truncation_policy.into())` —— 用**该模型的 truncation_policy**（默认 Bytes(10_000)）。
- 命令超时时 `build_content_with_timeout`（mod.rs:120）会前置一行 `command timed out after {ms} milliseconds`。
- **MCP / 结构化工具输出有 1.2× 余量**：`core/src/tools/context.rs:146` `truncate_function_output_payload(&payload, self.truncation_policy * 1.2)`。`Mul<f64>` 实现在 `protocol.rs:3319`（`bytes * 1.2` 向上取整）。

### 5. unified_exec（持久 PTY 会话）：token 预算 + 模型可加码

这是 Codex 较新的持久 shell 路径，用 **token 预算**而非字节，且**模型可以自己指定 `max_output_tokens`**：

- 默认预算 `codex-rs/core/src/unified_exec/mod.rs:70`：`const DEFAULT_MAX_OUTPUT_TOKENS: usize = 10_000;`
- 发给模型的工具 schema `codex-rs/core/src/tools/handlers/shell_spec.rs:52-56`（**给模型的原文**）：
  ```
  "max_output_tokens": "Output token budget. Defaults to 10000 tokens; larger requests may be capped by policy."
  ```
- 最终预算取二者较小值 `core/src/tools/context.rs:409-411`：
  ```rust
  fn model_output_max_tokens(&self) -> usize {
      resolve_max_tokens(self.max_output_tokens)          // 模型给的，默认 10000
          .min(self.truncation_policy.token_budget())     // 与模型策略预算取 min
  }
  ```
  `resolve_max_tokens`（mod.rs:177）：`max_tokens.unwrap_or(DEFAULT_MAX_OUTPUT_TOKENS)`。
- 实际截断 `context.rs:413-441` `truncated_output`：仍走 `formatted_truncate_text` / `truncate_text`（中间省略），若 live buffer 已经丢过字节，会额外前置 marker `... {omitted_bytes} bytes omitted ...`（mod.rs:181 `format_output_omission_marker`）。

**内部环形缓冲上限**（限制活会话内存，不是给模型的）：`core/src/unified_exec/mod.rs:71-72`：
```rust
pub(crate) const UNIFIED_EXEC_OUTPUT_MAX_BYTES: usize = 1024 * 1024;          // 1 MiB
pub(crate) const UNIFIED_EXEC_OUTPUT_MAX_TOKENS: usize = UNIFIED_EXEC_OUTPUT_MAX_BYTES / 4;  // 262,144 token
```
这是一个 head/tail 环形缓冲（`unified_exec/head_tail_buffer.rs`），live 会话最多缓 1 MiB（头尾各留），超了从中间挤掉。

### 6. 流式 / 增量

- **增量 delta**：`core/src/unified_exec/async_watcher.rs:35` `const UNIFIED_EXEC_OUTPUT_DELTA_MAX_BYTES: usize = 8192;` —— 持久会话每次增量输出块最大 8 KB。
- **yield 节奏**：`exec_command` 的 `yield_time_ms` 参数（shell_spec.rs:48）"Defaults to 10000 ms; effective range is 250-30000 ms"；`write_stdin` 可继续和会话交互（poll 5000-300000ms）。这构成 Codex 的"流式/交互式"读取机制——模型主动多次拉取，而不是一次性拿全部。

**Codex 小结**：默认字节单位、中间省略、默认 10k 字节（可服务端下发切 token）、MCP 1.2× 余量；unified_exec 走 token 预算（默认 10k，模型可加码但被策略 min 封顶），live 缓冲 1 MiB、增量块 8 KB。核心哲学是**保住首尾两端（错误常在末尾、命令回显在开头）+ 让模型自己重取，不做磁盘旁路**。

---

## 三、对比与取舍

| 维度 | ClaudeCode (JS) | Codex (Rust) |
|---|---|---|
| 计量单位 | **字符数** | **字节**（策略可切 token；默认 bytes） |
| 默认阈值 | **30,000 字符**（`BASH_MAX_OUTPUT_DEFAULT`） | **10,000 字节**（models.json，约 2500 token） |
| 上限/可调 | 上限 150k，环境变量 `BASH_MAX_OUTPUT_LENGTH`（操作员） | 服务端按模型下发 `truncation_policy`；unified_exec 模型可传 `max_output_tokens` |
| 截断方向 | **HEAD**（保留开头，丢尾部） | **MIDDLE**（保留头+尾，挖中间） |
| 截断标记原文 | `... [N lines truncated] ...` / `... [output truncated - NKB removed]`；预览段 `Preview (first 2.0KB)` | `…N chars/tokens truncated…`（正中）+ 头部 `Warning: truncated output (original token count: N)` |
| 写文件让模型读 | **有**：全量落盘（≤64MiB），tool_result 给 `<persisted-output>` 含路径+2KB 预览，模型 FileRead/tail | **无**：只中间截断塞标记，不给文件路径 |
| 磁盘/内存上限 | 磁盘 64 MiB（`MAX_PERSISTED_SIZE`）、内存 32 MiB（`MAX_STRING_LENGTH=2^25`） | live 缓冲 1 MiB 环形（`UNIFIED_EXEC_OUTPUT_MAX_BYTES`） |
| 模型能否要更多 | 不能（只有操作员改 env） | **能**：`max_output_tokens`，但被 `min(策略预算)` 封顶 |
| 流式/增量 | UI onProgress + 后台任务写文件 | unified_exec 8KB delta 块 + `yield_time_ms`/`write_stdin` 交互拉取 |
| 通用工具层 | `DEFAULT_MAX_RESULT_SIZE_CHARS=50_000`，所有工具超阈值都落盘 | MCP 输出 `truncation_policy * 1.2` 余量 |

**为什么会这样分道扬镳：**

1. **head vs middle**：ClaudeCode 赌"重要信息在开头 / 输出是自上而下读的"（编译、安装、测试的关键报错常在前面），尾部丢了也没关系——反正**全量都在磁盘**，需要尾部就 `tail` 那个文件。Codex 赌"shell 输出首尾都重要"——命令回显/启动信息在**开头**，真正的错误和退出码在**结尾**，所以中间省略两头都保住；它不落盘，丢了中间就真丢了，但换来实现极简、无文件 IO。

2. **落盘 vs 不落盘**：ClaudeCode 选择"零数据丢失"——完整输出永远写盘（`TaskOutput` 落到 session 目录，BashTool 再 link 到 tool-results），模型拿到路径后能二次精确读取（配合 FileRead 的 offset/limit）。代价是多层文件管理逻辑 + 64MiB 磁盘占用。Codex 选择"模型自驱"——不给文件，模型要么把 `max_output_tokens` 调大重取（unified_exec），要么自己重跑命令加 `head`/`tail`/`grep`。代价是可能丢中间数据，好处是无状态、无清理负担。

3. **字符 vs token 预算**：ClaudeCode 用字符数（简单、确定），阈值偏大（30k）。Codex 默认字节但内建 token 换算（`APPROX_BYTES_PER_TOKEN=4`），且**服务端可按模型把策略切成 token 模式**——直接把截断和上下文窗口经济学绑定，阈值偏小（10k 字节 ≈ 2.5k token）更省 context。Codex 的策略是可远程下发的模型元数据，ClaudeCode 的是本地静态常量 + GrowthBook 覆盖。

4. **共同点**：两者都(a)对图片旁路截断；(b)都有"内部大缓冲上限"防 OOM（CC 32MiB 内存/64MiB 磁盘，Codex 1MiB 环形）；(c)都把"给模型的阈值"设得远小于"物理能承载的量"，即**截断是为省 token，不是为省内存**；(d)都在截断标记里报告"丢了多少"（行数/字符数/KB/token），让模型知道有缺失。

---

## 四、确切常量速查表

**ClaudeCode**
- `BASH_MAX_OUTPUT_DEFAULT = 30_000` 字符 — `src/utils/shell/outputLimits.ts:4`
- `BASH_MAX_OUTPUT_UPPER_LIMIT = 150_000` 字符 — `outputLimits.ts:3`
- 环境变量 `BASH_MAX_OUTPUT_LENGTH` — `outputLimits.ts:8`
- `MAX_STRING_LENGTH = 2**25` (33,554,432 ≈32MiB) 累加器上限 — `src/utils/stringUtils.ts:88`
- 累加器提示语 `\n... [output truncated - NKB removed]` — `stringUtils.ts:188`
- `formatOutput` 提示语 `\n\n... [N lines truncated] ...` — `src/tools/BashTool/utils.ts:158`
- `MAX_PERSISTED_SIZE = 64 * 1024 * 1024` (64MiB) — `src/tools/BashTool/BashTool.tsx:732`
- `PREVIEW_SIZE_BYTES = 2000` — `src/utils/toolResultStorage.ts:109`
- `<persisted-output>` 消息模板 — `toolResultStorage.ts:189-199`
- `DEFAULT_MAX_RESULT_SIZE_CHARS = 50_000` — `src/constants/toolLimits.ts:13`
- BashTool `maxResultSizeChars: 30_000` — `BashTool.tsx:424`
- 覆盖阈值的 GrowthBook flag `tengu_satin_quoll` — `toolResultStorage.ts:43`

**Codex**
- `enum TruncationPolicy { Bytes(usize), Tokens(usize) }` — `codex-rs/protocol/src/protocol.rs:3284`
- 默认 `{ "mode": "bytes", "limit": 10000 }` (=Bytes(10_000)) — `codex-rs/models-manager/models.json:15-18` + 兜底 `model_info.rs:148`
- `APPROX_BYTES_PER_TOKEN = 4` — `codex-rs/utils/string/src/truncate.rs:4`
- `split_budget`: 头尾对半（`left=budget/2`) — `truncate.rs:126-129`
- 中间标记 `…N chars/tokens truncated…` — `truncate.rs:131-137`
- Warning 头 `Warning: truncated output (original token count: N)\nTotal output lines: M` — `codex-rs/utils/output-truncation/src/lib.rs:20-22`
- MCP 输出 1.2× 余量 (`policy * 1.2`) — `core/src/tools/context.rs:146` + `protocol.rs:3319`
- unified_exec `DEFAULT_MAX_OUTPUT_TOKENS = 10_000` — `core/src/unified_exec/mod.rs:70`
- 模型可传 `max_output_tokens`（默认 10000，被策略 min 封顶）— `shell_spec.rs:52-56` + `context.rs:409-411`
- `UNIFIED_EXEC_OUTPUT_MAX_BYTES = 1 MiB` / `..._MAX_TOKENS = 262,144` — `unified_exec/mod.rs:71-72`
- 增量块 `UNIFIED_EXEC_OUTPUT_DELTA_MAX_BYTES = 8192` — `unified_exec/async_watcher.rs:35`
- 省略标记 `... N bytes omitted ...` — `unified_exec/mod.rs:181`
- `yield_time_ms` 默认 10000ms (250-30000) — `shell_spec.rs:48`
