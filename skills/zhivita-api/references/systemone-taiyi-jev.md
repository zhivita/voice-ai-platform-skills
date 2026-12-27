# 决策评估模型接口规范 (`Taiyi Jev` / System One API)

太一决策评估大模型（`taiyi-jev`）通过 `POST /v1/systemone` 接口，将语音对话记录、流式 ASR 文本、知识文档片段或结构化 JSON 上下文直接转换为业务可消费的**经校准结构化概率判断结果**。

- **请求地址**：`POST https://platform.zhivita.com/v1/systemone`
- **请求头**：`Authorization: Bearer <YOUR_API_KEY>`、`Content-Type: application/json`
- **规格约束**：仅支持同步 JSON 响应与纯文本 / JSON 输入；单次请求上下文上限为 **`4096 tokens`**；单次请求支持多问题并行组合评估（建议总评估条目控制在 **`10 ~ 15` 条以内**）。
- **标准定价**：**¥0.500 / 百万 Tokens**（仅在 HTTP 200 且 `code == 0` 时按 `prompt_tokens` 计费）。

---

## 1. 四大决策原语与返回结构

请求通过顶层共享上下文 `state` 与问题字典 `questions` 描述评估任务：

| 问题类型 (`type`) | 决策模式 | `criteria` 约束 | 典型业务场景 | `predictions.<qid>` 核心返回字段 |
| :--- | :--- | :--- | :--- | :--- |
| `noul` | 是非判断（二分类） | 可选 `{ "true": "...", "false": "..." }` | 单意图判定、文本打断检测、流式轮次完整性、ASR 回复复用、条件门控 | `value`（布尔参考值）、`p_true`（`[0, 1]` 校准概率）、`probs` |
| `choice` | 互斥分类单选 | **必选 `2 ~ 26` 项**（含开启 `allow_none: true` 时自动追加的 `__none__`） | 工单/请求路由、动态槽位枚举（`allow_none: true` 兜底拒识）、下一步流程跳转 | `value`（未命中且 `allow_none: true` 时为 `null`）、`confidence`、`probs` |
| `score` | 有序等级评分 | **必选 `2 ~ 10` 项**有序档位（数组或字典） | RAG 文档相关性打分、客户购买意向强度评分、风险等级评估 | `value`、`expected_level`、`normalized_score`（`[0, 1]`）、`probs` |
| `multi_label` | 开放多标签筛选 | **必选**候选字典或数组；可选 `top_k`（默认 `7`） | 单轮多意图识别、多值实体提取、Function Calling 工具初筛路由、动态变量触发 | `matched`（默认命中列表）、`scores`（全量候选分数字典）、`items`（按分数降序 `[{value, score}]`） |

### 顶层与单题字段边界约束

| 字段 | 适用层级 | 约束与最佳实践 |
| :--- | :--- | :--- |
| `state` | 顶层必选 | 字符串、JSON 对象或 JSON 数组；**只放客观事实 / 对话上下文，严禁在 `state` 中混入判定规则或指令** |
| `questions` | 顶层必选 | 非空 JSON 对象：Key 为自定义问题 ID（仅用于映射 `predictions` 结果，**不参与模型推理**），Value 为单题配置 |
| `instructions` | 单题配置 | 当前评估维度的判定指令说明 |
| `criteria` | 单题配置 | 选项/标签/档位的语义判定标准（遵循上表条数限制） |
| `allow_none` | `choice` 专用 | 可选布尔值；设为 `true` 时允许在所有候选均不匹配时返回 `value: null`（计入 26 项上限中的 1 项 `__none__`） |
| `top_k` | 顶层或 `multi_label` | 可选整数，当 `multi_label` 候选数超过 `top_k` 时自动先语义粗排再精排；**优先级：顶层 `top_k` > 单题 `top_k` > 默认 `7`** |

---

## 2. 场景示例一：单轮多意图识别（`multi_label`）

### 请求体

```json
{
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
}
```

### 响应体

```json
{
  "code": 0,
  "request_id": "8f3c2d1e-6b4a-4f92-9a17-3c5e8b2d4a01",
  "info": "success",
  "predictions": {
    "customer_intent_v1": {
      "type": "multi_label",
      "matched": ["有购买意向", "询问产品规格", "询问安装费用"],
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
        { "value": "有购买意向", "score": 0.95842 },
        { "value": "询问产品规格", "score": 0.93165 },
        { "value": "询问安装费用", "score": 0.90418 }
      ]
    }
  },
  "usage": {
    "prompt_tokens": 1246,
    "completion_tokens": 7
  }
}
```

---

## 3. 场景示例二：单次请求四大原语并行组合决策

针对同一份对话上下文 `state` 同时需要多个独立判断维度时，强烈建议合并到同一次请求的 `questions` 中并行评估，可显著降低端到端延迟并共享上下文编码：

### cURL

```bash
curl -sS -X POST "https://platform.zhivita.com/v1/systemone" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${ZHIVITA_API_KEY}" \
  -d '{
    "state": "客服: 您好，看到您之前关注过新款 S6 车型，这周末门店有试驾专场，方便加个微信把试驾礼遇和地址发您吗？\n客户: S6 现在置换补贴有多少？周末我正好有空可以去看看，你加我这个手机号微信就行。",
    "questions": {
      "customer_intents_v1": {
        "type": "multi_label",
        "instructions": "识别客户当前轮发言表达的所有业务意图",
        "criteria": {
          "咨询置换补贴": "咨询购车置换补贴、金融政策或价格优惠",
          "预约到店试驾": "表达到店看车或预约试驾的意向",
          "要求稍后回电": "要求换个时间再回电联系",
          "明确拒绝": "明确表示没兴趣或拒绝继续沟通"
        }
      },
      "wechat_intent_v1": {
        "type": "choice",
        "allow_none": true,
        "instructions": "判断客户在加微沟通中的最新意向状态：",
        "criteria": {
          "agreed": "客户明确同意或认可添加微信",
          "rejected": "客户明确拒绝或不需要添加微信",
          "already_added": "客户表示之前已经加过微信"
        }
      },
      "purchase_intent_v1": {
        "type": "score",
        "instructions": "评估客户当前的购车意向强度",
        "criteria": [
          "0: 无购车意向或明确拒绝",
          "1: 仅简单了解，处于观望阶段",
          "2: 明确感兴趣，咨询政策或愿意到店试驾",
          "3: 明确计划近期下单或锁单"
        ]
      },
      "needs_advisor_contact_v1": {
        "type": "noul",
        "instructions": "客户是否表达了明确跟进意向或政策咨询需求，需要安排人工顾问重点跟进？",
        "criteria": {
          "true": "客户主动咨询补贴/价格/试驾细节，或同意加微/预约到店，具备高转化跟进价值",
          "false": "客户无明显兴趣、拒绝联系或仅做礼貌敷衍，无需人工重点跟进"
        }
      }
    }
  }'
```

### Python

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
        "state": (
            "客服: 您好，看到您之前关注过新款 S6 车型，这周末门店有试驾专场，方便加个微信把试驾礼遇和地址发您吗？\n"
            "客户: S6 现在置换补贴有多少？周末我正好有空可以去看看，你加我这个手机号微信就行。"
        ),
        "questions": {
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
assert data["code"] == 0, data
print("predictions:", data["predictions"])
print("prompt_tokens:", (data.get("usage") or data).get("prompt_tokens"))
```

### JavaScript (`fetch`)

```javascript
const res = await fetch('https://platform.zhivita.com/v1/systemone', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.ZHIVITA_API_KEY}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    state:
      '客服: 您好，看到您之前关注过新款 S6 车型，这周末门店有试驾专场，方便加个微信把试驾礼遇和地址发您吗？\n' +
      '客户: S6 现在置换补贴有多少？周末我正好有空可以去看看，你加我这个手机号微信就行。',
    questions: {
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
if (data.code === 0) {
  console.log('predictions:', data.predictions);
  console.log('prompt_tokens:', data.usage?.prompt_tokens ?? data.prompt_tokens);
} else {
  console.error('SystemOne error:', data.request_id, data.info);
}
```

---

## 4. 错误响应与计费说明

- **成功与失败判定**：业务状态码 `code == 0` 表示成功；非 `0` 表示参数校验错误或服务异常（请记录 `request_id` 便于排查）：

```json
{
  "code": 1,
  "predictions": null,
  "request_id": "d4e1f9a2-3b7c-48d0-a5e6-2f9c1b4d8e99",
  "info": "Input error: non-empty 'questions' dict required"
}
```

- **计费口径**：仅在 HTTP 200 且 `code == 0` 时按 `prompt_tokens`（兼容顶层 `prompt_tokens` 与 `usage.prompt_tokens`）计费，单价 **¥0.500 / 百万 Tokens**；`code != 0`、超时及上游异常均不计费。
