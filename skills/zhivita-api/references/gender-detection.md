# 音频性别识别接口规范 (`taiyi-gender-detect` / v1)

音频性别识别接口根据音频中指定时间片段的声音特征返回说话人性别标签（`male` / `female` / `unknown`）及极性分数 `score`。支持直接上传音频 Base64（WAV / MP3 / 裸 PCM）或引用 HTTP(S) / OSS `file_url`。

- **请求地址**：`POST https://platform.zhivita.com/v1/gender`
- **请求头**：`Authorization: Bearer <YOUR_API_KEY>`、`Content-Type: application/json`
- **标准定价**：**¥5.000 / 千次**（单次 ¥0.005）

---

## 1. 请求参数与互斥来源约束

> [!IMPORTANT]
> **音频来源三选一互斥**：`file_url`、`audio_base64`、`data` **必须且只能传其中一个**。未使用的字段请**直接省略，切勿传 `null` 或空字符串**。

| 字段 | 类型 | 必填 | 默认值与约束说明 |
| :--- | :--- | :--- | :--- |
| `audio_base64` / `data` | string | 三选一 | 音频文件的标准 Base64 字符串（**禁止带 `data:audio/...;base64,` 前缀与换行符**），解码前 Base64 字符串最大 **`8 MiB`** |
| `file_url` | string | 三选一 | 完整 HTTP(S) URL，最长 `8192` 字符，**不允许携带端口号、用户信息（userinfo）或 `#fragment`** |
| `audio_format` | string | 否 | 默认 `"auto"`，可选 `"auto"` / `"wav"` / `"mp3"` / `"pcm"` / `"pcm_s16le"`；**直传裸 PCM 时必填 `"pcm"` 或 `"pcm_s16le"`** |
| `sample_rate` | integer | 否 | 裸 PCM 默认 `8000`，可选 `8000` / `16000` / `24000` / `32000` / `48000`；上传 WAV / MP3 时建议省略 |
| `start_offset` | integer | 否 | 裁剪起点毫秒（含），默认 `0` |
| `end_offset` | integer | 否 | 裁剪终点毫秒（不含），默认至音频末尾；**填绝对时间点而非持续时长**，必须满足 `end_offset > start_offset` |

### 音频处理说明

- 模型最多截取并使用所选片段开头的 **10 秒**音频。
- 双声道音频默认取**左声道**；通话双轨录音建议调用前先提取目标说话人单声道音轨，或通过 `start_offset` / `end_offset` 定位到目标说话人独白片段。

---

## 2. 三种调用载荷格式

### 方式 A：Base64 直传 WAV 或 MP3（推荐）

```json
{
  "audio_base64": "<STANDARD_BASE64_WAV_OR_MP3>",
  "start_offset": 0,
  "end_offset": 3000
}
```

### 方式 B：Base64 直传裸 PCM16LE

```json
{
  "audio_base64": "<STANDARD_BASE64_PCM16LE>",
  "audio_format": "pcm",
  "sample_rate": 8000,
  "start_offset": 0,
  "end_offset": 2000
}
```

### 方式 C：音频 HTTP(S) / OSS URL 引用

```json
{
  "file_url": "https://your-bucket.oss-cn-hangzhou.aliyuncs.com/path/sample.wav",
  "start_offset": 1000,
  "end_offset": 2000
}
```

---

## 3. 响应格式、`score` 语义与计费矩阵

```json
{
  "gender": "female",
  "score": 0.012,
  "request_id": "req_8f3c2d1e6b4a4f92"
}
```

> [!WARNING]
> **`score` 极性语义防坑**：`score` 范围 `0 ~ 1`（有效片段不足 `100ms` 时为 `-1`），**越接近 `0` 越偏向 `female`，越接近 `1` 越偏向 `male`**！请直接使用 `gender` 字段作为分类判定标签，**切勿将 `score` 误解为男女两类共用的分类置信度**（例如 `female` 高确定性时 `score` 接近 `0.0` 而非 `1.0`）。

| HTTP 状态码 | 响应示例 | 含义说明 | 是否计费 |
| :--- | :--- | :--- | :--- |
| `200` | `{"gender":"male","score":1.0,"request_id":"..."}` | 识别成功（`male` 或 `female`） | **按 1 次计费** |
| `200` | `{"gender":"unknown","score":-1,"request_id":"..."}` | 有效片段不足 `100ms`，已触发服务处理 | **按 1 次计费** |
| `200` | `{"error":"音频文件不存在","request_id":"..."}` | `file_url` 音频对象缺失 | 不计费 |
| `400 / 403 / 413 / 5xx` | `{"msg":"...","request_id":"..."}` | 参数校验失败、权限受限、包体超限或服务异常 | 不计费 |

---

## 4. 多语言接入代码示例

### 4.1 cURL

```bash
# 本地 WAV / MP3 文件 Base64 直传
python3 - <<'PYTHON' | curl -sS "https://platform.zhivita.com/v1/gender" \
  -H "Authorization: Bearer ${ZHIVITA_API_KEY}" \
  -H "Content-Type: application/json" --data-binary @-
import base64, json
from pathlib import Path
raw = Path("sample.wav").read_bytes()
print(json.dumps({"audio_base64": base64.b64encode(raw).decode("ascii")}))
PYTHON
```

### 4.2 Python

```python
import base64
import os
from pathlib import Path
import requests

audio_b64 = base64.b64encode(Path("sample.wav").read_bytes()).decode("ascii")
resp = requests.post(
    "https://platform.zhivita.com/v1/gender",
    headers={
        "Authorization": f"Bearer {os.environ['ZHIVITA_API_KEY']}",
        "Content-Type": "application/json",
    },
    json={
        "audio_base64": audio_b64,
        "start_offset": 0,
        "end_offset": 3000,
    },
    timeout=15,
)
resp.raise_for_status()
data = resp.json()
if "error" in data:
    raise RuntimeError(f"Audio missing: {data}")
print("gender:", data["gender"], "polarity_score:", data["score"], "request_id:", data.get("request_id"))
```

### 4.3 JavaScript (`fetch`)

```javascript
const res = await fetch('https://platform.zhivita.com/v1/gender', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.ZHIVITA_API_KEY}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    audio_base64: '<STANDARD_BASE64_WAV_OR_MP3>',
    start_offset: 0,
    end_offset: 3000,
  }),
});
const data = await res.json();
console.log('gender:', data.gender, 'polarity_score:', data.score, 'request_id:', data.request_id);
```
