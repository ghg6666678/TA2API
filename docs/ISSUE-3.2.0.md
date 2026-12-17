# TeleAgent 3.2.0 内核适配：环境变量前缀改名、X-App-Version 校验、工具禁用失效

## 背景

把桌面端升级到 **TeleAgent 3.2.0**（内核 `v3.2.0-release-v3-2-0-20261204162340`，2026-12-07 构建，
`.version.json` 的 `superAgentCode`）之后，反代所有模型请求都失败。排查发现三个不兼容点：
前两个我已经修了（供其他适配方参考），**第三个还没修，想请作者确认 3.2.0 的工具禁用机制是不是变了**。

模型目录新增了三个模型（`xing4.1-preview` / `qwen4-max` / `kimi-k3.1-pro-a`），原有三个 `chat-*`
仍在，目录 JSON 结构没变，反代能自动识别——这部分没问题。

## 1. 环境变量前缀从 `OPENCODE_*` 改成 `TELEAGENT_*`（已修）

**现象**（修复前）：

```json
{"error":{"message":"上游错误：provider \"NewApi\" not found","type":"upstream_error"}}
```

内核日志：`prompt_async: session ses_…: provider "NewApi" not found`。

**原因**：3.2.0 内核二进制里 `OPENCODE_` 出现 **0 次**，`OPENCODE_CONFIG_CONTENT` 不被读取，
我们下发的 provider 配置（`provider.NewApi.models` 等）没加载。新版认的是：

```
TELEAGENT_CONFIG_CONTENT           # provider 配置（内容结构与旧版相同）
TELEAGENT_SERVER_USERNAME / PASSWORD
TELEAGENT_CLIENT
TELEAGENT_DISABLE_PROJECT_CONFIG
TELEAGENT_SHELL_PATH_PERMISSION_MODE
```

**验证**：只额外传 `TELEAGENT_CONFIG_CONTENT`（内容同 `OPENCODE_CONFIG_CONTENT`），
`GET /config/providers` 里 `NewApi` 立刻出现，报错消失。

**修复**：同时下发两套前缀（旧 `OPENCODE_*` 保留给未升级的内核）。

## 2. `X-App-Version` 必须是桌面端版本，不能用内核构建串（已修）

**现象**：provider 恢复后上游返回：

```json
{"code":40301,"message":"检测到客户端版本过低，请检查新版本并升级以继续使用"}
```

**原因**：内核发往上游的 `X-App-Version` 来自 `SUPER_AGENT_APP_VERSION`。
我们传的是内核构建串 `v3.2.0-release-v3-2-0-20261204162340`（来自 `kernelVersion()` =
`.version.json` 的 `superAgentCode`），网关只认桌面端版本 `3.2.0`。

**证据**（抓包看到的内核实际请求头）：

```
x-app-version: v3.2.0-release-v3-2-0-20261204162340   → 403 40301
```

把 `SUPER_AGENT_APP_VERSION` 换成 `3.2.0` 后，同一请求返回 200。

**修复**：新增 `appVersionForHeader()`，取值顺序 `TA_APP_VERSION` 环境变量 →
桌面端 exe 的 PE 版本资源（`C:\Program Files\TeleAgent\TeleAgent.exe`，UTF-16LE 分块扫
`FileVersion`）→ 兜底 `3.2.0`。

**建议**：`superAgentCode`（内核构建串）和桌面端 `appVersion`（`3.2.0`）是两种东西，
前者只能用于日志/诊断。

## 3. 内核自带工具没有被禁用，抢在客户端工具之前自己执行（未修，请作者确认）

**现象**：客户端请求带了 `tools`（例如 `shell`），模型**没有**通过工具桥返回 `tool_calls`，
而是直接在内核自己的目录里执行了命令，把结果写进回答：

```
请求 tools=[shell] → 返回 finish_reason=stop、tool_calls=null
content: 当前目录 D:\Program Files\TA2API\runtime 下没有普通文件，只有 7 个子目录…
```

同一请求在内核日志里：

```
[perm] tool=exec_command action=allow by=*:*          ← 被放行
[tool] truncate tool=exec_command outputLen=533       ← 实际执行了
```

**旧版（3.1.x）里这套禁用依赖两件事**：

1. 下发配置里的 `permission` 表：`bash` / `bash.windows` / `powershell` / `read` / `write` /
   `edit` / `glob` / `grep` / `list` / `apply_patch` / `webfetch` / … 全部 `deny`
   （见 `lib/kernel.mjs` 的 `KERNEL_TOOL_DENY`）；
2. 工具中继轮在 `POST /session/:id/prompt_async` 的 `body.tools` 里把内置工具全部置 `false`，
   只保留 MCP 桥挂进来的 `ta_*` 工具（见 `lib/shim.mjs` 的 `promptAsync`）。

**新版可能变了**（这是需要作者确认的部分）：

- 3.2.0 更新日志写「**支持按需搜索加载工具**」「支持原生异步工具调用」。工具集可能在 3.2.0 改成
  按需/搜索式加载，旧的 `permission` 按名字匹配可能不再覆盖全部内置工具；
- 日志里实际运行的 **`exec_command` 不在 `KERNEL_TOOL_DENY` 名单里**（名单里是 `bash` / `powershell`），
  疑似工具被改名或重构，导致 deny 表未命中 → `action=allow by=*:*`；
- `builtinFlags()` 依赖 `GET /experimental/tool/ids` 列出非 `ta_*` 的工具并置 `false`，
  这个列表在 3.2.0 里是否还包含这些工具也要确认。

**影响**：客户端工具调用（工具中继）失效；模型在反代进程自己的 `runtime/` 目录里实际执行命令，
对 Codex / Claude Code 这类客户端是错误的沙箱。

**复现步骤**：

```bash
curl -s http://127.0.0.1:8787/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"chat-flash","stream":false,
       "messages":[{"role":"user","content":"列出当前目录文件名"}],
       "tools":[{"type":"function","function":{"name":"shell","description":"run shell",
         "parameters":{"type":"object","properties":{"command":{"type":"array","items":{"type":"string"}}}}}}]}'
```

期望：返回 `tool_calls`（模型要求客户端执行 shell）；实际：`finish_reason=stop`，
回答里直接列出了一个磁盘目录的内容。

**想请作者核对**：3.2.0 里禁用内核自带工具的正确方式是什么？是 `permission` 表要改用新工具名，
还是 `prompt_async` 的 `tools` 开关语义变了（或新增了开关）？

## 环境

- Windows 10/11，Node v22.23.4
- TeleAgent 桌面端 3.2.0，内核 `v3.2.0-release-v3-2-0-20261204162340`
- 反代：TA2API（`main` 分支）

## 附：版本兼容性核对

| 项 | 3.1.1 | 3.2.0 | 结果 |
|---|---|---|---|
| 配置环境变量 | `OPENCODE_*` | `TELEAGENT_*` | 改名，需同时下发 |
| `X-App-Version` | 接受构建串 | 只认桌面端版本（3.2.0） | 传构建串会 40301 |
| 内置工具禁用 | `permission` deny + `tools` 开关 | 疑似失效（`exec_command` 被放行） | **待确认** |
| 模型目录 | 3 个 `chat-*` | 6 个（+ xing4.1-preview / qwen4-max / kimi-k3.1-pro-a） | 结构未变，正常 |
| 逐字流式（`message.part.delta`） | 同 | 同 | 未受影响 |
