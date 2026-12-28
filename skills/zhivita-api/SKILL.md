---
name: zhivita-api
description: >-
  ZhiVita AI 开放平台（platform.zhivita.com）官方开发者 API 与协议规范 Skill。当用户需要接入或查询 ZhiVita PaaS / 太一（Taiyi）系列接口时激活，涵盖：Taiyi Live 全双工实时语音交互（taiyi-live-flash / taiyi-live-pro，WSS /v1/realtime）、全双工话轮与交互控制 FDTC/TCM（zhivita-tcm-v2，WSS /v1/tcm/listen）、流式语音识别 ASR（taiyi-asr，WSS /v1/audio/asr/stream）、流式语音合成与声音克隆 TTS（taiyi-tts，WSS /v1/audio/tts/stream 与 /v1/audio/tts/voices）、太一 0-Decode 决策评估模型 System One（taiyi-jev-pro，POST /v1/systemone 的 noul/choice/score/multi_label 原语）、音频性别识别（taiyi-gender-detect，POST /v1/gender）、AI 语音助手识别（taiyi-voice-assistant-detect，POST /v1/voice-assistant/classification）、API Key（sk-zv-live-* / ek_*）鉴权、统一错误信封及产品定价。
---

# ZhiVita AI 开放平台开发者指南 (`zhivita-api`)

本 Skill 提供 **ZhiVita AI 开放平台**（`https://platform.zhivita.com`，Yiwise 旗下语音通话场景全套 API 平台）的权威接口协议规范、统一响应/错误信封、字段约束、计费口径与多语言接入示例。

> [!IMPORTANT]
> **开始写代码前必读对应参考文档**：本文件仅提供全局路由与关键防坑约束。在生成任何具体接口的请求代码、WebSocket 状态机或报文解析逻辑前，**必须**先按下方路由表读取 `references/` 中对应的接口规范文档，严格以最新文档字段为准，严禁凭空猜测字段名或套用旧版/其他厂商协议。

## 平台基础信息与当前边界

- **控制台首页**：`https://platform.zhivita.com/dashboard`
- **在线文档 / 模型广场 / Playground / 密钥管理**：`/docs`、`/models`、`/playground`、`/api-keys`
- **HTTP Base URL**：`https://platform.zhivita.com`
- **WebSocket Base URL**：`wss://platform.zhivita.com`
- **技术支持**：`platform@zhivita.com`
- **工具链现状说明（第一期）**：ZhiVita 平台目前**尚未发布官方 CLI 或开发者 MCP Server**。所有接入请直接通过标准 **HTTP REST** 或 **WebSocket** 客户端（或 ASR Java SDK `com.yiwise:asr-sdk`）调用接口，不要编造 `zhivita-cli` 或平台管理类 MCP 工具。（注：`Taiyi Live` 实时语音协议本身的 `session.configure.enabledTools` 支持挂载业务方自己的远程 MCP Server URL 供通话 Agent 调用，详见 `references/realtime-taiyi-live.md`。）

---

## 核心防坑规则（Critical Rules — 必须始终遵守）

1. **服务端 vs 浏览器端鉴权与 `X-Request-Id` 全链路追踪**：
   - **服务端直连**：在 HTTP 请求头或 WebSocket Upgrade 握手头中携带 `Authorization: Bearer sk-zv-live-YOUR_API_KEY`（推荐读取环境变量 `ZHIVITA_API_KEY`），严禁将永久 `api_key` 放入 URL Query。可选传入 `X-Request-Id`，网关会在响应头 `X-Request-Id` 及所有 HTTP JSON 响应体 / WebSocket 控制与错误帧的顶层 `request_id` 原样回传。
   - **浏览器 / 移动端直连**：**严禁**在前端硬编码永久 `api_key`。必须先由业务后端换取 **60 秒有效**的短期令牌 `ek_xxx`，再通过 `?model=<model_code>&token=ek_xxx` 建立 WebSocket 连接。

2. **全站统一 `snake_case` 扁平 HTTP 响应与嵌套 `error` 信封（重大规范）**：
   - **HTTP 200 成功响应**：直接在顶层平铺业务字段（全部键名 `snake_case`，顶层必含 `request_id`，按 Token 计费必含 `usage`）——**绝对不含 `code: 0`、`info: "success"` 或 `data: {...}` 外壳**！请按 `HTTP 200` 状态码判定成功，切勿在代码中写 `data["code"] == 0`！
   - **HTTP 4xx / 5xx 失败响应**：任何失败绝不返回 HTTP 200，统一返回对应 HTTP 状态码与嵌套错误对象 `{"error": {"code", "type", "message", "param", "retryable"}, "request_id": "..."}`。
   - **WebSocket 运行期统一错误帧与关闭码**：四大 WebSocket 接口运行期异常统一发送**小写 `"type": "error"`** 文本帧（顶层含 `request_id` 和嵌套 `error` 对象，**不再使用旧版大写 `Error` 或 `ConfigureFailure`**），致命错误按标准关闭码关连（`1000` 正常、`4400` 协议/参数错误、`4401` 鉴权拒绝、`4402` 额度耗尽、`4429` 限流/队列背压超限、`1011` 服务端内部异常）。

3. **WebSocket URL Query 参数白名单约束**：
   - `Taiyi Live`（`/v1/realtime`）：服务端建连**必须**带 `?model=taiyi-live-flash` 或 `?model=taiyi-live-pro`。
   - `FDTC`（`/v1/tcm/listen`）：服务端直连推荐零 Query（也兼容 `?model=zhivita-tcm-v2`）；携带其他任何参数直接握手返回 `400 invalid_query`。
   - `ASR`（`/v1/audio/asr/stream`）：服务端直连推荐零 Query（也兼容 `?model=taiyi-asr`）；携带其他参数返回 `400 invalid_parameter_value`。
   - `TTS`（`/v1/audio/tts/stream`）：服务端直连保持零 Query；**严禁**在 Query 或 JSON 请求体中传 `provider` / `tts_provider` / `vendor` / `engine` / `backend`（否则返回 `400 invalid_parameter_value`）。

4. **四类 WebSocket 接口的帧类型（Text vs Binary）截然不同，切勿混用**：
   - `Taiyi Live`（`WSS /v1/realtime`）：上下行**全部使用 UTF-8 JSON 文本帧**（音频用标准 Base64 放在 JSON 字段内，**禁止发送二进制帧**）。
   - `FDTC`（`WSS /v1/tcm/listen`）：控制与事件用 JSON 文本帧；上行双轨音频（`user_then_ai`）用**固定长度二进制帧**（8kHz `5120B` / 16kHz `10240B`，每 `160ms` 一帧，静音期也须持续发全 `0` 帧）。
   - `ASR`（`WSS /v1/audio/asr/stream`）：控制与下行事件用 JSON 文本帧；上行音频用**固定长度二进制帧**（每 `160ms` 一帧，首帧锁定单轨或 `user_then_ai` 双轨，静音期持续发全 `0` 帧）。
   - `TTS`（`WSS /v1/audio/tts/stream`）：上行**仅接受 JSON 文本帧**（二进制帧被忽略）；下行为 JSON 事件文本帧 + **裸 `linear16` 单声道 PCM16LE 二进制音频帧**。

5. **流式转写快照覆盖原则（禁止增量拼接）**：
   - `Taiyi Live` 的 `transcript.updated`（及 `response.text` / `response.played_text`）、`FDTC` 的 `TurnInfo`、`ASR` 的 `TurnInfo` 每次推送的都是当前话轮截至目前的**完整覆盖快照**。客户端必须按 `turnId` / `turn_index` + 单调递增 `revision` **整句覆盖替换**，严禁增量拼接。

6. **各接口高频防坑细节**：
   - **Taiyi Live**：收到 `session.created` 后 **10 秒内**发 `session.configure`；未确认输入帧 `<= 16`（超限 `4429 input_backpressure`）；`playback.command` 须 **2 秒内**回执 `playback.report`（超限 `4400 playback_protocol_error`）；开场白不可打断保护期拦截打断会推送第 21 类消息 `opening.uninterruptible`（仅作 UI 提示，非错误）。
   - **ASR `Configure` 严格字段校验**：`Configure` **仅接受 `mode`、`sample_rate`、`end_silence_ms` 三个字段**（已移除 `speaker_selection_enabled`！传入任何未知字段直接触发 `4400 invalid_parameter_value` 断连）。
   - **FDTC / ASR 队列背压**：待处理音频积压达 **100 帧（16 秒）** 时返回 `vad_backlog_exceeded` 并以 `4429` 关闭连接。
   - **System One (`POST /v1/systemone`)**：当前开放主力模型为 **`taiyi-jev-pro`**（默认，0-Decode **纯输入 Token 计费，输出免费 ¥0**，上限 `4096 tokens`）；`state` 只放客观上下文，不混判定规则；`choice` 开启 `allow_none: true` 启用原生校准 NOTA（未命中返回 `value: null`），且 `multi_label` 与 `choice` 均支持免费 `top_k` 大候选集语义粗排。
   - **音频性别识别 (`POST /v1/gender`)**：`audio_base64`、`data`、`file_url` 互斥三选一（未用字段直接省略）；响应字段现为 **`gender` + `confidence`**（**已替代旧版 `score`**！`male`/`female` 的 `confidence` 均在 `0.5 ~ 1.0`，数值越高越有把握，`unknown` 时为 `null`）；片段 `< 100ms` 返回 `HTTP 400 audio_too_short`（不计费），URL 404/不可达/解码失败返回 `HTTP 422`（不计费）。
   - **语音助手识别 (`POST /v1/voice-assistant/classification`)**：无状态多轮须每次传完整非空 `history`（`history: []` 返回 `HTTP 400`）；**请求与响应全面使用 `snake_case`**（`audio_id`、`audio_content`、`audio_start_offset`、`audio_end_offset`、响应 `{"request_id", "result"}`，**切勿再传旧版 camelCase `audioId`/`audioContent`**）；`audio_content` 仅支持带完整文件头的 PCM WAV（不支持裸 PCM 或 MP3，FFmpeg 管道 `0xFFFFFFFF` 长度未知 WAV 需落盘重封装）。

7. **计费口径**：全平台遵循 **超时、调用失败不计费**；四款按时长计费的 WebSocket 语音接口（`Taiyi Live Flash/Pro`、`FDTC`、`ASR`）建联成功后按秒计费，**单次会话不足 5 秒按 5 秒计费，超过 5 秒按秒向上取整计费**（`RegisterSpeaker` 参考声纹不计费）。

---

## 接口目录与参考文档路由表

按用户需求查阅对应的 `references/*.md` 获取完整报文结构、参数边界、错误码与多语言示例：

| 简称 | 产品 / 模块 | 模型代码 (`code`) | 协议与接入路径 | 标准定价 | 必读详细参考文档 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| — | **鉴权、统一错误信封与目录总览** | — | `Authorization: Bearer sk-zv-live-*`<br>`X-Request-Id` 透传 | — | [references/auth-and-catalog.md](references/auth-and-catalog.md) |
| `LIVEFLASH` | **Taiyi Live Flash**<br>全双工实时语音 · 极速响应 | `taiyi-live-flash` | `WSS /v1/realtime?model=taiyi-live-flash` | ¥0.200 / 分钟（按秒计费） | [references/realtime-taiyi-live.md](references/realtime-taiyi-live.md) |
| `LIVEPRO` | **Taiyi Live Pro**<br>全双工实时语音 · 高阶智能 | `taiyi-live-pro` | `WSS /v1/realtime?model=taiyi-live-pro` | ¥0.300 / 分钟（按秒计费） | [references/realtime-taiyi-live.md](references/realtime-taiyi-live.md) |
| `FDTC` | **Full-Duplex Turn Control (FDTC)**<br>全双工对话话轮与交互控制 | `zhivita-tcm-v2` | `WSS /v1/tcm/listen` | ¥0.045 / 分钟（开 ASR）<br>¥0.030 / 分钟（关 ASR） | [references/tcm-turn-control.md](references/tcm-turn-control.md) |
| `ASR` | **ASR 实时语音识别**<br>流式转写 + 声纹锁定 + 热词 | `taiyi-asr` | `WSS /v1/audio/asr/stream` | ¥0.015 / 分钟（按秒计费） | [references/asr-streaming.md](references/asr-streaming.md) |
| `TTS` | **TTS 实时语音合成 + 声音克隆**<br>多轮流式合成 + 打断 + 克隆 | `taiyi-tts` | `WSS /v1/audio/tts/stream`<br>`GET/POST /v1/audio/tts/voices` | ¥2.00 / 万字 | [references/tts-and-voice-cloning.md](references/tts-and-voice-cloning.md) |
| `JEV` | **Taiyi Jev (System One)**<br>太一 0-Decode 文本决策评估模型 | `taiyi-jev-pro` | `POST /v1/systemone` | ¥0.500 / 百万输入 Tokens<br>（输出免费 ¥0） | [references/systemone-taiyi-jev.md](references/systemone-taiyi-jev.md) |
| `GEND` | **Gender Recognition**<br>说话人音频性别识别 | `taiyi-gender-detect` | `POST /v1/gender` | ¥5.000 / 千次 | [references/gender-detection.md](references/gender-detection.md) |
| `VMD` | **Voice Assistant Detection**<br>外呼 AI 语音助手 / 真人识别 | `taiyi-voice-assistant-detect` | `POST /v1/voice-assistant/classification` | ¥5.000 / 千次 | [references/voice-assistant-detection.md](references/voice-assistant-detection.md) |
| `EMBEDAUDIO`<br>`JEVAUDIO` | **即将上线模型预览**<br>多模态向量 & 原生语音决策 | `taiyi-audio-embedding`<br>`taiyi-audio-jev` | `POST /v1/embeddings`<br>`POST /v1/audio/chat/completions` | 暂定（未正式开放） | [references/upcoming-apis.md](references/upcoming-apis.md) |

---

## 常见业务架构选型指引

1. **端到端低延迟 AI 语音通话 / 智能外呼 / 语音客服（一站式托管对话）**：
   - 首选 **Taiyi Live**（`WSS /v1/realtime`）：追求极致首包低延迟选 `taiyi-live-flash`，涉及复杂意图推理、多轮深度协商与异议安抚选 `taiyi-live-pro`。
   - 外呼接通前几轮可旁路并行调用 **语音助手识别**（`POST /v1/voice-assistant/classification`）识别代接 AI 语音秘书，以及 **音频性别识别**（`POST /v1/gender`）动态切换“先生/女士”称呼。
2. **自建 LLM 对话编排管线（BYO-LLM / 自定义话术状态机）**：
   - 用 **FDTC 全双工话轮控制**（`WSS /v1/tcm/listen`，自带流式 ASR + 打断 `STOP` / 续播 `RESUME` / 防抢话 / 附和 `BACKCHANNEL`）或纯 **流式 ASR**（`WSS /v1/audio/asr/stream`）采集转写；
   - 在 `EagerEndOfTurn` / `EndOfTurn`（或插话打断、`candidate` vs `final` 抢答复用校验）时调用 **Taiyi Jev (`taiyi-jev-pro`)**（`POST /v1/systemone`，40–120ms 响应）并行完成多意图/工具路由（`multi_label`）、带 NOTA 拒识的槽位提取（`choice` + `allow_none`）、RAG 文档相关性重排（`score`）与实时语音控制门控（`noul`）；
   - 将自建 LLM 流式文本送入 **流式 TTS**（`WSS /v1/audio/tts/stream`）边收边播，并在收到 FDTC `STOP` 指令时发送 `CancelTurn` 实时打断。
