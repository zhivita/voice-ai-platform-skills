# 实时语音交互接口 V1 (`Taiyi Live` / `realtime-voice-v1`)

本文定义 ZhiVita 实时语音交互接口 **V1**（`protocol: "realtime-voice-v1"`）的公开协议，适用于 **Taiyi Live Flash**（`taiyi-live-flash`）与 **Taiyi Live Pro**（`taiyi-live-pro`）。

客户端通过单条全双工 WebSocket **文本帧（Text Frame）** 连接持续发送麦克风音频与设备实际播放参考音频，接收 AI 语音、字幕、状态通知及平滑播放控制命令。所有上下行消息每帧只包含一个 UTF-8 JSON 对象，音频以标准 Base64 字符串编码，**禁止发送 WebSocket 二进制帧**。

> [!CAUTION]
> **字段命名特例提醒**：与平台其他纯 `snake_case` 接口不同，`Taiyi Live`（`realtime-voice-v1`）业务字段以 **`camelCase`** 为主（如 `eventId`、`voiceId`、`openingText`、`microphonePcm`、`playedSamples`、`session.created.audio.sampleRate`、`audio.output.start.sampleRate`），**仅 `session.configure` 与 `session.ready` 中的 `sample_rate` 以及 `error` 与 `session.closed` 顶层的 `request_id` 为 `snake_case`**，请严格区分！

---

## 1. 接口地址、鉴权与计费

两款产品共用同一接口端点 `/v1/realtime`，按必传查询参数 `model` 路由并按各自单价独立结算：

| 模型规格 | WebSocket 地址 | 产品定位 | 计费定价 |
| :--- | :--- | :--- | :--- |
| **Taiyi Live Flash** | `wss://platform.zhivita.com/v1/realtime?model=taiyi-live-flash` | 极致低首包时延，高速实时语音对话 | `¥0.200 / 分钟`（按秒计费） |
| **Taiyi Live Pro** | `wss://platform.zhivita.com/v1/realtime?model=taiyi-live-pro` | 更强复杂意图推理、多轮深度协商与异议安抚 | `¥0.300 / 分钟`（按秒计费） |

- **服务端鉴权与追踪**：WebSocket 握手请求头携带 `Authorization: Bearer <api_key>`，可选传入 `X-Request-Id`（1–64 位字母、数字及 `.`、`_`、`-`）；握手响应头回传 `X-Request-Id`，并在 `error` 与 `session.closed` 中以 `request_id` 字段原样回显。
- **前端 / 移动端安全规范**：严禁在浏览器前端、小程序或移动端暴露 API Key；开放平台未对外提供前端直连短期令牌，客户端实时通话请由您的**业务后端建立并代理 WebSocket 会话**。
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
  "systemPrompt": "你是一名专业、耐心的智能语音客服。",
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
- `systemPrompt` / `toolSystemPrompt`：服务端协议上限 `20,000` 字符（推荐 `systemPrompt` 控制在 `12,000` 字符以内以对齐控制台规范并保持低首包延迟）
- `enabledTools`：最多 `128` 项外部 MCP 工具定义对象数组，单项含 `{ name, description, inputSchema, serverUrl, title?, outputSchema? }`（`serverUrl` 须为完整 `http://` 或 `https://` URL，不含用户名密码与 `#fragment`）
- `tts`：`{ voiceId, speed: [0.5, 2.0], volume: [0.5, 2.0] }`（`voiceId` 取自 `GET /v1/audio/tts/voices` 返回的音色 `code`，如 `"zhangwei"`、`"zhoulang"`、`"zhaosusu"`、`"zhangxin"`、`"chenyuan"`、`"liuqi"`）
- `speaker`：`{"mode": "denoise"}`（默认通用人声降噪，禁止附带 `referencePcm` / `name`）或 `{"mode": "registered", "referencePcm": "<1s~10s 单声道 pcm_s16le 裸采样标准 Base64>", "name": "..."}`（8kHz 解码后 `16,000 ~ 160,000` 偶数字节；16kHz 解码后 `32,000 ~ 320,000` 偶数字节）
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
  "startSample": 25600,
  "microphonePcm": "<单轨麦克风 PCM 的 Base64>",
  "playbackReferencePcm": "<单轨设备真实播出 AI 波形的 Base64>",
  "playback": {
    "state": "playing",
    "responseId": "r_001",
    "playedSamples": 2560
  }
}
```

- `playbackReferencePcm`：同一 `160ms` 内设备**真实播出**的 AI 波形（含淡出尾音与渐入恢复，不可用未播缓存代替；`idle` 时全零；若混入了背景音，可选额外附带混音后的 `renderedPlaybackPcm`）。
- `playback`：`state` 为 `"idle"` | `"playing"` | `"backchannel"`；`idle` 时 `responseId: null` 且 `playedSamples: 0`。
- **16 帧背压流控**：未确认帧数 = `frameSeq - (throughFrameSeq + 1)`，上限取 `session.ready.limits.maxPendingInputFrames`（默认 **`16` 帧**；结合 `audio.input.ack.throughFrameSeq` 流控，超限触发 `4429 input_backpressure`）。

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

- 每个 `playback.command` 必须在 **`2` 秒内**携带 `commandId` 返回匹配回执：
  - `operation: "pause"` -> `state: "paused"`（若收到命令时已自然播完则回 `"completed"`）
  - `operation: "resume"` -> `state: "playing"`（若已自然播完则回 `"completed"`）
  - `operation: "cancel"` -> `state: "cancelled"`（若尚未开始出声 `audioStarted == false` 或已终态则回 `"discarded"`）
- 超时或状态违规将触发 `4400 playback_protocol_error`。
- **严格时序要求**：包含该响应最后一段实播波形的 `audio.input` 须**先于**终态（`completed` / `cancelled`）或暂停（`paused`）回执发送。

### 2.4 `session.ping`（心跳保活）

`{"eventId": "c_ping_001", "type": "session.ping"}`：无其他有效上行时建议每 **`15` 秒**发送一次（连续 **`45` 秒**无有效上行服务端关闭连接；心跳不延长建连后 10 秒首次配置期限）。

---

## 3. 服务端下行消息（21 类核心消息与关键 JSON 结构）

所有标准下行事件包含公共字段 `eventId`、`type`、`sessionId`、`serverSeq`（从 `1` 连续递增，按 `serverSeq` 顺序处理）、`timestamp`、`sessionOffsetMs`：

| 分类 | 消息类型 (`type`) | 说明 |
| :--- | :--- | :--- |
| 会话生命周期 | `session.created` / `session.progress` / `session.ready` / `session.pong` / `session.hangup` / `session.closed` | `session.progress` 推送初始化阶段（`connecting`/`configuring`/`registering_speaker`/`synthesizing_opening`）；`session.hangup` 携带挂机 `reason`（`algorithm_finish`/`farewell`）；`session.closed` 携带 `request_id`、`reason`（`connection_closed`/`hangup`/`max_duration`/`error`）、`lastAcceptedFrameSeq`、`durationMs` |
| 输入确认与转写 | `audio.input.ack` / `transcript.updated` | `audio.input.ack` 含 `throughFrameSeq`；`transcript.updated` 按 `turnId` + `revision` **整句覆盖**（开场白保护期附带 `openingBlocked: true` 与 `hint`；用户附和时 `disposition: "backchannel"`） |
| 回复与字幕 | `response.started` / `response.text` / `response.timing` / `response.played_text` / `response.skipped` | `response.started` 含 `responseId` 与 `kind`（`"reply"` \| `"backchannel"`）；推荐使用 `response.played_text` 渲染与语音同步的 AI 字幕（整句覆盖） |
| 流式音频输出 | `audio.output.start` / `audio.output.chunk` / `audio.output.end` | 按 `server-release-plan-v1`（`releaseConfig` + `releaseCuts`）实现最长 80ms 渐弱 + 20ms 静音平滑收尾与反向渐入恢复；收到 `audio.output.end` 后继续播完本地缓冲再上报 `completed` |
| 播放与状态控制 | `playback.command` / `agent.state` / `interaction.action` | `agent.state` 通知 `listening`/`waiting`/`speaking`；`interaction.action` 通知 `STOP`/`RESUME`/`BACKCHANNEL`；**播放器仅按 `playback.command`（`pause`/`resume`/`cancel`）执行并在 2 秒内回执** |
| 开场白保护 | **`opening.uninterruptible`** | 当开场白处于 `openingInterruptibleRatio` 保护期拦截打断时推送，**仅供 UI 提示，不触发打断或回复** |
| 错误通知 | **`error`** | 统一标准嵌套错误帧，顶层携带 `request_id` |

*(注：在特殊服务端步进/背景音场景下，还可能出现 `speaker.updated`、`audio.output.pacer`、`audio.background.chunk` 等扩展事件，客户端对未识别的 `type` 应做兼容忽略而非抛错崩溃。)*

### 3.1 关键下行消息 JSON 字段示例

```jsonc
// 1) session.created (注意 audio.sampleRate 为 camelCase)
{
  "eventId": "s_001",
  "type": "session.created",
  "protocol": "realtime-voice-v1",
  "sessionId": "sess_01JFX...",
  "serverSeq": 1,
  "audio": {
    "sampleRate": 8000,
    "encoding": "pcm_s16le",
    "samplesPerTrack": 1280,
    "bytesPerTrack": 2560,
    "frameDurationMs": 160,
    "channelsPerTrack": 1
  }
}

// 2) session.ready (注意 sample_rate 为 snake_case)
{
  "eventId": "s_003",
  "type": "session.ready",
  "sessionId": "sess_01JFX...",
  "serverSeq": 3,
  "sample_rate": 16000,
  "limits": {
    "maxPendingInputFrames": 16,
    "maxPlaybackBufferSamples": 960000
  }
}

// 3) audio.input.ack & transcript.updated
{ "eventId": "s_010", "type": "audio.input.ack", "sessionId": "sess_01JFX...", "serverSeq": 10, "throughFrameSeq": 3 }
{
  "eventId": "s_011",
  "type": "transcript.updated",
  "sessionId": "sess_01JFX...",
  "serverSeq": 11,
  "turnId": "1",
  "revision": 4,
  "text": "我想问一下上门安装怎么收费？",
  "final": true,
  "audioStartMs": 1920,
  "audioEndMs": 4160
}

// 4) response.started -> audio.output.start -> audio.output.chunk -> audio.output.end
{ "eventId": "s_012", "type": "response.started", "sessionId": "sess_01JFX...", "serverSeq": 12, "responseId": "r_001", "kind": "reply" }
{
  "eventId": "s_013",
  "type": "audio.output.start",
  "sessionId": "sess_01JFX...",
  "serverSeq": 13,
  "responseId": "r_001",
  "sampleRate": 16000,
  "encoding": "pcm_s16le",
  "channels": 1,
  "paused": false,
  "elapsedMs": 185,
  "releaseConfig": {
    "protocol": "server-release-plan-v1",
    "sampleRate": 16000,
    "maxReleaseSamples": 1280,
    "silenceSamples": 320,
    "fadeGains": [1.0, 0.999, "... 共 1280 项(8k 为 640 项)，末项为 0 ..."]
  }
}
{
  "eventId": "s_014",
  "type": "audio.output.chunk",
  "sessionId": "sess_01JFX...",
  "serverSeq": 14,
  "responseId": "r_001",
  "sequence": 0,
  "startSample": 0,
  "pcm": "<单声道 pcm_s16le 音频分片的 Base64>",
  "planStartSample": 0,
  "releaseCuts": "<Uint16LE 平滑切点数组的 Base64>"
}
{
  "eventId": "s_020",
  "type": "audio.output.end",
  "sessionId": "sess_01JFX...",
  "serverSeq": 20,
  "responseId": "r_001",
  "status": "completed",
  "chunks": 6,
  "samples": 38400
}

// 5) playback.command & opening.uninterruptible
{
  "eventId": "s_025",
  "type": "playback.command",
  "sessionId": "sess_01JFX...",
  "serverSeq": 25,
  "commandId": "cmd_001",
  "responseId": "r_001",
  "operation": "pause"
}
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

## 5. 生产级接入代码示例

### 5.1 cURL / `websocat`

```bash
# Taiyi Live Flash（如需高阶复杂推理将 model 改为 taiyi-live-pro）
websocat "wss://platform.zhivita.com/v1/realtime?model=taiyi-live-flash" \
  -H "Authorization: Bearer ${ZHIVITA_API_KEY}"
```

### 5.2 Python（`websockets` 双协程：160ms 节拍器 + 16 帧背压 + 真实播放回执）

```python
from __future__ import annotations

import asyncio
import base64
import json
import os
import uuid
from collections import deque
import websockets

API_KEY = os.environ["ZHIVITA_API_KEY"]
MODEL = os.environ.get("ZHIVITA_LIVE_MODEL", "taiyi-live-flash")  # 或 "taiyi-live-pro"
SAMPLE_RATE = 16000
SAMPLES_PER_FRAME = 2560 if SAMPLE_RATE == 16000 else 1280
BYTES_PER_FRAME = SAMPLES_PER_FRAME * 2
SILENCE_PCM = bytes(BYTES_PER_FRAME)


class TaiyiLiveClient:
    def __init__(self, ws):
        self.ws = ws
        self.ready = asyncio.Event()
        self.closed = False

        # 16 帧背压窗口：frame_seq - (acked_seq + 1) < max_pending
        self.frame_seq = 0
        self.acked_seq = -1
        self.max_pending = 16
        self.ack_cond = asyncio.Condition()

        # 播放队列与进度跟踪（按 responseId 拼接分片残余字节，避免句中不足一帧被提前补零断续）
        self.playback_state = "idle"  # "idle" | "playing" | "backchannel"
        self.active_response_id: str | None = None
        self.response_kind: dict[str, str] = {}
        self.response_paused: set[str] = set()
        self.started_reported: set[str] = set()
        self.completed_reported: set[str] = set()
        self.audio_ended: set[str] = set()
        self.pcm_remainder: dict[str, bytearray] = {}
        self.played_samples: dict[str, int] = {}
        # 队列项: (response_id, raw_pcm_bytes<=BYTES_PER_FRAME, real_original_samples)
        self.playout_queue: deque[tuple[str, bytes, int]] = deque()
        self.user_turns: dict[str, tuple[int, str]] = {}

    async def emit(self, event_type: str, **body):
        payload = {"eventId": f"c_{uuid.uuid4().hex[:12]}", "type": event_type, **body}
        await self.ws.send(json.dumps(payload, ensure_ascii=False))

    async def send_report(self, response_id: str, state: str, reason: str, command_id: str | None = None):
        report = {
            "responseId": response_id,
            "state": state,
            "reason": reason,
            "frameSeq": max(0, self.frame_seq - 1),
            "playedSamples": self.played_samples.get(response_id, 0),
        }
        if command_id:
            report["commandId"] = command_id
        await self.emit("playback.report", **report)

    def _has_queued_frames(self, rid: str) -> bool:
        return any(q_rid == rid for q_rid, _, _ in self.playout_queue)

    def _pop_playback_frame(self) -> tuple[bytes, dict, str | None, str | None]:
        # 检查是否有在上一拍刚好排空、且本拍前才收到 audio.output.end 的响应需补发 completed
        for rid in list(self.audio_ended):
            if (
                rid not in self.completed_reported
                and not self.pcm_remainder.get(rid)
                and not self._has_queued_frames(rid)
            ):
                if self.active_response_id == rid:
                    self.active_response_id = None
                    self.playback_state = "idle"
                return SILENCE_PCM, {"state": "idle", "responseId": None, "playedSamples": 0}, None, rid

        if not self.playout_queue:
            return SILENCE_PCM, {"state": "idle", "responseId": None, "playedSamples": 0}, None, None

        head_rid = self.playout_queue[0][0]
        if head_rid in self.response_paused:
            return SILENCE_PCM, {"state": "idle", "responseId": None, "playedSamples": 0}, None, None

        rid, raw_chunk, real_samples = self.playout_queue.popleft()
        self.active_response_id = rid
        kind = self.response_kind.get(rid, "reply")
        self.playback_state = "backchannel" if kind == "backchannel" else "playing"

        started_rid = None
        if rid not in self.started_reported:
            self.started_reported.add(rid)
            started_rid = rid

        padded_chunk = raw_chunk if len(raw_chunk) == BYTES_PER_FRAME else raw_chunk + bytes(BYTES_PER_FRAME - len(raw_chunk))
        # 注意：playedSamples 只累计消耗的真实原始语音采样 real_samples，绝不计入客户端尾部补零静音采样！
        self.played_samples[rid] = self.played_samples.get(rid, 0) + real_samples
        meta = {"state": self.playback_state, "responseId": rid, "playedSamples": self.played_samples[rid]}

        finished_rid = None
        if rid in self.audio_ended and not self._has_queued_frames(rid):
            finished_rid = rid
            self.active_response_id = None
            self.playback_state = "idle"
        return padded_chunk, meta, started_rid, finished_rid

    async def pacer_loop(self, mic_queue: asyncio.Queue[bytes]):
        await self.ready.wait()
        if self.closed:
            return
        loop = asyncio.get_running_loop()
        next_tick = loop.time()

        while not self.closed:
            async with self.ack_cond:
                while not self.closed and (self.frame_seq - (self.acked_seq + 1)) >= self.max_pending:
                    await self.ack_cond.wait()
            if self.closed:
                break

            try:
                mic_pcm = mic_queue.get_nowait()
            except asyncio.QueueEmpty:
                mic_pcm = SILENCE_PCM
            mic_pcm = (mic_pcm + SILENCE_PCM)[:BYTES_PER_FRAME]
            ref_pcm, playback_meta, started_rid, finished_rid = self._pop_playback_frame()

            try:
                if started_rid:
                    await self.send_report(started_rid, state="playing", reason="natural")

                # 严格时序：先发包含最后一段实播波形的 audio.input，再上报 completed 回执
                await self.emit(
                    "audio.input",
                    frameSeq=self.frame_seq,
                    startSample=self.frame_seq * SAMPLES_PER_FRAME,
                    microphonePcm=base64.b64encode(mic_pcm).decode("ascii"),
                    playbackReferencePcm=base64.b64encode(ref_pcm).decode("ascii"),
                    playback=playback_meta,
                )
                self.frame_seq += 1

                if finished_rid and finished_rid not in self.completed_reported:
                    self.completed_reported.add(finished_rid)
                    await self.send_report(finished_rid, state="completed", reason="natural")
            except websockets.ConnectionClosed:
                self.closed = True
                break

            next_tick += 0.160
            delay = next_tick - loop.time()
            if delay > 0:
                await asyncio.sleep(delay)
            else:
                next_tick = loop.time()

    async def recv_loop(self):
        try:
            async for raw in self.ws:
                evt = json.loads(raw)
                etype = evt.get("type")

                if etype == "session.created":
                    await self.emit(
                        "session.configure",
                        protocol="realtime-voice-v1",
                        mode="standard",
                        sample_rate=SAMPLE_RATE,
                        userTranscript=True,
                        userNoResponseTimeoutMs=5000,
                        openingText="您好，请问有什么可以帮您？",
                        openingInterruptibleRatio=0.5,
                        enabledTools=[],
                        tts={"voiceId": "zhangwei", "speed": 1.0, "volume": 1.0},
                        speaker={"mode": "denoise"},
                        backchannel={"mode": "low"},
                    )
                elif etype == "session.ready":
                    limits = evt.get("limits") or {}
                    self.max_pending = int(limits.get("maxPendingInputFrames", 16))
                    self.ready.set()
                elif etype == "audio.input.ack":
                    async with self.ack_cond:
                        self.acked_seq = max(self.acked_seq, int(evt["throughFrameSeq"]))
                        self.ack_cond.notify_all()
                elif etype == "transcript.updated":
                    tid, rev = str(evt.get("turnId", "")), int(evt.get("revision", 0))
                    if rev >= self.user_turns.get(tid, (-1, ""))[0]:
                        self.user_turns[tid] = (rev, evt.get("text", ""))
                        print(f"[用户 turn={tid} rev={rev}] {evt.get('text', '')}")
                elif etype == "response.started":
                    rid = evt["responseId"]
                    self.response_kind[rid] = evt.get("kind", "reply")
                    self.played_samples[rid] = 0
                    self.pcm_remainder[rid] = bytearray()
                elif etype == "audio.output.start":
                    rid = evt["responseId"]
                    self.pcm_remainder.setdefault(rid, bytearray())
                    if evt.get("paused", False):
                        self.response_paused.add(rid)
                elif etype == "audio.output.chunk":
                    rid = evt["responseId"]
                    buf = self.pcm_remainder.setdefault(rid, bytearray())
                    buf.extend(base64.b64decode(evt["pcm"]))
                    while len(buf) >= BYTES_PER_FRAME:
                        frame = bytes(buf[:BYTES_PER_FRAME])
                        del buf[:BYTES_PER_FRAME]
                        self.playout_queue.append((rid, frame, SAMPLES_PER_FRAME))
                elif etype == "audio.output.end":
                    rid = evt["responseId"]
                    buf = self.pcm_remainder.pop(rid, None)
                    if buf:
                        tail_bytes = bytes(buf)
                        self.playout_queue.append((rid, tail_bytes, len(tail_bytes) // 2))
                    self.audio_ended.add(rid)
                elif etype == "playback.command":
                    rid, op, cid = evt["responseId"], evt["operation"], evt["commandId"]
                    if rid in self.completed_reported:
                        if op in ("pause", "resume"):
                            await self.send_report(rid, "completed", "command", cid)
                        else:
                            await self.send_report(rid, "discarded", "command", cid)
                    elif op == "pause":
                        self.response_paused.add(rid)
                        if self.active_response_id == rid:
                            self.playback_state = "idle"
                        await self.send_report(rid, "paused", "command", cid)
                    elif op == "resume":
                        self.response_paused.discard(rid)
                        self.started_reported.add(rid)
                        kind = self.response_kind.get(rid, "reply")
                        self.playback_state = "backchannel" if kind == "backchannel" else "playing"
                        await self.send_report(rid, "playing", "command", cid)
                    elif op == "cancel":
                        started = self.played_samples.get(rid, 0) > 0
                        self.response_paused.discard(rid)
                        self.pcm_remainder.pop(rid, None)
                        self.completed_reported.add(rid)
                        self.playout_queue = deque((r, c, s) for r, c, s in self.playout_queue if r != rid)
                        if self.active_response_id == rid:
                            self.active_response_id = None
                            self.playback_state = "idle"
                        await self.send_report(rid, "cancelled" if started else "discarded", "command", cid)
                elif etype == "opening.uninterruptible":
                    print("开场白保护期提示:", evt.get("message"))
                elif etype == "error":
                    err = evt.get("error") or {}
                    print("error:", evt.get("request_id"), err)
                    if err.get("code") not in {
                        "invalid_state",
                        "response_generation_failed",
                        "response_audio_failed",
                        "tool_execution_failed",
                    }:
                        break
                elif etype in ("session.hangup", "session.closed"):
                    print(etype, evt)
                    break
        finally:
            self.closed = True
            self.ready.set()
            async with self.ack_cond:
                self.ack_cond.notify_all()


async def main():
    uri = f"wss://platform.zhivita.com/v1/realtime?model={MODEL}"
    headers = {"Authorization": f"Bearer {API_KEY}"}
    mic_queue: asyncio.Queue[bytes] = asyncio.Queue()
    async with websockets.connect(uri, additional_headers=headers, max_size=2 * 1024 * 1024) as ws:
        client = TaiyiLiveClient(ws)
        await asyncio.gather(client.recv_loop(), client.pacer_loop(mic_queue))


if __name__ == "__main__":
    asyncio.run(main())
```

### 5.3 Node.js（服务端 / 业务网关接入，`npm install ws`）

```javascript
import WebSocket from 'ws';

const API_KEY = process.env.ZHIVITA_API_KEY;
const SAMPLE_RATE = 16000;
const SAMPLES_PER_FRAME = SAMPLE_RATE === 16000 ? 2560 : 1280;
const BYTES_PER_FRAME = SAMPLES_PER_FRAME * 2;
const SILENCE_B64 = Buffer.alloc(BYTES_PER_FRAME).toString('base64');

const ws = new WebSocket('wss://platform.zhivita.com/v1/realtime?model=taiyi-live-flash', {
  headers: { Authorization: `Bearer ${API_KEY}` },
  maxPayload: 2 * 1024 * 1024,
});

let eventSeq = 0;
let frameSeq = 0;
let ackedSeq = -1;
let maxPending = 16;
let pacerTimer = null;

const responseKind = new Map();
const pausedSet = new Set();
const startedReported = new Set();
const completedReported = new Set();
const audioEnded = new Set();
const pcmRemainder = new Map();
const playedSamples = new Map();
const playoutQueue = []; // [{ rid, pcmBuf, realSamples }]

const emit = (type, body = {}) =>
  ws.send(JSON.stringify({ eventId: `c_${++eventSeq}`, type, ...body }));

const sendReport = (responseId, state, reason, commandId = undefined) => {
  const body = {
    responseId,
    state,
    reason,
    frameSeq: Math.max(0, frameSeq - 1),
    playedSamples: playedSamples.get(responseId) ?? 0,
  };
  if (commandId) body.commandId = commandId;
  emit('playback.report', body);
};

ws.on('message', (data) => {
  const msg = JSON.parse(data.toString('utf8'));
  if (msg.type === 'session.created') {
    emit('session.configure', {
      protocol: 'realtime-voice-v1',
      mode: 'standard',
      sample_rate: SAMPLE_RATE,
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
    maxPending = msg.limits?.maxPendingInputFrames ?? 16;
    pacerTimer = setInterval(() => {
      if (ws.readyState !== WebSocket.OPEN) return;
      if (frameSeq - (ackedSeq + 1) >= maxPending) return; // 遵守 16 帧背压上限

      // 检查上一拍已排空、本拍前刚收到 audio.output.end 的响应
      for (const rid of audioEnded) {
        if (
          !completedReported.has(rid) &&
          !(pcmRemainder.get(rid)?.length > 0) &&
          !playoutQueue.some((item) => item.rid === rid)
        ) {
          completedReported.add(rid);
          sendReport(rid, 'completed', 'natural');
        }
      }

      let refB64 = SILENCE_B64;
      let playbackMeta = { state: 'idle', responseId: null, playedSamples: 0 };
      let finishedRid = null;

      if (playoutQueue.length > 0 && !pausedSet.has(playoutQueue[0].rid)) {
        const { rid, pcmBuf, realSamples } = playoutQueue.shift();
        if (!startedReported.has(rid)) {
          startedReported.add(rid);
          sendReport(rid, 'playing', 'natural');
        }
        const padded =
          pcmBuf.length === BYTES_PER_FRAME
            ? pcmBuf
            : Buffer.concat([pcmBuf, Buffer.alloc(BYTES_PER_FRAME - pcmBuf.length)]);
        refB64 = padded.toString('base64');
        const nextPlayed = (playedSamples.get(rid) ?? 0) + realSamples;
        playedSamples.set(rid, nextPlayed);
        const state = responseKind.get(rid) === 'backchannel' ? 'backchannel' : 'playing';
        playbackMeta = { state, responseId: rid, playedSamples: nextPlayed };

        if (audioEnded.has(rid) && !playoutQueue.some((item) => item.rid === rid)) {
          finishedRid = rid;
        }
      }

      emit('audio.input', {
        frameSeq,
        startSample: frameSeq * SAMPLES_PER_FRAME,
        microphonePcm: SILENCE_B64,
        playbackReferencePcm: refB64,
        playback: playbackMeta,
      });
      frameSeq += 1;

      if (finishedRid && !completedReported.has(finishedRid)) {
        completedReported.add(finishedRid);
        sendReport(finishedRid, 'completed', 'natural');
      }
    }, 160);
  } else if (msg.type === 'audio.input.ack') {
    ackedSeq = Math.max(ackedSeq, msg.throughFrameSeq);
  } else if (msg.type === 'response.started') {
    responseKind.set(msg.responseId, msg.kind ?? 'reply');
    playedSamples.set(msg.responseId, 0);
    pcmRemainder.set(msg.responseId, Buffer.alloc(0));
  } else if (msg.type === 'audio.output.start') {
    if (!pcmRemainder.has(msg.responseId)) pcmRemainder.set(msg.responseId, Buffer.alloc(0));
    if (msg.paused) pausedSet.add(msg.responseId);
  } else if (msg.type === 'audio.output.chunk') {
    const rid = msg.responseId;
    let buf = Buffer.concat([pcmRemainder.get(rid) ?? Buffer.alloc(0), Buffer.from(msg.pcm, 'base64')]);
    while (buf.length >= BYTES_PER_FRAME) {
      playoutQueue.push({ rid, pcmBuf: buf.subarray(0, BYTES_PER_FRAME), realSamples: SAMPLES_PER_FRAME });
      buf = buf.subarray(BYTES_PER_FRAME);
    }
    pcmRemainder.set(rid, buf);
  } else if (msg.type === 'audio.output.end') {
    const rid = msg.responseId;
    const rem = pcmRemainder.get(rid);
    if (rem && rem.length > 0) {
      playoutQueue.push({ rid, pcmBuf: rem, realSamples: Math.floor(rem.length / 2) });
    }
    pcmRemainder.delete(rid);
    audioEnded.add(rid);
  } else if (msg.type === 'playback.command') {
    const rid = msg.responseId;
    if (completedReported.has(rid)) {
      sendReport(rid, msg.operation === 'cancel' ? 'discarded' : 'completed', 'command', msg.commandId);
    } else if (msg.operation === 'pause') {
      pausedSet.add(rid);
      sendReport(rid, 'paused', 'command', msg.commandId);
    } else if (msg.operation === 'resume') {
      pausedSet.delete(rid);
      startedReported.add(rid);
      sendReport(rid, 'playing', 'command', msg.commandId);
    } else if (msg.operation === 'cancel') {
      pausedSet.delete(rid);
      pcmRemainder.delete(rid);
      completedReported.add(rid);
      for (let i = playoutQueue.length - 1; i >= 0; i -= 1) {
        if (playoutQueue[i].rid === rid) playoutQueue.splice(i, 1);
      }
      const started = (playedSamples.get(rid) ?? 0) > 0;
      sendReport(rid, started ? 'cancelled' : 'discarded', 'command', msg.commandId);
    }
  } else if (msg.type === 'opening.uninterruptible') {
    console.log('opening protected:', msg.playedRatio, msg.interruptibleRatio);
  } else if (msg.type === 'error') {
    console.error('realtime error:', msg.error, 'request_id:', msg.request_id);
  }
});

ws.on('close', () => {
  if (pacerTimer) clearInterval(pacerTimer);
});
```
