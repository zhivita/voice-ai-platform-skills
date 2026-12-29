---
name: zhivita-api
description: >-
  ZhiVita AI 开放平台（platform.zhivita.com）官方开发者 PaaS API 与协议规范 Skill。当用户需要通过 HTTP/WebSocket 代码接入或查询 ZhiVita PaaS / 太一（Taiyi）系列开放接口时激活，涵盖：Taiyi Live 全双工实时语音交互（taiyi-live-flash / taiyi-live-pro，WSS /v1/realtime）、全双工话轮与交互控制 FDTC/TCM（zhivita-tcm-v2，WSS /v1/tcm/listen）、流式语音识别 ASR（taiyi-asr，WSS /v1/audio/asr/stream）、流式语音合成与声音克隆 TTS（taiyi-tts，WSS /v1/audio/tts/stream 与 /v1/audio/tts/voices）、太一 0-Decode 决策评估模型 System One（taiyi-jev-pro，POST /v1/systemone 的 noul/choice/score/multi_label 原语）、音频性别识别（taiyi-gender-detect，POST /v1/gender）、AI 语音助手识别（taiyi-voice-assistant-detect，POST /v1/voice-assistant/classification）、API Key（sk-zv-live-*）Bearer 鉴权、统一错误信封及产品定价。反触发：若用户是通过 zvt CLI 在 SaaS 工作台零代码配置托管外呼语音 Agent 或拨打体验电话，请路由至 zhivita-voice-agent-* Skills，不走本 Skill。
---

# ZhiVita AI 开放平台开发者指南 (`zhivita-api`)

本 Skill 提供 **ZhiVita AI 开放平台**（`https://platform.zhivita.com`，Yiwise 旗下语音通话场景全套 PaaS API 平台）的权威接口协议规范、统一响应/错误信封、字段约束、计费口径与多语言生产级接入代码规范。

> [!IMPORTANT]
> **开始写代码前必读对应参考文档**：本文件仅提供全局路由与关键防坑约束。在生成任何具体接口的请求代码、WebSocket 状态机或报文解析逻辑前，**必须**先按下方路由表读取 `references/` 中对应的接口规范文档，严格以最新文档字段为准，严禁凭空猜测字段名或套用旧版/其他厂商（如 OpenAI Realtime）协议。

## 平台基础信息与职责边界

- **控制台首页**：`https://platform.zhivita.com/dashboard`
- **在线文档 / 模型广场 / Playground / 密钥管理**：`/docs`、`/models`、`/playground`、`/api-keys`
- **HTTP Base URL**：`https://platform.zhivita.com`
- **WebSocket Base URL**：`wss://platform.zhivita.com`
- **技术支持**：`platform@zhivita.com`
- **工具链与职责边界说明**：
  - **开放平台 PaaS API（本 Skill）**：面向开发者通过标准 **HTTP REST** 或 **WebSocket** 客户端（或 ASR Java SDK `com.yiwise:asr-sdk`）直接调用 `platform.zhivita.com/v1/*` 底层模型与语音接口。开放平台目前尚未发布 PaaS 管理 CLI 或平台管理 MCP Server，请勿编造 `zhivita-cli`。（注：`Taiyi Live` 实时语音协议自身的 `session.configure.enabledTools` 支持挂载业务方自己的远程 MCP Server URL 供通话 Agent 调用。）
  - **与 `zhivita-voice-agent-*`（`zvt` CLI）的区分**：若用户意图是通过 `zvt` CLI 在 SaaS 外呼工作台零代码创建/调优托管外呼话术并拨打手机体验电话，属于 SaaS 托管外呼产品线，请交由 `zhivita-voice-agent-*` 系列 Skill 处理。

---

## 首次接入快速引导流程（创建 API Key -> 跑通一次最小调用）

当用户刚安装本 Skill、询问“怎么开始接入”或希望“完成 API Key 配置并跑通一次最小调用”时，建议按以下三步交互式引导：

1. **第一步：文字指引用户自行创建并在本地配置 `ZHIVITA_API_KEY`**
   - **操作边界（重要）**：
     - **不要调用浏览器自动化、桌面控制（Computer Use / `cua`）或系统命令去打开或操作用户的浏览器**：只需在对话中用文字给出控制台链接与步骤，由用户本人在自己的浏览器中完成创建。
     - **密钥明文不过对话框、不回显**：不要要求用户将 `sk-zv-live-...` 密钥粘贴到聊天窗口中，也不要读取、解析或打印用户本地 `.env` 中的密钥明文。
   - 若用户尚未配置 `ZHIVITA_API_KEY`，可先在项目目录准备不含真实密钥的 `.env.example`（或带空占位 `ZHIVITA_API_KEY=` 的 `.env`，并确认 `.env` 已加入 `.gitignore`），再用文字提示用户按以下步骤自行创建并填入：
     1. 在浏览器访问控制台密钥管理页：`https://platform.zhivita.com/api-keys`，点击右上角 **「+ 创建 API Key」**；
     2. 填写 **「密钥名称」**（可选设置频率限制 `1 ~ 1,200 次/分` 默认 `120`、过期时间、月度预算上限或 IP/CIDR 白名单），点击 **「立即创建」**；
     3. 复制生成的 `sk-zv-live-...` 密钥（明文仅展示一次），自行填入本地 `.env` 或在终端执行 `export ZHIVITA_API_KEY="sk-zv-live-..."`，完成后告知即可。

2. **第二步：0 成本快速验证连通性**
   - 用户确认已在终端导出 `ZHIVITA_API_KEY` 环境变量后，可先调用免费的音色列表查询接口验证 Bearer 鉴权与网络连通性（返回 HTTP `200`、可用音色列表及顶层 `request_id` 即代表连通，不消耗账户余额）：
     ```bash
     curl -sS "https://platform.zhivita.com/v1/audio/tts/voices" \
       -H "Authorization: Bearer ${ZHIVITA_API_KEY}"
     ```

3. **第三步：询问目标能力并跑通一次最小可运行调用（Hello World）**
   - 若用户尚未指定接口（或当前为空目录、尚未安装语言 SDK 依赖），优先推荐零外部依赖的 `curl` 最小调用，或提供以下能力供用户选择（选定后**先查阅下方路由表对应的 `references/*.md`** 再生成并运行最小示例）：
     - **太一决策模型（`POST /v1/systemone`，零音频依赖，直接用 `curl` 即可体验，单次约 ¥0.0001）**：发送一段客服对话文本，查看 `taiyi-jev-pro` 40–60ms 返回的校准概率与 NOTA 判别结果；
     - **实时流式语音合成（`WSS /v1/audio/tts/stream`，无需本地麦克风）**：流式合成一句欢迎语并保存为本地 `tts_output.wav` 试听；
     - **全双工实时语音 / 话轮控制 / 流式 ASR（`WSS /v1/realtime`、`/v1/tcm/listen`、`/v1/audio/asr/stream`）**：建立双协程 WebSocket 会话，验证 `session.ready`（接收开场白音频）或推送测试音频帧获取实时 `TurnInfo` 转写；
     - **外呼辅助判别（`POST /v1/voice-assistant/classification` 或 `POST /v1/gender`）**：用两轮对话文本识别真人/AI 语音助手，或传入短音频测试男女声识别。
   - 最小调用跑通并确认返回 `request_id` 后，再询问用户是否需要结合当前项目代码做正式业务集成。

---

## 核心接口规范与防坑要点

1. **统一服务端 Bearer 鉴权、前端后端中转与 `X-Request-Id` 追踪**：
   - **服务端鉴权**：所有 `/v1/*` HTTP 与 WebSocket 接口统一在请求头或 WebSocket Upgrade 握手头中携带 `Authorization: Bearer sk-zv-live-YOUR_API_KEY`（推荐读取环境变量 `ZHIVITA_API_KEY`），严禁将 API Key 放入 URL Query 参数。
   - **前端 / 小程序 / 移动端接入**：请勿在浏览器前端、小程序或移动端代码中硬编码或暴露 API Key。**开放平台当前未对外提供前端直连短期令牌换取接口**，所有客户端音频/请求请统一通过**您的业务后端中转或 WebSocket 代理**调用，请勿凭空编造 `/v1/ephemeral-token` 或 `/v1/realtime/sessions` 等换票接口。
   - **全链路追踪（`X-Request-Id`）**：可选在请求头/握手头传入 `X-Request-Id`（1–64 位字母、数字及 `.`、`_`、`-`，缺省自动生成 `req_...`），平台在响应头 `X-Request-Id` 及所有错误响应与支持追踪的 HTTP JSON / WebSocket 文本帧顶层 `request_id` 中原样透传。

2. **统一扁平响应、嵌套 `error` 信封与 `Taiyi Live` 命名特例（重大规范）**：
   - **HTTP 200 成功响应**：直接在顶层平铺业务字段（全部键名 `snake_case`，顶层含 `request_id`，按 Token 计费接口含 `usage`）——**绝对不含 `code: 0`、`info: "success"` 或 `data: {...}` 外壳**！请依据 `HTTP 200` 状态码判定成功，严禁写 `data["code"] == 0`！
   - **HTTP 4xx / 5xx 失败响应**：任何失败绝不返回 HTTP 200，统一返回对应 HTTP 状态码与嵌套错误对象 `{"error": {"code", "type", "message", "param", "retryable"}, "request_id": "..."}`。
   - **WebSocket 运行期统一错误帧与关闭码**：四大 WebSocket 接口运行期异常统一发送**小写 `"type": "error"`** 文本帧（顶层含 `request_id` 和嵌套 `error` 对象，**不再使用旧版大写 `Error` 或 `ConfigureFailure`**），致命错误按标准关闭码关连（`1000` 正常、`4400` 协议/参数错误、`4401` 鉴权失败、`4402` 额度不足、`4429` 限流/处理积压、`1011` 服务端异常）。
   - **字段命名特例警示**：所有 HTTP 接口以及 `FDTC`、`ASR`、`TTS` 的 JSON 字段名均使用 `snake_case`；**唯独 `Taiyi Live`（`WSS /v1/realtime`）消息字段以 `camelCase` 为主**（如 `eventId`、`voiceId`、`openingText`、`microphonePcm`、`playedSamples`、`session.created.audio.sampleRate`、`audio.output.start.sampleRate`），仅 **`session.configure` / `session.ready` 中的 `sample_rate`** 与 **`error` / `session.closed` 中的 `request_id`** 使用 `snake_case`，切勿混淆！

3. **WebSocket URL Query 参数白名单与端点存在性约束**：
   - `Taiyi Live`（`/v1/realtime`）：建连**必须**带 `?model=taiyi-live-flash` 或 `?model=taiyi-live-pro`。
   - `FDTC`（`/v1/tcm/listen`）：推荐零 Query（也兼容 `?model=zhivita-tcm-v2`）；携带其他查询参数握手直接返回 `400 invalid_query`。
   - `ASR`（`/v1/audio/asr/stream`）：推荐零 Query（也兼容 `?model=taiyi-asr`）；携带其他参数返回 `400 invalid_parameter_value`。
   - `TTS`（`/v1/audio/tts/stream`）：保持零 Query；**严禁**在 Query 或 JSON 请求体中传 `provider` / `tts_provider` / `vendor` / `engine` / `backend`（否则返回 `400 invalid_parameter_value`）。
   - **严禁编造 OpenAI 同名同步语音路径**：平台对外开放的 ASR 与 TTS 均为上述 **WebSocket 流式接口**（加 `/v1/audio/tts/voices` 音色 HTTP 接口），请勿生成 `/v1/audio/transcriptions` 或 `/v1/audio/speech`。

4. **四类 WebSocket 接口的帧类型（Text vs Binary）与节拍要求截然不同**：
   - `Taiyi Live`（`WSS /v1/realtime`）：上下行**全部使用 UTF-8 JSON 文本帧**（音频用标准 Base64 放在 JSON 字段内，**禁止发送二进制帧**；每 `160ms` 持续推流，静音填全零 Base64）。
   - `FDTC`（`WSS /v1/tcm/listen`）：控制与事件用 JSON 文本帧；上行双轨音频（`user_then_ai`）用**固定长度二进制帧**（8kHz `5120B` / 16kHz `10240B`，每 `160ms` 一帧，静音期持续发全 `0` 帧）。
   - `ASR`（`WSS /v1/audio/asr/stream`）：控制与下行事件用 JSON 文本帧；上行音频用**固定长度二进制帧**（每 `160ms` 一帧，首帧锁定单轨或 `user_then_ai` 双轨，静音期持续发全 `0` 帧）。
   - `TTS`（`WSS /v1/audio/tts/stream`）：上行**仅接受 JSON 文本帧**（二进制帧被忽略）；下行为 JSON 事件文本帧 + **裸 `linear16` 单声道 PCM16LE 二进制音频帧**。

5. **流式转写快照覆盖原则（禁止增量拼接）**：
   - `Taiyi Live` 的 `transcript.updated`（及 `response.text` / `response.played_text`）、`FDTC` 的 `TurnInfo`、`ASR` 的 `TurnInfo` 每次推送的都是当前话轮截至目前的**完整覆盖快照**。客户端必须按 `turnId` / `turn_index` + 单调递增 `revision` **整句覆盖替换**，严禁增量拼接。

6. **各接口高频防坑细节**：
   - **Taiyi Live**：必须拆分为**接收协程 + 160ms 定时推流协程**；收到 `session.created` 后 **10 秒内**发 `session.configure`；未确认输入帧 `<= 16`（结合 `audio.input.ack.throughFrameSeq` 背压流控，超限触发 `4429 input_backpressure`）；播放器动作只以 `playback.command` 为准并在 **2 秒内**携带 `commandId` 回执 `playback.report`（超限 `4400 playback_protocol_error`）；包含最后一段实播波形的 `audio.input` 须先于 `completed` / `paused` 回执发送；`opening.uninterruptible` 仅作 UI 保护期提示，非错误。
   - **ASR `Configure` 严格字段白名单**：`Configure` **仅接受 `mode`、`sample_rate`、`end_silence_ms` 三个字段**（已移除 `speaker_selection_enabled`！传入任何未知字段直接触发 `4400 invalid_parameter_value` 断连）。
   - **FDTC / ASR 队列背压**：单连接待处理音频积压达 **100 帧（16 秒）** 时返回 `vad_backlog_exceeded` 并以 `4429` 关闭连接。
   - **System One (`POST /v1/systemone`)**：当前开放主力模型为 **`taiyi-jev-pro`**（默认，0-Decode **纯输入 Token 计费，输出免费 ¥0**，上限 `4096 tokens`）；`state` 只放客观上下文，不混判定规则；`choice` 开启 `allow_none: true` 启用原生校准 NOTA（未命中返回 `value: null`），`multi_label` 与 `choice` 均支持免费 `top_k` 大候选集语义粗排。
   - **音频性别识别 (`POST /v1/gender`)**：`audio_base64`、`data`、`file_url` 互斥三选一（未用字段直接省略）；响应字段为 **`gender` + `confidence`**（已替代旧版 `score`，`male`/`female` 的 `confidence` 均在 `0.5 ~ 1.0`，`unknown` 时为 `null`）；片段 `< 100ms` 返回 `HTTP 400 audio_too_short`（不计费），接近静音片段仍可能产生高置信度结果，请选取清晰人声。
   - **语音助手识别 (`POST /v1/voice-assistant/classification`)**：无状态多轮须每次传完整非空 `history`（`history: []` 返回 `HTTP 400`）；全字段 `snake_case`（`audio_id`、`audio_content`、`audio_start_offset`、`audio_end_offset`）；`audio_content` 仅支持带完整标准文件头的 PCM WAV（不支持裸 PCM、MP3 或 FFmpeg 管道 `0xFFFFFFFF` 流式未知长度 WAV 头）。

7. **计费口径**：全平台遵循 **超时、调用失败不计费**；四款按时长计费的 WebSocket 语音接口（`Taiyi Live Flash/Pro`、`FDTC`、`ASR`）建联成功后按秒计费，**单次会话不足 5 秒按 5 秒计费，超过 5 秒按秒向上取整计费**（`RegisterSpeaker` 参考声纹不计费）。

---

## 接口目录与参考文档路由表

按用户需求查阅对应的 `references/*.md` 获取完整报文结构、参数边界、错误码与多语言生产级示例：

| 简称 | 产品 / 模块 | 模型代码 (`code`) | 协议与接入路径 | 标准定价 | 必读详细参考文档 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| — | **鉴权、统一错误信封与目录总览** | — | `Authorization: Bearer sk-zv-live-*`<br>`X-Request-Id` 透传 | — | [references/auth-and-catalog.md](references/auth-and-catalog.md) |
| `LIVEFLASH` | **Taiyi Live Flash**<br>全双工实时语音 · 极速响应 | `taiyi-live-flash` | `WSS /v1/realtime?model=taiyi-live-flash` | ¥0.200 / 分钟（按秒计费） | [references/realtime-taiyi-live.md](references/realtime-taiyi-live.md) |
| `LIVEPRO` | **Taiyi Live Pro**<br>全双工实时语音 · 高阶智能 | `taiyi-live-pro` | `WSS /v1/realtime?model=taiyi-live-pro` | ¥0.300 / 分钟（按秒计费） | [references/realtime-taiyi-live.md](references/realtime-taiyi-live.md) |
| `FDTC` | **Full-Duplex Turn Control (FDTC)**<br>全双工对话话轮与交互控制 | `zhivita-tcm-v2` | `WSS /v1/tcm/listen` | ¥0.115 / 分钟（含 ASR，默认）<br>¥0.100 / 分钟（不含 ASR） | [references/tcm-turn-control.md](references/tcm-turn-control.md) |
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
   - 外呼接通前几轮可旁路并行调用 **语音助手识别**（`POST /v1/voice-assistant/classification`）识别代接 AI 语音秘书，以及 **音频性别识别**（`POST /v1/gender`）动态切换“先生/女士”称呼。（**注意**：`Taiyi Live` 下行仅推文字转写 `transcript.updated`，不回传用户音频；旁路调用语音助手识别时，需由您的业务服务端从**本地采集的上行用户麦克风 PCM 流**中截取对应话轮片段，并封装为带标准长度头的单声道 16-bit PCM WAV 后上传；性别识别则可直接上传裸 PCM + `audio_format: "pcm"` 或 WAV。）
2. **自建 LLM 对话编排管线（BYO-LLM / 自定义话术状态机）**：
   - 用 **FDTC 全双工话轮控制**（`WSS /v1/tcm/listen`，自带流式 ASR + 打断 `STOP` / 续播 `RESUME` / 防抢话 / 附和 `BACKCHANNEL`）或纯 **流式 ASR**（`WSS /v1/audio/asr/stream`）采集转写；
   - 在 `EagerEndOfTurn` / `EndOfTurn`（或插话打断、`candidate` vs `final` 抢答复用校验）时调用 **Taiyi Jev (`taiyi-jev-pro`)**（`POST /v1/systemone`，40–120ms 响应）并行完成多意图/工具路由（`multi_label`）、带 NOTA 拒识的槽位提取（`choice` + `allow_none`）、RAG 文档相关性重排（`score`）与实时语音控制门控（`noul`）；
   - 将自建 LLM 流式文本送入 **流式 TTS**（`WSS /v1/audio/tts/stream`）边收边播，并在收到 FDTC `STOP` 指令时发送 `CancelTurn` 实时打断。
