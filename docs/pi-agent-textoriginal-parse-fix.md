# gnhf 修复：pi agent 最终输出被 ```yaml fence 包裹导致解析失败（failed 回滚）

## 一句话

gnhf 用 `--agent pi` 自主迭代时，pi 的 assistant 最终回复可能把 JSON 包在 ```yaml fence 里
（`text` 字段），而干净的 JSON 在 `textOriginal` 字段——gnhf 之前只读 `text` 导致 `parseAgentOutput`
失败，整轮被判 `failed` 并回滚改动。修复：`textFromContentBlock` 优先取 `textOriginal`。

## 背景 / 症状

用户在 Flux（HarmonyOS 项目）用 gnhf 做"驱动方法"自主迭代（objective 文件 + `--agent pi`）。
每轮 pi agent 干完活、改动正确、`build_project` 通过，但 gnhf 报：

```
× gnhf stopped
  pi ran for 26s before: Failed to parse pi output: pi output did not contain a parseable JSON object
  iterations  1 total  0 good  1 failed
  branch diff 0 commits
```

**本质**：agent 改对了、build 绿，但 gnhf 解析 pi 的最终 JSON 失败 → 判 `failed` → **回滚了 agent 的全部改动**（`0 commits`，工作区恢复干净）。这导致 gnhf **每一轮都失败回滚**，驱动系统无法推进。

## 根因

`pi.ts` 提取 assistant 最终回复文本的 `textFromContentBlock` 只取 `block.text`：

```ts
function textFromContentBlock(block: unknown): string | null {
  if (typeof block === "string") return block;
  if (!isRecord(block)) return null;
  if (typeof block.text === "string") return block.text;
  if (typeof block.content === "string") return block.content;
  return null;
}
```

而 pi 在 `--mode json` 下，assistant 的最终 content block 形如（deepseek-v4-flash 实测）：

```json
{ "type": "text",
  "text": "```yaml\nsuccess: true\n...```",
  "textOriginal": "{\"success\":true,\"...\":...}" }
```

- **`text`** = 被 wrap 成 ```yaml fence 的**非 JSON**（`parseAgentOutput` 解析它失败）
- **`textOriginal`** = **干净 JSON**（正是 gnhf 要的）

gnhf 取了 `text` → `parseAgentOutput` 抛 `did not contain a parseable JSON object` → 整轮 failed。
且 `textOriginal` 在 gnhf 源码里**从未被引用**（`grep textOriginal` 无匹配），说明这是 pi 侧引入的、gnhf 未适配的字段。

## 修复

`src/core/agents/pi.ts` `textFromContentBlock` —— 优先取 `textOriginal`（无 fence 的纯 JSON），
fallback 到 `text`：

```ts
function textFromContentBlock(block: unknown): string | null {
  if (typeof block === "string") return block;
  if (!isRecord(block)) return null;
  // pi 有时把最终 JSON 放在 textOriginal（干净 JSON），而 text 被 wrap 成 ```yaml fence。
  // 优先取 textOriginal（无 fence 的纯 JSON），fallback 到 text。
  if (typeof block.textOriginal === "string") return block.textOriginal;
  if (typeof block.text === "string") return block.text;
  if (typeof block.content === "string") return block.content;
  return null;
}
```

改完 `npx tsdown` 重新 build dist/cli.mjs。

## 验证（冒烟 objective）

用同一 gnhf objective（"最小改动：移除 CanvasView 标题的 U5 字样"）重跑：

- **修复前**：`1 good 0 failed` → 实际 `1 failed`，`0 commits`（parse fail，改动被回滚）
- **修复后**：`iterations 1 total  1 good  0 failed`，`branch diff 1 commit`，改动成功提交 ✅

同时确认修复无回归：转译层 3 个 passkey case（flux-translate-coincident/point-on-object/symmetric）
仍 `rate 1.000`。

## 为什么必须修（对本机驱动系统的影响）

本机有一套"驱动方法"开发系统：**我（orchestrator）点火 → gnhf 自主迭代（agent=pi）→ passkey 判据**。
gnhf 是固定执行引擎，但**固定的前提是它能正确消费 pi 的输出**。这个 bug 让 gnhf 每轮都
failed 回滚——无论 agent 干得多对，成果都被丢弃，驱动系统无法多轮推进。修复它才能让
"gnhf 自主 + passkey 判据"真正转起来。

## 相关

- gnhf 版本：0.1.49（本地 `~/.local/bin/gnhf` → `code/gnhf/dist/cli.mjs`）。
- 相关 gnhf 既有 fix：`f47d916 fix(agents): recover wrapped Pi JSON output`（处理 pi JSON 被 wrap，
  但未覆盖 `textOriginal` 这种字段，本次补上）。
- 注意：gnhf 通过软链发布，改源码后必须 `npx tsdown` 重 build，`dist/cli.mjs` 更新才生效。
