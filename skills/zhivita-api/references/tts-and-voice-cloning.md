# 实时语音合成与声音克隆接口规范 (`taiyi-tts` / TTS v1)

自研 ZhiVita TTS 实时流式语音合成服务通过全双工 WebSocket 提供低延迟双向流式合成（单连接多轮复用、流式文本逐段推送、边收边播、`CancelTurn` 实时打断与词/字级时间戳字幕），并配套提供音色目录查询与在线声音克隆 HTTP 接口。

- **标准定价**：**¥2.00 / 万字**（按 Unicode 文本字符数计费）

---

## 1. 接口列表与鉴权护栏

| 接口类型 | 方法与完整地址 | 说明 |
| :--- | :--- | :--- |
| **WebSocket** | `wss://platform.zhivita.com/v1/audio/tts/stream` | 双向流式实时语音合成（支持单连接多轮复用与 `CancelTurn` 实时打断） |
| **HTTP** | `GET https://platform.zhivita.com/v1/audio/tts/voices` | 查询当前服务已启用的对外音色列表（含 `code`、`name`、`sample_audio`、`is_default`、`remark`） |
| **HTTP** | `POST https://platform.zhivita.com/v1/audio/tts/voices` | 提交参考音频（Base64 JSON，最大 `20MB`）创建自定义克隆音色 |
| **HTTP** | `GET https://platform.zhivita.com/v1/audio/tts/voices/{id}` | 查询声音克隆任务或音色最新状态（`PENDING` / `TRAINING` / `READY` / `FAILED`） |

### 鉴权与 URL 参数安全护栏

- **服务端直连**：HTTP 请求头或 WebSocket 握手头携带 `Authorization: Bearer <YOUR_API_KEY>`，WebSocket URL **保持零 Query 参数**。
- **浏览器端直连**：先由业务后端换取 60s 有效短期令牌 `ek_xxx`，再连接 `wss://platform.zhivita.com/v1/audio/tts/stream?model=taiyi-tts&token=ek_xxx`。
- **禁止私有路由参数**：底层合成引擎由平台统一托管，请求 URL **严禁携带 `provider` / `tts_provider` / `vendor` / `engine` / `backend` 查询参数**，否则握手直接返回 `HTTP 400 INVALID_PARAMETER`。

---

## 2. 平台内置音色目录参考

实际可用音色列表请以 `GET /v1/audio/tts/voices` 实时返回为准（`Taiyi Live` 的 `tts.voiceId` 与 `TTS` 的 `voice` 参数通用以下 `code`）：

| 音色代码 (`code`) | 音色名称 | 默认音色 | 声线风格与推荐场景 |
| :--- | :--- | :--- | :--- |
| `zhangwei` | 张伟 | 是（默认） | 沉稳磁性中年男声｜销售场景 |
| `zhoulang` | 周朗 | 否 | 北方青年男声｜销售场景语音 |
| `zhaosusu` | 赵素素 | 否 | 青年沉稳女声｜全场景 |
| `zhangxin` | 张辛 | 否 | 青年清亮女声｜全场景 |
| `chenyuan` | 陈圆 | 否 | 青年温润女声｜客服回访医疗健康场景 |
| `liuqi` | 刘琪 | 否 | 东北青年女声｜客服回访医疗健康场景 |

---

## 3. 实时流式合成 WebSocket 协议

### 3.1 上下行帧类型契约

- **上行帧（Client -> Server）**：**仅接受 UTF-8 JSON Text 帧**（客户端发送的 Binary 帧将被忽略）。
- **下行帧（Server -> Client）**：
  - **Text 帧**：控制与状态事件（`Connected`、`ConfigureSuccess`、`TurnStarted`、`Subtitle`、`TurnComplete`、`TurnCancelled`、`Pong`、`Error`）。
  - **Binary 帧**：无文件头的裸 `linear16`（16-bit signed little-endian、单声道）PCM 音频分片，支持 `8000` / `16000` / `24000` Hz。

### 3.2 核心上行控制报文

#### 1）`Configure`（连接级默认配置）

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

- `sample_rate`：仅支持 `8000` / `16000` / `24000`（Hz）。
- `voice`：传入 `GET /v1/audio/tts/voices` 返回的音色 `code`（如 `"zhangwei"`）或克隆状态为 `READY` 的 `voice_id`；传 `"default"` 或省略使用服务端默认音色。
- `speed` / `volume`：语速与音量倍率，合法范围 `[0.5, 2.0]`，默认 `1.0`。
- `enable_subtitle`：是否推送词/字级时间戳 `Subtitle` 事件（布尔值）。

#### 2）多轮流式合成与实时打断（`StartTurn` -> `AppendText` -> `EndTurn` / `CancelTurn`）

单条 WebSocket 长连接支持连续多轮合成（上一轮 `TurnComplete` 或 `TurnCancelled` 后即可发起下一轮 `StartTurn`）：

```json
{ "type": "StartTurn", "turn_id": "turn-1", "voice": "zhangwei", "sample_rate": 16000 }
```
```json
{ "type": "AppendText", "turn_id": "turn-1", "text": "您好，欢迎使用智维实时语音合成服务。", "flush": true }
```
```json
{ "type": "EndTurn", "turn_id": "turn-1" }
```

- **流式逐段喂入**：大模型流式生成文本时，可对同一 `turn_id` 连续发送多条 `AppendText`（`flush: true` 触发立即合成输出），文本生成完毕后发送 `EndTurn`。
- **实时打断（Barge-in）**：在轮次活跃期间任意时刻发送 `{"type": "CancelTurn", "turn_id": "turn-1"}`，服务端立即中止当前轮次合成并返回 `TurnCancelled`。
- **优雅关闭连接**：`{"type": "CloseStream"}`。

### 3.3 下行完成事件（`TurnComplete`）

```json
{
  "type": "TurnComplete",
  "request_id": "req_8f3c2d1e6b4a4f92",
  "turn_id": "turn-1",
  "audio_bytes": 64000,
  "duration_ms": 2000,
  "text_characters": 18
}
```

---

## 4. 音色目录查询与在线声音克隆（HTTP）

1. **参考音频要求**：`5 ~ 30 秒` 清晰无混响单人声，Base64 JSON 提交，请求最大 `20MB`。
2. **克隆状态机**：创建后返回任务/音色 ID，轮询 `GET /v1/audio/tts/voices/{id}`，状态从 `PENDING` -> `TRAINING` -> `READY`（失败为 `FAILED`）；当 `status == "READY"` 后即可将该 `voice_id` 传入 WebSocket `Configure.voice` 或 `StartTurn.voice` 进行流式合成。

```bash
# 1. 查询当前可用音色列表
curl -sS -X GET "https://platform.zhivita.com/v1/audio/tts/voices" \
  -H "Authorization: Bearer ${ZHIVITA_API_KEY}"

# 2. 提交参考音频（5~30s 清晰单人声）创建克隆音色
AUDIO_B64=$(base64 -i sample.wav | tr -d '\n')
curl -sS -X POST "https://platform.zhivita.com/v1/audio/tts/voices" \
  -H "Authorization: Bearer ${ZHIVITA_API_KEY}" \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"客服女声小美\",\"audio_base64\":\"${AUDIO_B64}\",\"audio_format\":\"wav\",\"sample_rate\":16000,\"language\":\"zh\",\"gender\":\"female\"}"

# 3. 轮询克隆状态（status == READY 后使用 voice_id 合成）
curl -sS -X GET "https://platform.zhivita.com/v1/audio/tts/voices/<task_or_voice_id>" \
  -H "Authorization: Bearer ${ZHIVITA_API_KEY}"
```

---

## 5. 计费口径与核心错误码

- **计费口径**：按轮次根据 Unicode 文本字符数（`TEXT_CHAR`，取 `TurnComplete.text_characters`）透明结算，定价 **¥2.00 / 万字**。
- **打断计费规则**：对于中途 `CancelTurn` 打断的轮次，**仅在已下发音频字节 `audio_bytes > 0` 时**按本轮已提交文本字数结算；无音频产出不计费。
- **核心错误码**：`INVALID_PARAMETER`、`INVALID_CONFIG`、`TURN_ACTIVE`、`TURN_ALREADY_ACTIVE`、`TURN_ID_MISMATCH`、`TURN_ENDING`、`NO_ACTIVE_TURN`、`SYNTHESIS_FAILED`。

---

## 6. WebSocket 流式合成代码示例

### 6.1 Python（服务端直连合成并接收裸 PCM）

```python
import asyncio
import json
import os
import websockets

API_KEY = os.environ["ZHIVITA_API_KEY"]
HEADERS = {"Authorization": f"Bearer {API_KEY}"}


async def main():
    uri = "wss://platform.zhivita.com/v1/audio/tts/stream"
    async with websockets.connect(uri, additional_headers=HEADERS) as ws:
        print("Connected:", json.loads(await ws.recv()))

        # 1. 可选：配置采样率（8000 / 16000 / 24000）、音色 code、语速与音量
        await ws.send(json.dumps({
            "type": "Configure",
            "sample_rate": 16000,
            "voice": "zhangwei",
            "speed": 1.0,
            "volume": 1.0,
            "enable_subtitle": True,
        }))
        print("ConfigureSuccess:", json.loads(await ws.recv()))

        # 2. 启动轮次并流式推送文本（支持多次 AppendText，任意时刻可发 CancelTurn 打断）
        await ws.send(json.dumps({"type": "StartTurn", "turn_id": "turn-1"}))
        await ws.send(json.dumps({
            "type": "AppendText",
            "turn_id": "turn-1",
            "text": "您好，欢迎体验智维实时流式语音合成服务。",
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
                if evt.get("type") == "TurnComplete":
                    print("Done:", evt, "pcm_bytes=", len(pcm_chunks))
                    break
                if evt.get("type") == "Error":
                    raise RuntimeError(evt)

        await ws.send(json.dumps({"type": "CloseStream"}))


if __name__ == "__main__":
    asyncio.run(main())
```

### 6.2 JavaScript（浏览器端 60s 短期令牌接入）

```javascript
// 浏览器端请先通过业务后端换取 60s 短期令牌 ek_xxx，严禁在前端硬编码永久 API Key
const ws = new WebSocket(
  'wss://platform.zhivita.com/v1/audio/tts/stream?model=taiyi-tts&token=ek_YOUR_EPHEMERAL_TOKEN'
);
ws.binaryType = 'arraybuffer';

ws.onmessage = (event) => {
  if (event.data instanceof ArrayBuffer) {
    // 收到裸 linear16 单声道 PCM16LE 音频分片，可直接送入 Web Audio API 实时播放
    console.log('PCM chunk bytes:', event.data.byteLength);
    return;
  }
  const msg = JSON.parse(event.data);
  if (msg.type === 'Connected') {
    ws.send(JSON.stringify({
      type: 'Configure',
      sample_rate: 16000,
      voice: 'zhangwei',
      speed: 1.0,
      volume: 1.0,
      enable_subtitle: true,
    }));
    ws.send(JSON.stringify({ type: 'StartTurn', turn_id: 'turn-1' }));
    ws.send(JSON.stringify({
      type: 'AppendText',
      turn_id: 'turn-1',
      text: '您好，欢迎体验智维实时流式语音合成服务。',
      flush: true,
    }));
    ws.send(JSON.stringify({ type: 'EndTurn', turn_id: 'turn-1' }));
  } else if (msg.type === 'TurnComplete') {
    console.log('合成完成:', msg.duration_ms, 'ms, chars=', msg.text_characters);
    ws.send(JSON.stringify({ type: 'CloseStream' }));
  }
};
```
