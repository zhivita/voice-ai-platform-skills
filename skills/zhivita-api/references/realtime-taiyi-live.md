# 实时语音交互接口 V1 (`Taiyi Live` / `realtime-voice-v1`)

本文定义 ZhiVita 实时语音交互接口 V1 的公开全双工 WebSocket 协议，适用于 **Taiyi Live Flash**（`taiyi-live-flash`）与 **Taiyi Live Pro**（`taiyi-live-pro`）。

客户端通过单条全双工 WebSocket 连接持续发送麦克风音频和设备实际播放参考音频，接收 AI 音频、实时字幕、状态通知及播放控制命令。

- **协议标识**：消息中的 `protocol` 固定为 `"realtime-voice-v1"`，客户端须原样提交并校验服务端返回值。
- **帧格式硬约束**：所有上下行消息**统一使用 UTF-8 WebSocket 文本帧（Text Frame）**，每帧只包含一个 JSON 对象；音频通过标准 Base64 字符串传递，**禁止发送 WebSocket 二进制帧（Binary Frame）**。

---

## 1. 模型规格与接入地址

两款产品共用同一接口端点 `/v1/realtime`，按 `model` 参数路由并按各自单价独立计费：

| 模型名称 | 模型代码 (`model`) | 服务端 WebSocket 地址 | 定位与适用场景 | 标准定价 |
| :--- | :--- | :--- | :--- | :--- |
| **Taiyi Live Flash** | `taiyi-live-flash` | `wss://platform.zhivita.com/v1/realtime?model=taiyi-live-flash` | 极致低首包时延，高速实时语音对话交互 | ¥0.200 / 分钟 |
| **Taiyi Live Pro** | `taiyi-live-pro` | `wss://platform.zhivita.com/v1/realtime?model=taiyi-live-pro` | 更强复杂意图推理、多轮深度协商与异议安抚 | ¥0.300 / 分钟 |

### 会话与职责边界

- **一连接一会话**：连接成功即创建会话，连接断开即结束会话。断线重连会创建全新会话，不恢复旧会话，也不重放旧音频。客户端无需调用单独的创建会话、提交话轮、触发回复或关闭会话接口。
- **客户端职责**：音频采集、重采样、播放、平滑淡出/渐入收尾，以及真实播放进度与回执上报（`playback.report`）。
- **服务端职责**：话轮起止判断、回复生成、MCP 工具调用执行及打断/续播/附和交互决策。
- **客户端禁忌**：**不要**根据转写内容自行请求回复；**不要**根据话轮编号（`turnId`）变化或 `interaction.action` 通知自行取消音频，播放器控制**只以 `playback.command` 为准**。

---

## 2. 鉴权、握手状态码与关闭码

- **服务端直连**：在 WebSocket HTTP Upgrade 握手头携带 `Authorization: Bearer <api_key>`（禁止通过 URL Query 传递 `api_key`）。
- **浏览器端直连**：先由业务后端换取 60s 有效短期令牌 `ek_xxx`，再连接 `wss://platform.zhivita.com/v1/realtime?model=taiyi-live-flash&token=ek_xxx`。

| 阶段 | 状态码 | 含义与处理建议 |
| :--- | :--- | :--- |
| WebSocket 握手 | `HTTP 101` | 升级成功，等待首条 `session.created` |
| WebSocket 握手 | `HTTP 400` | URL 参数非法或 `model` 取值不支持 |
| WebSocket 握手 | `HTTP 401` | 缺少 `api_key` / 短期令牌，或密钥无效 |
| WebSocket 握手 | `HTTP 403` | 来源 IP/Origin 策略拒绝、账户欠费或超出月度预算上限 |
| WebSocket 握手 | `HTTP 429` | 并发会话容量或频率超限，稍后指数退避重连 |
| WebSocket 握手 | `HTTP 503` | 服务暂不可用，稍后重试 |
| WebSocket 关闭 | `1000` | 会话正常结束（客户端主动挂断也直接执行 `Close(1000)`） |
| WebSocket 关闭 | `1011` | 服务端致命业务错误关闭连接 |
| WebSocket 关闭 | `1013` | 会话并发容量已满，连接建立后保护性关闭 |

握手被拒绝时不会收到 WebSocket 业务消息；升级成功后，业务错误通过下行 `error` 消息通知。

---

## 3. 通用消息格式与 5 大关联 ID

### 3.1 客户端上行公共字段

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `eventId` | string | 是 | 本连接内唯一，非空，最长 128 字符 |
| `type` | string | 是 | 上行消息类型（仅 4 类，见第 4 节） |

- 上行消息无需携带 `sessionId`、`serverSeq` 或时间戳。
- 非音频消息按 `eventId` 去重；`audio.input` 的 `eventId` 和 `frameSeq` 均不得重复，不重发旧音频帧。

### 3.2 服务端下行公共字段

所有下行消息均包含以下公共字段（服务端返回的未列明附加字段客户端应忽略）：

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `eventId` | string | 服务端生成的事件唯一 ID |
| `type` | string | 下行消息类型（共 20 类，见第 5 节） |
| `sessionId` | string | 当前 WebSocket 会话唯一 ID（排查问题必带） |
| `serverSeq` | integer | 从 `1` 开始，按连接内下发顺序连续递增 |
| `timestamp` | integer | 服务端事件 Unix 毫秒时间戳（`timestamp = createdAt + sessionOffsetMs`） |
| `sessionOffsetMs` | integer | 自会话创建起经过的单调时钟毫秒数（非负） |

> 多个事件发生在同一毫秒时，**处理顺序严格以 `serverSeq` 为准**，不要按时间戳延迟执行播放命令。

### 3.3 五大核心关联标识

| 字段 | 含义 |
| :--- | :--- |
| `sessionId` | 会话唯一标识（所有下行消息必带） |
| `eventId` | 单条消息唯一标识（`session.pong` 与 `error` 通过 `relatedEventId` 指回触发该响应的上行 `eventId`） |
| `turnId` | 用户话轮编号（字符串，可能跳号；无关联播报如开场白可为 `"-1"` 或 `null`） |
| `responseId` | 单次 AI 播报唯一标识；一个 `turnId` 可关联多个 `responseId`，字幕、音频缓存、进度与控制命令均按 `responseId` 管理 |
| `commandId` | 单次播放控制命令标识，用于 `playback.report` 关联执行回执 |

---

## 4. 客户端上行消息（共 4 类，全部必须实现）

客户端只发送以下 4 类业务消息；主动结束通话直接执行 WebSocket `Close(1000)`：

| `type` | 发送时机 | 是否必须实现 |
| :--- | :--- | :--- |
| `session.configure` | 收到 `session.created` 后 **10 秒内**发送一次 | 必须 |
| `audio.input` | 收到 `session.ready` 后，通话期间每 **160ms** 连续发送 | 必须 |
| `playback.report` | 实际播放状态变化、`playback.command` 执行完成（**2 秒内**）或播放失败时 | 必须 |
| `session.ping` | 无其他有效上行消息时，建议每 **15 秒**发送 | 必须 |

### 4.1 `session.configure`：配置本次会话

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

| 字段 | 类型 | 必填 | 默认值 / 约束说明 |
| :--- | :--- | :--- | :--- |
| `protocol` | string | 是 | 固定 `"realtime-voice-v1"`，须与 `session.created.protocol` 一致 |
| `mode` | string | 否 | `"standard"`（极速对话模式，延迟更低，默认）或 `"native_audio"`（原声深度理解模式，直接理解用户原始语音）；区分大小写，两种模式均支持 `enabledTools` 且消息格式完全相同 |
| `sample_rate` | integer | 否 | 默认 `8000`，仅支持 `8000` / `16000`（Hz）；统一控制上行 `audio.input`、`speaker.referencePcm` 及下行 `audio.output.*` 采样率 |
| `userTranscript` | boolean | 否 | 默认 `true`，是否推送用户实时文字字幕 `transcript.updated`（仅接受布尔值） |
| `userNoResponseTimeoutMs` | integer | 否 | 默认 `5000` 毫秒，范围 `0..3600000`；传 `0` 关闭无应答主动追问 |
| `openingText` | string | 否 | 默认 `""`（不播报）；trim 后最多 `1000` 个 UTF-16 字符。非空时在 `session.ready` 前完成整句合成（失败返回致命错误结束会话），就绪后以 `phase="opening"` 自动下发 |
| `openingInterruptibleRatio` | number | 否 | 默认 `0`，范围 `[0, 1]`：`0` 立即允许打断，`0.5` 实际播满 50% `playedSamples` 后开放打断，`1` 播完后开放打断 |
| `enabledTools` | object[] | 否 | 默认 `[]`，最多 `128` 项 MCP 工具定义（见下表） |
| `systemPrompt` | string | 否 | trim 后最多 `20000` 个 UTF-16 字符；省略或空串使用默认提示词 |
| `toolSystemPrompt` | string | 否 | trim 后最多 `20000` 字符；工具选择专用提示词，留空沿用 `systemPrompt` |
| `tts` | object | 否 | `{ voiceId, speed, volume }`：`voiceId` 取自 `GET /v1/audio/tts/voices` 的 `code`（如 `"zhangwei"`、`"zhoulang"`、`"liuqi"`，区分大小写，不可传空串或 `null`）；`speed` 与 `volume` 范围 `[0.5, 2.0]`，默认 `1.0` |
| `speaker` | object | 否 | 默认 `{"mode": "denoise"}`：`mode` 为 `"denoise"`（通用人声降噪，**禁止**传 `referencePcm` 或 `name`）或 `"registered"`（声纹锁定，**必填** `referencePcm`：单声道 `pcm_s16le` 裸采样标准 Base64，无 WAV 头无前缀，与会话 `sample_rate` 一致，时长 `1s~10s`，解码后 8kHz 为 `16000~160000` 偶数字节、16kHz 为 `32000~320000` 偶数字节；可选 `name` 最长 128 字符；注册完成后才下发 `session.ready`） |
| `backchannel` | object | 否 | 默认 `{"mode": "low"}`：`mode` 取值 `"low"`（较少附和）或 `"high"`（更积极附和），区分大小写 |

> **配置锁定约束**：首次合法配置生效后在本连接内固定；用新 `eventId` 再次发送配置会返回非致命 `INVALID_STATE`。除明确允许空串的字段外，**切勿用 `null` 或空串代替默认值**。

#### `enabledTools` 单项结构（挂载外部 MCP 工具）

| 字段 | 类型 | 必填 | 说明 |
| :--- | :--- | :--- | :--- |
| `name` | string | 是 | 非空且在本次 `enabledTools` 内唯一，最长 256 字符 |
| `description` | string | 是 | 非空工具能力说明（业务触发时机建议写入 `toolSystemPrompt`） |
| `inputSchema` | object | 是 | 对象型 JSON Schema；无参工具传 `{"type":"object","properties":{}}` |
| `serverUrl` | string | 是 | 非空绝对 `http://` 或 `https://` MCP 地址（不含凭证与 `#fragment`） |
| `title` | string / null | 否 | 展示标题，不参与路由 |
| `outputSchema` | object / null | 否 | 工具输出 JSON Schema |

### 4.2 `audio.input`：连续双轨音频输入与 16 帧背压流控

必须在收到 `session.ready` 后开始发送。麦克风轨与实际播放参考轨共享同一媒体时钟，每帧固定 **160ms**：

| 规格项 | `sample_rate = 8000`（默认） | `sample_rate = 16000` |
| :--- | :--- | :--- |
| 编码 / 声道 | `pcm_s16le` 裸采样 / 单声道 | `pcm_s16le` 裸采样 / 单声道 |
| 帧时长 / 采样数 | `160ms` / `1280` 个采样 | `160ms` / `2560` 个采样 |
| 单轨解码字节数 | `2560` 字节 | `5120` 字节 |
| 单轨 Base64 长度 | `3416` 字符（无换行、无文件头、无前缀） | `6828` 字符（无换行、无文件头、无前缀） |
| `startSample` | `frameSeq * 1280` | `frameSeq * 2560` |

```json
{
  "eventId": "c_audio_0010",
  "type": "audio.input",
  "frameSeq": 10,
  "startSample": 12800,
  "microphonePcm": "<单轨麦克风 PCM 的 Base64>",
  "playbackReferencePcm": "<单轨实际播放参考 PCM 的 Base64>",
  "playback": {
    "state": "playing",
    "responseId": "r_001",
    "playedSamples": 2560
  }
}
```

- `frameSeq`：从 `0` 开始，每帧严格 `+1`。
- `microphonePcm`：当前 160ms 麦克风音轨（无声填全零字节 Base64）。
- `playbackReferencePcm`：同一 160ms 内**设备实际播出的 AI 波形**（含淡出尾音与恢复渐入，**不可用未播缓存替代**；`idle` 时必须全零）。
- `playback.state`：`"idle"`（当前无实际播出）| `"playing"`（播放 `kind="reply"`）| `"backchannel"`（播放 `kind="backchannel"`）。
- `playback.responseId`：当前播放的 `responseId`；`idle` 时必须为 `null`。
- `playback.playedSamples`：当前响应累计已实际播出的原始采样数（单调不减、不超过已收到总数；`idle` 时必须为 `0`）。
- **16 帧流控**：服务端通过 `audio.input.ack` 返回累计确认序号 `throughFrameSeq`（收到首个确认前视为 `-1`）。客户端**未确认帧数 = 已发送帧数 - (`throughFrameSeq` + 1)，最多 16 帧**；达到 16 帧时必须暂停发送，等待新的 `audio.input.ack`。

### 4.3 `playback.report`：实际播放状态与命令执行回执

报告播放设备真实执行结果（**绝不可将收到音频分片或收到 `audio.output.end` 当作播放完毕**）：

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

- `state` 取值：`"playing"` | `"paused"` | `"completed"` | `"cancelled"` | `"discarded"`。
- `reason` 取值：`"natural"`（自然开始/播完）| `"command"`（响应服务端 `playback.command`）。
- **2 秒回执硬约束**：每个 `playback.command` 必须在 **2 秒内**返回携带对应 `commandId` 的匹配回执：
  - `pause` -> `"paused"` 或 `"completed"`
  - `resume` -> `"playing"` 或 `"completed"`
  - `cancel` -> `"cancelled"` 或 `"discarded"`
- **时序顺序要求**：包含该响应最后一段实播波形的 `audio.input` **必须先于**终态或暂停 `playback.report` 发送。

### 4.4 `session.ping`：心跳保活

- 无其他有效上行消息时建议每 **15 秒**发送一次：`{"eventId": "c_ping_001", "type": "session.ping"}`，服务端返回 `session.pong`。
- 连续 **45 秒**无任何有效上行消息，服务端将关闭会话。
- 心跳**不会延长**建连后 10 秒内必须发送首次 `session.configure` 的期限。

---

## 5. 服务端下行消息（共 20 类）

| 分类 | `type` | 客户端主要处理逻辑 |
| :--- | :--- | :--- |
| 会话 | `session.created` | 记录 `sessionId` 与默认格式，**10 秒内**提交 `session.configure` |
| 会话 | `session.progress` | 可选展示初始化进度（`connecting` / `configuring` / `registering_speaker` / `synthesizing_opening`） |
| 会话 | `session.ready` | 记录生效配置（`mode`、`sample_rate`、`userTranscript`、`speaker`、`tts`、`backchannel`、`limits`），开始发 `audio.input` |
| 会话 | `session.pong` | 心跳响应（携带 `relatedEventId`） |
| 会话 | `session.hangup` | 收到服务端挂机信号（`reason`: `algorithm_finish` / `farewell`），停止发送 `audio.input`，排空本地播放后关闭连接 |
| 会话 | `session.closed` | 释放媒体资源并断开（原因：`connection_closed` / `hangup` / `max_duration` / `error`） |
| 输入确认 | `audio.input.ack` | 更新 `throughFrameSeq`，控制未确认帧 `<= 16` |
| 转写 | `transcript.updated` | 按 `turnId` + `revision` **整句覆盖**显示用户转写（`event`: `StartOfTurn` / `UpdateOfTurn` / `EagerEndOfTurn` / `TurnResumed` / `EndOfTurn`） |
| 回复 | `response.started` | 为 `responseId` 创建独立状态和音频缓存（`kind`: `reply` / `backchannel`） |
| 回复 | `response.text` | 整句覆盖完整待播文本 |
| 回复 | `response.timing` | 可选展示大模型耗时 `llmMs` |
| 回复 | `response.played_text` | 整句覆盖已播文本（**推荐作为 UI 字幕源**） |
| 回复 | `response.skipped` | 工具追问重复或为空被跳过，不新建播报缓存 |
| 音频 | `audio.output.start` | 初始化响应音频及 `server-release-plan-v1` 平滑收尾参数（80ms 尾音：8k 为 `640` 采样、16k 为 `1280` 采样；20ms 静音：8k 为 `160`、16k 为 `320`） |
| 音频 | `audio.output.chunk` | 校验、缓存并流式播放 `pcm`（Base64），更新 `releaseCuts` |
| 音频 | `audio.output.end` | 标记服务端合成下发结束（`status`、`samples`），**继续播完本地缓存后**上报 `state="completed"` |
| 播放控制 | `playback.command` | 执行 `operation`（`pause` / `resume` / `cancel`），并在 **2 秒内**回执 `playback.report` |
| 业务状态 | `agent.state` | 展示 Agent 状态：`listening` / `waiting` / `speaking` |
| 交互通知 | `interaction.action` | 仅作 UI 状态/动作通知展示（`STOP` / `RESUME` / `BACKCHANNEL`，携带 `responseId` / `turnId`），**只按 `playback.command` 操作播放器** |
| 错误 | `error` | 按 `error.fatal` 布尔值决定继续会话或清理结束 |

---

## 6. 暂停、恢复、取消与平滑收尾（`server-release-plan-v1`）

1. 按 `responseId` 保存原始 PCM、当前播放头位置及 `releaseCuts`（新分片覆盖重叠区域）。
2. 收到 `playback.command` 的 `pause` 或 `cancel` 时，按当前播放头查出保留尾音采样数（最多 `maxReleaseSamples`，只取已收到但尚未播放的采样）。
3. 将 `fadeGains` 线性插值拉伸覆盖整段尾音（末点衰减至 `0`），并在尾音后追加 `silenceSamples` 个零采样（最长 80ms 淡出尾音 + 20ms 静音）。
4. 收尾波形仍须如实回传至 `audio.input.playbackReferencePcm`；`playedSamples` **只累计消耗的原始语音采样**，不计入额外补的 `silenceSamples` 静音采样。
5. `pause` 保留尾音后的未播缓存；收到 `resume` 时从尾音消耗后的原始位置继续，用反向 `fadeGains` 在 `maxReleaseSamples` 内平滑渐入，**不得从头重播**。
6. `cancel` 永久丢弃剩余未播缓存；收尾完成后发送对应 `playback.report`。
7. 新响应须等旧响应自然播完或收尾结束后接替，**禁止多条响应叠播**。

---

## 7. 系统限制与核心错误码

- **普通文本消息上限**：`131072` 字节（128 KiB）
- **`session.configure` 消息上限**：`1411072` 字节
- **最大未确认输入帧**：`16` 帧
- **单次会话默认时长上限**：`3600000` ms（60 分钟）
- **核心错误码**：
  `INVALID_ARGUMENT`、`INVALID_STATE`、`INVALID_AUDIO_FRAME`、`INPUT_BACKPRESSURE`、`PLAYBACK_PROTOCOL_ERROR`、`INIT_TIMEOUT`、`SPEAKER_REGISTRATION_FAILED`、`RESPONSE_GENERATION_FAILED`、`RESPONSE_AUDIO_FAILED`、`TOOL_EXECUTION_FAILED`、`UPSTREAM_UNAVAILABLE`、`CAPACITY_EXCEEDED`、`INTERNAL_ERROR`。

---

## 8. 快速接入代码示例

### 8.1 cURL / `websocat`

```bash
# Taiyi Live Flash（如需高阶推理将 model 改为 taiyi-live-pro）
websocat "wss://platform.zhivita.com/v1/realtime?model=taiyi-live-flash" \
  -H "Authorization: Bearer sk-zv-live-YOUR_API_KEY"
```

### 8.2 Python（服务端直连 `websockets`）

```python
import asyncio
import base64
import json
import os
import websockets

API_KEY = os.environ["ZHIVITA_API_KEY"]
HEADERS = {"Authorization": f"Bearer {API_KEY}"}


async def main():
    # model 可选 "taiyi-live-flash" 或 "taiyi-live-pro"
    uri = "wss://platform.zhivita.com/v1/realtime?model=taiyi-live-flash"
    async with websockets.connect(uri, additional_headers=HEADERS, max_size=2 * 1024 * 1024) as ws:
        created = json.loads(await ws.recv())
        print("created:", created["sessionId"])

        # 收到 session.created 后 10 秒内发送 session.configure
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

        # 16kHz 下每 160ms 单轨 2560 采样（5120B）；8kHz 下每 160ms 单轨 1280 采样（2560B）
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
                # 收到 pause / resume / cancel 命令须在 2 秒内关联 commandId 回执 playback.report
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

            elif evt_type in ("session.hangup", "error"):
                print(evt_type, evt)
                break


if __name__ == "__main__":
    asyncio.run(main())
```

### 8.3 JavaScript（浏览器端 60s 短期令牌接入）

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
      mode: 'standard', // 'standard' | 'native_audio'
      sample_rate: 16000, // 8000 | 16000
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
    // 通话期间每 160ms 连续发送双轨 audio.input（结合 audio.input.ack 控制未确认帧 <= 16）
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
  } else if (msg.type === 'session.hangup') {
    console.log('server hangup:', msg.reason, msg.turnId, msg.responseId);
  }
};
```
