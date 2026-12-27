# Full-Duplex Turn Control (TCM 全双工话轮与交互控制 — `zhivita-tcm-v2`)

本文定义 **ZhiVita TCM（Turn & Conversation Management）话轮与交互控制服务** 的公开全双工 WebSocket 协议。

客户端通过单条全双工 WebSocket 长连接实时发送**双轨通话音频**（用户麦克风轨 + AI 实际播放参考轨，支持 `8000 Hz` 与 `16000 Hz`），接收流式语音转写、话轮起止事件（`TurnInfo`）以及实时打断、恢复续播、防抢话与 AI 智能附和控制指令（`InteractionAction`）。

> **架构边界**：TCM **不内置**对话回复大模型（LLM）与语音合成（TTS），适合业务方自建大模型对话编排与 TTS 播放链路，仅将全双工声学降噪、声纹锁定、VAD 分句与打断/续播/附和状态机交由 ZhiVita 托管。

---

## 1. 连接入口、鉴权与帧规范

| 接入模式 | WebSocket 连接地址 | 鉴权与参数约束 |
| :--- | :--- | :--- |
| **服务端直连** | `wss://platform.zhivita.com/v1/tcm/listen` | 握手头 `Authorization: Bearer <api_key>`；**必须零 Query 参数** |
| **浏览器端直连** | `wss://platform.zhivita.com/v1/tcm/listen?model=zhivita-tcm-v2&token=ek_xxx` | 后端换取 60s 有效短期令牌 `ek_xxx` |

- **帧类型**：
  - 控制消息与服务端下行事件：**UTF-8 JSON 文本帧（Text Frame）**
  - 实时双轨通话音频：**固定长度二进制帧（Binary Frame）**
- **单条消息上限**：最大支持 `16 MiB`（`16,777,216` 字节，用于可选 `RegisterSpeaker` 上传最长 30s 参考声纹；客户端建连建议显式配置 `max_size >= 16 MiB`）。

### HTTP 握手状态码

| HTTP 状态码 | `code` | 说明 |
| :--- | :--- | :--- |
| `101 Switching Protocols` | — | 握手升级成功，等待服务端首条 `Connected` 消息 |
| `400 Bad Request` | `INVALID_QUERY` | 请求 URL 携带了非法或不被允许的查询参数 |
| `401 Unauthorized` | `UNAUTHORIZED` | 缺少 `Authorization: Bearer <api_key>` 请求头或密钥无效 |
| `426 Upgrade Required` | — | 请求头未包含合法的 `Upgrade: websocket` |

---

## 2. 客户端上行报文（Client -> Server）

### 2.1 `Configure`（会话配置，可选 JSON 文本帧）

须在收到 `Connected` 后、`RegisterSpeaker` 及第一帧二进制音频前发送。请求体**至少包含 1 个配置字段**，不支持空配置或未定义字段。

```json
{
  "type": "Configure",
  "sample_rate": 16000,
  "asr_enabled": true,
  "reply_backchannel": { "mode": "low" }
}
```

| 字段名 | 类型 | 必填 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| `type` | string | 是 | `"Configure"` | 固定值 `"Configure"` |
| `sample_rate` | integer | 否 | `8000` | 会话音频采样率（Hz），仅支持 `8000` 或 `16000`；设为 `16000` 后每 160ms 双轨二进制帧长变为 `10240` 字节 |
| `asr_enabled` | boolean | 否 | `true` | 是否开启内置流式语音转写；设为 `false` 时 `TurnInfo.transcript` 固定为 `""`（定价降至 ¥0.030 / 分钟） |
| `reply_backchannel` | object | 否 | `{"mode": "low"}` | AI 智能附和活跃度配置：`mode` 取值 `"low"` \| `"high"` |

### 2.2 `RegisterSpeaker`（指定说话人声纹锁定，可选 JSON 文本帧）

不调用该接口时默认采用通用人声降噪模式。如需锁定目标说话人，请在 `Configure`（如有）之后、首帧二进制音频之前调用一次（**参考音频不计入通话计费时长**）：

| 字段名 | 类型 | 必填 | 校验规则与说明 |
| :--- | :--- | :--- | :--- |
| `type` | string | 是 | 固定值 `"RegisterSpeaker"` |
| `sample_rate` | integer | 否 | 支持 `8000` 或 `16000`（省略默认沿用当前会话 `sample_rate`） |
| `audio_b64` | string | 是 | 目标说话人参考音频：标准 Base64（无 WAV 头、无 `data:` 前缀），单声道 PCM16LE，时长 `1s ~ 30s`（8000 Hz 为 `16,000 ~ 480,000` 偶数字节；16000 Hz 为 `32,000 ~ 960,000` 偶数字节） |

### 2.3 `ContextUpdate`（对话上下文与热词更新，可选 JSON 文本帧）

仅在 `asr_enabled = true` 时生效。注意：**发送该消息时，`context_revision`、`keyterms` 与 `context.history` 三个字段均为必填**：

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

- `context_revision`：连接内**严格递增**的非负整数。
- `keyterms`：热词字符串数组，`<= 100` 项，无热词传 `[]`。
- `context.history`：历史消息数组，每项含 `role`（`"user"` | `"assistant"`）与 `text`，无历史传 `[]`。

### 2.4 `PlaybackUpdate`（AI 播放状态同步，JSON 文本帧）

本地 AI 播放器状态变化时发送：

```json
{
  "type": "PlaybackUpdate",
  "playback_revision": 1,
  "state": "SPEAKING",
  "response_id": "resp_001"
}
```

- `playback_revision`：连接内严格递增整数。
- `state`：`"LISTENING"` | `"SPEAKING"` | `"BACKCHANNEL"`。
- `response_id`：当 `state` 为 `"SPEAKING"` 或 `"BACKCHANNEL"` 时**必填且非空**。

### 2.5 二进制双轨 PCM 音频帧（Binary Frame）

| 参数 | `sample_rate = 8000`（默认） | `sample_rate = 16000` |
| :--- | :--- | :--- |
| 编码与双轨布局 | `linear16` 裸 PCM，2 轨非交错前后拼接（`user_then_ai`） | `linear16` 裸 PCM，2 轨非交错前后拼接（`user_then_ai`） |
| 单帧时长 | 固定 `160 ms` | 固定 `160 ms` |
| 单帧总字节数 | 固定 **`5120` 字节**（前 `2560B` 用户轨 + 后 `2560B` AI 实播轨） | 固定 **`10240` 字节**（前 `5120B` 用户轨 + 后 `5120B` AI 实播轨） |

- **静音保活推流**：静音期也必须保持每 `160ms` 发送全 `0` 字节帧。
- **积压保护断连**：单连接待处理积压超过 **100 帧（16 秒）** 时，服务端返回 `Error(INVALID_MESSAGE)` 并主动关闭连接。

### 2.6 `CloseStream`（优雅结束会话）

```json
{ "type": "CloseStream" }
```

---

## 3. 服务端下行报文（Server -> Client）

1. **`Connected` / `ConfigureSuccess` / `ConfigureFailure` / `SpeakerRegistered`**：建连就绪、配置回执（含生效 `sample_rate`）与声纹锁定确认。
2. **`TurnInfo`（用户话轮状态与文本快照）**：
   - 每次下发当前话轮的**完整快照**（客户端须按递增 `revision` 整句覆盖 `transcript`，切勿增量拼接）。
   - `event` 取值：`StartOfTurn` / `UpdateOfTurn` / `EagerEndOfTurn` / `TurnResumed` / `EndOfTurn`。
   - **附和过滤规则**：当 `event == "EndOfTurn"` 且 `trigger == "backchannel"` 时，表示用户仅发出简短附和（如“嗯嗯”），**仅作界面转写展示，不应触发下游大模型生成新回复**。
3. **`InteractionAction`（实时播放控制与 AI 附和提示）**：
   - 按 `action.action_id` 去重。
   - `STOP` / `RESUME`：通过 `target_response_id` 控制当前播放中的 AI 回复（打断暂停或恢复续播），通过 `target_turn_index` 控制待播防抢话暂挂。
   - `BACKCHANNEL`：`suggested_text` 返回 `"continuer"` | `"encourage"` | `"info_ack"` | `"empathy"` 四类建议附和标签，业务方据此播放对应类型的预置附和短音频。
4. **`Error`**：`INVALID_QUERY`、`UNAUTHORIZED`、`INVALID_CONFIGURATION`、`INVALID_MESSAGE`、`TARGET_SPEAKER_UNAVAILABLE`、`TARGET_VAD_UNAVAILABLE`。

---

## 4. 计费口径

- 仅对匹配当前生效采样率帧长（8kHz `5120B` / 16kHz `10240B`）的通话二进制音频帧按每帧 `160ms` 累计时长。
- 每累计 30 秒有效音频分片结算、断开时补齐尾差（单通有效通话向上取整至整秒，无音频上行不计费）；`RegisterSpeaker` 参考音频不计入计费时长。
- 开启内置 ASR（`asr_enabled = true`，默认）：**¥0.045 / 分钟**；关闭内置 ASR（`asr_enabled = false`）：**¥0.030 / 分钟**。

---

## 5. 快速接入代码示例

### 5.1 cURL / `websocat`

```bash
websocat "wss://platform.zhivita.com/v1/tcm/listen" \
  -H "Authorization: Bearer sk-zv-live-YOUR_API_KEY"
```

### 5.2 Python（服务端直连 `websockets`）

```python
import asyncio
import json
import os
import websockets

API_KEY = os.environ["ZHIVITA_API_KEY"]
HEADERS = {"Authorization": f"Bearer {API_KEY}"}


async def main():
    # 单条消息最大支持 16MiB（用于可选 RegisterSpeaker 上传 1s~30s 参考音频）
    uri = "wss://platform.zhivita.com/v1/tcm/listen"
    async with websockets.connect(uri, additional_headers=HEADERS, max_size=16 * 1024 * 1024) as ws:
        connected = json.loads(await ws.recv())
        print("Connected:", connected)

        # 1. 可选：首帧音频前配置采样率（8000 / 16000）、内置转写开关与 AI 附和活跃度（low / high）
        await ws.send(json.dumps({
            "type": "Configure",
            "sample_rate": 16000,
            "asr_enabled": True,
            "reply_backchannel": {"mode": "low"},
        }))
        print("ConfigureSuccess:", await ws.recv())

        # 2. 可选：asr_enabled=True 时同步热词与对话历史（context_revision、keyterms、context.history 均必填）
        await ws.send(json.dumps({
            "type": "ContextUpdate",
            "context_revision": 1,
            "keyterms": ["顺丰速运", "运单号"],
            "context": {"history": []},
        }))

        # 3. 上报初始 AI 播放状态（LISTENING / SPEAKING / BACKCHANNEL）
        await ws.send(json.dumps({
            "type": "PlaybackUpdate",
            "playback_revision": 1,
            "state": "LISTENING",
        }))

        # 4. 每 160ms 发送一帧双轨 PCM16LE 二进制帧（8kHz 为 5120B，16kHz 为 10240B；前用户轨 + 后 AI 实播参考轨）
        user_pcm = bytes(5120)
        ai_pcm = bytes(5120)
        await ws.send(user_pcm + ai_pcm)

        # 5. 优雅结束会话
        await ws.send(json.dumps({"type": "CloseStream"}))


if __name__ == "__main__":
    asyncio.run(main())
```

### 5.3 JavaScript（浏览器端 60s 短期令牌接入）

```javascript
// 浏览器端请先通过业务后端换取 60s 短期令牌 ek_xxx，严禁在前端硬编码永久 API Key
const ws = new WebSocket(
  'wss://platform.zhivita.com/v1/tcm/listen?model=zhivita-tcm-v2&token=ek_YOUR_EPHEMERAL_TOKEN'
);
ws.binaryType = 'arraybuffer';

ws.onmessage = (event) => {
  const msg = JSON.parse(event.data);
  if (msg.type === 'Connected') {
    ws.send(JSON.stringify({
      type: 'Configure',
      sample_rate: 16000,
      asr_enabled: true,
      reply_backchannel: { mode: 'low' },
    }));
  } else if (msg.type === 'ConfigureSuccess') {
    ws.send(JSON.stringify({ type: 'PlaybackUpdate', playback_revision: 1, state: 'LISTENING' }));
    // 每 160ms 发送双轨 PCM16LE 二进制帧（8kHz 为 5120B，16kHz 为 10240B，user_then_ai）
    ws.send(new Uint8Array(msg.sample_rate === 16000 ? 10240 : 5120));
  } else if (msg.type === 'TurnInfo') {
    if (msg.event === 'EndOfTurn' && msg.trigger === 'backchannel') {
      console.log('用户附和转写（仅展示，不触发回复）:', msg.transcript);
    } else {
      console.log('话轮快照:', msg.event, msg.turn_index, msg.transcript);
    }
  } else if (msg.type === 'InteractionAction') {
    // action.type: STOP | RESUME | BACKCHANNEL（suggested_text: continuer | encourage | info_ack | empathy）
    console.log('交互控制指令:', msg.action);
  }
};
```
