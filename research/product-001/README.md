# product-001 — 飞书最佳实践库：代表案例拆解

**对象**：https://www.feishu.cn/practice_template  
**模式**：Research（只读）  
**日期**：2026-12-14  
**状态**：draft

## Executive verdict

1. **这是什么**：飞书官方「最佳实践库」——用真实客户/行业场景，推销多维表格（Bitable）+ 自动化 + 权限 + 仪表盘的落地配方，不是独立 SaaS 产品。  
2. **值不值得拆**：值得。它暴露了飞书在 ToB 里真正卖的东西——**把 N×N 人肉协同改成 N+表+N 的工作流平台**，对 AI 工程作品集可抽象为「表驱动工作流 + 事件自动化」。  
3. **本次深拆 2 个代表案例**  
   - **A. 设计行销需求管理**（`/practice_template/55789`）——最经典的「表单收集 → 分配 → 通知 → 附件归档 → 仪表盘」闭环。  
   - **B. 轻型招聘管理**——多表关联（需求→岗位→进度→候选人→面试）+ 漏斗状态机，复杂度更高。  
4. **证据充分度**：中高（官网案例文较完整）；提效数字与未点开的模板副本标宣称/未知。  
5. **机会裁决**：不建议克隆「飞书实践库」；建议做 **垂直场景的表驱动工作流切片**（外贸询盘 / 客户门户任务流），对齐 GlassPortal、询盘 Agent 能力。见 `opportunity.md`。

## 文件导航

| 文件 | 内容 |
|------|------|
| [sources.md](./sources.md) | 来源与证据边界 |
| [product-analysis.md](./product-analysis.md) | 库概要 + 两案例功能/流程/数据 |
| [knowledge-graph.md](./knowledge-graph.md) | **知识图**：概念、实体、关系 |
| [project-diagrams.md](./project-diagrams.md) | **项目图解**：架构、时序、状态机 |
| [business-analysis.md](./business-analysis.md) | 商业模式（飞书侧） |
| [feature-matrix.md](./feature-matrix.md) | 能力矩阵 / 对照 |
| [opportunity.md](./opportunity.md) | 机会与作品集讲法 |
