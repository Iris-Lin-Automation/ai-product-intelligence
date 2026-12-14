# Case Study: 从表驱动工作流里拆出可落地的 AI 工程切片

**Iris Lin** · [`ai-product-intelligence`](https://github.com/Iris-Lin-Automation/ai-product-intelligence) · `product-001`  
**对象**：[飞书最佳实践库](https://www.feishu.cn/practice_template)  
**案例**：设计行销需求管理 · 轻型招聘漏斗

---

## 一句话

把官方最佳实践拆成 **数据模型、状态机、事件规则、权限边界**，再映射到可交付的垂直闭环——询盘工单、客户门户任务流。原则是：**先改协同拓扑，再决定 AI 插在哪。**

---

## 能力与产出

| 能力 | 本 case 产出 |
|------|-------------|
| 业务 → 可实现规格 | ER / 时序 / 状态机 / 自动化规则表 |
| AI 边界 | 中枢是「表 + 状态 + 事件」；LLM 只挂摘要 / 路由 / JD 等插槽 |
| 范围取舍 | 不抄实践库、不抄整张餐饮设计表、不做红海 ATS |
| 工程对齐 | FastAPI · Next.js · Postgres/SQLite · Webhook · 可选 LLM；对接 GlassPortal / 外贸询盘 |
| 证据纪律 | 结论标 `事实 / 推测 / 未知 / 宣称`，不编用户数与提效百分比 |

> 飞书实践库的核心不是行业文案，而是把多人×多人的人肉协同改成多人→表→多人。本 case 抽出表单入口、字段级权限、事件自动化、仪表盘量化这套骨架，映射到询盘工单与客户材料收集；AI 只做高杠杆插槽，不充当工作流引擎。

---

## 代表切片

### Case A — 设计行销需求（短闭环工单）

[官方案例](https://www.feishu.cn/practice_template/55789)

门店策划要设计物料，以前 Excel + 私聊：N×N 漏需求、无存档、无量化。

**工程骨架：**

```text
表单（必填约束）
  → 主表记录
  → 负责人按「映射表」分配执行人
  → 字段变更 / 定时触发 → IM/Webhook 通知
  → 附件归档
  → 仪表盘按人/状态聚合
  → 三角色字段级权限（提需 / 分配 / 执行）
```

可迁移到外贸询盘、设计外包、客服升级单——schema 同构。

### Case B — 轻型招聘（长闭环漏斗）

中小团队上不起重 ATS，又受不了 Excel 版本混乱。

**建模原则：**

```text
编制意图(需求)
  → 对外 HC(岗位)
  → 执行盘子(进度)
  → 人选(候选人)
  → 证据(面试轮次)
```

每一层只回答一个问题，避免单表字段爆炸。与 CRM 管道、实施项目阶段同类。

---

## 架构

### 协同拓扑：Before → After

```text
Before:  策划 ⇄ 设计师 ⇄ 负责人   （N×N 私聊，状态在人头里）
After:   策划 → [表单/主表/规则引擎] → 设计师
              ↖________ 负责人分配 / 仪表盘 ________↗
```

### 可交付最小栈

```text
Next.js 表单/看板  →  FastAPI  →  Postgres/SQLite
                        ↓
              规则引擎（字段事件 + Cron）
                        ↓
              邮件 / 飞书机器人 / Webhook
                        ↓
              可选 LLM：摘要 · 路由建议 · JD 草稿
```

- [knowledge-graph.md](./knowledge-graph.md) — 知识图  
- [project-diagrams.md](./project-diagrams.md) — 项目图解  

---

## 判断

| 决策 | 结论 |
|------|------|
| 复制飞书实践库网站？ | 不做。 |
| 原样抄餐饮设计表？ | 不做。 |
| 值得做的切片？ | 询盘/设计工单 MVP；GlassPortal 式客户材料任务流。 |
| 轻量招聘 ATS 产品化？ | 仅作建模练习，不作 Commercial 主线。 |

三档路线见 [opportunity.md](./opportunity.md)。

---

## 与其他项目的衔接

| 本 case 能力 | 落地方向 |
|--------------|----------|
| 表单 → 状态机 → 通知 | 外贸询盘工作流 |
| 外部材料收集 + 权限/票据 | GlassPortal（Notion→品牌化客户门户） |
| 多表漏斗建模 | CRM / 实施管道前置 schema |
| 证据分级研究 | 本仓库 Research → Design → Build |

---

## 附录

| 文件 | 内容 |
|------|------|
| [product-analysis.md](./product-analysis.md) | 功能 / 流程 / 数据流 |
| [business-analysis.md](./business-analysis.md) | 商业模式 |
| [feature-matrix.md](./feature-matrix.md) | 自建 vs Bitable vs Notion |
| [sources.md](./sources.md) | 来源与证据边界 |
| [opportunity.md](./opportunity.md) | 机会与路线 |

**说明**：案例页客户提效数字按宣称/未验证处理；招聘字段有二手交叉处标推测。本目录为 Research 产出，可运行 Demo 属后续 Design/Build。

## 链接

- https://github.com/Iris-Lin-Automation/ai-product-intelligence  
- https://www.feishu.cn/practice_template  
- https://www.feishu.cn/practice_template/55789  
