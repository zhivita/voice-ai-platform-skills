# API Key 鉴权规范、统一错误信封与开放 API 目录定价表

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
- **技术支持邮箱**：`platform@zhivita.com`

---

## 1. 认证方式与全链路追踪

### 1.1 服务端 Bearer 认证与 `X-Request-Id`

开放平台所有 HTTP 与 WebSocket 接口（`/v1/*`）均使用控制台创建的 API Key（`sk-zv-live-...`）进行鉴权，请在 HTTP 请求头或 WebSocket Upgrade 握手请求头中携带：

```http
Authorization: Bearer <your_api_key>
X-Request-Id: <optional_request_id>
```

- **密钥保存**：密钥明文仅在控制台「调用管理 - API Key」创建或轮换时展示一次，推荐通过服务端环境变量 `ZHIVITA_API_KEY` 注入。切勿将 API Key 放入 URL Query 参数。
- **全链路请求追踪（`X-Request-Id`）**：可在 HTTP 请求或 WebSocket 握手请求头中传入自定义追踪 ID（支持 **1–64 位字母、数字及 `.`、`_`、`-`**，缺省时由平台自动生成 `req_...`）。平台会在响应头中回传 `X-Request-Id`，并在所有错误响应与支持追踪的 HTTP JSON 响应体 / WebSocket 下行控制帧顶层透传 `request_id`，便于问题排查。
- **安全护栏与控制台密钥管理（`https://platform.zhivita.com/api-keys`）**：
  - 点击右上角 **「+ 创建 API Key」** 时可按密钥精细配置：**密钥名称**（必填）、**用途备注**（可选）、**频率限制**（`1 ~ 1,200 次/分`，默认 `120`）、**过期时间**（可选，留空永不过期）、**月度预算上限**（开关开启后按自然月封顶消费额度）以及 **IP / CIDR 白名单**（支持每行一条 IPv4 / IPv6 单地址或网段，如 `203.0.113.10/32`、`198.51.100.0/24`）。
  - 已创建的业务密钥支持 **编辑 / 更换 / 禁用 / 作废** 操作（明文仅在创建或更换时展示一次）。
  - *注*：每个账号默认内置 1 个系统托管的 Playground 专用密钥，专供控制台在线调试使用，不在业务密钥列表中展示，也不受业务密钥变更影响。

### 1.2 前端 / 小程序 / 移动端接入架构约束

> [!WARNING]
> **切勿在浏览器前端、小程序或移动端代码中硬编码或暴露 API Key。**
> 开放平台当前所有 `/v1/*` 接口均为服务端 Bearer 鉴权接口，**不对外开放前端直连短期令牌（`ek_` 仅限平台控制台 Playground 内部使用）**。面向终端用户的 Web 网页、小程序、App 或 SIP 语音网关场景，请统一**由您的业务后端持有 `ZHIVITA_API_KEY` 进行 HTTP 中转或 WebSocket 媒体流代理转发**。

| 目标服务 | 服务端直连 WebSocket / HTTP 地址（请求头携带 `Authorization: Bearer <api_key>`） | Query 参数约束 |
| :--- | :--- | :--- |
| **Taiyi Live Flash** | `wss://platform.zhivita.com/v1/realtime?model=taiyi-live-flash` | **必传** `model=taiyi-live-flash` |
| **Taiyi Live Pro** | `wss://platform.zhivita.com/v1/realtime?model=taiyi-live-pro` | **必传** `model=taiyi-live-pro` |
| **FDTC 话轮控制** | `wss://platform.zhivita.com/v1/tcm/listen` | 推荐零 Query（兼容 `?model=zhivita-tcm-v2`，其他参数返回 `400 invalid_query`） |
| **流式 ASR** | `wss://platform.zhivita.com/v1/audio/asr/stream` | 推荐零 Query（兼容 `?model=taiyi-asr`，其他参数返回 `400 invalid_parameter_value`） |
| **流式 TTS** | `wss://platform.zhivita.com/v1/audio/tts/stream` | **零 Query**（严禁传 `provider`/`vendor`/`engine` 等参数） |

---

## 2. 通用 HTTP 响应与错误信封规范

### 2.1 HTTP 成功响应（`HTTP 200`）

- 响应体为 JSON 格式，直接在顶层平铺返回各接口定义的业务字段（**不含 `code: 0`、`info: "success"`、`data: {...}` 外壳**）；
- 所有 HTTP 请求与响应键名统一使用 `snake_case`；
- 顶层返回 `"request_id"`（与响应头 `X-Request-Id` 一致）；按 Token 计费的接口顶层返回 `"usage"` 用量信息。

### 2.2 HTTP 失败响应（`HTTP 4xx / 5xx`）

任何失败场景**绝不返回 `HTTP 200`**，统一返回对应 HTTP 状态码与唯一嵌套错误结构：

```json
{
  "error": {
    "code": "invalid_parameter_value",
    "type": "invalid_request_error",
    "message": "请求参数或配置不合法，请检查入参后重试",
    "param": "model",
    "retryable": false
  },
  "request_id": "req_01JFX9K2M8P4Q7R1"
}
```

> 当 `retryable` 为 `true` 时，建议采用指数退避策略重试（遇到 `429` 时可参考响应头 `Retry-After`）。

| HTTP 状态码 | `error.type` | 常见 `error.code` | `retryable` | 说明 |
| :---: | :--- | :--- | :---: | :--- |
| `400` | `invalid_request_error` | `missing_required_parameter` / `invalid_parameter_value` / `invalid_model` / `invalid_query` / `context_length_exceeded` / `audio_too_short` | `false` | 必填参数缺失、参数格式/取值不合法、模型不可用、上下文超限或音频不足最短时长 |
| `401` | `authentication_error` | `unauthorized` | `false` | 缺失、无效、已禁用或已过期的 `Authorization: Bearer <api_key>` |
| `402` | `invalid_request_error` | `insufficient_quota` | `false` | 账户余额不足、达到预算上限或账户状态受限 |
| `403` | `invalid_request_error` | `forbidden` | `false` | 来源 IP 不在白名单或无访问权限 |
| `404` | `invalid_request_error` | `not_found` / `voice_mapping_not_found` | `false` | 请求的资源或音色不存在 |
| `405` | `invalid_request_error` | `method_not_allowed` / `invalid_parameter_value` | `false` | 不支持当前 HTTP 请求方法 |
| `409` | `invalid_request_error` | `voice_mapping_already_exists` | `false` | 资源或克隆音色映射已存在冲突 |
| `413` | `invalid_request_error` | `payload_too_large` | `false` | 请求体或上传文件体积超过上限 |
| `422` | `invalid_request_error` | `audio_url_not_found` / `audio_url_unreachable` / `audio_decode_failed` | `false` | 外部 `file_url` 链接无法访问（404/不可达/私网拦截），或媒体内容解码失败 |
| `426` | `invalid_request_error` | `upgrade_required` | `false` | 该接口为 WebSocket 端点，请使用 WebSocket Upgrade 协议连接 |
| `429` | `rate_limit_error` | `rate_limit_exceeded` / `concurrency_exceeded` | `true` | 请求速率或并发连接数超过上限，请结合 `Retry-After` 退避重试 |
| `500` / `502` | `server_error` | `internal_error` / `inference_error` | `true` | 服务处理或上游推理网关异常（响应体绝不包含内部堆栈） |
| `503` | `server_error` | `service_unavailable` / `engine_overloaded` | `true` | 服务繁忙、队列过载或暂不可用，请退避重试 |
| `504` | `server_error` | `service_timeout` | `true` | 服务响应超时，请稍后重试 |

---

## 3. WebSocket 统一错误帧与关闭码（Close Codes）

所有实时流式接口（`/v1/realtime`、`/v1/tcm/listen`、`/v1/audio/asr/stream`、`/v1/audio/tts/stream`）在会话运行期间发生异常时，统一发送顶层小写 `"type": "error"` 的 JSON 文本帧：

```json
{
  "type": "error",
  "request_id": "req_01JFX9K2M8P4Q7R1",
  "error": {
    "code": "rate_limit_exceeded",
    "type": "stream_error",
    "message": "请求过于频繁，请稍后重试",
    "param": null,
    "retryable": true
  }
}
```

发生致命错误时，服务端会在下发上述 `error` 帧后按以下标准关闭码断开连接：

| Close Code | 触发场景 | 说明 |
| :---: | :--- | :--- |
| `1000` | 正常结束 | 客户端发送 `CloseStream` 或主动正常关闭会话 |
| `4400` | 客户端协议/参数错误 | 消息格式非法、参数不合法、二进制音频帧字节数不符合要求、初始化或回执超时 |
| `4401` | 鉴权或权限失败 | API Key 无效、已失效或无访问权限 |
| `4402` | 额度不足 | 会话期间账户余额不足或达到 API Key 预算上限 |
| `4429` | 限流或处理积压 | 并发数超限、请求过于频繁，或音频发送速率过快导致未确认窗口/VAD 积压超限 |
| `1011` | 服务端异常 | 服务内部或上游引擎异常导致连接中断，建议采用指数退避策略重连 |

---

## 4. 开放 API 目录与官方定价表

### 4.1 全局计费基本原则

- **超时、调用失败不计费**：参数校验失败、建联失败、鉴权拒绝、请求超时及服务端异常均不计费。
- **按时长计费接口的秒级计量规则**：`Taiyi Live Flash`、`Taiyi Live Pro`、`FDTC`、`ASR` 四款长连接语音产品在建联成功后按有效 `160ms` 音频帧累计时长按秒计费（每累计 30 秒分片结算，断开时补齐尾差）；**单次会话不足 5 秒按 5 秒计费，超过 5 秒后按秒向上取整计费**（`RegisterSpeaker` 声纹参考音频不计入计费时长）。
- **实时透明核对**：实际消耗从账户余额实时抵扣，可在控制台「观测中心 - 用量统计」按独立产品计费项核对明细。

### 4.2 全量产品目录（已上线 8 款 · 即将上线 2 款）

| 简称 | 产品名称 | 模型代码 (`code`) | 协议与路径 | 职能 / 输入模态 | 计费模式 | 官方标准定价 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `LIVEFLASH` | **Taiyi Live Flash**<br>*(Taiyi Live 系列)* | `taiyi-live-flash` | `WSS /v1/realtime` | 通话交互 · 语音处理 | 按时长计费<br>*(按秒计费)* | **¥0.200 / 分钟** | 已上线 |
| `LIVEPRO` | **Taiyi Live Pro**<br>*(Taiyi Live 系列)* | `taiyi-live-pro` | `WSS /v1/realtime` | 通话交互 · 语音处理 | 按时长计费<br>*(按秒计费)* | **¥0.300 / 分钟** | 已上线 |
| `FDTC` | **Full-Duplex Turn Control**<br>*(全双工对话交互控制)* | `zhivita-tcm-v2` | `WSS /v1/tcm/listen` | 通话交互 · 语音处理 | 按时长计费<br>*(按秒计费)* | **¥0.115 / 分钟**（含 ASR，默认）<br>**¥0.100 / 分钟**（不含 ASR） | 已上线 |
| `ASR` | **ASR**<br>*(流式语音识别)* | `taiyi-asr` | `WSS /v1/audio/asr/stream` | 通话交互 · 语音处理 | 按时长计费<br>*(按秒计费)* | **¥0.015 / 分钟** | 已上线 |
| `TTS` | **TTS**<br>*(实时流式语音合成 + 克隆)* | `taiyi-tts` | `WSS /v1/audio/tts/stream`<br>`GET/POST /v1/audio/tts/voices` | 通话交互 · 文本处理 | 按字符计费<br>*(Unicode 字符数)* | **¥2.00 / 万字** | 已上线 |
| `JEV` | **Taiyi Jev**<br>*(Taiyi 模型系列 · System One)* | `taiyi-jev-pro` | `POST /v1/systemone` | 决策 · 文本处理 | 按 Token 计费<br>*(纯输入计费，输出免费)* | **¥0.500 / 百万输入 Tokens** | 已上线 |
| `GEND` | **Gender Recognition**<br>*(说话人性别识别)* | `taiyi-gender-detect` | `POST /v1/gender` | 决策 · 语音处理 | 按次数计费 | **¥5.000 / 千次**<br>*(¥0.005 / 次)* | 已上线 |
| `VMD` | **Voice Assistant Detection**<br>*(AI 语音助手识别)* | `taiyi-voice-assistant-detect` | `POST /v1/voice-assistant/classification` | 决策 · 语音 + 文本处理 | 按次数计费 | **¥5.000 / 千次**<br>*(¥0.005 / 次)* | 已上线 |
| `EMBEDAUDIO` | **Audio & Text Embedding**<br>*(多模态向量表征)* | `taiyi-audio-embedding` | `POST /v1/embeddings` | 检索 · 语音 + 文本处理 | 按 Token 计费 | 暂定 | 即将上线 |
| `JEVAUDIO` | **Taiyi Audio Jev**<br>*(太一原生多模态语音大模型)* | `taiyi-audio-jev` | `POST /v1/audio/chat/completions` | 决策 · 语音 + 文本处理 | 按 Token 计费 | 暂定 | 即将上线 |
