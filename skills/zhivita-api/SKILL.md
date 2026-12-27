---
name: zhivita-api
description: >-
  ZhiVita AI 开放平台（platform.zhivita.com）官方开发者 API 与协议规范 Skill。当用户需要接入或查询 ZhiVita PaaS / 太一（Taiyi）系列接口时激活，涵盖：Taiyi Live 全双工实时语音交互（taiyi-live-flash / taiyi-live-pro，WSS /v1/realtime）、全双工话轮与交互控制 TCM（zhivita-tcm-v2，WSS /v1/tcm/listen）、流式语音识别 ASR（taiyi-asr，WSS /v1/audio/asr/stream 及 com.yiwise:asr-sdk）、流式语音合成与声音克隆 TTS（taiyi-tts，WSS /v1/audio/tts/stream 与 /v1/audio/tts/voices）、太一决策评估模型 System One（taiyi-jev，POST /v1/systemone 的 noul/choice/score/multi_label 原语）、音频性别识别（taiyi-gender-detect，POST /v1/gender）、AI 语音助手/信箱识别（taiyi-voicemail-detect，POST /v1/voice-assistant/classification）、API Key（sk-zv-live-* / ek_*）鉴权及产品定价。
---

# ZhiVita AI 开放平台开发者指南 (`zhivita-api`)

本 Skill 提供 **ZhiVita AI 开放平台**（`https://platform.zhivita.com`，Yiwise 旗下语音通话场景全套 API 平台）的权威接口协议规范、字段约束、计费口径与多语言接入示例。

> [!IMPORTANT]
> **开始写代码前必读对应参考文档**：本文件仅提供全局路由与关键防坑约束。在生成任何具体接口的请求代码、WebSocket 状态机或报文解析逻辑前，**必须**先按下方路由表读取 `references/` 中对应的接口规范文档，严格以文档字段为准，严禁凭空猜测字段名或套用 OpenAI Realtime / 其他厂商的协议格式。

## 平台基础信息与当前边界

- **控制台首页**：`https://platform.zhivita.com/dashboard`
- **在线文档 / 模型广场 / Playground / 密钥管理**：`/docs`、`/models`、`/playground`、`/api-keys`
- **HTTP Base URL**：`https://platform.zhivita.com`
- **WebSocket Base URL**：`wss://platform.zhivita.com`
- **技术支持**：`support@zhivita.com`
- **工具链现状说明（第一期）**：ZhiVita 平台目前**尚未发布官方 CLI 或开发者 MCP Server**。所有接入请直接通过标准 **HTTP REST** 或 **WebSocket** 客户端（或 ASR 官方 Java SDK `com.yiwise:asr-sdk`）调用接口，不要编造 `zhivita-cli` 或平台管理类 MCP 工具。（注：`Taiyi Live` 实时语音协议本身的 `session.configure.enabledTools` 支持挂载业务方自己的远程 MCP Server URL 供通话 Agent 调用，详见 `references/realtime-taiyi-live.md`。）

---

## 核心防坑规则（Critical Rules — 必须始终遵守）

1. **服务端 vs 浏览器端鉴权严格分离**：
   - **服务端直连**：在 HTTP 请求头或 WebSocket Upgrade 握手头中携带 `Authorization: Bearer sk-zv-live-YOUR_API_KEY`（推荐从环境变量 `ZHIVITA_API_KEY` 读取）。**严禁**通过 URL Query 参数传递永久 `api_key`。
   - **浏览器 / 移动端直连**：**严禁**在前端硬编码永久 `api_key`。必须先由业务后端换取 **60 秒有效**的一次性短期令牌 `ek_xxx`，再通过 `?model=<model_code>&token=ek_xxx` 建连。
2. **服务端 WebSocket URL Query 参数严格校验（极易踩坑）**：
   - `Taiyi Live`（`/v1/realtime`）服务端建连**必须**带 `?model=taiyi-live-flash` 或 `?model=taiyi-live-pro`。
   - `TCM`（`/v1/tcm/listen`）、`ASR`（`/v1/audio/asr/stream`）、`TTS`（`/v1/audio/tts/stream`）服务端直连**必须保持零 Query 参数**！携带任何未定义参数（尤其是 TTS 禁止携带 `provider` / `tts_provider` / `vendor` / `engine` / `backend`）会在握手阶段直接返回 `HTTP 400`（`INVALID_QUERY` / `INVALID_PARAMETER`）。
3. **四类 WebSocket 接口的帧类型（Text vs Binary）截然不同，切勿混用**：
   - `Taiyi Live`（`WSS /v1/realtime`）：上下行**全部使用 UTF-8 JSON 文本帧**（音频用标准 Base64 放在 JSON 字段内，**禁止发送二进制帧**）。
   - `TCM`（`WSS /v1/tcm/listen`）：控制与事件用 JSON 文本帧；上行双轨音频（`user_then_ai`）用**固定长度二进制帧**（8kHz `5120B` / 16kHz `10240B`，每 `160ms` 一帧，静音期也须持续发全 0 帧）。
   - `ASR`（`WSS /v1/audio/asr/stream`）：控制与下行事件用 JSON 文本帧；上行音频用**固定长度二进制帧**（每 `160ms` 一帧，首帧锁定单轨或 `user_then_ai` 双轨，静音期也须发全 0 帧驱动 VAD 判停）。
   - `TTS`（`WSS /v1/audio/tts/stream`）：上行**仅接受 JSON 文本帧**（客户端发二进制帧会被忽略）；下行为 JSON 事件文本帧 + **裸 `linear16` 单声道 PCM16LE 二进制音频帧**。
4. **流式转写快照覆盖原则（禁止增量拼接）**：
   - `Taiyi Live` 的 `transcript.updated`（以及 `response.text` / `response.played_text`）、`TCM` 的 `TurnInfo`、`ASR` 的 `TurnInfo` 每次推送的都是当前话轮截至目前的**完整覆盖快照**。客户端必须按 `turnId` / `turn_index` 为主键、按单调递增 `revision` **整句覆盖替换**，严禁做字符串增量追加拼接。
5. **特定接口关键语义陷阱**：
   - **Taiyi Live 回执与流控**：收到 `session.created` 后 **10 秒内**必须发 `session.configure`；未确认输入音频帧（对比 `audio.input.ack.throughFrameSeq`）**不得超过 16 帧**；收到 `playback.command` 必须在 **2 秒内**回执 `playback.report`，且只能根据 `playback.command` 控制播放器，不要根据 `interaction.action` 或话轮变化自行取消音频。
   - **TCM / ASR 队列背压上限**：须按约 `160ms/帧` 实时节拍推流；单连接待处理音频积压达到 **100 帧（16 秒）** 时服务端返回 `INVALID_MESSAGE` 并断开连接。
   - **System One (`POST /v1/systemone`)**：仅做纯文本/JSON 同步评估（上限 `4096 tokens`）；`state` 只放客观事实/对话上下文，不要混入判定规则；成功判定为 HTTP 200 且 `code == 0`。
   - **音频性别识别 (`POST /v1/gender`)**：`file_url`、`audio_base64`、`data` 三者**互斥必选其一**（未用字段直接省略，**不要传 `null`**）；返回的 `score` 范围 `0 ~ 1` 表示极性（**越接近 `0` 越偏向 `female`，越接近 `1` 越偏向 `male`**，片段 `<100ms` 时为 `-1`），**切勿误当作通用置信度**，应直接使用 `gender` 标签。
   - **语音助手识别 (`POST /v1/voice-assistant/classification`)**：服务**无状态**，多轮通话每次请求必须传截至当前的完整 `history` 数组；`index` / `audioStartOffset` / `audioEndOffset` 严格校验 JSON 整数（不接受 `null` 或字符串）。
6. **统一计费原则**：全平台所有接口均遵循 **超时、调用失败不计费** 原则。

---

## 接口目录与参考文档路由表

按用户需求查阅对应的 `references/*.md` 获取完整报文结构、参数边界、错误码与 cURL / Python / JavaScript / Java 示例：

| 产品 / 模块 | 模型代码 (`code`) | 协议与接入路径 | 标准定价 | 必读详细参考文档 |
| :--- | :--- | :--- | :--- | :--- |
| **鉴权规范与目录总览** | — | `Authorization: Bearer sk-zv-live-*`<br>`GET /v1/realtime/models` | — | [references/auth-and-catalog.md](references/auth-and-catalog.md) |
| **Taiyi Live Flash**<br>全双工实时语音 · 极速响应 | `taiyi-live-flash` | `WSS /v1/realtime?model=taiyi-live-flash` | ¥0.200 / 分钟 | [references/realtime-taiyi-live.md](references/realtime-taiyi-live.md) |
| **Taiyi Live Pro**<br>全双工实时语音 · 高阶智能 | `taiyi-live-pro` | `WSS /v1/realtime?model=taiyi-live-pro` | ¥0.300 / 分钟 | [references/realtime-taiyi-live.md](references/realtime-taiyi-live.md) |
| **Full-Duplex Turn Control (TCM)**<br>全双工话轮与交互控制 | `zhivita-tcm-v2` | `WSS /v1/tcm/listen` | ¥0.045 / 分钟（开 ASR）<br>¥0.030 / 分钟（关 ASR） | [references/tcm-turn-control.md](references/tcm-turn-control.md) |
| **ASR 实时语音识别**<br>流式转写 + 声纹锁定 + 热词 | `taiyi-asr` | `WSS /v1/audio/asr/stream` | ¥0.015 / 分钟 | [references/asr-streaming.md](references/asr-streaming.md) |
| **TTS 实时语音合成 + 声音克隆**<br>多轮流式合成 + 打断 + 克隆 | `taiyi-tts` | `WSS /v1/audio/tts/stream`<br>`GET/POST /v1/audio/tts/voices` | ¥2.00 / 万字 | [references/tts-and-voice-cloning.md](references/tts-and-voice-cloning.md) |
| **Taiyi Jev (System One)**<br>太一文本决策评估大模型 | `taiyi-jev` | `POST /v1/systemone` | ¥0.500 / 百万 Tokens | [references/systemone-taiyi-jev.md](references/systemone-taiyi-jev.md) |
| **Gender Recognition**<br>说话人音频性别识别 | `taiyi-gender-detect` | `POST /v1/gender` | ¥5.000 / 千次 | [references/gender-detection.md](references/gender-detection.md) |
| **Voice Assistant Detection**<br>外呼 AI 语音助手 / 真人识别 | `taiyi-voicemail-detect` | `POST /v1/voice-assistant/classification` | ¥5.000 / 千次 | [references/voice-assistant-detection.md](references/voice-assistant-detection.md) |
| **即将上线模型预览**<br>多模态向量 & 原生语音决策 | `taiyi-audio-embedding`<br>`taiyi-audio-jev` | `POST /v1/embeddings`<br>`POST /v1/audio/chat/completions` | 暂定（未正式开放） | [references/upcoming-apis.md](references/upcoming-apis.md) |

---

## 常见业务架构选型指引

当用户描述语音业务需求但未指定具体接口时，按以下架构推荐组合：

1. **端到端低延迟 AI 语音通话 / 智能外呼 / 语音客服（一站式托管对话）**：
   - 首选 **Taiyi Live**（`WSS /v1/realtime`）：追求极致首包低延迟选 `taiyi-live-flash`，涉及复杂意图推理、多轮深度协商与异议安抚选 `taiyi-live-pro`。
   - 外呼接通前几轮可旁路并行调用 **语音助手识别**（`POST /v1/voice-assistant/classification`）识别代接 AI 语音秘书，以及 **音频性别识别**（`POST /v1/gender`）动态切换“先生/女士”称呼。
2. **自建 LLM 对话编排管线（BYO-LLM / 自定义话术状态机）**：
   - 用 **TCM 全双工话轮控制**（`WSS /v1/tcm/listen`，自带流式 ASR + 打断 `STOP` / 续播 `RESUME` / 防抢话 / 附和 `BACKCHANNEL`）或纯 **流式 ASR**（`WSS /v1/audio/asr/stream`）采集转写；
   - 在 `EagerEndOfTurn` / `EndOfTurn` 时调用 **Taiyi Jev**（`POST /v1/systemone`）并行完成多意图识别（`multi_label`）、槽位路由（`choice`）、意向评分（`score`）与条件门控（`noul`）；
   - 将自建 LLM 生成的流式文本送入 **流式 TTS**（`WSS /v1/audio/tts/stream`）边收边播，并在收到 TCM `STOP` 指令时发送 `CancelTurn` 实时打断。

---

## 快速连通性验证

引导用户配置环境变量 `ZHIVITA_API_KEY`（控制台 `https://platform.zhivita.com/api-keys` 创建，`sk-zv-live-` 开头）后，可用以下命令快速验证密钥连通性：

```bash
curl -sS -X GET "https://platform.zhivita.com/v1/realtime/models?model=taiyi-live-flash" \
  -H "Authorization: Bearer ${ZHIVITA_API_KEY}"
```
