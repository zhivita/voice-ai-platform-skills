# 实时语音合成与声音克隆接口规范 (`taiyi-tts` / TTS v1)

## 1. 服务与接口概览

ZhiVita TTS 提供双向流式实时语音合成（单连接多轮复用与实时打断）及音色查询/声音克隆 HTTP 接口。所有 HTTP 响应体与所有 WebSocket 服务端下行 Text 帧（含 `Connected`、`ConfigureSuccess`、`TurnStarted`、`Subtitle`、`TurnComplete`、`TurnCancelled`、`Pong`、`error`）均在顶层携带 `request_id`（透传自 `X-Request-Id`）。

- **鉴权方式**：请求头 / WebSocket 握手头携带 `Authorization: Bearer <api_key>`；前端网页/小程序/移动端请通过业务后端代理调用。
- **标准定价**：**`¥2.00 / 万字`**（按 Unicode 文本字符数计费，取 `TurnComplete.text_characters`；中途 `CancelTurn` 打断时仅在 `audio_bytes > 0` 时按已产出部分结算，无音频产出不计费；超时或失败不计费）。

| 接口类型 | 方法 / 路径 | 说明 |
| :--- | :--- | :--- |
| **WebSocket** | `wss://platform.zhivita.com/v1/audio/tts/stream` | 双向流式实时语音合成（零 Query 直连；输出裸单声道 PCM16LE，支持 `8000` / `16000` / `24000` Hz） |
| **HTTP** | `GET https://platform.zhivita.com/v1/audio/tts/voices` | 查询已启用的对外音色列表（含 `code`、`name`、`sample_audio`、`is_default`、`remark`、`request_id`） |
| **HTTP** | `POST https://platform.zhivita.com/v1/audio/tts/voices` | 提交参考音频创建克隆音色（`name` 与 `audio_base64` 均必填，建议 `5 ~ 30s` 清晰单人声，HTTP 请求体上限 `20MB`） |
| **HTTP** | `GET https://platform.zhivita.com/v1/audio/tts/voices/{id}` | 查询克隆任务或音色状态（`status`: `PENDING` / `TRAINING` / `READY` / `FAILED`） |

> [!WARNING]
> **安全约束**：严禁在 URL Query 参数或 JSON 请求体中传入 `provider`、`tts_provider`、`vendor`、`engine`、`backend`，否则直接拒绝并返回 `400 invalid_parameter_value`。

---

## 2. 平台内置音色目录与声音克隆参数

### 2.1 内置音色目录（实际可用列表以 `GET /v1/audio/tts/voices` 实时返回为准）

`Taiyi Live` 的 `tts.voiceId` 与 `TTS` 的 `voice` 参数通用以下音色 `code`：

| 音色代码 (`code`) | 音色名称 | 默认音色 | 声线风格与推荐场景 |
| :--- | :--- | :---: | :--- |
| `zhangwei` | 张伟 | 是 | 沉稳磁性中年男声｜销售场景 |
| `zhoulang` | 周朗 | 否 | 北方青年男声｜销售场景语音 |
| `zhaosusu` | 赵素素 | 否 | 青年沉稳女声｜全场景 |
| `zhangxin` | 张辛 | 否 | 青年清亮女声｜全场景 |
| `chenyuan` | 陈圆 | 否 | 青年温润女声｜客服回访医疗健康场景 |
| `liuqi` | 刘琪 | 否 | 东北青年女声｜客服回访医疗健康场景 |

### 2.2 声音克隆 HTTP 参数参考（`POST /v1/audio/tts/voices`）

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :---: | :--- |
| `name` | `string` | **是** | 自定义克隆音色显示名称 |
| `audio_base64` | `string` | **是** | 参考音频文件的标准 Base64 编码字符串（无 `data:` 前缀，建议 `5 ~ 30s` 无背景音乐清晰单人声，请求体上限 `20MB`） |
| `audio_format` | `string` | 否 | 参考音频格式（如 `"wav"`、`"mp3"`） |
| `sample_rate` | `integer` | 否 | 参考音频采样率（如 `16000`、`24000`） |
| `language` | `string` | 否 | 语种标识（如 `"zh"`） |
| `gender` | `string` | 否 | 声线性别标记（`"male"` / `"female"`） |

创建请求返回 HTTP `200` 顶层扁平 JSON（含 `request_id`、音色/任务标识及初始 `status`）；通过 `GET /v1/audio/tts/voices/{id}` 轮询至 `status == "READY"` 后，即可将该音色标识传入 WebSocket `Configure.voice` 或 `StartTurn.voice` 使用。

---

## 3. WebSocket 实时合成协议（`/v1/audio/tts/stream`）

### 3.1 上行报文（Text JSON，Binary 帧忽略）

- **`Configure`**（仅在无活跃轮次时发送，发送后请等待 `ConfigureSuccess` 再开启轮次）：
  ```json
  {
    "type": "Configure",
    "sample_rate": 16000,
    "voice": "zhangwei",
    "speed": 1.0,
    "volume": 1.0,
    "enable_subtitle": true
  }
  ```
  `sample_rate`（`8000` / `16000` / `24000`，默认 `16000`）、`voice`（默认 `"default"`，可传内置 `code` 或已 `READY` 的克隆音色标识）、`speed`（`[0.5, 2.0]`）、`volume`（`[0.5, 2.0]`）、`enable_subtitle`（`boolean`）。
- **`StartTurn`**：开启新一轮合成，支持可选 `turn_id` 及轮次级 `sample_rate` / `voice` / `speed` / `volume` / `enable_subtitle` 覆盖：
  ```json
  { "type": "StartTurn", "turn_id": "turn-1" }
  ```
- **`AppendText`**：流式追加文本片段（`turn_id`、`text`、`flush`）；若当前无活跃轮次将自动开启新轮次：
  ```json
  { "type": "AppendText", "turn_id": "turn-1", "text": "您好，欢迎体验知维塔实时流式语音合成服务。", "flush": true }
  ```
- **`EndTurn`**：`{"type": "EndTurn", "turn_id": "turn-1"}` 通知本轮文本输入结束，等待剩余音频分片与 `TurnComplete`。
- **`CancelTurn`**：`{"type": "CancelTurn", "turn_id": "turn-1"}` 实时打断并取消当前轮次，服务端下发 `TurnCancelled`。
- **`Ping` / `CloseStream`**：应用层心跳（回复 `Pong`）与优雅关闭（服务端以 `1000` 关闭）。

### 3.2 下行报文

- **Text JSON**：
  - `Connected` / `ConfigureSuccess` / `Pong`
  - `TurnStarted`：含 `request_id`、`turn_id`、`sample_rate`
  - `Subtitle`：启用 `enable_subtitle: true` 时推送词/字级时间戳（`start_ms` / `end_ms`）
  - `TurnComplete`：`{"type": "TurnComplete", "request_id": "...", "turn_id": "turn-1", "audio_bytes": 48000, "duration_ms": 1500, "text_characters": 21}`
  - `TurnCancelled`：`{"type": "TurnCancelled", "request_id": "...", "turn_id": "turn-1", "audio_bytes": 16000, "duration_ms": 500}`
  - `error`：运行期异常帧
- **Binary Frame**：纯裸 `linear16`（16-bit signed LE 单声道 PCM，不含 WAV 头），时长换算关系：`duration_ms = audio_bytes * 1000 / (sample_rate * 2)`。

---

## 4. 错误码与关闭码

HTTP 错误统一返回标准嵌套信封（`400 missing_required_parameter` / `invalid_parameter_value`、`401 unauthorized`、`404 not_found` / `voice_mapping_not_found`、`409 voice_mapping_already_exists`、`426 upgrade_required`、`502 inference_error`、`500 internal_error`）。

WebSocket 运行期统一发送标准**小写 `type: "error"`** 帧（**不再使用旧版大写 `Error` 或 `ConfigureFailure`**）：

```json
{
  "type": "error",
  "request_id": "req_01JFX9K2M8P4Q7R1",
  "error": {
    "code": "synthesis_failed",
    "type": "stream_error",
    "message": "语音合成或音色克隆处理失败，请稍后重试",
    "param": null,
    "retryable": true
  }
}
```

| `error.code` | `retryable` | 是否断连 / Close Code | 触发场景 |
| :--- | :---: | :--- | :--- |
| `invalid_json` | `false` | 是（`4400`） | 上行文本帧非合法 JSON 对象 |
| `unsupported_message` | `false` | 是（`4400`） | 未知消息 `type`（`param: "type"`） |
| `invalid_parameter_value` | `false` | `Configure`/`StartTurn` 参数非法断开（`4400`）；`turn_id` 不匹配不断开 | 采样率/语速/音量越界，或 `turn_id` 与当前活跃轮次不一致 |
| `invalid_state` | `false` | 否（保持连接） | 轮次进行中发 `Configure`/`StartTurn`，或 `EndTurn` 后继续 `AppendText` |
| `synthesis_failed` | `true` | 是（`1011`） | 合成过程中上游建连或流式合成异常 |

---

## 5. 多语言接入代码示例

### 5.1 HTTP 音色查询与声音克隆（cURL）

```bash
# 1. 查询当前服务已启用的音色列表（获取 voice code）
curl -sS -X GET "https://platform.zhivita.com/v1/audio/tts/voices" \
  -H "Authorization: Bearer ${ZHIVITA_API_KEY}"

# 2. 提交参考音频（5~30s 清晰单人声）创建克隆音色
AUDIO_B64=$(base64 < sample.wav | tr -d '\r\n')
curl -sS -X POST "https://platform.zhivita.com/v1/audio/tts/voices" \
  -H "Authorization: Bearer ${ZHIVITA_API_KEY}" \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"客服女声小美\",\"audio_base64\":\"${AUDIO_B64}\",\"audio_format\":\"wav\",\"sample_rate\":16000,\"language\":\"zh\",\"gender\":\"female\"}"

# 3. 按创建返回的音色/任务 ID 轮询克隆状态（status == READY 后可用于合成）
curl -sS -X GET "https://platform.zhivita.com/v1/audio/tts/voices/${VOICE_ID}" \
  -H "Authorization: Bearer ${ZHIVITA_API_KEY}"
```

### 5.2 Python（WebSocket 流式合成并封装保存为 WAV）

```python
import asyncio
import json
import os
import wave
import websockets

API_KEY = os.environ["ZHIVITA_API_KEY"]
HEADERS = {"Authorization": f"Bearer {API_KEY}"}
SAMPLE_RATE = 16000


async def main():
    uri = "wss://platform.zhivita.com/v1/audio/tts/stream"
    async with websockets.connect(uri, additional_headers=HEADERS) as ws:
        print("Connected:", json.loads(await ws.recv()))

        await ws.send(json.dumps({
            "type": "Configure",
            "sample_rate": SAMPLE_RATE,
            "voice": "zhangwei",
            "speed": 1.0,
            "volume": 1.0,
            "enable_subtitle": True,
        }))
        cfg_ack = json.loads(await ws.recv())
        if cfg_ack.get("type") == "error":
            raise RuntimeError(cfg_ack)
        print("ConfigureSuccess:", cfg_ack)

        await ws.send(json.dumps({"type": "StartTurn", "turn_id": "turn-1"}))
        await ws.send(json.dumps({
            "type": "AppendText",
            "turn_id": "turn-1",
            "text": "您好，欢迎体验知维塔实时流式语音合成服务。",
            "flush": True,
        }))
        await ws.send(json.dumps({"type": "EndTurn", "turn_id": "turn-1"}))

        pcm_chunks = bytearray()
        while True:
            frame = await ws.recv()
            if isinstance(frame, bytes):
                pcm_chunks.extend(frame)  # 裸 linear16 PCM16LE 单声道音频分片
            else:
                evt = json.loads(frame)
                if evt.get("type") in ("TurnComplete", "TurnCancelled"):
                    print("Done:", evt, "pcm_bytes=", len(pcm_chunks))
                    break
                if evt.get("type") == "error":
                    raise RuntimeError(evt)

        await ws.send(json.dumps({"type": "CloseStream"}))

    with wave.open("tts_output.wav", "wb") as wf:
        wf.setnchannels(1)
        wf.setsampwidth(2)
        wf.setframerate(SAMPLE_RATE)
        wf.writeframes(pcm_chunks)


if __name__ == "__main__":
    asyncio.run(main())
```

### 5.3 Node.js（服务端流式合成接入，`npm install ws`）

```javascript
import WebSocket from 'ws';

const ws = new WebSocket('wss://platform.zhivita.com/v1/audio/tts/stream', {
  headers: { Authorization: `Bearer ${process.env.ZHIVITA_API_KEY}` },
});

ws.on('message', (data, isBinary) => {
  if (isBinary) {
    console.log('PCM chunk bytes:', data.byteLength);
    return;
  }
  const msg = JSON.parse(data.toString('utf8'));
  if (msg.type === 'Connected') {
    // 先发送 Configure，待收到 ConfigureSuccess 后再启动轮次
    ws.send(JSON.stringify({
      type: 'Configure',
      sample_rate: 16000,
      voice: 'zhangwei',
      speed: 1.0,
      volume: 1.0,
      enable_subtitle: true,
    }));
  } else if (msg.type === 'ConfigureSuccess') {
    ws.send(JSON.stringify({ type: 'StartTurn', turn_id: 'turn-1' }));
    ws.send(JSON.stringify({
      type: 'AppendText',
      turn_id: 'turn-1',
      text: '您好，欢迎体验知维塔实时流式语音合成服务。',
      flush: true,
    }));
    ws.send(JSON.stringify({ type: 'EndTurn', turn_id: 'turn-1' }));
  } else if (msg.type === 'TurnComplete' || msg.type === 'TurnCancelled') {
    console.log('轮次结束:', msg.type, msg.duration_ms, 'ms');
    ws.send(JSON.stringify({ type: 'CloseStream' }));
  } else if (msg.type === 'error') {
    console.error('TTS error:', msg.error, 'request_id:', msg.request_id);
  }
});
```
