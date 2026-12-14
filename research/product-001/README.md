# Case Study: 从表驱动工作流里拆出可落地的 AI 工程切片

**Iris Lin · AI Product / Agent Engineering Portfolio**  
**系列**：[`ai-product-intelligence`](https://github.com/Iris-Lin-Automation/ai-product-intelligence) · Research `product-001`  
**研究对象**：[飞书最佳实践库](https://www.feishu.cn/practice_template)  
**深拆案例**：设计行销需求管理 · 轻型招聘漏斗  
**类型**：证据驱动的产品逆向 → 可迁移架构抽象（非竞品克隆）

---

## 一句话

我不做「飞书教程搬运」。我把官方最佳实践拆成 **数据模型、状态机、事件规则、权限边界**，再映射到我自己能交付的垂直闭环——询盘工单、客户门户任务流——让招聘方和合作伙伴一眼看到：**我会先改协同拓扑，再决定 AI 插在哪。**

---

## 给招聘方 / 合作伙伴看什么

| 你想确认的能力 | 这份 case 怎么证明 |
|----------------|-------------------|
| 把模糊业务拆成可实现规格 | 两案例 → ER / 时序 / 状态机 / 自动化规则表 |
| 知道 AI 该用在哪、不该用在哪 | 明确：中枢是「表 + 状态 + 事件」，LLM 只挂摘要/路由/JD 等插槽 |
| 有否决权，不硬推 Demo | 否决「抄实践库 / 抄整张餐饮设计表 / 红海 ATS」 |
| 能接到我的工程栈 | FastAPI · Next.js · Postgres/SQLite · Webhook · 可选 LLM；对齐 GlassPortal / 外贸询盘 |
| 证据意识 | 结论标 `事实 / 推测 / 未知 / 宣称`，不编用户数和提效百分比 |

**30 秒口述（面试/BD 开场）：**

> 飞书实践库看起来像行业文案，核心其实是把多人×多人的人肉协同，改成多人→表→多人。我拆了设计需求工单和招聘五表漏斗，抽出表单入口、字段级权限、五条事件自动化、仪表盘量化这套骨架，然后映射到询盘工单和客户材料收集——AI 只做高杠杆插槽，不假装自己是工作流引擎。

---

## 我拆了什么（代表切片）

### Case A — 设计行销需求（短闭环工单）

[官方案例](https://www.feishu.cn/practice_template/55789)

**业务真相**：门店策划要设计物料，以前 Excel + 私聊，N×N 漏需求、无存档、无量化。

**我抽象出的工程骨架：**

```text
表单（必填约束）
  → 主表记录
  → 负责人按「映射表」分配执行人
  → 字段变更 / 定时触发 → IM/Webhook 通知
  → 附件归档
  → 仪表盘按人/状态聚合
  → 三角色字段级权限（提需 / 分配 / 执行）
```

**为什么对工程有用**：这是最小可收费的「工单操作系统」。换成外贸询盘、设计外包、客服升级单，schema 几乎同构。

### Case B — 轻型招聘（长闭环漏斗）

**业务真相**：中小团队上不起重 ATS，又受不了 Excel 版本地狱。

**我抽象出的建模原则：**

```text
编制意图(需求)
  → 对外 HC(岗位)
  → 执行盘子(进度)
  → 人选(候选人)
  → 证据(面试轮次)
```

每一层只回答一个问题，避免单表字段爆炸。这和 CRM 管道、实施项目阶段是同一类数据设计。

---

## 架构图（作品集主视觉）

### 协同拓扑：Before → After

```text
Before:  策划 ⇄ 设计师 ⇄ 负责人   （N×N 私聊，状态在人头里）
After:   策划 → [表单/主表/规则引擎] → 设计师
              ↖________ 负责人分配 / 仪表盘 ________↗
```

### 可自建的最小栈（我对齐的交付形态）

```text
Next.js 表单/看板  →  FastAPI  →  Postgres/SQLite
                        ↓
              规则引擎（字段事件 + Cron）
                        ↓
              邮件 / 飞书机器人 / Webhook
                        ↓
              可选 LLM：摘要 · 路由建议 · JD 草稿
```

完整 ER、时序、状态机见：

- [knowledge-graph.md](./knowledge-graph.md) — 知识图  
- [project-diagrams.md](./project-diagrams.md) — 项目图解  

---

## 我的判断（合作前先说清楚）

| 决策 | 结论 |
|------|------|
| 复制飞书实践库网站？ | 不做。渠道与内容壁垒不在我这边。 |
| 原样抄餐饮设计表？ | 不做。没有差异化，还绑死飞书身份体系。 |
| 值得做的切片？ | **询盘/设计工单 MVP**；**GlassPortal 式客户材料任务流**。 |
| 轻量招聘 ATS 产品化？ | 可当建模练习；不作为 Commercial 主线。 |

细节与三档路线（MVP / Portfolio / Commercial）写在 [opportunity.md](./opportunity.md)。

---

## 和我其他项目怎么咬合

| 本 case 抽出的能力 | 落到我已有/在建方向 |
|--------------------|---------------------|
| 表单 → 状态机 → 通知 | 外贸询盘工作流 |
| 外部材料收集 + 权限/票据 | GlassPortal（Notion→品牌化客户门户） |
| 多表漏斗建模 | CRM / 实施管道类 Agent 前置 schema |
| 证据分级研究习惯 | 本仓库整套 Research → Design → Build |

一句话：**研究不是终点，是为了少写错代码、少对客户说空话。**

---

## 仓库里还有什么（深读）

| 文件 | 给谁看 |
|------|--------|
| [product-analysis.md](./product-analysis.md) | 想核对功能/流程/数据流的人 |
| [business-analysis.md](./business-analysis.md) | 关心飞书侧商业动机的人 |
| [feature-matrix.md](./feature-matrix.md) | 做自建 vs Bitable vs Notion 对照的人 |
| [sources.md](./sources.md) | 要原始链接与证据边界的人 |
| [opportunity.md](./opportunity.md) | 要「做不做、做什么切片」裁决的人 |

---

## 诚信边界

- 案例页客户提效数字（如人均 5%–10%）按 **宣称/未验证** 处理，不当作我的成果。  
- 招聘五表字段级结构有二手交叉；企业内官方模板未逐一点击处以 **推测** 标注。  
- 本目录是 **Research 卷宗**，不是已上线 SaaS；可运行 Demo 属于后续 Design/Build。

---

## 链接

- 工作台仓库：https://github.com/Iris-Lin-Automation/ai-product-intelligence  
- 飞书实践库：https://www.feishu.cn/practice_template  
- 设计需求案例：https://www.feishu.cn/practice_template/55789  

*若你是招聘方或潜在合作伙伴：可以直接从「一句话 + 架构图 + 判断表」聊；需要落地 POC 时，优先询盘工单或客户材料收集闭环。*
