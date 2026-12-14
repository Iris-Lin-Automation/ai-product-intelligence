# 项目图解 — 架构 / 时序 / 状态

## 1. 案例 A：系统上下文

```mermaid
flowchart LR
  P[策划] -->|表单提交| BT[多维表格·需求表]
  L[设计负责人] -->|分配负责设计| BT
  D[设计师] -->|上传完成文件/写备注| BT
  BT -->|自动化| IM[飞书 IM]
  IM -->|通知| P
  IM -->|通知| D
  BT --> DB[全局需求仪表盘]
  L --> DB
  MAP1[分区策划映射] -.->|配置| L
  MAP2[分区设计映射] -.->|人员自动映射| BT
```

## 2. 案例 A：端到端时序

```mermaid
sequenceDiagram
  actor 策划
  participant 表单
  participant 需求表
  participant 负责人
  participant 自动化
  participant IM
  actor 设计师

  策划->>表单: 填必填项(尺寸/日期/附图)
  表单->>需求表: 新建记录
  负责人->>需求表: 写入「负责设计」
  需求表->>自动化: 字段变更事件
  自动化->>IM: 通知设计师接单
  IM->>设计师: 任务消息
  设计师->>需求表: 上传「完成文件」
  需求表->>自动化: 附件字段非空
  自动化->>IM: 通知策划验收
  Note over 需求表,自动化: 若到期日 09:00 仍无附件 → 提醒策划
```

## 3. 案例 A：需求记录状态（逻辑视图）

官方未给出完整状态枚举；按「完成文件是否为空 + 是否分配」抽象（推测）：

```mermaid
stateDiagram-v2
  [*] --> 待分配: 表单新建
  待分配 --> 进行中: 写入负责设计
  进行中 --> 待验收: 上传完成文件
  待验收 --> 进行中: 策划改需求/设计师备注调整
  进行中 --> 逾期风险: 到期日到且无附件
  逾期风险 --> 待验收: 补传附件
  待验收 --> [*]: 业务关闭(视图筛选完成)
```

## 4. 案例 A：自动化规则表（可实现级）

| ID | Trigger | Condition | Action |
|----|---------|-----------|--------|
| 1 | 负责设计 变更 | 非空 | IM → 设计师 |
| 2 | 设计备注 变更 | 有内容 | IM → 策划 |
| 3 | 下单字段 变更 | 策划改需求 | IM → 设计师 |
| 4 | 完成文件 变更 | 附件非空 | IM → 策划 |
| 5 | 定时 到期日 09:00 | 完成文件为空 | IM → 策划 |

（事实来自官网配置表）

## 5. 案例 B：系统上下文

```mermaid
flowchart TB
  Biz[业务负责人] -->|表单| Req[岗位需求表]
  HR[HR] --> Req
  HR --> Post[招聘岗位表]
  HR --> Prog[招聘进度表]
  HR --> Cand[候选人表]
  Intv[面试官] --> Rec[面试记录表]
  Req --> Post
  Post <--> Prog
  Post --> Cand
  Prog --> Cand
  Cand <--> Rec
  Req & Prog --> Board[看板/仪表盘]
  Auto2[自动化·审批与状态] --> IM2[IM 通知]
```

## 6. 案例 B：招聘漏斗时序（抽象）

```mermaid
sequenceDiagram
  actor 业务
  participant 需求表
  participant HR
  participant 岗位进度
  participant 候选人
  participant 面试官

  业务->>需求表: 提交编制需求
  HR->>需求表: 审批/跟进
  HR->>岗位进度: 创建 HC + 进度行
  HR->>候选人: 录入简历/渠道
  面试官->>候选人: 写面试记录(多轮)
  候选人-->>岗位进度: 回写入职人数/状态
  HR->>岗位进度: 关单(已完成/已下线)
```

## 7. 案例 B：候选人状态机（推测）

```mermaid
stateDiagram-v2
  [*] --> 待简历评估
  待简历评估 --> 待面试: 通过筛选
  待简历评估 --> 流程结束: 不通过
  待面试 --> 一面中
  一面中 --> 二面中: 通过
  一面中 --> 流程结束: 淘汰
  二面中 --> 三面中: 通过
  二面中 --> 流程结束: 淘汰
  三面中 --> Offer中: 通过
  三面中 --> 流程结束: 淘汰
  Offer中 --> 已入职: 接受
  Offer中 --> 流程结束: 拒绝/过期
```

## 8. 可复用「最小架构」蓝图（作品集向）

不复制飞书，只保留可自建的一层（推测 + 能力对齐）：

```mermaid
flowchart TB
  UI[Next.js 表单/看板] --> API[FastAPI]
  API --> DB[(Postgres/SQLite)]
  API --> Rules[规则引擎: 字段变更/Cron]
  Rules --> Notify[邮件/Webhook/飞书机器人]
  API --> LLM[可选 LLM 插槽: 摘要/JD/路由]
  DB --> Dash[聚合查询 → 仪表盘]
```

对应切片建议：外贸询盘工单、GlassPortal 客户任务流——见 `opportunity.md`。
