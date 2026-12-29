# 语音助手识别接口规范 (`taiyi-voice-assistant-detect` / v1)

## 1. 接口地址与鉴权

语音助手识别（Voice Assistant Detection，模型广场代码 `taiyi-voice-assistant-detect`，兼容历史标识 `taiyi-voicemail-detect`）适用于电话外呼、客户回访等场景。接口根据对话文本和语音，判断待识别方是**真人（`human`）**、**可交互的 AI 语音助手（`voice_assistant`）**，还是**暂时无法确定（`unknown`）**。

```http
POST https://platform.zhivita.com/v1/voice-assistant/classification
Content-Type: application/json
Authorization: Bearer <YOUR_API_KEY>
X-Call-Record-Id: demo-call-001
```

使用平台 API Key 进行 Bearer 鉴权。`X-Call-Record-Id`（以及 `X-Call-Log-Id`、`X-Session-Id`、`X-Request-Id`）为可选追踪请求头。平台为每次请求返回顶层 `request_id`，排查问题时请保留该值。

> [!NOTE]
> `user` 表示待识别方，`assistant` 表示与其对话的本端系统。请按识别目标分配角色，无需区分谁拨打电话。仅有语音信箱、来电提示音或菜单播报时，接口可能返回 `unknown`。

---

## 2. 请求示例

接口**无状态**。多轮识别时，每次都要按时间顺序提交**截至当前的完整对话历史**（复用同一通话标识不会自动恢复历史）。

> [!CAUTION]
> **全字段 `snake_case` 规范**：所有请求与响应字段统一使用 `snake_case`（如 `audio_id`、`audio_content`、`audio_start_offset`、`audio_end_offset`、`request_id`），**请勿使用旧版 camelCase 字段名**（否则会触发 `HTTP 400 invalid_parameter_value`）。

### 2.1 仅传文本

#### cURL

```bash
curl -sS "https://platform.zhivita.com/v1/voice-assistant/classification" \
  -H "Authorization: Bearer $ZHIVITA_API_KEY" \
  -H "Content-Type: application/json" \
  -H "X-Call-Record-Id: demo-call-001" \
  --data-binary '{
    "audio_id": "demo-call-001",
    "history": [
      {"role": "assistant", "content": "您好，请问现在方便通话吗？"},
      {"role": "user", "content": "机主现在不方便，我可以帮您转达。"}
    ]
  }'
```

#### Python

```python
import os
import requests

url = "https://platform.zhivita.com/v1/voice-assistant/classification"
headers = {
    "Authorization": f"Bearer {os.environ['ZHIVITA_API_KEY']}",
    "X-Call-Record-Id": "demo-call-001",
}
payload = {
    "audio_id": "demo-call-001",
    "history": [
        {"role": "assistant", "content": "您好，请问现在方便通话吗？"},
        {"role": "user", "content": "机主现在不方便，我可以帮您转达。"},
    ],
}

response = requests.post(url, headers=headers, json=payload, timeout=60)
print(response.status_code, response.json())
response.raise_for_status()
```

#### Node.js

```javascript
const url = "https://platform.zhivita.com/v1/voice-assistant/classification";
const response = await fetch(url, {
  method: "POST",
  headers: {
    Authorization: "Bearer " + process.env.ZHIVITA_API_KEY,
    "Content-Type": "application/json",
    "X-Call-Record-Id": "demo-call-001",
  },
  body: JSON.stringify({
    audio_id: "demo-call-001",
    history: [
      { role: "assistant", content: "您好，请问现在方便通话吗？" },
      { role: "user", content: "机主现在不方便，我可以帮您转达。" },
    ],
  }),
  signal: AbortSignal.timeout(60000),
});

console.log(response.status, await response.json());
if (!response.ok) process.exitCode = 1;
```

### 2.2 传入对端单话轮 WAV 音频

#### cURL

```bash
base64 < sample.wav | tr -d '\r\n' | jq -Rs '{
  audio_id: "demo-call-001",
  history: [
    {role: "assistant", content: "您好，请问现在方便通话吗？"},
    {role: "user", audio_content: .}
  ]
}' | curl -sS "https://platform.zhivita.com/v1/voice-assistant/classification" \
  -H "Authorization: Bearer $ZHIVITA_API_KEY" \
  -H "Content-Type: application/json" \
  -H "X-Call-Record-Id: demo-call-001" \
  --data-binary @-
```

#### Python

```python
import base64
import os
from pathlib import Path
import requests

url = "https://platform.zhivita.com/v1/voice-assistant/classification"
headers = {
    "Authorization": f"Bearer {os.environ['ZHIVITA_API_KEY']}",
    "X-Call-Record-Id": "demo-call-001",
}
audio = base64.b64encode(Path("sample.wav").read_bytes()).decode("ascii")
payload = {
    "audio_id": "demo-call-001",
    "history": [
        {"role": "assistant", "content": "您好，请问现在方便通话吗？"},
        {"role": "user", "audio_content": audio},
    ],
}

response = requests.post(url, headers=headers, json=payload, timeout=60)
response.raise_for_status()
print(response.json())
```

#### Node.js

```javascript
import { readFile } from "node:fs/promises";

const audio = (await readFile("sample.wav")).toString("base64");
const url = "https://platform.zhivita.com/v1/voice-assistant/classification";
const response = await fetch(url, {
  method: "POST",
  headers: {
    Authorization: "Bearer " + process.env.ZHIVITA_API_KEY,
    "Content-Type": "application/json",
    "X-Call-Record-Id": "demo-call-001",
  },
  body: JSON.stringify({
    audio_id: "demo-call-001",
    history: [
      { role: "assistant", content: "您好，请问现在方便通话吗？" },
      { role: "user", audio_content: audio },
    ],
  }),
  signal: AbortSignal.timeout(60000),
});

console.log(response.status, await response.json());
if (!response.ok) process.exitCode = 1;
```

### 2.3 同时传入文本和 WAV 音频（推荐，声学+语义融合判别）

在同一条 `user` 消息中同时填写 `content` 和 `audio_content`。请提前截取该话轮对应的 WAV 音频（服务只记录 `audio_start_offset` / `audio_end_offset` 偏移量，不会再次裁剪音频）：

```json
{
  "audio_id": "demo-call-001",
  "history": [
    {
      "index": 1,
      "role": "assistant",
      "content": "您好，请问现在方便通话吗？"
    },
    {
      "index": 2,
      "role": "user",
      "content": "机主现在不方便，我可以帮您转达。",
      "audio_content": "<WAV_BASE64>",
      "audio_start_offset": 1200,
      "audio_end_offset": 4600
    }
  ]
}
```

---

## 3. 请求参数与音频格式约束

请求体为 UTF-8 JSON 对象，只接受下表列出的 `snake_case` 字段；**可选字段无值时请直接省略（不要传 `null`）**：

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :---: | :--- |
| `audio_id` | string | 否 | 原始通话音频标识，至少包含一个非空白字符。服务不会据此下载音频 |
| `history` | array | **是** | **非空话轮数组**（`history: []` 返回 `HTTP 400`），按提交顺序处理 |
| `history[].role` | string | **是** | `"assistant"` 表示本端系统，`"user"` 表示待识别方 |
| `history[].index` | integer | 否 | 话轮编号（服务不会按该字段排序或去重） |
| `history[].content` | string | 否 | 本端系统的文本或待识别语音的转写文本（空字符串不提供判断依据） |
| `history[].audio_content` | string | 否 | 单个话轮的**完整 PCM WAV 文件**经标准 Base64 编码后的字符串；仅 `user` 音频参与识别 |
| `history[].audio_start_offset` | integer | 否 | 该话轮在原始通话中的开始时间（毫秒，`>= 0`） |
| `history[].audio_end_offset` | integer | 否 | 该话轮在原始通话中的结束时间（毫秒，`>= 0`，同时传入时不得早于 `audio_start_offset`） |

- **严格整数校验**：`index`、`audio_start_offset`、`audio_end_offset` 必须为严格 JSON 整数（如 `1200`），不接受 `"1200"`、`1200.0`、布尔值或 `null`。
- **音频容器限制**：**没有音频时请省略 `audio_content`**（传入的音频都会被校验，包括 `assistant` 的音频）。建议使用单声道、16 位 PCM WAV，保留完整 WAV 文件头，Base64 字符串中不要包含换行或 `data:audio/wav;base64,` 前缀。**裸 PCM 和 MP3 不能直接传入**。

---

## 4. 成功响应与计费口径

HTTP `200` **仅返回顶层平铺的 `request_id` 和 `result`**（无 `code: 0`）：

```json
{
  "request_id": "req_9c4e1a2b7f0348d1",
  "result": "voice_assistant"
}
```

| `result` | 业务含义 | 建议处理 |
| :--- | :--- | :--- |
| `"human"` | 待识别方为真人 | 进入正常通话流程 |
| `"voice_assistant"` | 已识别到可交互的 AI 语音助手 | 按业务需要留言、挂机或分流 |
| `"unknown"` | 现有证据不足，或尚无可用的 `user` 消息 | 补充后续 `user` 话轮，再次提交完整历史 |

> **建议调用时机**：若 `history` 非空但只有本端 `assistant` 播报，接口会返回 HTTP 200 和 `"unknown"`（计费 1 次）。建议在获取到**首条有效的 `user` 文本或音频后**再发起识别。

- **定价**：**`¥5.000 / 千次`（单次 `¥0.005`）**。每次 HTTP 200 成功请求计费 1 次（`human`、`voice_assistant`、`unknown` 均计费）；参数校验失败（`4xx`）、服务端超时和上游服务异常（`5xx`）均不计费。

---

## 5. 错误响应与 FFmpeg WAV 排障技巧

```json
{
  "request_id": "req_9c4e1a2b7f0348d2",
  "error": {
    "code": "audio_decode_failed",
    "type": "invalid_request_error",
    "message": "Invalid Base64 or PCM WAV audio.",
    "param": "history.1.audio_content",
    "retryable": false
  }
}
```

`error.param` 按数组下标从 `0` 开始计数（如 `history.1.audio_content` 指向第二项，与 `index` 字段无关）。

| HTTP | `error.code` | `retryable` | 处理建议 |
| :---: | :--- | :---: | :--- |
| `400` | `missing_required_parameter` | `false` | 检查 `history` 是否缺失、为 `null` 或空数组 `[]`，并确认每项都有 `role` |
| `400` | `invalid_parameter_value` | `false` | 检查 JSON 格式、`snake_case` 字段名、严格整数类型、角色取值和起止时间 |
| `400` | `context_length_exceeded` | `false` | 对话历史超过模型上下文上限，精简输入后重新提交 |
| `405` | `invalid_parameter_value` | `false` | 使用 `POST` 方法 |
| `422` | `audio_decode_failed` | `false` | 核对 Base64 编码、WAV 文件头、实际音频长度及音频帧完整性 |
| `500` | `inference_error` | `true` | 推理超时或内部异常，保留 `request_id` 并退避重试 |
| `503` | `engine_overloaded` | `true` | 服务繁忙，降低并发并稍后退避重试 |

> [!TIP]
> **WAV 本地能播放却返回 `422 audio_decode_failed`？**
> FFmpeg 向管道（pipe / stdout）流式输出 WAV 时，常将 `data` 块长度写为 `0xFFFFFFFF`（表示长度未知），接口会拒绝该类流式头 WAV。若已确认 PCM 音频完整，可先落盘重封装为标准长度 WAV 文件后再编码上传：
> ```bash
> ffmpeg -nostdin -v error -n -i input.wav -map 0:a:0 -c:a copy ready.wav
> ```
