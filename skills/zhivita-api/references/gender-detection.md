# 音频性别识别接口规范 (`taiyi-gender-detect` / v1)

## 1. 接口地址与鉴权（Gender Recognition / `taiyi-gender-detect`）

根据语音片段的声音特征识别男声或女声，返回分类标签 `gender` 和置信度 `confidence`。每次请求识别一个片段。

```http
POST https://platform.zhivita.com/v1/gender
Authorization: Bearer <YOUR_API_KEY>
Content-Type: application/json
```

将 API Key 保存到环境变量 `ZHIVITA_API_KEY`。平台会生成 `request_id`（支持通过请求头 `X-Request-Id` 透传），排查问题时请保留该值。

---

## 2. 调用示例（来源互斥三选一）

每次请求**必须且只能**传 `audio_base64`、`data` 或 `file_url` 中的一项（`data` 是 `audio_base64` 的别名，未使用的字段请直接省略，不要传 `null`）。

### 2.1 WAV 或 MP3 文件

将 `sample.wav` 放在当前目录。使用 MP3 时替换为对应文件名即可。

#### cURL

```bash
# Bash · 需要 jq 和 curl
set -o pipefail
base64 < sample.wav | tr -d '\r\n' |
  jq -Rs '{audio_base64: .}' |
  curl -sS "https://platform.zhivita.com/v1/gender" \
    -H "Authorization: Bearer $ZHIVITA_API_KEY" \
    -H "Content-Type: application/json" \
    --data-binary @-
```

#### Python

```python
import base64
import os
from pathlib import Path
import requests

audio = Path("sample.wav").read_bytes()
payload = {
    "audio_base64": base64.b64encode(audio).decode("ascii"),
}

response = requests.post(
    "https://platform.zhivita.com/v1/gender",
    headers={"Authorization": f"Bearer {os.environ['ZHIVITA_API_KEY']}"},
    json=payload,
    timeout=30,
)
response.raise_for_status()
data = response.json()
print("gender:", data["gender"], "confidence:", data["confidence"], "request_id:", data["request_id"])
```

#### Node.js

```javascript
// Node.js 18+ · 保存为 gender.mjs，执行 node gender.mjs
import { readFile } from "node:fs/promises";

const payload = {
  audio_base64: (await readFile("sample.wav")).toString("base64"),
};

const response = await fetch("https://platform.zhivita.com/v1/gender", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.ZHIVITA_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify(payload),
  signal: AbortSignal.timeout(30000),
});
console.log(response.status, await response.json());
```

### 2.2 裸 PCM 音频

准备 `sample.pcm`，格式为 8 kHz 单声道、16 位有符号小端 PCM。示例截取前 2 秒，请按实际音频设置采样率。

#### cURL

```bash
set -o pipefail
base64 < sample.pcm | tr -d '\r\n' |
  jq -Rs '{
    audio_base64: ., audio_format: "pcm", sample_rate: 8000,
    start_offset: 0, end_offset: 2000
  }' |
  curl -sS "https://platform.zhivita.com/v1/gender" \
    -H "Authorization: Bearer $ZHIVITA_API_KEY" \
    -H "Content-Type: application/json" \
    --data-binary @-
```

#### Python

```python
import base64
import os
from pathlib import Path
import requests

audio = Path("sample.pcm").read_bytes()
payload = {
    "audio_base64": base64.b64encode(audio).decode("ascii"),
    "audio_format": "pcm",
    "sample_rate": 8000,
    "start_offset": 0,
    "end_offset": 2000,
}

response = requests.post(
    "https://platform.zhivita.com/v1/gender",
    headers={"Authorization": f"Bearer {os.environ['ZHIVITA_API_KEY']}"},
    json=payload,
    timeout=30,
)
print(response.status_code, response.json())
```

### 2.3 音频公网 URL

将可直接下载的公网音频链接保存到环境变量 `AUDIO_URL`（示例截取第 1 秒至第 2 秒）：

#### cURL

```bash
set -o pipefail
jq -n '{
  file_url: env.AUDIO_URL, start_offset: 1000, end_offset: 2000
}' |
  curl -sS "https://platform.zhivita.com/v1/gender" \
    -H "Authorization: Bearer $ZHIVITA_API_KEY" \
    -H "Content-Type: application/json" \
    --data-binary @-
```

#### Python

```python
import os
import requests

payload = {
    "file_url": os.environ["AUDIO_URL"],
    "start_offset": 1000,
    "end_offset": 2000,
}

response = requests.post(
    "https://platform.zhivita.com/v1/gender",
    headers={"Authorization": f"Bearer {os.environ['ZHIVITA_API_KEY']}"},
    json=payload,
    timeout=30,
)
print(response.status_code, response.json())
```

#### Node.js

```javascript
const payload = {
  file_url: process.env.AUDIO_URL,
  start_offset: 1000,
  end_offset: 2000,
};

const response = await fetch("https://platform.zhivita.com/v1/gender", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.ZHIVITA_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify(payload),
  signal: AbortSignal.timeout(30000),
});
console.log(response.status, await response.json());
```

> [!NOTE]
> 私有 OSS 对象可使用短期签名 URL，签名有效期需覆盖下载过程；也可直接上传 Base64。平台会检查域名解析结果和每次重定向的目标地址，禁止访问私网、环回、链路本地及云元数据地址。

---

## 3. 请求参数与限制

| 字段 | 类型 | 要求与默认值 |
| :--- | :--- | :--- |
| `audio_base64` / `data` | string | 标准 Base64，不带空格、换行或 `data:audio/...;base64,` 前缀。**解码后最多 `8 MiB`（`8,388,608` 字节）** |
| `file_url` | string | 最长 `8192` 字符。仅支持公网 HTTP（80）或 HTTPS（443），建议省略端口。不能包含用户信息或 URL 片段。最多跟随 3 次重定向，下载内容最多 `8 MiB` |
| `audio_format` | string | 默认 `"auto"`（自动识别 WAV、MP3），也可指定 `"wav"` 或 `"mp3"`；**裸 PCM 必须显式指定 `"pcm"` 或 `"pcm_s16le"`** |
| `sample_rate` | integer | 裸 PCM 默认 `8000` Hz，可选 `8000`、`16000`、`24000`、`32000`、`48000`。WAV 和 MP3 按文件头读取，建议省略 |
| `start_offset` | integer | 起点毫秒，包含该时刻，默认 `0` |
| `end_offset` | integer | 终点毫秒，不包含该时刻，默认到文件末尾。**填写从文件开头算起的绝对时间点，必须大于 `start_offset`** |

- **时长**：按实际截取后的音频计算，**至少需要 `100` 毫秒**（不足 100ms 返回 `HTTP 400 audio_too_short`）；模型最多使用所选片段开头的 **`10` 秒**。
- **声道**：WAV 和 MP3 支持单声道、双声道。双声道**只取左声道**；如果目标说话人在右声道，请先提取该声道。
- **大小**：设置起止时间不会减少上传或下载量，文件超过 `8 MiB` 时请先在本地裁剪后再提交。

> [!TIP]
> `100` 毫秒是最低时长要求；**接近静音的微弱噪声片段仍可能产生高置信度结果**（仅全零静音返回 `unknown`）。建议结合 VAD 选取目标说话人清晰、连续的语音片段，避开静音、回铃音和多人重叠说话。

---

## 4. 成功响应与计费规则

### 4.1 识别成功（`HTTP 200`）

使用 `gender` 判断类别。**`confidence` 表示模型对该返回类别的置信度（已替代旧版 `score`）**：

```json
{
  "request_id": "req_8f3c2d1e6b4a4f92",
  "gender": "female",
  "confidence": 0.988
}
```

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `request_id` | string | 平台生成的请求标识，排查问题时请提供该值 |
| `gender` | string | `"male"` 表示男声，`"female"` 表示女声，`"unknown"` 表示无法判别 |
| `confidence` | number 或 `null` | 模型对返回类别的置信度：**男声和女声均在 `0.5` 至 `1.0` 之间，数值越高表示模型对该类别越有把握**；无法判别（`unknown`）时为 `null` |

### 4.2 无法判别（`HTTP 200`）

当片段达到最低时长（`>= 100ms`），但模型无法判别时（例如输入为全零静音）：

```json
{
  "request_id": "req_6f93f1358e4a4a15",
  "gender": "unknown",
  "confidence": null
}
```

### 4.3 计费规则

**价格为 `¥5.000 / 千次`（折合每次 `¥0.005`）。**

| HTTP 状态 | 结果 | 计费 |
| :---: | :--- | :--- |
| `200` | `male` 或 `female` | **1 次** |
| `200` | `unknown`（`confidence` 为 `null`） | **1 次** |
| `400` | 片段不足 100 毫秒（`audio_too_short`）或请求参数非法 | 不计费 |
| `422` | 音频不存在、无法下载或解码失败 | 不计费 |
| 其他 `4xx` / `5xx` | 请求失败 | 不计费 |

---

## 5. 错误响应与处理

```json
{
  "request_id": "req_01JFX9K2M8P4Q7R1",
  "error": {
    "code": "audio_url_not_found",
    "type": "invalid_request_error",
    "message": "无法获取音频资源（上游返回 HTTP 404）",
    "param": "file_url",
    "retryable": false
  }
}
```

| HTTP | `error.code` | `retryable` | 处理建议 |
| :---: | :--- | :---: | :--- |
| `400` | `missing_required_parameter` | `false` | 补充一种音频来源（`audio_base64` / `data` / `file_url`） |
| `400` | `invalid_parameter_value` | `false` | 检查来源是否互斥，以及音频格式、采样率、起止时间和文件大小 |
| `400` | `audio_too_short` | `false` | 检查起点是否接近文件末尾，确保实际截取的片段至少有 `100` 毫秒 |
| `422` | `audio_url_not_found` | `false` | 检查音频对象是否存在及 URL 路径是否正确 |
| `422` | `audio_url_unreachable` | `false` | 检查公网可达性、签名有效期、下载权限和重定向目标，或改用 Base64 |
| `422` | `audio_decode_failed` | `false` | 检查 Base64 编码、文件完整性和 `audio_format` 是否与实际格式一致 |
| `500` | `inference_error` | `true` | 保留 `request_id`，退避重试 |
| `503` | `engine_overloaded` | `true` | 降低并发，等待后退避重试 |
