# ASR 实时语音识别接口规范 (`taiyi-asr`)

自研 ZhiVita ASR 实时流式语音识别服务，支持 `8000 Hz` / `16000 Hz` 音频流，内置智能降噪与目标说话人 VAD，支持可选声纹锁定（`1s ~ 30s`）、多方言识别、业务热词与多轮对话上下文增强。

- **标准定价**：**¥0.015 / 分钟**（按时长计费，超时或调用失败不计费）
- **单帧消息上限**：单条 WebSocket 文本/二进制消息最大支持 `16 MB`

---

## 1. 接口接入与握手鉴权

| 接入方式 | 连接地址（`protocol_version = 1`） | 鉴权与 Query 参数规则 |
| :--- | :--- | :--- |
| **服务端直连**<br>*(兼容官方 Java SDK `com.yiwise:asr-sdk`)* | `wss://platform.zhivita.com/v1/audio/asr/stream` | 握手请求头携带 `Authorization: Bearer <YOUR_API_KEY>`；**必须保持零 Query 参数**（网关自动路由至 `taiyi-asr`） |
| **浏览器端短期令牌直连** | `wss://platform.zhivita.com/v1/audio/asr/stream?model=taiyi-asr&token=ek_YOUR_EPHEMERAL_TOKEN` | 业务后端换取 60s 有效短期令牌 `ek_xxx`；**仅允许传 `model=taiyi-asr&token=ek_...`** |

携带任何其他未定义 Query 参数将在握手阶段被拒绝并返回 `HTTP 400 INVALID_QUERY`。

### 握手阶段 HTTP 状态码

| HTTP 状态码 | 错误码 (`code`) | 说明 |
| :--- | :--- | :--- |
| `101 Switching Protocols` | — | 握手成功，服务端立即下发首条 `Connected` 文本消息 |
| `400 Bad Request` | `INVALID_QUERY` | URL 包含非法或未定义的 Query 参数 |
| `401 Unauthorized` | `UNAUTHORIZED` | 缺失或无效的 `Authorization: Bearer` 头，或短期令牌 `ek_xxx` 无效/过期 |
| `426 Upgrade Required` | — | 非 WebSocket Upgrade 请求 |

---

## 2. 工作模式与标准调用时序

两种模式均由服务端目标说话人 VAD 自动判断话轮起止与静音判停，上行推流规范完全一致，仅下行事件粒度不同：

| 模式 (`mode`) | 下行 `TurnInfo.event` 粒度 | 适用场景 |
| :--- | :--- | :--- |
| `dual_stream`（默认） | `StartOfTurn`、`UpdateOfTurn`、`EagerEndOfTurn`、`TurnResumed`、`EndOfTurn` | 实时字幕刷新 + `EagerEndOfTurn` 提前预热下游检索/LLM |
| `stream_in` | 仅 `StartOfTurn` + `EndOfTurn` | 仅需 VAD 判停（或 `ForceEndTurn`）后的每轮最终定稿文本 |

### 调用顺序要点

1. 建连后等待收到 `Connected` 消息。
2. 如需修改 `mode`、`sample_rate`、`end_silence_ms`（或 `speaker_selection_enabled`），**必须在 `RegisterSpeaker` 和第一帧二进制音频之前**发送 `Configure`。
3. 如需启用目标说话人定向声纹识别，**必须在第一帧二进制音频之前**发送一次 `RegisterSpeaker`。
4. 开始推流后，严格按 **`160ms` 固定节拍**连续发送二进制 PCM 音频帧；**用户不说话时也必须持续发送全 `0` 静音帧**以驱动服务端 VAD 静音判停。
5. 结束识别时发送 `CloseStream` 并等待连接正常关闭（`1000`）。

---

## 3. 客户端上行报文（Client -> Server）

### 3.1 二进制音频帧（Binary Frame）

| 参数 | 要求 |
| :--- | :--- |
| 编码格式 | `linear16`（16-bit 有符号小端裸 PCM16LE，不含 WAV 文件头） |
| 采样率 | `8000 Hz`（默认）或 `16000 Hz`（通过 `Configure` 指定） |
| 单帧时长 | 固定 `160 ms` |
| `8000 Hz` 支持帧大小 | **`2560 B`（单轨）** 或 **`5120 B`（双轨 `user_then_ai`）** |
| `16000 Hz` 支持帧大小 | **`5120 B`（单轨）** 或 **`10240 B`（双轨 `user_then_ai`）** |

- **单轨 vs 双轨（`user_then_ai`）**：单轨全部字节为用户麦克风语音；双轨前半部分为用户麦克风语音，后半部分为同一 160ms 时间窗的设备播放参考音轨（未播放时填全 `0`）。
- **首帧锁定规则**：单条连接收到第一帧二进制音频后即锁定帧长（单轨或双轨），后续不可混发不同长度的帧。
- **流控断连规则**：单连接待处理 VAD 音频积压达到 **100 帧（16 秒）** 时，服务端返回 `Error(INVALID_MESSAGE)` 并关闭连接。

### 3.2 `Configure` —— 会话参数配置（Text JSON，可选）

须在 `RegisterSpeaker` 和第一帧音频前发送，至少包含一个配置字段（不支持未知或第三方厂商私有字段）：

```json
{
  "type": "Configure",
  "mode": "dual_stream",
  "sample_rate": 8000,
  "end_silence_ms": 640
}
```

| 字段 | 类型 | 必填 | 取值范围 / 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `type` | string | 是 | `"Configure"` | 固定值 |
| `mode` | string | 否 | `"dual_stream"`（默认）/ `"stream_in"` | 双流式实时增量+终态，或单流式仅终态 |
| `sample_rate` | integer | 否 | `8000`（默认）/ `16000` | 上行音频采样率（Hz） |
| `end_silence_ms` | integer | 否 | `160 ~ 1500`，默认 `640` | 判定 `EndOfTurn` 所需的连续静音毫秒数（按 160ms 帧向上对齐） |
| `speaker_selection_enabled` | boolean | 否 | `false` | 可选自动选人开关（模型详情页快速示例支持） |

### 3.3 `RegisterSpeaker` —— 目标说话人声纹注册（Text JSON，可选）

须在第一帧音频前发送，每条连接最多调用 1 次。注册成功后仅定向识别该目标说话人语音：

```json
{
  "type": "RegisterSpeaker",
  "sample_rate": 8000,
  "audio_b64": "<Base64 编码的 8000Hz 或 16000Hz 单声道 PCM16LE 裸字节>"
}
```

- `audio_b64`：解码后时长 `1 秒 ~ 30 秒`，偶数字节（`8000 Hz`：`16000 ~ 480000 B`；`16000 Hz`：`32000 ~ 960000 B`）。

### 3.4 `ContextUpdate` —— 热词与对话上下文更新（Text JSON，可选）

连接建立后任意时刻均可发送，新快照在下一段新开启的语音中生效：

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

| 字段 | 类型 | 必填 | 约束与说明 |
| :--- | :--- | :--- | :--- |
| `type` | string | 是 | 固定 `"ContextUpdate"` |
| `context_revision` | long | 是 | `>= 0`，连接内单调递增；`<=` 当前已生效版本号的旧消息会被静默忽略 |
| `keyterms` | string[] | 否 | 业务热词列表，最多 `100` 项，单条 `1 ~ 64` 字符，默认 `[]` |
| `context.history` | object[] | 否 | 最近多轮对话历史，每项含 `role`（`"user"` / `"assistant"`）与 `text`，默认 `[]` |
| `assistant` | object | 否 | 当前助手正在或刚刚播报的文本：含 `text`（必填字符串）及可选 `response_id`、`response_revision` |

### 3.5 `ForceEndTurn` 与 `CloseStream`

```json
{ "type": "ForceEndTurn" }
```
```json
{ "type": "CloseStream" }
```

- `ForceEndTurn`：主动立即闭合当前活跃话轮（如用户松开 PTT 按键）；无活跃话轮时静默忽略。
- `CloseStream`：通知服务端停止识别并正常关闭连接（状态码 `1000`）。

---

## 4. 服务端下行报文（Server -> Client）

所有下行报文均为 UTF-8 JSON 文本帧：

1. **`Connected`**：首条就绪消息，包含 `request_id`、`protocol_version` (`1`)、`mode`、`encoding` (`"linear16"`)、`frame_ms` (`160`)、`sample_rate`、`channel_bytes`、`supported_frame_bytes`、`end_silence_ms`、`speaker_registration_allowed`。
2. **`ConfigureSuccess` / `ConfigureFailure`**：配置成功回执，或配置失败（`code: "INVALID_CONFIGURATION"`，连接保持不断开，原配置不变）。
3. **`SpeakerRegistered`**：声纹注册成功回执（含 `sample_rate`、`reference_bytes`、`retained_reference_bytes`、`reference_seconds`、`threshold`）。
4. **`TurnInfo`（核心实时话轮识别快照）**：

> [!CAUTION]
> **快照覆盖消费规则**：`transcript` 与 `words` 始终是当前话轮截至目前的**完整覆盖快照**。调用方必须以 `turn_index` 为主键，按单调递增的 `revision` **直接覆盖替换本地文本，严禁做增量追加拼接**！

```json
{
  "type": "TurnInfo",
  "request_id": "6c4e7f12-9e6b-4b4e-9b7a-2e5d3a91c102",
  "sequence_id": 12,
  "event": "EndOfTurn",
  "turn_index": 1,
  "revision": 5,
  "audio_window_start_ms": 320,
  "audio_window_end_ms": 2400,
  "transcript": "帮我查一下明天的航班。",
  "words": [
    { "word": "帮我", "punctuation": "", "start_ms": 340, "end_ms": 620 },
    { "word": "查一下", "punctuation": "", "start_ms": 620, "end_ms": 1080 },
    { "word": "明天的", "punctuation": "", "start_ms": 1280, "end_ms": 1680 },
    { "word": "航班", "punctuation": "。", "start_ms": 1680, "end_ms": 2040 }
  ],
  "confidence": 0.94,
  "end_of_turn_confidence": 1.0,
  "trigger": "vad_silence",
  "final": true
}
```

### `TurnInfo.event` 生命周期

| `event` | `final` | 含义与调用方处理建议 |
| :--- | :--- | :--- |
| `StartOfTurn` | `false` | 当前话轮首次产出非空识别文本，标志新一轮发言开始 |
| `UpdateOfTurn` | `false` | 仅 `dual_stream` 下发：发言过程中的实时识别文本更新，用于刷新实时字幕 |
| `EagerEndOfTurn` | `false` | 仅 `dual_stream` 下发：检测到用户停顿并产出分段收敛文本，但尚未满 `end_silence_ms`；下游可提前预热检索或推理 |
| `TurnResumed` | `false` | 仅 `dual_stream` 下发：在 `EagerEndOfTurn` 后、未满 `end_silence_ms` 前用户继续说话；沿用同一 `turn_index`，下游应撤回前次预热 |
| `EndOfTurn` | `true` | 静音达到 `end_silence_ms` 或收到 `ForceEndTurn`，本轮发言最终定稿，正式提交下游业务处理 |

- `trigger` 取值：`asr_sentence_start` / `asr_result_change` / `asr_final` / `vad_silence` / `force_end`。

---

## 5. 错误码一览

| 错误码 (`code`) | 出现阶段 | 是否断开连接 | 原因与处理建议 |
| :--- | :--- | :--- | :--- |
| `INVALID_QUERY` | HTTP 握手 (400) | 是 | 服务端直连须零 Query；浏览器端仅传 `model=taiyi-asr&token=ek_...` |
| `UNAUTHORIZED` | HTTP 握手 (401) | 是 | 检查 `Authorization: Bearer` 头，或重新换取 60s 短期令牌 `ek_xxx` |
| `INVALID_CONFIGURATION` | `ConfigureFailure` | 否 | 仅在 `RegisterSpeaker` 和首帧音频前发送 `Configure`，且仅传合法字段与取值 |
| `INVALID_MESSAGE` | 运行期 `Error` | 协议校验失败不断开；VAD 队列达 100 帧断开 | 检查 JSON 格式、声纹长度（1s~30s）、帧长一致性及 160ms 发送节拍 |
| `TARGET_SPEAKER_UNAVAILABLE` | 运行期 `Error` | 是 | 服务端目标说话人 VAD 声学流异常中断，建议客户端按需重建新连接 |

---

## 6. 多语言接入代码示例

### 6.1 cURL / `websocat`

```bash
websocat "wss://platform.zhivita.com/v1/audio/asr/stream" \
  -H "Authorization: Bearer sk-zv-live-YOUR_API_KEY"
```

### 6.2 Python（服务端直连 `websockets`）

```python
import asyncio
import json
import os
import websockets

API_KEY = os.environ["ZHIVITA_API_KEY"]
HEADERS = {"Authorization": f"Bearer {API_KEY}"}


async def main():
    uri = "wss://platform.zhivita.com/v1/audio/asr/stream"
    async with websockets.connect(uri, additional_headers=HEADERS, max_size=16 * 1024 * 1024) as ws:
        connected = json.loads(await ws.recv())
        print("Connected:", connected)

        # 1. 可选：首帧音频前配置模式、采样率与静音判停阈值
        await ws.send(json.dumps({
            "type": "Configure",
            "mode": "dual_stream",
            "sample_rate": 8000,
            "end_silence_ms": 640,
        }))
        print("Configure:", await ws.recv())

        # 2. 可选：下发业务热词与对话上下文（context_revision 单调递增）
        await ws.send(json.dumps({
            "type": "ContextUpdate",
            "context_revision": 1,
            "keyterms": ["缙云县", "顺丰速运"],
        }))

        # 3. 每 160ms 发送 2560B（单轨）或 5120B（双轨 user_then_ai）8kHz PCM16LE 裸字节
        await ws.send(bytes(2560))

        # 4. 可选主动结句与优雅关闭
        await ws.send(json.dumps({"type": "ForceEndTurn"}))
        await ws.send(json.dumps({"type": "CloseStream"}))


if __name__ == "__main__":
    asyncio.run(main())
```

### 6.3 JavaScript（浏览器端 60s 短期令牌接入）

```javascript
const ws = new WebSocket(
  'wss://platform.zhivita.com/v1/audio/asr/stream?model=taiyi-asr&token=ek_YOUR_EPHEMERAL_TOKEN'
);
ws.binaryType = 'arraybuffer';
const turns = new Map();

ws.onmessage = (event) => {
  const msg = JSON.parse(event.data);
  if (msg.type === 'Connected') {
    ws.send(JSON.stringify({ type: 'Configure', end_silence_ms: 640, speaker_selection_enabled: false }));
    // 首帧起每 160ms 发送 2560B 单轨或 5120B 双轨 8kHz PCM16LE 二进制帧
    ws.send(new Uint8Array(2560));
  } else if (msg.type === 'TurnInfo') {
    // 严格按 turn_index + revision 覆盖快照，切勿增量拼接
    const prev = turns.get(msg.turn_index);
    if (!prev || msg.revision >= prev.revision) {
      turns.set(msg.turn_index, msg);
      console.log(msg.event, msg.turn_index, msg.transcript);
    }
  }
};
```

### 6.4 Java 官方 SDK（`com.yiwise:asr-sdk`）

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
        // 服务端零 Query 直连，网关自动路由至 taiyi-asr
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

            // 每 160ms 发送一帧裸 PCM16LE（单轨 sendMonoAudio；双轨可调用 sendConversationAudio）
            session.sendMonoAudio(new byte[session.channelBytes()]).get(5, TimeUnit.SECONDS);

            session.forceEndTurn().get(5, TimeUnit.SECONDS);
            session.closeStream().get(5, TimeUnit.SECONDS);
        }
    }
}
```
