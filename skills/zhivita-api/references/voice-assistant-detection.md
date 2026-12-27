# 语音助手识别接口规范 (`taiyi-voicemail-detect` / v1)

语音助手识别接口（Voice Assistant Detection）适用于智能外呼、电话营销、客户回访等场景，根据通话双边对话文本（本端外呼机器人 `assistant` 与接听方 `user`）以及可选的对端单话轮 WAV 语音，实时判别接听方是**真人（`human`）**、**可交互 AI 语音助手（`voice_assistant`）**还是**暂无法确定（`unknown`）**。

- **请求地址**：`POST https://platform.zhivita.com/v1/voice-assistant/classification`
- **请求头**：
  - `Authorization: Bearer <YOUR_API_KEY>`（必填）
  - `Content-Type: application/json`（必填）
  - `X-Call-Record-Id` / `X-Call-Log-Id` / `X-Session-Id`（可选追踪头，同一通电话多轮调用建议保持一致）
- **标准定价**：**¥5.000 / 千次**（单次 ¥0.005）

---

## 1. 无状态多轮调用契约与请求参数

- **无状态设计**：服务端不保存会话历史；同一通外呼在接通后第 1 轮、第 2 轮、第 N 轮连续判别时，**每次请求均须提交截至当前的完整 `history` 话轮数组**。
- **文本与音频组合灵活性**：对端 `user` 话轮可**仅传 ASR 转写文本 `content`**、**仅传 `audioContent`**（带 WAV 文件头的完整标准 Base64，不含 `data:` 前缀），或**同时传入文本与 WAV 音频**以获得最高声学+语义综合判别准确度。

### 请求体示例

```json
{
  "audioId": "demo-call-001",
  "history": [
    {
      "index": 1,
      "role": "assistant",
      "content": "您好，请问现在方便接听吗？"
    },
    {
      "index": 2,
      "role": "user",
      "content": "您好，机主现在不方便接听，请问您有什么事，我可以帮您转达。",
      "audioContent": "<OPTIONAL_COMPLETE_WAV_BASE64>",
      "audioStartOffset": 1200,
      "audioEndOffset": 4600
    }
  ]
}
```

### 字段严格类型约束

| 字段 | 类型 | 必填 | 说明与校验规则 |
| :--- | :--- | :--- | :--- |
| `audioId` | string | 否 | 原始通话业务标识；**传入时不可为空字符串 `""`**（仅作标识记录，不会触发远程音频下载） |
| `history` | array | 否 | 截至当前的完整对话话轮数组，省略等同于 `[]` |
| `history[].role` | string | 是 | 仅允许 `"assistant"`（本端外呼机器人）或 `"user"`（待识别接听方） |
| `history[].content` | string | 是 | 本端播报文本或对端 ASR 转写文本（允许传空字符串 `""`） |
| `history[].audioContent` | string | 否 | 对端单话轮**完整 WAV 文件**的标准 Base64 字符串（建议单声道 16-bit PCM WAV，禁止带 `data:audio/...` 前缀） |
| `history[].index` | integer | 否 | 话轮序号；**严格校验 JSON 整数类型（不接受 `null` 或字符串，未赋值请直接省略该字段）** |
| `history[].audioStartOffset` | integer | 否 | 话轮起始毫秒偏移；**严格校验 JSON 整数类型（不接受 `null` 或字符串）** |
| `history[].audioEndOffset` | integer | 否 | 话轮结束毫秒偏移；**严格校验 JSON 整数类型（不接受 `null` 或字符串）** |

---

## 2. 响应结构、策略建议与计费口径

```json
{
  "code": 0,
  "result": "voice_assistant",
  "requestId": "req_9c4e1a2b7f0348d1"
}
```

| `result` 取值 | 业务含义 | 推荐外呼处理策略 |
| :--- | :--- | :--- |
| `"human"` | 判为真人接听 | 进入正常真人外呼对话流程 |
| `"voice_assistant"` | 判为可交互 AI 语音助手（如手机防骚扰 AI 秘书） | 切换至简短留言话术、直接挂机或标记号码稍后重呼 |
| `"unknown"` | 当前证据不足或尚无有效对端消息 | 保持待定，继续对话并在下一轮追加完整 `history` 再次调用 |

- **计费口径**：HTTP 200 且 `code == 0` 时按 **1 次**计费（`human` / `voice_assistant` / `unknown` 均计费，单价 **¥5.000 / 千次**）；参数校验错误（`400` / `422`）、请求超时及上游 `5xx` 异常均不计费。

---

## 3. 多语言接入代码示例

### 3.1 cURL（纯文本快速判别）

```bash
curl -sS -X POST "https://platform.zhivita.com/v1/voice-assistant/classification" \
  -H "Authorization: Bearer ${ZHIVITA_API_KEY}" \
  -H "Content-Type: application/json" \
  -H "X-Call-Record-Id: demo-call-001" \
  -d '{
    "audioId": "demo-call-001",
    "history": [
      {"index": 1, "role": "assistant", "content": "您好，请问现在方便接听吗？"},
      {"index": 2, "role": "user", "content": "您好，机主现在不方便接听，请问您有什么事，我可以帮您转达。"}
    ]
  }'
```

### 3.2 Python（文本 + 对端单话轮 WAV 音频融合判别）

```python
import base64
import os
from pathlib import Path
import requests

# 可选：读取对端 user 该轮录音的完整 WAV 文件并编码为标准 Base64
wav_b64 = base64.b64encode(Path("remote-01.wav").read_bytes()).decode("ascii")

resp = requests.post(
    "https://platform.zhivita.com/v1/voice-assistant/classification",
    headers={
        "Authorization": f"Bearer {os.environ['ZHIVITA_API_KEY']}",
        "Content-Type": "application/json",
        "X-Call-Record-Id": "demo-call-001",
    },
    json={
        "audioId": "demo-call-001",
        "history": [
            {"index": 1, "role": "assistant", "content": "您好，请问现在方便接听吗？"},
            {
                "index": 2,
                "role": "user",
                "content": "您好，机主现在不方便接听，请问您有什么事，我可以帮您转达。",
                "audioContent": wav_b64,
                "audioStartOffset": 1200,
                "audioEndOffset": 4600,
            },
        ],
    },
    timeout=40,
)
resp.raise_for_status()
data = resp.json()
assert data["code"] == 0, data
print("result:", data["result"], "requestId:", data["requestId"])
```

### 3.3 JavaScript (`fetch`)

```javascript
const res = await fetch('https://platform.zhivita.com/v1/voice-assistant/classification', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.ZHIVITA_API_KEY}`,
    'Content-Type': 'application/json',
    'X-Call-Record-Id': 'demo-call-001',
  },
  body: JSON.stringify({
    audioId: 'demo-call-001',
    history: [
      { index: 1, role: 'assistant', content: '您好，请问现在方便接听吗？' },
      {
        index: 2,
        role: 'user',
        content: '您好，机主现在不方便接听，请问您有什么事，我可以帮您转达。',
      },
    ],
  }),
});
const data = await res.json();
if (data.code === 0) {
  console.log('result:', data.result, 'requestId:', data.requestId);
}
```
