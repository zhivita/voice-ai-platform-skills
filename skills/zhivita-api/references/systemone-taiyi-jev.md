# 决策模型 API 文档（System One API / `taiyi-jev-pro`）

## 模型简介

本模型是一款专为语音对话中的业务判别、路由与评分任务打造的轻量化 **0-Decode 专用模型**，深度适配真实语音对话与智能客服多轮对话场景。

决策模型直接通过 **System One API** 在单次前向推理中输出业务代码可直接消费的**结构化校准概率结果**——**毫秒级响应、仅按输入计费（输出免费）**；同时**完全兼容标准 System One 接口范式**，支持已有业务无痛迁移，并针对原始 JEV **System One 协议**缺少“以上都不对”选项和大候选集吃力的问题，模型原生补齐了 **NOTA（以上都不对）** 与 **大候选集自动粗排**的能力。

## 为什么选择决策模型？

| 对比维度 | 决策模型（System One） | 通用大模型（Chat LLM） | 传统小模型（BERT / 规则） |
| :--- | :--- | :--- | :--- |
| **典型延迟** | **40–60 ms**（单维）/ **~120 ms**（8 候选多标签） | 500 ms – 5s+ | 10–30 ms |
| **成本与计费** | **仅按输入计费、输出免费** | 输出贵 3–4×，需为格式/解释付费 | 需长期养多套常驻实例与标注成本 |
| **输出与概率** | **100% 合法 JSON + 底层校准概率**，自由卡阈值 | 易格式漂移/幻觉标签，置信度不可信 | 输出固定，跨场景难校准、难泛化 |
| **架构维护成本** | **一套底座 + 统一接口，强泛化** | 单轮多维需拼长 Prompt 或多次往返 | 每个模型需要单独训练 |

## 核心优势

- **极速低价：0-Decode 毫秒响应，纯输入计费（输出 ¥0）**：不生成多余自由文本，单次前向直接输出分布，轻松满足全双工实时通话 SLA；仅按输入 Token 计费（参考价 ¥0.50 / 百万输入 Token，单次单维判别约 **¥0.0001**），无输出 Token 与 JSON 冗余开销，账单线性可预期。
- **兼容 System One 标准，业务无痛迁移**：完整兼容标准 System One API 协议与 `noul` / `choice` / `score` 三大经典原语，已有 System One / JEV 接入方**只需切换服务地址与模型名即可平滑迁移**，零业务重构成本；同一份上下文支持混用多原语并发评估，大幅减少往返延迟。
- **原生 NOTA，解决原始 JEV“被迫硬选”的核心缺陷**：原始 JEV 与常规封闭式决策模型在面对闲聊、未表态或无匹配选项时缺乏原生拒识能力，极易被迫“硬选一个”造成高误报与脏槽位污染（人工拼凑“其他”选项又会破坏概率校准）。本模型**原生内置 NOTA（None of the Above）能力**：`choice` 开启 `allow_none: true` 即可启用底层原生校准 NOTA，证据不足直接返回 `null`；`multi_label` 经海量真实空命中与硬负例专项校准，无匹配时干净返回空列表 `[]`，且各候选独立校准、**增删或调换候选顺序零干扰**。
- **内置免费语义粗排，百级大候选集开箱即用**：面向几十至上百个业务意图或 Agent 工具，接口**自动免费完成领域精调语义初筛 + 精排**，既保召回又直接帮业务省下多余精排 Token 费用。
- **深度适配中文实时语音与客服链路**：针对真实电话外呼与智能客服专项打磨，天然抗无标点、碎片断句与 ASR 识别噪声，可直接扛起**有效打断判定、话轮完整性、预生成回复复用、告别防误挂**等高实时语音卡点。

## 核心能力：四大决策原语

完全兼容标准 System One 三大原语，并原生扩展支持 `allow_none`（NOTA）与开放多标签 `multi_label`：

| 决策原语 | 能力定位 | 核心说明与典型用途 |
| :--- | :--- | :--- |
| `noul` | 是非判断 | 评估单个条件是否成立，返回 `[0, 1]` 校准概率，支持自定义单/双阈值。适用于**单意图识别判定**（如转人工、退款或特定诉求）、实时语音打断检测、流式话轮完整性、ASR 回复复用与合规门控。 |
| `choice` | 分类单选 | 从 2~26 个互斥选项中选出最优结果并输出完整概率分布；**原生支持 `allow_none`（NOTA）兜底和免费 `top_k` 粗排**，防止误分类与脏槽位。适用于模型路由、工单路由、动态变量枚举与对话流程跳转。 |
| `score` | 有序评分 | 按 2~10 档有序标准打分，同时返回期望分与归一化分（`[0, 1]`），支持连续排序与跨题比较。适用于 RAG 文档相关性精排、客户意向强度与风险分级。 |
| **`multi_label`** | 多标签筛选 | **专为开放多标签与大候选集打造**：支持单轮多命中与**原生空集拒识**，各候选独立精准校准（换序/增删零干扰），内置大候选集**免费自动语义粗排（`top_k`）**。适用于单轮多意图识别、多值实体提取与 Function Calling 工具路由。 |

## 开放模型规格

当前正式开放旗舰主力版 `pro`，同时为轻量高速与均衡档位预留版本演进空间：

| 模型档位 | 模型标识 | 状态 | 定位与推荐场景 |
| :--- | :--- | :--- | :--- |
| `pro` | `taiyi-jev-pro`（默认） | **已开放** | **旗舰主力版**：兼顾高精度、复杂语境理解与毫秒级响应，全面覆盖多意图与动态实体识别（`multi_label`）、复杂工单/流程路由、RAG 文档精排、Agent 工具选择及实时语音判别。 |
| `lite` | 待定 | 待定（敬请期待） | **均衡版**：面向中等参数规模与常规高频在线业务。 |
| `mini` | 待定 | 待定（敬请期待） | **极速版**：面向极致低延迟、超高并发的实时语音控制与单点门控链路。 |

## 基础规格与鉴权

| 规格项 | 说明 |
| :--- | :--- |
| 接口地址 | `POST https://platform.zhivita.com/v1/systemone` |
| 鉴权方式 | Bearer Token：`Authorization: Bearer <API_KEY>`（可选传入 `X-Request-Id`） |
| 当前开放模型 | `taiyi-jev-pro`（默认，旗舰主力版）；`lite` / `mini` 待定 |
| 接口协议 | **System One API**，同步返回顶层扁平结构化 JSON（无 `code: 0` 外壳，不支持流式输出） |
| 典型延迟 | 单维判别（`noul` / `choice`）约 **40–60 ms**；8 候选 `multi_label` 约 **120 ms** |
| 计费方式 | **纯输入 Token 计费，输出 Token 免费（¥0）**；标准单价 **¥0.500 / 百万输入 Tokens**（含大候选集免费语义粗排） |
| 支持输入 | 纯文本、ASR 转写文本、结构化 JSON 对象或数组（暂不支持图片、音频、视频等多模态输入） |
| 上下文长度 | 最大支持 **4K tokens**（`4096 tokens`） |

---

## 工作方式

System One API 通过 `state`（共享待评估内容）和 `questions`（评估问题集合）描述一次决策评估任务，并在 HTTP `200` 响应的顶层 `predictions` 中按问题 ID 返回结构化概率判断结果。

核心顶层请求参数：

| 参数 | 说明 |
| :--- | :--- |
| `state` | 待评估内容，可以是纯文本（如多轮通话记录、流式 ASR 文本、文档正文）或结构化 JSON 对象/数组。所有问题共享同一份 `state`。**不要将判定规则或输出格式要求混入 `state`。** |
| `questions` | 评估问题集合（以自定义问题 ID 为键的非空对象）。每道问题定义一个判断维度，包括问题类型、判断指令与判定标准。 |
| `top_k` | 可选。全局设置 `multi_label` 与 `choice` 问题的语义初筛召回上限；未传时 `multi_label` 默认 `7`，`choice` 在小候选集（≤26/25）下全量评估、超出上限时自动初筛至 `26`（开启 `allow_none` 时为 `25`）。 |
| `model` | 可选。指定模型名称，默认为 `"taiyi-jev-pro"`（后续将陆续开放 `"taiyi-jev-lite"` 与 `"taiyi-jev-mini"` 档位）；传入不支持的模型名时返回 `HTTP 400`（`invalid_parameter_value`）。 |

### 为什么提供扩展原语 `multi_label`？

- **支持多命中与零命中**：单轮可同时召回多个符合条件的候选；若均不匹配则自然返回空集 `[]`，避免强行归类。
- **候选池 Peer-Aware 对比**：评估每个候选时会结合同池其余候选做相对辨析，显著降低语义相近意图间的误触发。
- **大候选集自动初筛**：候选数量超出 `top_k` 时自动执行语义粗排后再精排，无需业务侧手动裁剪候选集，兼顾召回与延迟。
- **分数全透明，阈值自控**：返回每个进入精排候选的独立校准概率（`scores` / `items`），调用方可按业务诉求自定义阈值或取 Top-N。

---

## 典型场景示例

### 场景 1：多意图与动态实体识别（`multi_label`）

```bash
curl -sS "https://platform.zhivita.com/v1/systemone" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ZHIVITA_API_KEY" \
  -H "X-Request-Id: req_01JFX9K2M8P4Q7R1" \
  -d '{
    "model": "taiyi-jev-pro",
    "state": "客服: 您好，这边是某家电品牌官方客服，本月家用中央空调正在做满减活动，最高立减一千五，请问您近期有安装计划吗？\n客户: 我买是打算买，不过是在老家，房子装修好准备装两台，你们那个是一拖几的呀？另外上门安装怎么收费？",
    "questions": {
      "customer_intent_v1": {
        "type": "multi_label",
        "instructions": "识别客户当前轮发言表达的所有业务意图",
        "top_k": 7,
        "criteria": {
          "有购买意向": "客户明确表示有购买、安装或选购家电的计划",
          "询问产品规格": "客户询问产品参数、型号配置、匹数或一拖几等规格信息",
          "询问安装费用": "客户询问上门安装、辅材、拆旧或售后维修是否收费及收费标准",
          "询问门店地址": "客户询问线下门店位置、营业时间或表示想自己到店查看",
          "预约上门测量": "客户希望安排工程师上门勘测、量尺或出设计方案",
          "要求转人工": "客户明确要求转接人工专员或稍后回电沟通",
          "明确拒绝": "客户明确表示不需要、已经买过了或拒绝继续推销"
        }
      }
    }
  }'
```

响应示例（HTTP 200）：

```json
{
  "request_id": "req_01JFX9K2M8P4Q7R1",
  "predictions": {
    "customer_intent_v1": {
      "type": "multi_label",
      "matched": ["有购买意向", "询问产品规格", "询问安装费用"],
      "threshold": 0.34,
      "scores": {
        "有购买意向": 0.95842,
        "询问产品规格": 0.93165,
        "询问安装费用": 0.90418,
        "预约上门测量": 0.07234,
        "询问门店地址": 0.02115,
        "要求转人工": 0.01108,
        "明确拒绝": 0.00426
      },
      "items": [
        {"value": "有购买意向", "score": 0.95842},
        {"value": "询问产品规格", "score": 0.93165},
        {"value": "询问安装费用", "score": 0.90418},
        {"value": "预约上门测量", "score": 0.07234},
        {"value": "询问门店地址", "score": 0.02115},
        {"value": "要求转人工", "score": 0.01108},
        {"value": "明确拒绝", "score": 0.00426}
      ]
    }
  },
  "usage": {
    "prompt_tokens": 1246
  }
}
```

### 场景 2：带兜底拒识的动态槽位枚举（`choice` + `allow_none` NOTA）

将 `allow_none` 设为 `true` 后，模型会自动追加内部兜底项 `__none__`；若客户岔开话题或尚未表态导致兜底项概率最高，则 `value` 返回 `null`，避免强行误填脏槽位：

```bash
curl -sS "https://platform.zhivita.com/v1/systemone" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $ZHIVITA_API_KEY" \
  -d '{
    "state": "客服: 方便加一下您的微信吗？我把最新报价单和门店定位发给您。\n客户: 你们门店周末开门吗？我想先问清楚营业时间。",
    "questions": {
      "wechat_intent_v1": {
        "type": "choice",
        "allow_none": true,
        "instructions": "判断客户在加微沟通中的最新意向状态：",
        "criteria": {
          "agreed": "客户明确同意或认可添加微信",
          "rejected": "客户明确拒绝或不需要添加微信",
          "already_added": "客户表示之前已经加过微信"
        }
      }
    }
  }'
```

响应示例：

```json
{
  "request_id": "req_5b7e1a908c3d4e21b6f4",
  "predictions": {
    "wechat_intent_v1": {
      "type": "choice",
      "value": null,
      "confidence": 0.8735,
      "probs": {
        "agreed": 0.0521,
        "rejected": 0.0613,
        "already_added": 0.0131,
        "__none__": 0.8735
      }
    }
  },
  "usage": {
    "prompt_tokens": 172
  }
}
```

### 场景 3：单意图识别与全双工语音实时控制（`noul`）

#### 3A. 单意图识别（如是否触发“要求转人工”）

```json
{
  "state": "客服: 您好，您咨询的套餐变更业务可以通过手机客户端自助办理，需要我发送操作指引短信给您吗？\n客户: 我手机上弄了半天都没弄明白，别发短信了，直接帮我接你们人工客服说吧。",
  "questions": {
    "intent_transfer_human_v1": {
      "type": "noul",
      "instructions": "判断客户当前轮发言是否命中「要求转人工客服」意图。",
      "criteria": {
        "true": "客户明确提出转人工、找真人客服、让专员回电，或明确拒绝自助指引并要求人工处理",
        "false": "客户未提出转人工诉求，仅咨询业务细节、接受自助引导或表达其他常规问题"
      }
    }
  }
}
```

#### 3B. 文本打断判定（区分真打断 vs 附和语气词）

```json
{
  "state": "客服: 那我帮您看下，您这边是要寄布料，是吗？\n客户: 啊，对啊\n客服正在播报(截至插话点): 好嘞，布料能寄的。那我把您的发货信息记一下，方便后面的同事联系您，\n客户插话: 你们那个价格好像有点贵，我再问问",
  "questions": {
    "valid_interrupt_v1": {
      "type": "noul",
      "instructions": "判断客服正在播报语音时，客户的上述插话是否构成需要立即停播并重新回应的有效打断。",
      "criteria": {
        "true": "客户明确提问、拒绝、更正、表达异议、提供新信息或要求停顿，需要客服立即停止当前播报并回应",
        "false": "客户仅附和（如嗯、好的、对）、语气词、礼貌结束语或无意义语音碎片，无需打断当前播报"
      }
    }
  }
}
```

#### 3C. 流式抢答 ASR 预生成回复复用判定（建议设高阈值 `p_true >= 0.85`）

```json
{
  "state": "上一轮对话: 我跟您核对一下，收货地址是星海市高新区云帆大道88号，对吗？\n先发候选文本(candidate): 你不用写高新区了\n最终识别文本(final): 你不用写高新区了直接写云帆大道88号B座前台就行",
  "questions": {
    "asr_reuse_v1": {
      "type": "noul",
      "instructions": "判断客户最终识别文本(final)与先发候选文本(candidate)的核心意图和关键信息是否完全一致，从而可以直接复用针对 candidate 已生成的回复而无需重新生成。"
    }
  }
}
```

### 场景 4：RAG 知识文档相关性精排（`score`）

```json
{
  "state": "用户查询(Query): 我在国外出差期间因为航班延误产生的酒店住宿费，能走公司差旅报销吗？\n候选知识文档(Document):\n《员工国内及海外差旅管理办法（2026修订版）》第四章 第12条 不可抗力与行程变更：员工因公出差期间，如遇恶劣天气、航空管制或承运方机械故障导致航班取消或延误超过 4 小时，由此产生的额外机场餐饮费及就近经济型酒店住宿费（单晚不超过目的地住宿标准上限的 120%），可凭航空公司出具的书面延误证明与正规发票实报实销；如因个人原因误机改签所产生的费用，由员工自行承担。",
  "questions": {
    "doc_relevance_v1": {
      "type": "score",
      "instructions": "按相关性从低到高评估该候选知识文档对回答用户查询的帮助程度（0=不相关，1=弱相关，2=中度相关，3=高度相关）。",
      "criteria": [
        "0: 完全不相关，无法回答用户查询或属于错误主题",
        "1: 弱相关，仅涉及相近领域或部分关键词但不能直接解答",
        "2: 中度相关，包含有帮助的参考信息但不够完整直接",
        "3: 高度相关，直接准确回答用户查询"
      ]
    }
  }
}
```

响应示例：

```json
{
  "request_id": "req_7a1d4c892e5b4f038b61",
  "predictions": {
    "doc_relevance_v1": {
      "type": "score",
      "value": "3",
      "expected_level": 2.7835,
      "normalized_score": 0.927833,
      "probs": {
        "0": 0.0085,
        "1": 0.0245,
        "2": 0.142,
        "3": 0.825
      }
    }
  },
  "usage": {
    "prompt_tokens": 312
  }
}
```

### 场景 5：Function Calling 工具调用路由（`multi_label`）

```json
{
  "state": "客服: 您好，请问您预约周六下午两点到市中心门店试驾可以吗？\n[历史已调用工具] query_store_schedule({\"store\": \"市中心门店\"})\n[工具返回] {\"available_slots\": [\"周六14:00\", \"周日10:00\"]}\n客户(当前轮): 周六下午没空，改成周日上午十点吧，另外把门店地址短信发我一下",
  "questions": {
    "tool_router_v1": {
      "type": "multi_label",
      "instructions": "结合历史工具调用记录与当前轮客户诉求，判断当前轮需要触发哪些业务工具",
      "criteria": {
        "query_store_schedule": "query_store_schedule: 查询门店可预约时段 (参数: store)",
        "book_test_drive": "book_test_drive: 确认并创建客户试驾预约记录 (参数: store, time_slot)",
        "send_store_sms": "send_store_sms: 向客户手机号发送门店地址与导航短信 (参数: store)",
        "transfer_human": "transfer_human: 客户强烈要求人工客服或触发投诉升级时转人工 (参数: reason)"
      }
    }
  }
}
```

### 场景 6：同一请求多题并行组合决策（Python & JavaScript）

建议单次请求总评估条目控制在 `10 ~ 15` 条以内；若某题依赖另一题结果则拆为串行请求。

#### Python

```python
import os
import requests

resp = requests.post(
    "https://platform.zhivita.com/v1/systemone",
    headers={
        "Authorization": f"Bearer {os.environ['ZHIVITA_API_KEY']}",
        "Content-Type": "application/json",
    },
    json={
        "model": "taiyi-jev-pro",
        "state": (
            "客服: 您好，这边是某新能源品牌顾问，看到您之前关注过新款 S6 车型，这周末门店有试驾专场，方便加个微信把试驾礼遇和地址发您吗？\n"
            "客户: S6 现在置换补贴有多少？周末我正好有空可以去看看，你加我这个手机号微信就行。"
        ),
        "questions": {
            "customer_intents_v1": {
                "type": "multi_label",
                "instructions": "识别客户当前轮表达的所有业务意图",
                "criteria": {
                    "咨询置换补贴": "咨询购车置换补贴、金融政策或价格优惠",
                    "预约到店试驾": "表达到店看车或预约试驾的意向",
                    "要求稍后回电": "要求换个时间再回电联系",
                    "明确拒绝": "明确表示没兴趣或拒绝继续沟通",
                },
            },
            "wechat_intent_v1": {
                "type": "choice",
                "allow_none": True,
                "instructions": "判断客户在加微沟通中的最新意向状态：",
                "criteria": {
                    "agreed": "客户明确同意或认可添加微信",
                    "rejected": "客户明确拒绝或不需要添加微信",
                    "already_added": "客户表示之前已经加过微信",
                },
            },
            "purchase_intent_v1": {
                "type": "score",
                "instructions": "评估客户当前的购车意向强度",
                "criteria": [
                    "0: 无购车意向或明确拒绝",
                    "1: 仅简单了解，处于观望阶段",
                    "2: 明确感兴趣，咨询政策或愿意到店试驾",
                    "3: 明确计划近期下单或锁单",
                ],
            },
            "needs_advisor_contact_v1": {
                "type": "noul",
                "instructions": "客户是否表达了明确跟进意向或政策咨询需求，需要安排人工顾问重点跟进？",
                "criteria": {
                    "true": "客户主动咨询补贴/价格/试驾细节，或同意加微/预约到店，具备高转化跟进价值",
                    "false": "客户无明显兴趣、拒绝联系或仅做礼貌敷衍，无需人工重点跟进",
                },
            },
        },
    },
    timeout=30,
)
resp.raise_for_status()
data = resp.json()
print("request_id:", data.get("request_id"))
print("predictions:", data["predictions"])
print("prompt_tokens:", (data.get("usage") or {}).get("prompt_tokens"))
```

#### JavaScript (`fetch`)

```javascript
const res = await fetch('https://platform.zhivita.com/v1/systemone', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.ZHIVITA_API_KEY}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    model: 'taiyi-jev-pro',
    state:
      '客服: 您好，这边是某新能源品牌顾问，看到您之前关注过新款 S6 车型，这周末门店有试驾专场，方便加个微信把试驾礼遇和地址发您吗？\n' +
      '客户: S6 现在置换补贴有多少？周末我正好有空可以去看看，你加我这个手机号微信就行。',
    questions: {
      customer_intents_v1: {
        type: 'multi_label',
        instructions: '识别客户当前轮表达的所有业务意图',
        criteria: {
          咨询置换补贴: '咨询购车置换补贴、金融政策或价格优惠',
          预约到店试驾: '表达到店看车或预约试驾的意向',
          要求稍后回电: '要求换个时间再回电联系',
          明确拒绝: '明确表示没兴趣或拒绝继续沟通',
        },
      },
      wechat_intent_v1: {
        type: 'choice',
        allow_none: true,
        instructions: '判断客户在加微沟通中的最新意向状态：',
        criteria: {
          agreed: '客户明确同意或认可添加微信',
          rejected: '客户明确拒绝或不需要添加微信',
          already_added: '客户表示之前已经加过微信',
        },
      },
    },
  }),
});
const data = await res.json();
if (res.ok && data.predictions) {
  console.log('request_id:', data.request_id);
  console.log('predictions:', data.predictions);
  console.log('prompt_tokens:', data.usage?.prompt_tokens);
} else {
  console.error('error:', data.error, 'request_id:', data.request_id);
}
```

---

## API 完整参数参考

`POST https://platform.zhivita.com/v1/systemone`

### 请求体顶层参数

| 参数名 | 类型 | 必选 | 说明 |
| :--- | :--- | :---: | :--- |
| `model` | string | 否 | 默认 `"taiyi-jev-pro"`（后续陆续开放 `"taiyi-jev-lite"` / `"taiyi-jev-mini"`）；传入非支持模型名返回 `HTTP 400`（`invalid_parameter_value`，`param: "model"`）。 |
| `state` | string / object / array | 是 | 待评估的共享客观上下文；非字符串自动序列化为结构化文本。缺失返回 `HTTP 400`（`missing_required_parameter`）。 |
| `questions` | object | 是 | 非空对象，键为自定义问题 ID（仅用于关联结果，不参与推理），值为单题配置对象。 |
| `top_k` | integer | 否 | 全局覆盖 `multi_label` 与 `choice` 语义初筛召回上限（正整数；`choice` 触发时须在 `[2, 26]`，开启 `allow_none` 为 `[1, 25]`）。未传时 `multi_label` 回退至单题 `top_k` 或默认 `7`；`choice` 回退至单题 `top_k`，均未传且候选超 `26/25` 上限时自动初筛至 `26/25`，未超上限则全量评估。 |

### 问题配置对象字段

| 字段名 | 适用题型 | 类型 / 必选 | 说明与约束 |
| :--- | :--- | :--- | :--- |
| `type` | 全部 | string / 否 | 可选值：`noul`（兼容别名 `bool`）、`choice`（默认值）、`score`、`multi_label`。 |
| `instructions` | 全部 | string / 否 | 定义判断目标与口径；线上场景建议显式填写清晰中文指令。 |
| `criteria` | 全部 | 见说明 | • `noul`（可选）：`{"true": "...", "false": "..."}`<br>• `choice`（必选）：支持 `{"选项ID": "说明"}`、`["选项A", "选项B"]` 或 `[{"value": "选项ID", "description": "说明"}]`；支持超 26 项大候选集（配合 `top_k` 初筛），精排有效总选项数（含 `__none__`）须在 `[2, 26]`<br>• `score`（必选）：按程度由低到高排列的 `2..10` 项字符串数组或键可数值排序的对象<br>• `multi_label`（必选）：支持 `{"选项名": "判定描述"}`（推荐）、`[{"value": "选项名", "description": "判定描述"}]` 或 `[["选项名", "判定描述"]]` |
| `allow_none` | 仅 `choice` | boolean / 否 | 默认 `false`。设为 `true` 时自动增加内部兜底项 `__none__`（始终保留不被 `top_k` 裁掉），命中兜底项时 `value` 返回 `null`；自定义精排选项上限变为 25 个。 |
| `top_k` | `multi_label` / `choice` | integer / 否 | 单题级语义初筛召回上限（顶层 `top_k` 优先级高于单题）。 |
| `threshold` | `noul` / `multi_label` | number / 否 | 判定阈值（范围 `[0, 1]`）；`noul` 默认 `0.5`，`multi_label` 默认 `0.34`。 |

### 响应体字段（`HTTP 200`）

- 顶层：`request_id`（string）、`predictions`（object）、`usage.prompt_tokens`（integer，计费依据）。
- 单题 `predictions.<qid>`：
  - `noul`：`type` (`"noul"`)、`value` (boolean)、`p_true` (number `[0, 1]`)、`probs` (`{"true": number, "false": number}`)
  - `choice`：`type` (`"choice"`)、`value` (string / `null`)、`confidence` (number `[0, 1]`)、`probs` (object，含 `allow_none` 时的 `"__none__"`)
  - `score`：`type` (`"score"`)、`value` (string `"0".."N-1"`)、`expected_level` (number `[0, N-1]`)、`normalized_score` (number `[0, 1]`)、`probs` (object)
  - `multi_label`：`type` (`"multi_label"`)、`matched` (`string[]`，零命中为 `[]`)、`threshold` (number)、`scores` (object)、`items` (`[{"value", "score"}]`)

### 错误响应（`HTTP 4xx / 5xx`）

所有失败直接返回对应 HTTP 状态码与统一错误信封（绝不返回 `HTTP 200` 包装错误）：

```json
{
  "error": {
    "code": "invalid_parameter_value",
    "type": "invalid_request_error",
    "message": "问题 'q1' 的 type 'multi_choice' 不受支持，允许值为 noul、choice、score、multi_label",
    "param": "questions.q1.type",
    "retryable": false
  },
  "request_id": "req_01JFX9K2M8P4Q7R1"
}
```

| HTTP | `error.type` | `error.code` | 触发场景与 `param` 约定 | `retryable` |
| :---: | :--- | :--- | :--- | :---: |
| `400` | `invalid_request_error` | `missing_required_parameter` | 缺少必填字段 `state` 或 `questions` | `false` |
| `400` | `invalid_request_error` | `invalid_parameter_value` | `model`、`questions`、`type`、`top_k`、`threshold` 或 `criteria` 取值/数量非法（如 `param: "questions.q1.type"`） | `false` |
| `400` | `invalid_request_error` | `context_length_exceeded` | 渲染后输入超过 `4096 tokens` 上限（`param: "state"`） | `false` |
| `500` | `server_error` | `inference_error` | 模型推理内部异常（`param: null`） | `true` |
| `503` | `server_error` | `engine_overloaded` | 推理队列繁忙或超时保护（`param: null`） | `true` |

---

## 使用限制与工程最佳实践

- **职责边界**：System One API 仅返回结构化校准概率判断结果，不生成面向终端用户的自然语言回复话术。
- **上下文窗口管理**：单次请求中 `state` 与单题渲染后的总长度上限为 **`4096 tokens`**；长多轮通话建议保留最近关键轮次（如近 `6 ~ 8` 轮）。
- **正确理解校准概率与双阈值策略**：对于 `noul`，`p_true` 接近 `0.5` 代表模型证据不足/不确定，而非“程度中等”。对误判敏感的高风险门控（如流式抢答 ASR 预生成回复复用），建议采用**上下双阈值**（如 `p_true >= 0.85` 放行复用、中间灰区走保守重算）。
- **单题单一有序维度原则**：`score` 每道题只评估一个有序维度；跨不同档位数量（如 4 档题 vs 10 档题）横向比较或统一设阈值时，请使用 `normalized_score`（`[0, 1]`）而非 `expected_level`。
