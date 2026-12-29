# ASR 实时语音识别接口规范 (`taiyi-asr` / `asr-v1`)

## 1. 概述与连接入口

**ZhiVita ASR 实时语音识别服务（`asr-v1`）** 通过全双工 WebSocket 提供低延迟实时流式转写、目标说话人定向声纹锁定、多方言识别、业务热词及对话上下文注入能力。

- **WebSocket 地址**：`wss://platform.zhivita.com/v1/audio/asr/stream`（支持零 Query 直连，或 `?model=taiyi-asr`；携带其他查询参数握手直接返回 `400 invalid_parameter_value`）
- **身份鉴权与追踪**：服务端握手请求头携带 `Authorization: Bearer <api_key>`，可选传入 `X-Request-Id`（响应头及所有下行帧顶层 `request_id` 原样透传）；前端网页/小程序/移动端严禁硬编码 API Key，请通过业务后端代理转发
- **单帧消息上限**：支持单条文本/二进制帧最大 **`16 MiB`**（`16,777,216` 字节）
- **计费口径**：定价 **`¥0.015 / 分钟`**，按秒精确结算；**建联成功后不足 5 秒按 5 秒计费，超过 5 秒按有效音频累计向上取整至整秒计费**，仅建联失败或服务端异常不计费；`RegisterSpeaker` 参考音频不计入通话时长。

---

## 2. 工作模式与音频流规范

支持两种识别输出模式（默认 `dual_stream`，可在首帧音频前通过 `Configure` 切换）。两种模式**均统一由服务端目标说话人 VAD 自动判断话轮起止与静音判停，音频推流契约完全一致（单轨/双轨均支持）**，仅下行事件粒度不同：

| 模式 (`mode`) | 音频流规格 | 下行 `TurnInfo.event` |
| :--- | :--- | :--- |
| `dual_stream`（默认） | 固定 `160ms` 裸 PCM16LE 帧 + 服务端 VAD 自动分句与 `end_silence_ms` 静音判停 | 完整流式事件：`StartOfTurn`、`UpdateOfTurn`、`EagerEndOfTurn`、`TurnResumed`、`EndOfTurn` |
| `stream_in` | 固定 `160ms` 裸 PCM16LE 帧 + 服务端 VAD 自动分句与 `end_silence_ms` 静音判停 | 仅在 VAD 判停（或 `ForceEndTurn`）后输出终态：`StartOfTurn` + `EndOfTurn`（不下发中间 `UpdateOfTurn` / `EagerEndOfTurn` / `TurnResumed`） |

### 二进制音频帧规格（每 `160ms` 一帧，静音期须持续发全 `0` 帧）

| 采样率 (`sample_rate`) | 单轨帧大小（用户轨） | 双轨帧大小（`user_then_ai`：前半用户 + 后半 AI 参考） |
| :---: | :---: | :---: |
| `8000 Hz`（默认） | `2560` 字节 | `5120` 字节 |
| `16000 Hz` | `5120` 字节 | `10240` 字节 |

> **帧长锁定与队列背压**：首帧二进制音频到达后即锁定单/双轨帧长，会话期间不可混发不同长度帧（否则下发 `invalid_audio_frame` 并以 `4400` 关连）；单连接待处理 VAD 积压达到 `100` 帧（16 秒）时下发 `vad_backlog_exceeded` 并以 `4429` 关闭连接。

---

## 3. 上行控制报文（Client -> Server，Text JSON）

### 3.1 `Configure`（可选，须在 `RegisterSpeaker` 与首帧音频之前发送）

```json
{
  "type": "Configure",
  "mode": "dual_stream",
  "sample_rate": 16000,
  "end_silence_ms": 640
}
```

| 字段 | 类型 | 取值范围 / 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `mode` | `string` | `"dual_stream"` \| `"stream_in"`，默认 `"dual_stream"` | 识别输出模式：双流式实时增量+终态 或 单流式仅终态 |
| `sample_rate` | `integer` | `8000` \| `16000`，默认 `8000` | 上行音频采样率（Hz） |
| `end_silence_ms` | `integer` | **`160 ~ 1500`**，默认 `640` | 判定话轮结束（`EndOfTurn`）所需的连续静音时长（毫秒），按 160ms 帧向上对齐 |

> [!CAUTION]
> **严格字段白名单**：`Configure` **仅接受以上三个配置字段（已移除旧版 `speaker_selection_enabled`）**！传入任何未知字段或越界参数会直接触发标准 `error` 帧（`code: "invalid_parameter_value"`）并以 **`4400`** 关闭连接。

### 3.2 `RegisterSpeaker`（可选，须在首帧音频前，每连接最多 1 次）

```json
{
  "type": "RegisterSpeaker",
  "sample_rate": 16000,
  "audio_b64": "<1s~30s 单声道 PCM16LE Base64>"
}
```

- `sample_rate`：可选 `8000` 或 `16000`（省略默认与会话 `sample_rate` 一致）；
- `audio_b64`：解码后 **`1s ~ 30s`** 偶数字节裸 PCM16LE 标准 Base64（无 WAV 头、无 `data:` 前缀；8kHz 为 `16,000 ~ 480,000` B，16kHz 为 `32,000 ~ 960,000` B）。

### 3.3 `ContextUpdate` / `ForceEndTurn` / `CloseStream`

```json
{
  "type": "ContextUpdate",
  "context_revision": 1,
  "keyterms": ["缙云县", "顺丰速运", "运单号"],
  "context": {
    "history": [
      { "role": "assistant", "text": "您好，请问寄往哪里？" },
      { "role": "user", "text": "寄到丽水缙云县。" }
    ]
  },
  "assistant": {
    "response_id": "resp_1",
    "response_revision": 1,
    "text": "好嘞，请问具体在哪个小区？"
  }
}
```

- `ContextUpdate`：任意时刻更新 `context_revision`（必填，单调递增整数），以及可选的 `keyterms`（最多 100 项，每项 1~64 字）、`context.history` 与 `assistant`；
- `ForceEndTurn`：`{"type": "ForceEndTurn"}` 主动立即闭合当前活跃话轮（输出 `event: "EndOfTurn", trigger: "force_end"`）；
- `CloseStream`：`{"type": "CloseStream"}` 优雅结束识别并等待服务端 `1000` 正常关闭。

---

## 4. 下行报文（Server -> Client）

- `Connected`：握手成功后首条推送，返回 `request_id`、`protocol_version: 1`、`mode`、`encoding: "linear16"`、`frame_ms: 160`、`sample_rate`、`channel_bytes`、`supported_frame_bytes`、`end_silence_ms`、`speaker_registration_allowed`；
- `ConfigureSuccess`：配置生效回执（包含生效的 `mode`、`sample_rate`、`end_silence_ms`；配置失败不再返回 `ConfigureFailure`，直接下发标准小写 `type: "error"` 帧并 `4400` 断开）；
- `SpeakerRegistered`：声纹注册确认（返回 `sample_rate`、`reference_bytes`、`retained_reference_bytes`、`reference_seconds`、`threshold`）；
- `TurnInfo`：实时话轮覆盖快照（**必须按 `turn_index` 与递增 `revision` 整句覆盖，切勿增量拼接**；可选含 `speaker` 元数据，词级 `words[]` 可选含 `speaker_id`）：

```json
{
  "type": "TurnInfo",
  "request_id": "req_01JFX9K2M8P4Q7R1",
  "sequence_id": 12,
  "event": "EndOfTurn",
  "turn_index": 1,
  "revision": 5,
  "audio_window_start_ms": 320,
  "audio_window_end_ms": 2400,
  "transcript": "帮我查一下明天的航班。",
  "words": [
    { "word": "帮我", "punctuation": "", "start_ms": 340, "end_ms": 620 }
  ],
  "confidence": 0.94,
  "end_of_turn_confidence": 1.0,
  "trigger": "vad_silence",
  "final": true
}
```

| `TurnInfo.event` | `final` | 语义 |
| :--- | :---: | :--- |
| `StartOfTurn` | `false` | 当前话轮首次产出非空识别文本，标志新一轮发言开始 |
| `UpdateOfTurn` | `false` | 仅 `dual_stream` 下发：发言过程中的实时识别文本更新，用于刷新实时字幕 |
| `EagerEndOfTurn` | `false` | 仅 `dual_stream` 下发：检测到用户停顿并产出分段收敛文本，但尚未满 `end_silence_ms`，下游可据此提前预热检索或推理 |
| `TurnResumed` | `false` | 仅 `dual_stream` 下发：在 `EagerEndOfTurn` 后、未满 `end_silence_ms` 前用户继续说话；沿用同一 `turn_index`，下游应撤回前次预热 |
| `EndOfTurn` | `true` | 静音达到 `end_silence_ms` 或收到 `ForceEndTurn`，本轮发言最终定稿，正式提交下游业务处理 |

### `TurnInfo` 与 `WordInfo` 关键字段说明

- `turn_index`（long，从 `1` 连续递增）+ `revision`（long，同一话轮内从 `1` 递增）：整句覆盖主键。
- `audio_window_start_ms` / `audio_window_end_ms`（long）：连接级音频时间轴起止毫秒。
- `words[]`：词级时间戳数组（可能为 `[]`），每项含 `word`（词文本）、`punctuation`（紧随标点，无标点为 `""`）、`start_ms`（long）、`end_ms`（long）及可选 `speaker_id`。
- `confidence`（double `0.0 ~ 1.0`）与 `end_of_turn_confidence`（`EndOfTurn` 为 `1.0`，其余为 `0.0`）。
- `trigger`（string）：触发原因枚举 `asr_sentence_start` / `asr_result_change` / `asr_final` / `vad_silence` / `force_end`。

---

## 5. 运行期 `error` 帧与关闭码

```json
{
  "type": "error",
  "request_id": "req_01JFX9K2M8P4Q7R1",
  "error": {
    "code": "invalid_audio_frame",
    "type": "stream_error",
    "message": "音频格式、采样率、帧长或帧序号不符合协议要求",
    "param": null,
    "retryable": false
  }
}
```

| `error.code` | `retryable` | WS Close Code | 常见原因 |
| :--- | :---: | :---: | :--- |
| `invalid_message` | `false` | `4400` | 非法 JSON、不支持的 `type`，或 `Configure`/`RegisterSpeaker` 发送时机/次数违规 |
| `invalid_parameter_value` | `false` | `4400` | 配置/声纹/上下文参数非法或含未知字段（见 `error.param`） |
| `invalid_audio_frame` | `false` | `4400` | 二进制帧字节数不符合当前采样率契约或中途变化 |
| `vad_backlog_exceeded` | `true` | `4429` | 待处理 VAD 音频积压 `>= 100` 帧（16 秒） |
| `target_speaker_unavailable` | `true` | `1011` | 目标说话人 VAD 声学流异常中断，请重建连接 |

---

## 6. 多语言接入代码示例

### 6.1 cURL / `websocat`

```bash
websocat "wss://platform.zhivita.com/v1/audio/asr/stream" \
  -H "Authorization: Bearer ${ZHIVITA_API_KEY}"
```

### 6.2 Python（`websockets` 双协程：160ms 节拍发送 + `TurnInfo` 快照覆盖接收）

```python
import asyncio
import json
import os
from pathlib import Path
import websockets

API_KEY = os.environ["ZHIVITA_API_KEY"]
HEADERS = {"Authorization": f"Bearer {API_KEY}"}
SAMPLE_RATE = 8000
FRAME_BYTES = 5120 if SAMPLE_RATE == 16000 else 2560  # 单轨 160ms PCM16LE（若传 user_then_ai 双轨则翻倍）


async def stream_pcm_file(ws, pcm_data: bytes):
    loop = asyncio.get_running_loop()
    next_tick = loop.time()

    for offset in range(0, len(pcm_data), FRAME_BYTES):
        chunk = pcm_data[offset : offset + FRAME_BYTES].ljust(FRAME_BYTES, b"\x00")
        await ws.send(chunk)
        next_tick += 0.160
        delay = next_tick - loop.time()
        if delay > 0:
            await asyncio.sleep(delay)

    # 尾部补发 640ms 静音帧使 VAD 自然触发 EndOfTurn，或直接发送 ForceEndTurn
    for _ in range(4):
        await ws.send(bytes(FRAME_BYTES))
        await asyncio.sleep(0.160)
    await ws.send(json.dumps({"type": "CloseStream"}))


async def recv_turns(ws):
    turns: dict[int, tuple[int, str]] = {}
    async for raw in ws:
        msg = json.loads(raw)
        if msg.get("type") == "TurnInfo":
            t_idx, rev = int(msg["turn_index"]), int(msg["revision"])
            if rev >= turns.get(t_idx, (-1, ""))[0]:
                turns[t_idx] = (rev, msg.get("transcript", ""))
                print(f"[{msg['event']}] turn={t_idx} rev={rev} final={msg['final']}: {turns[t_idx][1]}")
        elif msg.get("type") == "error":
            raise RuntimeError(msg)


async def main():
    uri = "wss://platform.zhivita.com/v1/audio/asr/stream"
    pcm_bytes = Path("sample_8k_mono.pcm").read_bytes() if Path("sample_8k_mono.pcm").exists() else bytes(FRAME_BYTES * 10)

    async with websockets.connect(uri, additional_headers=HEADERS, max_size=16 * 1024 * 1024) as ws:
        print("Connected:", json.loads(await ws.recv()))

        # 1. 首帧音频前配置（严格仅允许 mode / sample_rate / end_silence_ms 三字段）
        await ws.send(json.dumps({
            "type": "Configure",
            "mode": "dual_stream",
            "sample_rate": SAMPLE_RATE,
            "end_silence_ms": 640,
        }))
        cfg_ack = json.loads(await ws.recv())
        if cfg_ack.get("type") == "error":
            raise RuntimeError(cfg_ack)
        print("ConfigureSuccess:", cfg_ack)

        # 2. 可选：下发业务热词与上下文
        await ws.send(json.dumps({
            "type": "ContextUpdate",
            "context_revision": 1,
            "keyterms": ["缙云县", "顺丰速运"],
            "context": {"history": []},
        }))

        await asyncio.gather(stream_pcm_file(ws, pcm_bytes), recv_turns(ws))


if __name__ == "__main__":
    asyncio.run(main())
```

### 6.3 Node.js（服务端接入，`npm install ws`）

```javascript
import WebSocket from 'ws';

const ws = new WebSocket('wss://platform.zhivita.com/v1/audio/asr/stream', {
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
      mode: 'dual_stream',
      sample_rate: 8000,
      end_silence_ms: 640,
    }));
  } else if (msg.type === 'ConfigureSuccess') {
    const silenceFrame = Buffer.alloc(msg.sample_rate === 16000 ? 5120 : 2560);
    pacerTimer = setInterval(() => {
      if (ws.readyState === WebSocket.OPEN) ws.send(silenceFrame);
    }, 160);
  } else if (msg.type === 'TurnInfo') {
    // 严格按 turn_index + revision 覆盖快照，切勿增量拼接
    const prev = turns.get(msg.turn_index);
    if (!prev || msg.revision >= prev.revision) {
      turns.set(msg.turn_index, msg);
      console.log(msg.event, msg.turn_index, msg.transcript);
    }
  } else if (msg.type === 'error') {
    console.error('ASR error:', msg.error, 'request_id:', msg.request_id);
  }
});

ws.on('close', () => {
  if (pacerTimer) clearInterval(pacerTimer);
});
```

### 6.4 Java 客户端 SDK（`com.yiwise:asr-sdk`）

Maven 依赖（Java 8+）：

```xml
<dependency>
    <groupId>com.yiwise</groupId>
    <artifactId>asr-sdk</artifactId>
    <version>0.0.1-SNAPSHOT</version>
</dependency>
```

调用示例：

```java
import com.yiwise.asr.base.protocol.ConfigureRequest;
import com.yiwise.asr.base.protocol.TurnInfo;
import com.yiwise.asr.sdk.*;

import java.net.URI;
import java.util.Arrays;
import java.util.Collections;
import java.util.concurrent.TimeUnit;

public class ZhivitaAsrClientExample {
    public static void main(String[] args) throws Exception {
        AsrClientOptions options = AsrClientOptions.builder(
                        URI.create("wss://platform.zhivita.com/v1/audio/asr/stream"))
                .bearerToken(System.getenv("ZHIVITA_API_KEY"))
                .build();

        try (AsrWebSocketSession session = new AsrWebSocketClient().connect(options, new AsrEventListener() {
            @Override
            public void onConnected(AsrConnectedInfo info) {
                System.out.println("Connected: requestId=" + info.requestId() + ", mode=" + info.mode());
            }

            @Override
            public void onTurnInfo(TurnInfo turn) {
                System.out.printf("[%s] turn=%d rev=%d final=%s text=%s%n",
                        turn.event(), turn.turnIndex(), turn.revision(), turn.isFinal(), turn.transcript());
            }
        }).get(5, TimeUnit.SECONDS)) {

            session.configure(new ConfigureRequest()
                    .mode("dual_stream")
                    .sampleRate(8000)
                    .endSilenceMs(640)).get(5, TimeUnit.SECONDS);

            session.sendContext(new AsrContextUpdate(
                    1L,
                    Arrays.asList("缙云县", "顺丰速运"),
                    Collections.singletonList(new AsrContextUpdate.Message("user", "我要寄快递")),
                    new AsrContextUpdate.Assistant("resp_1", 1L, "请问寄往哪里？")
            )).get(5, TimeUnit.SECONDS);

            // 每 160ms 发送一帧裸 PCM16LE（单轨 sendMonoAudio；双轨调用 sendConversationAudio）
            session.sendMonoAudio(new byte[session.channelBytes()]).get(5, TimeUnit.SECONDS);

            session.forceEndTurn().get(5, TimeUnit.SECONDS);
            session.closeStream().get(5, TimeUnit.SECONDS);
        }
    }
}
```
