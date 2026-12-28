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

所有开放平台 HTTP 与 WebSocket 接口（`/v1/**`）均使用平台颁发的 API Key（`sk-zv-live-...`）进行认证，请在请求头中携带：

```http
Authorization: Bearer <your_api_key>
X-Request-Id: <optional_request_id>
```

- **密钥保存**：密钥明文仅在控制台「调用管理 - API Key」创建或更换时展示一次，推荐通过环境变量 `ZHIVITA_API_KEY` 注入。服务端直连**切勿**将永久 `api_key` 放入 URL Query 参数。
- **全链路请求追踪（`X-Request-Id`）**：调用方可在任意 HTTP 请求或 WebSocket 握手请求头中传入 `X-Request-Id`（缺省时由网关自动生成 `req_...`）。网关会在所有响应头中回传 `X-Request-Id`，并在所有 HTTP `200 / 4xx / 5xx` JSON 响应体及 WebSocket 下行控制/错误帧的顶层 `request_id` 中原样透传。
- **安全护栏建议**：生产环境建议在控制台（`https://platform.zhivita.com/api-keys`）为业务密钥配置 Key 级 RPM 频率限流、来源 IP/CIDR 白名单与月度预算上限，并定期更换密钥（注：账号默认内置 1 个系统托管的 Playground 专用密钥，不在业务密钥列表中展示，不受业务密钥变更影响）。

### 1.2 浏览器 / 移动端短期令牌接入（Ephemeral Token）

> [!WARNING]
> **前端网页或移动端严禁硬编码永久 API Key。** 请由业务后端换取 **60 秒有效**的一次性短期令牌（`ek_...`），再通过 URL Query 参数建连。

| 目标服务 | 服务端直连 WebSocket URL（带 `Authorization` 头） | 浏览器端短期令牌 WebSocket URL（60s `ek_xxx`） |
| :--- | :--- | :--- |
| **Taiyi Live Flash** | `wss://platform.zhivita.com/v1/realtime?model=taiyi-live-flash` | `wss://platform.zhivita.com/v1/realtime?model=taiyi-live-flash&token=ek_YOUR_EPHEMERAL_TOKEN` |
| **Taiyi Live Pro** | `wss://platform.zhivita.com/v1/realtime?model=taiyi-live-pro` | `wss://platform.zhivita.com/v1/realtime?model=taiyi-live-pro&token=ek_YOUR_EPHEMERAL_TOKEN` |
| **FDTC 话轮控制** | `wss://platform.zhivita.com/v1/tcm/listen` *(也支持 `?model=zhivita-tcm-v2`)* | `wss://platform.zhivita.com/v1/tcm/listen?model=zhivita-tcm-v2&token=ek_YOUR_EPHEMERAL_TOKEN` |
| **流式 ASR** | `wss://platform.zhivita.com/v1/audio/asr/stream` *(也支持 `?model=taiyi-asr`)* | `wss://platform.zhivita.com/v1/audio/asr/stream?model=taiyi-asr&token=ek_YOUR_EPHEMERAL_TOKEN` |
| **流式 TTS** | `wss://platform.zhivita.com/v1/audio/tts/stream` *(零 Query)* | `wss://platform.zhivita.com/v1/audio/tts/stream?model=taiyi-tts&token=ek_YOUR_EPHEMERAL_TOKEN` |

---

## 2. 全站统一 HTTP 响应与错误信封规范

### 2.1 HTTP 成功响应（`HTTP 200`）

- 直接在顶层平铺业务结果字段（**不含 `code: 0`、`info: "success"`、`data: {...}` 外壳**）；
- 所有请求与响应键名统一使用 `snake_case`；
- 顶层必含 `"request_id"`（与响应头 `X-Request-Id` 一致）；按 Token 计费的接口顶层必含 `"usage"`。

### 2.2 HTTP 失败响应（`HTTP 4xx / 5xx`）

任何失败场景**绝不返回 `HTTP 200`**，统一返回对应 HTTP 状态码与唯一嵌套错误信封：

```json
{
  "error": {
    "code": "audio_url_not_found",
    "type": "invalid_request_error",
    "message": "无法获取 file_url 指向的音频资源（目标返回 HTTP 404）",
    "param": "file_url",
    "retryable": false
  },
  "request_id": "req_01JFX9K2M8P4Q7R1"
}
```

| HTTP 状态码 | `error.type` | 常见 `error.code` | `retryable` | 说明 |
| :---: | :--- | :--- | :---: | :--- |
| `400` | `invalid_request_error` | `missing_required_parameter` / `invalid_parameter_value` / `invalid_query` / `context_length_exceeded` / `audio_too_short` | `false` | 必填参数缺失、取值/枚举/字段名非法、上下文超限或音频不足最短时长 |
| `401` | `authentication_error` | `unauthorized` | `false` | 缺失或无效的 `Authorization: Bearer <api_key>` |
| `402` | `invalid_request_error` | `insufficient_quota` | `false` | 账户余额不足、预算超限或账户状态受限 |
| `403` | `invalid_request_error` | `forbidden` | `false` | 来源 IP 不在白名单或无权访问 |
| `404` | `invalid_request_error` | `not_found` / `voice_mapping_not_found` | `false` | 请求的资源或音色不存在 |
| `405` | `invalid_request_error` | `method_not_allowed` / `invalid_parameter_value` | `false` | HTTP 方法不受支持 |
| `409` | `invalid_request_error` | `voice_mapping_already_exists` | `false` | 资源或克隆音色映射已存在冲突 |
| `413` | `invalid_request_error` | `payload_too_large` | `false` | 请求体或音频体积超出网关上限 |
| `422` | `invalid_request_error` | `audio_url_not_found` / `audio_url_unreachable` / `audio_decode_failed` | `false` | `file_url` 404/不可达/私网拦截，或音频 Base64/容器解码失败 |
| `426` | `invalid_request_error` | `upgrade_required` | `false` | WebSocket 端点未使用 Upgrade 协议接入 |
| `429` | `rate_limit_error` | `rate_limit_exceeded` / `concurrency_exceeded` | `true` | 请求速率或并发连接数超过上限，请结合 `Retry-After` 退避重试 |
| `500` | `server_error` | `inference_error` / `internal_error` | `true` | 推理或服务端内部异常（响应体绝不包含堆栈或内部实现细节） |
| `502` | `server_error` | `inference_error` | `true` | 上游推理网关异常 |
| `503` | `server_error` | `engine_overloaded` / `service_unavailable` | `true` | 推理队列过载或服务暂不可用，请退避重试 |
| `504` | `server_error` | `service_timeout` | `true` | 服务端响应超时 |

---

## 3. WebSocket 统一错误帧与关闭码（Close Codes）

所有实时流式接口（`/v1/realtime`、`/v1/tcm/listen`、`/v1/audio/asr/stream`、`/v1/audio/tts/stream`）运行期发生异常时，统一发送顶层小写 `"type": "error"` 文本帧：

```json
{
  "type": "error",
  "request_id": "req_01JFX9K2M8P4Q7R1",
  "error": {
    "code": "vad_backlog_exceeded",
    "type": "stream_error",
    "message": "音频上行队列积压超限，请按 160ms 实时节拍发送并重建连接",
    "param": null,
    "retryable": true
  }
}
```

致命错误发送上述 `error` 帧后按标准 Close Code 关闭连接：

| Close Code | 触发场景 | 说明 |
| :---: | :--- | :--- |
| `1000` | 正常结束 | 客户端发送 `CloseStream` 或正常关闭会话 |
| `4400` | 客户端协议/参数错误 | 非法 JSON/消息类型、配置或初始化超时、二进制音频帧字节数非法 |
| `4401` | 鉴权或策略拒绝 | 令牌失效或权限策略校验失败 |
| `4402` | 额度中断 | 会话中途账户余额耗尽或触发预算保护 |
| `4429` | 限流或背压超限 | 并发容量已满、输入/输出背压或待处理 VAD 音频积压达到 `100` 帧 |
| `1011` | 服务端内部异常 | 推理引擎、声纹流或上游依赖异常中断，建议按退避策略重连 |

---

## 4. 开放 API 目录与官方定价表

### 4.1 全局计费基本原则

- **超时、调用失败不计费**：参数校验失败、建联失败、鉴权拒绝、请求超时及服务端异常均不计费。
- **按时长计费接口的秒级计量规则**：`Taiyi Live Flash`、`Taiyi Live Pro`、`FDTC`、`ASR` 四款长连接语音产品在建联成功后按有效 160ms 音频帧累计时长按秒计费（每累计 30 秒分片结算，断开时补齐尾差）；**单次会话不足 5 秒按 5 秒计费，超过 5 秒后按秒向上取整计费**（`RegisterSpeaker` 声纹参考音频不计入计费时长）。
- **实时透明核对**：实际消耗从账户余额实时抵扣，可在控制台「观测中心 - 用量统计」按独立产品计费项核对明细。

### 4.2 全量产品目录（已上线 8 款 · 即将上线 2 款）

| 简称 | 产品名称 | 模型代码 (`code`) | 协议与路径 | 职能 / 输入模态 | 计费模式 | 官方标准定价 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `LIVEFLASH` | **Taiyi Live Flash**<br>*(Taiyi Live 系列)* | `taiyi-live-flash` | `WSS /v1/realtime` | 通话交互 · 语音处理 | 按时长计费<br>*(按秒计费)* | **¥0.200 / 分钟** | 已上线 |
| `LIVEPRO` | **Taiyi Live Pro**<br>*(Taiyi Live 系列)* | `taiyi-live-pro` | `WSS /v1/realtime` | 通话交互 · 语音处理 | 按时长计费<br>*(按秒计费)* | **¥0.300 / 分钟** | 已上线 |
| `FDTC` | **Full-Duplex Turn Control**<br>*(全双工对话交互控制)* | `zhivita-tcm-v2` | `WSS /v1/tcm/listen` | 通话交互 · 语音处理 | 按时长计费<br>*(按秒计费)* | **¥0.045 / 分钟**（开内置 ASR，默认）<br>**¥0.030 / 分钟**（关内置 ASR） | 已上线 |
| `ASR` | **ASR**<br>*(流式语音识别)* | `taiyi-asr` | `WSS /v1/audio/asr/stream` | 通话交互 · 语音处理 | 按时长计费<br>*(按秒计费)* | **¥0.015 / 分钟** | 已上线 |
| `TTS` | **TTS**<br>*(实时流式语音合成 + 克隆)* | `taiyi-tts` | `WSS /v1/audio/tts/stream`<br>`GET/POST /v1/audio/tts/voices` | 通话交互 · 文本处理 | 按字符计费<br>*(Unicode 字符数)* | **¥2.00 / 万字** | 已上线 |
| `JEV` | **Taiyi Jev**<br>*(Taiyi 模型系列 · System One)* | `taiyi-jev-pro` | `POST /v1/systemone` | 决策 · 文本处理 | 按 Token 计费<br>*(纯输入计费，输出免费)* | **¥0.500 / 百万输入 Tokens** | 已上线 |
| `GEND` | **Gender Recognition**<br>*(说话人性别识别)* | `taiyi-gender-detect` | `POST /v1/gender` | 决策 · 语音处理 | 按次数计费 | **¥5.000 / 千次**<br>*(¥0.005 / 次)* | 已上线 |
| `VMD` | **Voice Assistant Detection**<br>*(AI 语音助手识别)* | `taiyi-voice-assistant-detect` | `POST /v1/voice-assistant/classification` | 决策 · 语音 + 文本处理 | 按次数计费 | **¥5.000 / 千次**<br>*(¥0.005 / 次)* | 已上线 |
| `EMBEDAUDIO` | **Audio & Text Embedding**<br>*(多模态向量表征)* | `taiyi-audio-embedding` | `POST /v1/embeddings` | 检索 · 语音 + 文本处理 | 按 Token 计费 | 暂定 | 即将上线 |
| `JEVAUDIO` | **Taiyi Audio Jev**<br>*(太一原生多模态语音大模型)* | `taiyi-audio-jev` | `POST /v1/audio/chat/completions` | 决策 · 语音 + 文本处理 | 按 Token 计费 | 暂定 | 即将上线 |
