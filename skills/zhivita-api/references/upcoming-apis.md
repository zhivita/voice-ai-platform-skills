# 即将上线模型与接口预览（Upcoming APIs）

> [!WARNING]
> 以下两款模型在 ZhiVita AI 开放平台模型广场（`https://platform.zhivita.com/models`）当前处于 **「即将上线」** 状态，定价暂定，尚未开放正式生产调用。为生产环境编写业务代码时，请优先使用已正式上线的 8 款接口（例如文本决策使用 `taiyi-jev-pro` `POST /v1/systemone`，原声深度实时交互使用 `Taiyi Live` 的 `mode: "native_audio"`）；仅在用户明确询问新模型规划或做前置接口桩代码设计时参考本页。

---

## 1. Audio & Text Embedding（`EMBEDAUDIO` · 语音与文本多模态向量表征）

- **模型代码**：`taiyi-audio-embedding`
- **职能与模态**：检索 · 语音处理 + 文本处理
- **计费模式**：按 Token 计费（定价暂定）
- **产品说明**：跨语音与文本的统一语义向量表征接口，支持直接用语音片段检索文本知识库，消除同音异义 ASR 转写误差导致的漏召回。
- **规划端点**：`POST https://platform.zhivita.com/v1/embeddings`

### 预览调用示例

```bash
curl -X POST "https://platform.zhivita.com/v1/embeddings" \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "taiyi-audio-embedding",
    "modality": "text",
    "input": "新能源SUV续航里程与试驾预约政策"
  }'
```

---

## 2. Taiyi Audio Jev（`JEVAUDIO` · 太一原生多模态语音大模型）

- **模型代码**：`taiyi-audio-jev`（属 Taiyi 模型系列，与已上线的文本版 `taiyi-jev-pro` 独立定价）
- **职能与模态**：决策 · 语音处理 + 文本处理
- **计费模式**：按 Token 计费（定价暂定）
- **产品说明**：太一原生多模态语音大模型，端到端理解语音情绪、语速犹豫与副语言特征并直接完成对话决策。
- **规划端点**：`POST https://platform.zhivita.com/v1/audio/chat/completions`

### 预览调用示例

```bash
curl -X POST "https://platform.zhivita.com/v1/audio/chat/completions" \
  -H "Authorization: Bearer <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "taiyi-audio-jev",
    "modalities": ["audio", "text"],
    "messages": [
      {
        "role": "user",
        "content": "..."
      }
    ]
  }'
```
