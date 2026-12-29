# ZhiVita PaaS Skills

面向 AI 编程智能体（Claude Code、Cursor、Codex、Antigravity、Windsurf、Cline、WorkBuddy 等）的 **[ZhiVita AI 开放平台](https://platform.zhivita.com)** 官方开发者 Skills 仓库。

安装后，你的 AI 编程助手将自动掌握 ZhiVita PaaS 全部实时语音交互（Taiyi Live）、全双工话轮控制（FDTC）、流式 ASR / TTS、声音克隆、太一（Taiyi Jev）0-Decode 决策评估模型及外呼辅助判别接口的精确协议规范、统一错误信封、防坑守则与多语言（cURL / Python / Node.js / Java）接入代码。

---

## 快速安装

### 一键复制给 AI 编程助手（推荐新手起步）

直接复制以下提示词发送给 Claude Code、Cursor、Codex、WorkBuddy 或 Antigravity，AI 将在当前项目内安装本 Skill（避免全局目录沙箱拦截）、用文字指引配置 API Key 并带你在本地跑通第一次最小调用：

```text
请执行 npx -y skills add zhivita/zhivita-paas-skills -y（https://github.com/zhivita/zhivita-paas-skills）在当前项目安装 ZhiVita 开放平台官方 Skill。读取规范后，若本地尚未配置 ZHIVITA_API_KEY，请仅用文字指引我自行前往控制台（https://platform.zhivita.com/api-keys）创建并填入本地环境变量或 .env（无需自动操作我的浏览器，也无需我把密钥发到对话中），随后询问我想体验的接口并带我跑通一次最小调用。
```

### 方式一：通过 `skills` CLI 命令行安装

支持自动识别并安装到 Claude Code、Cursor、Codex、Antigravity、Windsurf、Cline、GitHub Copilot、OpenCode 等主流 Agent：

```bash
# 安装到当前项目（推荐在开启工作区文件沙箱的 Agent 中使用，写入项目 .agents/skills/）
npx -y skills add zhivita/zhivita-paas-skills -y

# 或在终端手动全局安装（对本机所有项目生效）
npx -y skills add zhivita/zhivita-paas-skills -g -y
```

### 方式二：Claude Code Plugin 安装

```text
/plugin marketplace add zhivita/zhivita-paas-skills
/plugin install zhivita-paas-skills
```

### 方式三：手动克隆安装

将 `skills/zhivita-api` 复制或软链接至全局 `~/.agents/skills/`（或项目的 `.agents/skills/`、`.claude/skills/`）目录：

```bash
git clone https://github.com/zhivita/zhivita-paas-skills.git
mkdir -p ~/.agents/skills
cp -R zhivita-paas-skills/skills/zhivita-api ~/.agents/skills/
```

---

## 包含的 Skill 与接口覆盖范围

当前包含核心开发者文档技能 **`zhivita-api`**（[`skills/zhivita-api/SKILL.md`](skills/zhivita-api/SKILL.md)），采用按需渐进式加载（Progressive Disclosure）组织完整协议参考文档：

| 简称 | 产品 / 能力 | 模型代码 (`code`) | 协议与端点 | 标准定价 | 参考文档 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| — | **API Key 鉴权、统一错误信封与目录总览** | — | `Authorization: Bearer sk-zv-live-*`<br>`X-Request-Id` 全链路透传 | — | [`auth-and-catalog.md`](skills/zhivita-api/references/auth-and-catalog.md) |
| `LIVEFLASH` | **Taiyi Live Flash**<br>全双工实时语音 · 极速响应 | `taiyi-live-flash` | `WSS /v1/realtime?model=taiyi-live-flash` | ¥0.200 / 分钟（按秒计费） | [`realtime-taiyi-live.md`](skills/zhivita-api/references/realtime-taiyi-live.md) |
| `LIVEPRO` | **Taiyi Live Pro**<br>全双工实时语音 · 高阶智能 | `taiyi-live-pro` | `WSS /v1/realtime?model=taiyi-live-pro` | ¥0.300 / 分钟（按秒计费） | [`realtime-taiyi-live.md`](skills/zhivita-api/references/realtime-taiyi-live.md) |
| `FDTC` | **Full-Duplex Turn Control (FDTC)**<br>全双工对话交互控制 | `zhivita-tcm-v2` | `WSS /v1/tcm/listen` | ¥0.100 ~ ¥0.115 / 分钟（按秒计费） | [`tcm-turn-control.md`](skills/zhivita-api/references/tcm-turn-control.md) |
| `ASR` | **ASR 实时语音识别**<br>流式转写 · 声纹锁定 · 热词增强 | `taiyi-asr` | `WSS /v1/audio/asr/stream` | ¥0.015 / 分钟（按秒计费） | [`asr-streaming.md`](skills/zhivita-api/references/asr-streaming.md) |
| `TTS` | **TTS 实时语音合成 + 声音克隆**<br>多轮复用 · 实时打断 · 在线克隆 | `taiyi-tts` | `WSS /v1/audio/tts/stream`<br>`GET/POST /v1/audio/tts/voices` | ¥2.00 / 万字 | [`tts-and-voice-cloning.md`](skills/zhivita-api/references/tts-and-voice-cloning.md) |
| `JEV` | **Taiyi Jev (System One)**<br>太一 0-Decode 文本决策评估大模型 | `taiyi-jev-pro` | `POST /v1/systemone` | ¥0.500 / 百万输入 Tokens（输出免费） | [`systemone-taiyi-jev.md`](skills/zhivita-api/references/systemone-taiyi-jev.md) |
| `GEND` | **Gender Recognition**<br>说话人音频性别识别 | `taiyi-gender-detect` | `POST /v1/gender` | ¥5.000 / 千次 | [`gender-detection.md`](skills/zhivita-api/references/gender-detection.md) |
| `VMD` | **Voice Assistant Detection**<br>外呼 AI 语音助手 / 真人识别 | `taiyi-voice-assistant-detect` | `POST /v1/voice-assistant/classification` | ¥5.000 / 千次 | [`voice-assistant-detection.md`](skills/zhivita-api/references/voice-assistant-detection.md) |
| `EMBEDAUDIO`<br>`JEVAUDIO` | **即将上线模型预览**<br>多模态向量 & 原生多模态语音决策 | `taiyi-audio-embedding`<br>`taiyi-audio-jev` | `POST /v1/embeddings`<br>`POST /v1/audio/chat/completions` | 暂定 | [`upcoming-apis.md`](skills/zhivita-api/references/upcoming-apis.md) |

---

## 前置准备

1. 登录 [ZhiVita AI 开放平台控制台](https://platform.zhivita.com/dashboard)，进入 **调用管理 -> API Key**（`https://platform.zhivita.com/api-keys`）创建密钥（格式为 `sk-zv-live-...`）。
2. 在服务端开发环境中配置环境变量：

```bash
export ZHIVITA_API_KEY="sk-zv-live-YOUR_API_KEY"
```

3. 快速验证调用（以 `Taiyi Jev` 决策模型为例）：

```bash
curl -sS -X POST "https://platform.zhivita.com/v1/systemone" \
  -H "Authorization: Bearer ${ZHIVITA_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "taiyi-jev-pro",
    "state": "客服: 请问需要帮您转接人工专员吗？\n客户: 好的，麻烦帮我转一下人工。",
    "questions": {
      "transfer_human": {
        "type": "noul",
        "instructions": "判断客户是否明确要求转接人工客服"
      }
    }
  }'
```

---

## 提示词示例（Example Prompts）

安装本 Skill 后，可以直接向 AI 编程助手提出如下开发任务：

- *“帮我用 Python `websockets` 接入 ZhiVita `taiyi-live-flash` 实时语音接口，支持 16kHz 双轨 `160ms` 节拍音频推流、`audio.input.ack` 16 帧背压控制、`opening.uninterruptible` 开场白保护提示和 `playback.command` 2 秒内回执。”*
- *“基于 ZhiVita FDTC（`/v1/tcm/listen`）+ 自建大模型 + ZhiVita 流式 TTS（`/v1/audio/tts/stream`）写一个支持实时打断（`STOP` -> `CancelTurn`）的全双工语音对话服务。”*
- *“用 ZhiVita System One（`POST /v1/systemone`，模型 `taiyi-jev-pro`）实现外呼客户单轮多标签意图识别（`multi_label`）、加微状态 NOTA 单选（`choice` + `allow_none`）、RAG 文档相关性打分（`score`）与实时打断判定（`noul`）。”*
- *“写一个外呼接通前 2 轮的前置检测模块：同时调用 ZhiVita 语音助手识别接口判断是否为 AI 秘书代接，并调用性别识别接口读取 `gender` 与 `confidence` 决定称呼先生还是女士。”*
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

- [x] **Phase 1 (`v0.1.0` ~ `v0.2.3`)**：全量开放平台 HTTP & WebSocket 接口协议文档、首次接入引导 SOP、统一 `snake_case` 响应与错误信封规范、防坑约束与多语言生产级接入示例 Skills
- [ ] **Phase 2**：官方开放平台开发者 CLI 工具与对应操作 Skills
- [ ] **Phase 3**：官方 ZhiVita MCP Server 集成

---

## 相关链接与支持

- **控制台工作台**：https://platform.zhivita.com/dashboard
- **开发者文档**：https://platform.zhivita.com/docs
- **模型广场**：https://platform.zhivita.com/models
- **在线体验 Playground**：https://platform.zhivita.com/playground
- **技术支持**：platform@zhivita.com
- **许可证**：[MIT](LICENSE)
