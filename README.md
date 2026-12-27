# ZhiVita PaaS Skills

面向 AI 编程智能体（Claude Code、Cursor、Codex、Antigravity、Windsurf、Cline、WorkBuddy 等）的 **[ZhiVita AI 开放平台](https://platform.zhivita.com)** 官方开发者 Skills 仓库。

安装后，你的 AI 编程助手将自动掌握 ZhiVita PaaS 全部实时语音交互、全双工话轮控制、流式 ASR / TTS、声音克隆、太一（Taiyi）决策评估模型及外呼辅助判别接口的精确协议规范、字段约束、防坑守则与多语言（cURL / Python / JavaScript / Java）接入代码。

---

## 快速安装

### 方式一：通过 `skills` CLI 一键安装（推荐）

支持自动识别并安装到 Claude Code、Cursor、Codex、Antigravity、Windsurf、Cline、GitHub Copilot、OpenCode 等主流 Agent：

```bash
npx skills add zhivita/zhivita-paas-skills
```

### 方式二：Claude Code Plugin 安装

```text
/plugin marketplace add zhivita/zhivita-paas-skills
/plugin install zhivita-paas-skills
```

### 方式三：手动克隆安装

将 `skills/zhivita-api` 复制或软链接至项目的 `.agents/skills/`（或 `.claude/skills/`）目录：

```bash
git clone https://github.com/zhivita/zhivita-paas-skills.git
mkdir -p .agents/skills
cp -R zhivita-paas-skills/skills/zhivita-api .agents/skills/
```

---

## 包含的 Skill 与接口覆盖范围

当前包含核心开发者文档技能 **`zhivita-api`**（[`skills/zhivita-api/SKILL.md`](skills/zhivita-api/SKILL.md)），采用按需渐进式加载（Progressive Disclosure）组织完整协议参考文档：

| 产品 / 能力 | 模型代码 (`code`) | 协议与端点 | 计费方式 | 参考文档 |
| :--- | :--- | :--- | :--- | :--- |
| **API Key 鉴权与目录总览** | — | `Authorization: Bearer sk-zv-live-*`<br>`GET /v1/realtime/models` | — | [`auth-and-catalog.md`](skills/zhivita-api/references/auth-and-catalog.md) |
| **Taiyi Live Flash**<br>全双工实时语音 · 极速响应 | `taiyi-live-flash` | `WSS /v1/realtime?model=taiyi-live-flash` | ¥0.200 / 分钟 | [`realtime-taiyi-live.md`](skills/zhivita-api/references/realtime-taiyi-live.md) |
| **Taiyi Live Pro**<br>全双工实时语音 · 高阶智能 | `taiyi-live-pro` | `WSS /v1/realtime?model=taiyi-live-pro` | ¥0.300 / 分钟 | [`realtime-taiyi-live.md`](skills/zhivita-api/references/realtime-taiyi-live.md) |
| **Full-Duplex Turn Control (TCM)**<br>全双工话轮与交互控制 | `zhivita-tcm-v2` | `WSS /v1/tcm/listen` | ¥0.030 ~ ¥0.045 / 分钟 | [`tcm-turn-control.md`](skills/zhivita-api/references/tcm-turn-control.md) |
| **ASR 实时语音识别**<br>流式转写 · 声纹锁定 · 热词增强 | `taiyi-asr` | `WSS /v1/audio/asr/stream` | ¥0.015 / 分钟 | [`asr-streaming.md`](skills/zhivita-api/references/asr-streaming.md) |
| **TTS 实时语音合成 + 声音克隆**<br>多轮复用 · 实时打断 · 在线克隆 | `taiyi-tts` | `WSS /v1/audio/tts/stream`<br>`GET/POST /v1/audio/tts/voices` | ¥2.00 / 万字 | [`tts-and-voice-cloning.md`](skills/zhivita-api/references/tts-and-voice-cloning.md) |
| **Taiyi Jev (System One)**<br>太一文本决策评估大模型 | `taiyi-jev` | `POST /v1/systemone` | ¥0.500 / 百万 Tokens | [`systemone-taiyi-jev.md`](skills/zhivita-api/references/systemone-taiyi-jev.md) |
| **Gender Recognition**<br>说话人音频性别识别 | `taiyi-gender-detect` | `POST /v1/gender` | ¥5.000 / 千次 | [`gender-detection.md`](skills/zhivita-api/references/gender-detection.md) |
| **Voice Assistant Detection**<br>外呼 AI 语音助手 / 真人识别 | `taiyi-voicemail-detect` | `POST /v1/voice-assistant/classification` | ¥5.000 / 千次 | [`voice-assistant-detection.md`](skills/zhivita-api/references/voice-assistant-detection.md) |
| **即将上线模型预览**<br>多模态向量 & 原生语音大模型 | `taiyi-audio-embedding`<br>`taiyi-audio-jev` | `POST /v1/embeddings`<br>`POST /v1/audio/chat/completions` | 暂定 | [`upcoming-apis.md`](skills/zhivita-api/references/upcoming-apis.md) |

---

## 前置准备

1. 登录 [ZhiVita AI 开放平台控制台](https://platform.zhivita.com/dashboard)，进入 **调用管理 -> API Key**（`https://platform.zhivita.com/api-keys`）创建密钥（格式为 `sk-zv-live-...`）。
2. 在开发环境中配置环境变量：

```bash
export ZHIVITA_API_KEY="sk-zv-live-YOUR_API_KEY"
```

3. 快速验证连通性：

```bash
curl -sS -X GET "https://platform.zhivita.com/v1/realtime/models?model=taiyi-live-flash" \
  -H "Authorization: Bearer ${ZHIVITA_API_KEY}"
```

---

## 提示词示例（Example Prompts）

安装本 Skill 后，可以直接向 AI 编程助手提出如下开发任务：

- *“帮我用 Python `websockets` 接入 ZhiVita `taiyi-live-flash` 实时语音接口，支持 16kHz 双轨音频推流、`audio.input.ack` 16 帧背压控制和 `playback.command` 2 秒内回执。”*
- *“基于 ZhiVita TCM（`/v1/tcm/listen`）+ 自建大模型 + ZhiVita 流式 TTS（`/v1/audio/tts/stream`）写一个支持实时打断（`STOP` -> `CancelTurn`）的全双工语音对话服务。”*
- *“用 ZhiVita System One（`POST /v1/systemone`）实现外呼客户单轮多标签意图识别（`multi_label`）、加微状态单选（`choice` + `allow_none`）与意向强度打分（`score`）并行调用。”*
- *“写一个外呼接通前 2 轮的前置检测模块：同时调用 ZhiVita 语音助手识别接口判断是否为 AI 秘书代接，并调用性别识别接口决定称呼先生还是女士。”*
- *“写一段脚本上传 15 秒参考 WAV 音频克隆 ZhiVita TTS 音色，轮询到 `READY` 后用新音色流式合成语音并保存为 WAV 文件。”*

---

## 仓库结构

```text
zhivita-paas-skills/
├── README.md
├── LICENSE
├── plugin.json                         # Antigravity / Gemini CLI 插件清单
├── .claude-plugin/                     # Claude Code 插件与 Marketplace 清单
│   ├── plugin.json
│   └── marketplace.json
├── assets/
│   └── logo.svg
└── skills/
    └── zhivita-api/
        ├── SKILL.md                    # Skill 主入口：核心防坑规则、架构选型与路由表
        └── references/                 # 完整 HTTP / WebSocket 接口协议与多语言示例
            ├── auth-and-catalog.md
            ├── realtime-taiyi-live.md
            ├── tcm-turn-control.md
            ├── asr-streaming.md
            ├── tts-and-voice-cloning.md
            ├── systemone-taiyi-jev.md
            ├── gender-detection.md
            ├── voice-assistant-detection.md
            └── upcoming-apis.md
```

---

## Roadmap

- [x] **Phase 1 (`v0.1.0`)**：全量开放平台 HTTP & WebSocket 接口协议文档、防坑约束与多语言接入示例 Skills
- [ ] **Phase 2**：官方开发者 CLI 工具与对应操作 Skills
- [ ] **Phase 3**：官方 ZhiVita MCP Server 集成

---

## 相关链接与支持

- **控制台工作台**：https://platform.zhivita.com/dashboard
- **开发者文档**：https://platform.zhivita.com/docs
- **模型广场**：https://platform.zhivita.com/models
- **在线体验 Playground**：https://platform.zhivita.com/playground
- **技术支持**：support@zhivita.com
- **许可证**：[MIT](LICENSE)
