# Full-Duplex Turn Control (FDTC / TCM — `zhivita-tcm-v2`)

## 1. 概述与连接入口

**Full-Duplex Turn Control（FDTC / TCM）** 提供全双工对话话轮与交互控制服务。客户端通过单条 WebSocket 长连接持续发送双轨通话音频（用户麦克风轨 + AI 实际播放参考轨，支持 `8000 Hz` 与 `16000 Hz`），接收流式转写、话轮起止事件（`TurnInfo`）及打断、恢复续播、防抢话与 AI 附和控制指令（`InteractionAction`）。

> **职责边界**：FDTC 不内置对话回复大模型（LLM）与语音合成（TTS），由业务方自由编排回复生成与语音合成播放链路。

- **WebSocket 地址**：`wss://platform.zhivita.com/v1/tcm/listen`（支持零 Query 直连，或携带 `?model=zhivita-tcm-v2`；携带其他查询参数握手直接返回 `400 invalid_query`）
- **鉴权与追踪**：服务端握手请求头携带 `Authorization: Bearer <api_key>`，可选传入 `X-Request-Id`（握手响应头与所有下行文本帧顶层 `request_id` 原样透传）；前端网页/小程序/移动端严禁暴露 API Key，请由业务后端代理转发
- **单帧消息上限**：支持最大 **`16 MiB`**（`16,777,216` 字节），满足 `RegisterSpeaker` 上传 `1s ~ 30s` 参考音频（客户端建连请显式配置 `max_size >= 16 MiB`）
- **计费口径**：每累计 30 秒有效音频分片结算、断开时补齐尾差；**建联成功后不足 5 秒按 5 秒计费，超过 5 秒按有效音频累计向上取整至整秒计费**，仅建联失败或服务端异常不计费；`RegisterSpeaker` 参考音频不计入计费时长。
  - 开启内置 ASR（`asr_enabled = true`，默认）：**`¥0.115 / 分钟`**（含 ASR）
  - 关闭内置 ASR（`asr_enabled = false`）：**`¥0.100 / 分钟`**（不含 ASR）

---

## 2. 上行接口（Client -> Server）

控制消息使用 UTF-8 JSON **文本帧**，双轨通话音频使用固定长度 **二进制帧**：

1. **`Configure`**（可选 JSON 文本帧，须在 `RegisterSpeaker` 与首帧音频前发送，至少包含 1 个字段，不支持未知字段）：
   ```json
   {
     "type": "Configure",
     "sample_rate": 16000,
     "asr_enabled": true,
     "reply_backchannel": { "mode": "low" }
   }
   ```
   - `sample_rate`：`8000`（默认）或 `16000`
   - `asr_enabled`：`true`（默认）或 `false`（关闭后 `TurnInfo.transcript` 固定为 `""`）
   - `reply_backchannel`：`{"mode": "low" | "high"}`（默认 `"low"`）
2. **`RegisterSpeaker`**（可选 JSON 文本帧，每连接最多 1 次，须在首帧音频前；不传默认启用通用人声降噪）：
   - `sample_rate`：可选 `8000` / `16000`（省略沿用会话采样率）
   - `audio_b64`：`1s ~ 30s` 单声道裸 PCM16LE 标准 Base64（无 WAV 头、无 `data:` 前缀；8kHz `16,000 ~ 480,000` 偶数字节；16kHz `32,000 ~ 960,000` 偶数字节）
3. **`ContextUpdate`**（可选 JSON 文本帧，仅 `asr_enabled = true` 生效）：
   ```json
   {
     "type": "ContextUpdate",
     "context_revision": 1,
     "keyterms": ["顺丰速运", "运单号"],
     "context": {
       "history": [
         { "role": "user", "text": "你好，请问明天天气怎么样？" },
         { "role": "assistant", "text": "明天杭州晴转多云，气温十八到二十五度。" }
       ]
     }
   }
   ```
   - 发送时 `context_revision`（严格递增非负整数）、`keyterms`（`<= 100` 项，1~64 字，无热词传 `[]`）、`context.history[]`（`role` + `text`，无历史传 `[]`）均必填。
4. **`PlaybackUpdate`**（JSON 文本帧，本地 AI 播放器状态变化时发送）：
   ```json
   {
     "type": "PlaybackUpdate",
     "playback_revision": 1,
     "state": "SPEAKING",
     "response_id": "resp_001"
   }
   ```
   - `playback_revision`：严格递增整数；`state`：`LISTENING` / `SPEAKING` / `BACKCHANNEL`；`response_id`：播放态（`SPEAKING` / `BACKCHANNEL`）必填非空（`LISTENING` 态可省略）。
5. **二进制双轨 PCM 帧（Binary Frame，每 `160ms` 一帧，非交错前后拼接布局 `user_then_ai`）**：
   - `8000 Hz`：固定 **`5120` 字节**（前 `2560B` 用户轨 + 后 `2560B` AI 实播参考轨）
   - `16000 Hz`：固定 **`10240` 字节**（前 `5120B` 用户轨 + 后 `5120B` AI 实播参考轨）
   - **静音期请持续发送全 `0` 帧**，确保正常累计静音触发 `EndOfTurn`。
6. **`CloseStream`**：`{"type": "CloseStream"}` 优雅结束会话（服务端以 `1000` 正常关闭）。

---

## 3. 下行接口（Server -> Client）与报文结构

- **`Connected`**：返回 `request_id`、`protocol_version: 2`、`frame_ms: 160`、`sample_rate`、`channels: 2`、`layout: "user_then_ai"`、`asr_enabled`、`reply_backchannel`。
- **`ConfigureSuccess`**：配置校验通过回执（**注意**：配置非法不再返回 `ConfigureFailure`，改为直接发送标准小写 `type: "error"` 帧并以 `4400` 关连）。
- **`SpeakerRegistered`**：声纹锁定确认（`sample_rate`、`reference_bytes`、`retained_reference_bytes`、`reference_seconds`）。
- **`TurnInfo`**：用户话轮**完整覆盖快照**（按 `turn_index` + 单调递增 `revision` 整句覆盖 `transcript`，切勿增量拼接），`event` 为 `StartOfTurn` / `UpdateOfTurn` / `EagerEndOfTurn` / `TurnResumed` / `EndOfTurn`（当 `event == "EndOfTurn"` 且 `trigger == "backchannel"` 时仅作用户附和展示，不触发下游大模型回复）。
- **`InteractionAction`**：实时交互控制指令，控制明细位于嵌套对象 **`action`** 内：

```json
{
  "type": "InteractionAction",
  "request_id": "req_01JFX9K2M8P4Q7R1",
  "audio_position_ms": 3520,
  "action": {
    "type": "STOP",
    "action_id": "act_01JFX...",
    "target_response_id": "resp_001",
    "target_turn_index": 1,
    "suggested_text": null
  }
}
```

| `action.type` | 分支条件 | 业务动作建议 |
| :--- | :--- | :--- |
| `STOP` | `action.target_response_id` 非空 | **打断暂停当前播报**：立即暂停/打断正在播报的 `target_response_id`（如向流式 TTS 发 `CancelTurn` 或暂停本地缓冲），并上报 `PlaybackUpdate(LISTENING)` |
| `STOP` | `action.target_response_id` 为空且 `target_turn_index` 非空 | **防抢话暂挂回复**：用户尚未真正说完，暂缓播报针对用户话轮 `target_turn_index` 预生成的回复 |
| `RESUME` | `action.target_response_id` 非空 | **恢复续播**：用户插话被判定为非打断，恢复继续播报刚才被暂停的 `target_response_id` |
| `RESUME` | `action.target_response_id` 为空且 `target_turn_index` 非空 | **解除暂挂**：开始播报此前针对 `target_turn_index` 暂挂的回复 |
| `BACKCHANNEL` | `action.suggested_text` 为 `continuer` / `encourage` / `info_ack` / `empathy` | **AI 智能附和**：可按建议类别播放简短附和音（如“嗯嗯”“明白”），期间上报 `PlaybackUpdate(BACKCHANNEL)`，并用 `action.action_id` 去重 |

---

## 4. 运行期标准 `error` 帧与关闭码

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

| `error.code` | `retryable` | WS Close Code | 常见原因 |
| :--- | :---: | :---: | :--- |
| `invalid_message` | `false` | `4400` | 非法 JSON、缺少或不支持的消息 `type` |
| `invalid_parameter_value` | `false` | `4400` | `Configure` / `RegisterSpeaker` / `ContextUpdate` / `PlaybackUpdate` 校验失败、含未知字段或发送时机非法 |
| `invalid_audio_frame` | `false` | `4400` | 二进制帧字节数与当前采样率不匹配（8k 需 `5120B`，16k 需 `10240B`） |
| `vad_backlog_exceeded` | `true` | `4429` | 单连接待处理音频积压 `>= 100` 帧（16 秒） |
| `target_speaker_unavailable` | `true` | `1011` | 目标说话人/语音处理流异常中断，请重建连接 |
| `inference_error` | `true` | `1011` | 服务端内部推理或消息处理异常 |

---

## 5. 生产级接入代码示例

### 5.1 cURL / `websocat`

```bash
websocat "wss://platform.zhivita.com/v1/tcm/listen" \
  -H "Authorization: Bearer ${ZHIVITA_API_KEY}"
```

### 5.2 Python（`websockets` 双协程：160ms 双轨节拍推流 + 话轮/打断消费）

```python
import asyncio
import json
import os
import websockets

API_KEY = os.environ["ZHIVITA_API_KEY"]
HEADERS = {"Authorization": f"Bearer {API_KEY}"}
SAMPLE_RATE = 16000
TRACK_BYTES = 5120 if SAMPLE_RATE == 16000 else 2560  # 单轨 160ms 字节数（双轨拼接后为 10240B / 5120B）


async def pacer_loop(ws, audio_queue: asyncio.Queue[tuple[bytes, bytes]], stop_evt: asyncio.Event):
    silence = bytes(TRACK_BYTES)
    loop = asyncio.get_running_loop()
    next_tick = loop.time()

    while not stop_evt.is_set():
        try:
            user_pcm, ai_pcm = audio_queue.get_nowait()
        except asyncio.QueueEmpty:
            user_pcm, ai_pcm = silence, silence

        # user_then_ai 非交错前后拼接布局（静音期持续发全 0 帧）
        try:
            await ws.send(user_pcm[:TRACK_BYTES].ljust(TRACK_BYTES, b"\x00") + ai_pcm[:TRACK_BYTES].ljust(TRACK_BYTES, b"\x00"))
        except websockets.ConnectionClosed:
            stop_evt.set()
            break
        next_tick += 0.160
        delay = next_tick - loop.time()
        if delay > 0:
            await asyncio.sleep(delay)
        else:
            next_tick = loop.time()


async def recv_loop(ws, stop_evt: asyncio.Event):
    turns: dict[int, tuple[int, str]] = {}
    seen_actions: set[str] = set()

    try:
        async for raw in ws:
            msg = json.loads(raw)
            mtype = msg.get("type")

            if mtype == "TurnInfo":
                # 严格按 turn_index + revision 整句覆盖快照，禁止增量拼接
                t_idx, rev = int(msg["turn_index"]), int(msg["revision"])
                if rev >= turns.get(t_idx, (-1, ""))[0]:
                    turns[t_idx] = (rev, msg.get("transcript", ""))
                if msg.get("event") == "EndOfTurn" and msg.get("trigger") == "backchannel":
                    print(f"[用户附和 turn={t_idx}，仅展示不触发回复] {turns[t_idx][1]}")
                else:
                    print(f"[{msg.get('event')} turn={t_idx} rev={rev}] {turns[t_idx][1]}")

            elif mtype == "InteractionAction":
                action = msg.get("action") or {}
                act_id = action.get("action_id")
                if act_id and act_id in seen_actions:
                    continue
                if act_id:
                    seen_actions.add(act_id)
                print("InteractionAction:", action)

            elif mtype == "error":
                print("FDTC error:", msg.get("request_id"), msg.get("error"))
                break
    finally:
        stop_evt.set()


async def main():
    uri = "wss://platform.zhivita.com/v1/tcm/listen"
    async with websockets.connect(uri, additional_headers=HEADERS, max_size=16 * 1024 * 1024) as ws:
        print("Connected:", json.loads(await ws.recv()))

        # 1. 首帧音频前配置并等待 ConfigureSuccess
        await ws.send(json.dumps({
            "type": "Configure",
            "sample_rate": SAMPLE_RATE,
            "asr_enabled": True,
            "reply_backchannel": {"mode": "low"},
        }))
        cfg_ack = json.loads(await ws.recv())
        if cfg_ack.get("type") == "error":
            raise RuntimeError(cfg_ack)
        print("ConfigureSuccess:", cfg_ack)

        # 2. 可选：同步热词与对话历史（context_revision、keyterms、context.history 均必填）
        await ws.send(json.dumps({
            "type": "ContextUpdate",
            "context_revision": 1,
            "keyterms": ["顺丰速运", "运单号"],
            "context": {"history": []},
        }))

        # 3. 上报初始 AI 播放状态
        await ws.send(json.dumps({
            "type": "PlaybackUpdate",
            "playback_revision": 1,
            "state": "LISTENING",
        }))

        stop_evt = asyncio.Event()
        audio_queue: asyncio.Queue[tuple[bytes, bytes]] = asyncio.Queue()
        await asyncio.gather(recv_loop(ws, stop_evt), pacer_loop(ws, audio_queue, stop_evt))


if __name__ == "__main__":
    asyncio.run(main())
```

### 5.3 Node.js（服务端接入，`npm install ws`）

```javascript
import WebSocket from 'ws';

const ws = new WebSocket('wss://platform.zhivita.com/v1/tcm/listen', {
  headers: { Authorization: `Bearer ${process.env.ZHIVITA_API_KEY}` },
  maxPayload: 16 * 1024 * 1024,
});

const turns = new Map();
let pacerTimer = null;

ws.on('message', (data) => {
  const msg = JSON.parse(data.toString('utf8'));
  if (msg.type === 'Connected') {
    ws.send(JSON.stringify({
      type: 'Configure',
      sample_rate: 16000,
      asr_enabled: true,
      reply_backchannel: { mode: 'low' },
    }));
  } else if (msg.type === 'ConfigureSuccess') {
    ws.send(JSON.stringify({ type: 'PlaybackUpdate', playback_revision: 1, state: 'LISTENING' }));
    const frameBytes = msg.sample_rate === 16000 ? 10240 : 5120;
    const silenceDualFrame = Buffer.alloc(frameBytes);
    pacerTimer = setInterval(() => {
      if (ws.readyState === WebSocket.OPEN) ws.send(silenceDualFrame);
    }, 160);
  } else if (msg.type === 'TurnInfo') {
    const prev = turns.get(msg.turn_index);
    if (!prev || msg.revision >= prev.revision) {
      turns.set(msg.turn_index, msg);
      if (msg.event === 'EndOfTurn' && msg.trigger === 'backchannel') {
        console.log('用户附和转写（仅展示，不触发回复）:', msg.transcript);
      } else {
        console.log('话轮快照:', msg.event, msg.turn_index, msg.transcript);
      }
    }
  } else if (msg.type === 'InteractionAction') {
    console.log('交互控制指令:', msg.action);
  } else if (msg.type === 'error') {
    console.error('FDTC error:', msg.error, 'request_id:', msg.request_id);
  }
});

ws.on('close', () => {
  if (pacerTimer) clearInterval(pacerTimer);
});
```
