# API Key 鉴权规范与开放 API 目录定价表

- **平台名称**：ZhiVita AI 开放平台（Yiwise · ZhiVita Platform）
- **生产区域**：`Production · cn-east`
- **HTTP Base URL**：`https://platform.zhivita.com`
- **WebSocket Base URL**：`wss://platform.zhivita.com`
- **控制台入口**：
  - 工作台概览：`https://platform.zhivita.com/dashboard`
  - API Key 管理：`https://platform.zhivita.com/api-keys`
  - 模型广场：`https://platform.zhivita.com/models`
  - 在线体验 Playground：`https://platform.zhivita.com/playground`
  - 开发者文档：`https://platform.zhivita.com/docs`
- **技术支持邮箱**：`support@zhivita.com`

---

## 1. API Key 鉴权规范

### 1.1 服务端统一 Bearer Token 鉴权（HTTP & WebSocket）

所有开放平台 HTTP 接口（如 `/v1/systemone`、`/v1/gender`、`/v1/voice-assistant/classification`、`/v1/audio/tts/voices`、`/v1/audio/speech`、`/v1/audio/transcriptions`）与服务端 WebSocket 接口（在 HTTP Upgrade 握手请求头中携带）均统一使用标准 Bearer Token 鉴权：

```http
Authorization: Bearer sk-zv-live-xxxxxxxxxxxxxxxxxxxxxxxx
```

- **密钥格式**：`sk-zv-live-...`（密钥明文仅在控制台「调用管理 - API Key」创建或更换时展示一次，请妥善保存并通过环境变量如 `ZHIVITA_API_KEY` 注入）。
- **禁止 URL 明文传参**：服务端直连时**严禁**将永久 `api_key` 放入 URL Query 参数。

### 1.2 快速连通性验证（cURL）

```bash
curl -X GET "https://platform.zhivita.com/v1/realtime/models?model=taiyi-live-flash" \
  -H "Authorization: Bearer sk-zv-live-YOUR_API_KEY"
```

### 1.3 浏览器 / 移动端短期令牌鉴权（Ephemeral Token）

> [!WARNING]
> **严禁在网页前端或移动端客户端硬编码永久 `api_key`。**

浏览器或移动端直连 WebSocket 时，必须先由你自己的业务后端向平台换取 **60 秒有效**的一次性短期令牌 `ek_xxx`，前端再通过 URL Query 参数 `model` 与 `token` 建立 WebSocket 连接：

| 目标服务 | 服务端直连 WebSocket URL（带 `Authorization` 头） | 浏览器端短期令牌 WebSocket URL（60s `ek_xxx`） |
| :--- | :--- | :--- |
| **Taiyi Live Flash** | `wss://platform.zhivita.com/v1/realtime?model=taiyi-live-flash` | `wss://platform.zhivita.com/v1/realtime?model=taiyi-live-flash&token=ek_YOUR_EPHEMERAL_TOKEN` |
| **Taiyi Live Pro** | `wss://platform.zhivita.com/v1/realtime?model=taiyi-live-pro` | `wss://platform.zhivita.com/v1/realtime?model=taiyi-live-pro&token=ek_YOUR_EPHEMERAL_TOKEN` |
| **TCM 话轮控制** | `wss://platform.zhivita.com/v1/tcm/listen` *(零 Query)* | `wss://platform.zhivita.com/v1/tcm/listen?model=zhivita-tcm-v2&token=ek_YOUR_EPHEMERAL_TOKEN` |
| **流式 ASR** | `wss://platform.zhivita.com/v1/audio/asr/stream` *(零 Query)* | `wss://platform.zhivita.com/v1/audio/asr/stream?model=taiyi-asr&token=ek_YOUR_EPHEMERAL_TOKEN` |
| **流式 TTS** | `wss://platform.zhivita.com/v1/audio/tts/stream` *(零 Query)* | `wss://platform.zhivita.com/v1/audio/tts/stream?model=taiyi-tts&token=ek_YOUR_EPHEMERAL_TOKEN` |

> **关键差异**：服务端直连时，仅 `/v1/realtime` 需要 `?model=...`；`/v1/tcm/listen`、`/v1/audio/asr/stream`、`/v1/audio/tts/stream` 服务端直连必须保持**零 Query 参数**，否则握手返回 `HTTP 400`。

### 1.4 安全护栏与平滑轮换建议

- 在控制台「调用管理 - API Key」（`https://platform.zhivita.com/api-keys`）中为生产密钥配置：
  - **Key 级 RPM 调用频率限流**（例如 `120 次/分`）
  - **来源 IP / CIDR 白名单**
  - **月度消费预算封顶**
- 定期通过控制台的 **「平滑轮换（双活宽限期）」** 功能零停机替换线上密钥。
- *注*：每个账号默认内置 1 个系统托管的 Playground 专用密钥，不在用户业务密钥列表中展示，也不受业务密钥编辑、禁用或作废操作影响。

---

## 2. 开放 API 目录与官方定价表

### 2.1 全局计费基本原则

- **超时、调用失败不计费**：参数校验失败、鉴权拒绝、请求超时及上游 `5xx` 异常均不产生费用。
- **实时透明结算**：实际有效消耗从账户可用余额中按秒 / 按 Token / 按次数 / 按字符实时抵扣，可在控制台「观测中心 - 用量统计」按独立产品计费项核对明细。

### 2.2 全量产品目录（已上线 8 款 · 即将上线 2 款）

| 简称 | 产品名称 | 模型代码 (`code`) | 协议与路径 | 职能 / 输入模态 | 计费模式 | 官方标准定价 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `LIVE·F` | **Taiyi Live Flash**<br>*(Taiyi Live 系列)* | `taiyi-live-flash` | `WSS /v1/realtime` | 通话交互 · 语音处理 | 按时长计费 | **¥0.200 / 分钟** | 已上线 |
| `LIVE·P` | **Taiyi Live Pro**<br>*(Taiyi Live 系列)* | `taiyi-live-pro` | `WSS /v1/realtime` | 通话交互 · 语音处理 | 按时长计费 | **¥0.300 / 分钟** | 已上线 |
| `TC` | **Full-Duplex Turn Control**<br>*(TCM 全双工话轮控制)* | `zhivita-tcm-v2` | `WSS /v1/tcm/listen` | 通话交互 · 语音处理 | 按时长计费<br>*(按秒精确结算)* | **¥0.045 / 分钟**（开内置 ASR，默认）<br>**¥0.030 / 分钟**（关内置 ASR） | 已上线 |
| `ASR` | **ASR**<br>*(流式语音识别)* | `taiyi-asr` | `WSS /v1/audio/asr/stream` | 通话交互 · 语音处理 | 按时长计费 | **¥0.015 / 分钟** | 已上线 |
| `TTS` | **TTS**<br>*(实时流式语音合成 + 克隆)* | `taiyi-tts` | `WSS /v1/audio/tts/stream`<br>`GET/POST /v1/audio/tts/voices` | 通话交互 · 文本处理 | 按字符计费<br>*(Unicode 字符数)* | **¥2.00 / 万字** | 已上线 |
| `JEV` | **Taiyi Jev**<br>*(Taiyi 模型系列 · System One)* | `taiyi-jev` | `POST /v1/systemone` | 决策 · 文本处理 | 按 Token 计费<br>*(`prompt_tokens`)* | **¥0.500 / 百万 Tokens** | 已上线 |
| `GND` | **Gender Recognition**<br>*(说话人性别识别)* | `taiyi-gender-detect` | `POST /v1/gender` | 决策 · 语音处理 | 按次数计费 | **¥5.000 / 千次**<br>*(¥0.005 / 次)* | 已上线 |
| `VMD` | **Voice Assistant Detection**<br>*(AI 语音助手识别)* | `taiyi-voicemail-detect` | `POST /v1/voice-assistant/classification` | 决策 · 语音 + 文本处理 | 按次数计费 | **¥5.000 / 千次**<br>*(¥0.005 / 次)* | 已上线 |
| `EMB` | **Audio & Text Embedding**<br>*(多模态向量表征)* | `taiyi-audio-embedding` | `POST /v1/embeddings` | 检索 · 语音 + 文本处理 | 按 Token 计费 | 暂定 | 即将上线 |
| `A-JEV` | **Taiyi Audio Jev**<br>*(太一原生多模态语音大模型)* | `taiyi-audio-jev` | `POST /v1/audio/chat/completions` | 决策 · 语音 + 文本处理 | 按 Token 计费 | 暂定 | 即将上线 |
