# 实时语音交互接口 V1 (`Taiyi Live` / `realtime-voice-v1`)

本文定义 ZhiVita 实时语音交互接口 **V1**（`protocol: "realtime-voice-v1"`）的公开协议，适用于 **Taiyi Live Flash**（`taiyi-live-flash`）与 **Taiyi Live Pro**（`taiyi-live-pro`）。

客户端通过单条全双工 WebSocket **文本帧（Text Frame）** 连接持续发送麦克风音频与设备实际播放参考音频，接收 AI 语音、字幕、状态通知及平滑播放控制命令。所有上下行消息每帧只包含一个 UTF-8 JSON 对象，音频以标准 Base64 字符串编码，**禁止发送 WebSocket 二进制帧**。

---

## 1. 接口地址、鉴权与计费

两款产品共用同一接口端点 `/v1/realtime`，按 `model` 参数路由并按各自单价独立结算：

| 模型规格 | WebSocket 地址 | 产品定位 | 计费定价 |
| :--- | :--- | :--- | :--- |
| **Taiyi Live Flash** | `wss://platform.zhivita.com/v1/realtime?model=taiyi-live-flash` | 极致低首包时延，高速实时语音对话 | `¥0.200 / 分钟`（按秒计费） |
| **Taiyi Live Pro** | `wss://platform.zhivita.com/v1/realtime?model=taiyi-live-pro` | 更强复杂意图推理、多轮深度协商与异议安抚 | `¥0.300 / 分钟`（按秒计费） |

- **服务端鉴权与追踪**：握手请求头携带 `Authorization: Bearer <api_key>`，可选传入 `X-Request-Id`；握手响应头回传 `X-Request-Id`，并在 `error` 与 `session.closed` 中以 `request_id` 字段原样回显。
- **浏览器端鉴权**：严禁在前端硬编码永久 `api_key`。请先通过业务后端换取 60s 有效短期令牌 `ek_xxx`，再连接 `wss://platform.zhivita.com/v1/realtime?model=taiyi-live-flash&token=ek_xxx`。
- **计费口径**：建联成功后按有效上行音频帧（`160ms`/帧）累计时长按秒计费，每累计 `30` 秒分片结算、断开时补齐尾差；**单次会话不足 5 秒按 5 秒计费，超过 5 秒按秒向上取整计费**（仅建联失败或服务端异常不计费）。
- **一连接一会话与职责边界**：
  - 连接成功即创建会话，断开即结束（断线重连会创建全新会话，不恢复旧会话）；主动挂断直接执行 WebSocket `Close(1000)`。
  - 客户端负责采集、重采样、播放、平滑收尾与真实播放回执上报；**切勿**根据转写自行请求回复，也**切勿**根据 `turnId` 变化或 `interaction.action` 自行取消播放，播放器操作**只以 `playback.command` 为准**。

---

## 2. 客户端上行消息（4 类 JSON 文本帧，不发二进制帧）

所有上行消息均包含本连接内唯一的非空 `eventId`（最长 128 字符）与 `type`：

### 2.1 `session.configure`（建连配置）

收到 `session.created` 后 **10 秒内**发送一次（消息体积上限 `1,411,072` B；首次合法配置生效后在本连接内锁定，重复发送返回非致命 `invalid_state`）：

```json
{
  "eventId": "c_config_001",
  "type": "session.configure",
  "protocol": "realtime-voice-v1",
  "mode": "standard",
  "sample_rate": 16000,
  "userTranscript": true,
  "userNoResponseTimeoutMs": 5000,
  "openingText": "您好，请问有什么可以帮您？",
  "openingInterruptibleRatio": 0.5,
  "enabledTools": [],
  "tts": {
    "voiceId": "zhangwei",
    "speed": 1.0,
    "volume": 1.0
  },
  "speaker": {
    "mode": "denoise"
  },
  "backchannel": {
    "mode": "low"
  }
}
```

- `protocol`（必填）：固定 `"realtime-voice-v1"`
- `mode`：`"standard"`（默认，极速对话）或 `"native_audio"`（原声深度理解）；两种模式均支持 `enabledTools`
- `sample_rate`：`8000`（默认）或 `16000` Hz（同时决定上下行音频与 `speaker.referencePcm` 采样率）
- `userTranscript`：默认 `true`，是否推送用户实时文字字幕 `transcript.updated`
- `userNoResponseTimeoutMs`：默认 `5000`（范围 `0..3600000` ms；传 `0` 关闭无应答主动追问）
- `openingText`：开场白文本（默认 `""`，trim 后最多 `1000` 字符；非空时在 `session.ready` 前合成完毕并自动下发）
- `openingInterruptibleRatio`：开场白可打断比例（范围 `[0, 1]`，默认 `0`；例如 `0.5` 表示实际播满 50% `playedSamples` 后才开放打断）
- `systemPrompt` / `toolSystemPrompt`：各自最多 `20000` 字符
- `enabledTools`：最多 `128` 项外部 MCP 工具定义对象数组，单项含 `{ name, description, inputSchema, serverUrl, title?, outputSchema? }`
- `tts`：`{ voiceId, speed: [0.5, 2.0], volume: [0.5, 2.0] }`（`voiceId` 取自 `GET /v1/audio/tts/voices` 返回的音色 `code`，如 `"zhangwei"`、`"zhoulang"`、`"zhaosusu"`、`"zhangxin"`、`"chenyuan"`、`"liuqi"`）
- `speaker`：`{"mode": "denoise"}`（默认通用人声降噪，禁止附带 `referencePcm` / `name`）或 `{"mode": "registered", "referencePcm": "<1s~10s 单声道 pcm_s16le 裸采样标准 Base64>", "name": "..."}`（8kHz 解码后 `16000~160000` 偶数字节；16kHz 解码后 `32000~320000` 偶数字节）
- `backchannel`：`{"mode": "low" | "high"}`（默认 `"low"`）

### 2.2 `audio.input`（连续双轨音频推流与 16 帧流控）

`session.ready` 后每 **`160ms`** 持续发送，静音不断帧（无声填全零字节 Base64）：

| 规格项 | `8000 Hz`（默认） | `16000 Hz` |
| :--- | :--- | :--- |
| 单轨编码 | 单声道裸 `pcm_s16le` | 单声道裸 `pcm_s16le` |
| 单帧采样数 / 字节数 | `1280` 采样 / `2560 B`（Base64 `3416` 字符） | `2560` 采样 / `5120 B`（Base64 `6828` 字符） |
| `startSample` | `frameSeq * 1280` | `frameSeq * 2560` |

```json
{
  "eventId": "c_audio_0010",
  "type": "audio.input",
  "frameSeq": 10,
  "startSample": 12800,
  "microphonePcm": "<单轨麦克风 PCM 的 Base64>",
  "playbackReferencePcm": "<单轨设备真实播出 AI 波形的 Base64>",
  "playback": {
    "state": "playing",
    "responseId": "r_001",
    "playedSamples": 2560
  }
}
```

- `playbackReferencePcm`：同一 160ms 内设备**真实播出**的 AI 波形（含淡出尾音与渐入恢复，不可用未播缓存代替；`idle` 时全零）。
- `playback`：`state` 为 `"idle"` | `"playing"` | `"backchannel"`；`idle` 时 `responseId: null` 且 `playedSamples: 0`。
- **16 帧背压流控**：未确认帧数 = `已发送帧数 - (throughFrameSeq + 1)`，上限 **`16` 帧**（结合 `audio.input.ack.throughFrameSeq` 流控；超限会触发 `4429 input_backpressure`）。

### 2.3 `playback.report`（真实播放状态与 2 秒命令回执）

上报播放设备真实状态（`state`: `"playing"` / `"paused"` / `"completed"` / `"cancelled"` / `"discarded"` / `"failed"`；`reason`: `"natural"` / `"command"`）：

```json
{
  "eventId": "c_cmd_receipt_001",
  "type": "playback.report",
  "commandId": "cmd_001",
  "responseId": "r_001",
  "state": "paused",
  "reason": "command",
  "frameSeq": 25,
  "playedSamples": 4200
}
```

- 每个 `playback.command` 必须在 **`2` 秒内**携带 `commandId` 返回匹配回执（`pause` -> `paused|completed`；`resume` -> `playing|completed`；`cancel` -> `cancelled|discarded`）；超时或违规将触发 `4400 playback_protocol_error`。
- 包含该响应最后一段实播波形的 `audio.input` 须先于终态或暂停回执发送。

### 2.4 `session.ping`（心跳保活）

`{"eventId": "c_ping_001", "type": "session.ping"}`：无其他有效上行时建议每 **`15` 秒**发送一次（连续 **`45` 秒**无有效上行服务端关闭连接；心跳不延长建连后 10 秒首次配置期限）。

---

## 3. 服务端下行消息（共 21 类）

所有下行消息包含公共字段 `eventId`、`type`、`sessionId`、`serverSeq`（从 1 连续递增，同一毫秒内按 `serverSeq` 顺序处理）、`timestamp`、`sessionOffsetMs`：

| 分类 | 消息类型 (`type`) | 说明 |
| :--- | :--- | :--- |
| 会话生命周期 | `session.created` / `session.progress` / `session.ready` / `session.pong` / `session.hangup` / `session.closed` | `session.hangup` 携带挂机原因（`algorithm_finish` / `farewell`）；`session.closed` 携带 `request_id`、`reason`（`connection_closed` / `hangup` / `max_duration` / `error`）、`lastAcceptedFrameSeq`、`durationMs` |
| 输入确认与转写 | `audio.input.ack` / `transcript.updated` | `transcript.updated` 按 `turnId` + `revision` **整句覆盖**；开场白不可打断阶段附带可选 `openingBlocked: true` 与 `hint` 提示 |
| 回复与字幕 | `response.started` / `response.text` / `response.timing` / `response.played_text` / `response.skipped` | 推荐使用 `response.played_text` 渲染与实际语音同步的 AI 字幕（整句覆盖） |
| 流式音频输出 | `audio.output.start` / `audio.output.chunk` / `audio.output.end` | 按 `server-release-plan-v1`（`releaseConfig` + `releaseCuts`）实现最长 80ms 渐弱（8k `640` / 16k `1280` 采样）+ 20ms 静音（8k `160` / 16k `320` 采样）平滑收尾与反向渐入恢复；收到 `audio.output.end` 后继续播完本地缓存再上报 `completed` |
| 播放与状态控制 | `playback.command` / `agent.state` / `interaction.action` | `agent.state` 为 `listening`/`waiting`/`speaking`；`interaction.action` 为 `STOP`/`RESUME`/`BACKCHANNEL` 状态通知；**播放器仅按 `playback.command`（`pause`/`resume`/`cancel`）执行并在 2 秒内回执** |
| 开场白保护 | **`opening.uninterruptible`** | 当开场白处于 `openingInterruptibleRatio` 保护期拦截话轮/打断事件时推送（含 `responseId`、`turnId`、`sourceEvent`、`interruptibleRatio`、`playedRatio`、`playedSamples`、`totalSamples`、`message`），**仅供 UI 提示，不触发打断或回复** |
| 错误通知 | **`error`** | 统一标准嵌套错误帧，顶层携带 `request_id`（`snake_case`） |

### `opening.uninterruptible` 示例

```json
{
  "type": "opening.uninterruptible",
  "responseId": "opening-c_001",
  "turnId": "1",
  "sourceEvent": "STOP",
  "interruptibleRatio": 0.5,
  "playedRatio": 0.25,
  "playedSamples": 4000,
  "totalSamples": 16000,
  "message": "当前开场白处于 50% 不可打断阶段（已播 25%），暂不处理打断与回复"
}
```

---

## 4. 错误帧与 WebSocket 关闭码

```json
{
  "type": "error",
  "request_id": "req_01JFX9K2M8P4Q7R1",
  "error": {
    "code": "playback_protocol_error",
    "type": "stream_error",
    "message": "播放状态上报或命令回执不符合协议要求或已超时",
    "param": null,
    "retryable": false
  }
}
```

> **致命 vs 非致命规则**：致命错误下发 `error` 后紧跟 `session.closed (reason="error")` 并按标准关闭码关闭连接；非致命错误（`invalid_state`、`response_generation_failed`、`response_audio_failed`、`tool_execution_failed`）保持连接继续后续对话。

| `error.code` | `retryable` | 致命关闭码 | 说明 |
| :--- | :---: | :---: | :--- |
| `init_timeout` / `invalid_argument` / `invalid_audio_frame` / `playback_protocol_error` | `false` | `4400` | 初始化超时（10s 未配置）、配置参数非法、音频帧非法或播放回执超时/违规 |
| `invalid_state` | `false` | 非致命 | 会话配置已锁定后重复发送 `session.configure`，原配置继续生效 |
| `input_backpressure` / `output_backpressure` / `capacity_exceeded` | `true` | `4429` | 未确认输入帧超 16 帧、客户端消费过慢或并发容量已满 |
| `speaker_registration_failed` / `upstream_unavailable` / `inference_error` / `internal_error` | `true` | `1011` | 声纹注册失败、上游不可用或服务端内部异常 |
| `response_generation_failed` / `response_audio_failed` / `tool_execution_failed` | `true` | 非致命 | 本轮回复生成、语音合成或 MCP 工具调用失败，保持连接继续下一轮 |

*(补充上限：普通上行文本帧最大 `131,072 B` [128 KiB]，`session.configure` 最大 `1,411,072 B`，单次会话默认最长 `3,600,000 ms` [60 分钟]。)*

---

## 5. 快速接入代码示例

### 5.1 cURL / `websocat`

```bash
# Taiyi Live Flash（如需高阶复杂推理将 model 改为 taiyi-live-pro）
websocat "wss://platform.zhivita.com/v1/realtime?model=taiyi-live-flash" \
  -H "Authorization: Bearer sk-zv-live-YOUR_API_KEY"
```

### 5.2 Python（服务端直连 `websockets`）

```python
import asyncio
import base64
import json
import os
import websockets

API_KEY = os.environ["ZHIVITA_API_KEY"]
HEADERS = {"Authorization": f"Bearer {API_KEY}"}


async def main():
    # model 支持 "taiyi-live-flash" 或 "taiyi-live-pro"
    uri = "wss://platform.zhivita.com/v1/realtime?model=taiyi-live-flash"
    async with websockets.connect(uri, additional_headers=HEADERS, max_size=2 * 1024 * 1024) as ws:
        created = json.loads(await ws.recv())
        print("created:", created["sessionId"])

        await ws.send(json.dumps({
            "eventId": "c_cfg_1",
            "type": "session.configure",
            "protocol": "realtime-voice-v1",
            "mode": "standard",
            "sample_rate": 16000,
            "userTranscript": True,
            "userNoResponseTimeoutMs": 5000,
            "openingText": "您好，请问有什么可以帮您？",
            "openingInterruptibleRatio": 0.5,
            "enabledTools": [],
            "tts": {"voiceId": "zhangwei", "speed": 1.0, "volume": 1.0},
            "speaker": {"mode": "denoise"},
            "backchannel": {"mode": "low"},
        }))

        silence_16k_b64 = base64.b64encode(bytes(5120)).decode("ascii")
        frame_seq = 0
        resp_samples = {}

        while True:
            evt = json.loads(await ws.recv())
            evt_type = evt.get("type")

            if evt_type == "session.ready":
                await ws.send(json.dumps({
                    "eventId": f"c_audio_{frame_seq}",
                    "type": "audio.input",
                    "frameSeq": frame_seq,
                    "startSample": frame_seq * 2560,
                    "microphonePcm": silence_16k_b64,
                    "playbackReferencePcm": silence_16k_b64,
                    "playback": {"state": "idle", "responseId": None, "playedSamples": 0},
                }))
                frame_seq += 1

            elif evt_type == "audio.output.start":
                rid = evt["responseId"]
                resp_samples[rid] = 0
                if not evt.get("paused"):
                    await ws.send(json.dumps({
                        "eventId": f"c_rep_start_{rid}",
                        "type": "playback.report",
                        "responseId": rid,
                        "state": "playing",
                        "reason": "natural",
                        "frameSeq": frame_seq - 1,
                        "playedSamples": 0,
                    }))

            elif evt_type == "audio.output.chunk":
                rid = evt["responseId"]
                pcm_bytes = base64.b64decode(evt["pcm"])
                resp_samples[rid] = resp_samples.get(rid, 0) + len(pcm_bytes) // 2

            elif evt_type == "audio.output.end":
                rid = evt["responseId"]
                if evt.get("status") == "completed":
                    await ws.send(json.dumps({
                        "eventId": f"c_rep_end_{rid}",
                        "type": "playback.report",
                        "responseId": rid,
                        "state": "completed",
                        "reason": "natural",
                        "frameSeq": frame_seq - 1,
                        "playedSamples": evt["samples"],
                    }))
                    print("opening playback completed, samples=", evt["samples"])
                    break

            elif evt_type == "playback.command":
                op = evt["operation"]
                mapped = "paused" if op == "pause" else ("playing" if op == "resume" else "cancelled")
                await ws.send(json.dumps({
                    "eventId": f"c_cmd_{evt['commandId']}",
                    "type": "playback.report",
                    "commandId": evt["commandId"],
                    "responseId": evt["responseId"],
                    "state": mapped,
                    "reason": "command",
                    "frameSeq": frame_seq - 1,
                    "playedSamples": resp_samples.get(evt["responseId"], 0),
                }))

            elif evt_type == "opening.uninterruptible":
                print("opening protected:", evt.get("playedRatio"), evt.get("interruptibleRatio"))

            elif evt_type in ("session.hangup", "error"):
                print(evt_type, evt.get("request_id"), evt)
                break


if __name__ == "__main__":
    asyncio.run(main())
```

### 5.3 JavaScript（浏览器端 60s 短期令牌接入）

```javascript
// 浏览器端请先通过业务后端换取 60s 短期令牌 ek_xxx，严禁在前端硬编码永久 API Key
const ws = new WebSocket(
  'wss://platform.zhivita.com/v1/realtime?model=taiyi-live-flash&token=ek_YOUR_EPHEMERAL_TOKEN'
);
let eventSeq = 0;
let frameSeq = 0;
const emit = (type, body = {}) =>
  ws.send(JSON.stringify({ eventId: `c_${++eventSeq}`, type, ...body }));

ws.onmessage = (event) => {
  const msg = JSON.parse(event.data);
  if (msg.type === 'session.created') {
    emit('session.configure', {
      protocol: 'realtime-voice-v1',
      mode: 'standard',
      sample_rate: 16000,
      userTranscript: true,
      userNoResponseTimeoutMs: 5000,
      openingText: '您好，请问有什么可以帮您？',
      openingInterruptibleRatio: 0.5,
      enabledTools: [],
      tts: { voiceId: 'zhangwei', speed: 1.0, volume: 1.0 },
      speaker: { mode: 'denoise' },
      backchannel: { mode: 'low' },
    });
  } else if (msg.type === 'session.ready') {
    const samplesPerFrame = msg.sample_rate === 16000 ? 2560 : 1280;
    const silenceB64 = btoa(String.fromCharCode(...new Uint8Array(samplesPerFrame * 2)));
    emit('audio.input', {
      frameSeq,
      startSample: frameSeq * samplesPerFrame,
      microphonePcm: silenceB64,
      playbackReferencePcm: silenceB64,
      playback: { state: 'idle', responseId: null, playedSamples: 0 },
    });
    frameSeq += 1;
  } else if (msg.type === 'playback.command') {
    const state =
      msg.operation === 'pause' ? 'paused' : msg.operation === 'resume' ? 'playing' : 'cancelled';
    emit('playback.report', {
      commandId: msg.commandId,
      responseId: msg.responseId,
      state,
      reason: 'command',
      frameSeq: frameSeq - 1,
      playedSamples: 0,
    });
  } else if (msg.type === 'opening.uninterruptible') {
    console.log('opening protected:', msg.playedRatio, msg.interruptibleRatio);
  } else if (msg.type === 'error') {
    console.error('realtime error:', msg.error, 'request_id:', msg.request_id);
  } else if (msg.type === 'session.hangup') {
    console.log('server hangup:', msg.reason, msg.turnId, msg.responseId);
  }
};
```
