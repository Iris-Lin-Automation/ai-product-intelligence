---
name: ai-product-intelligence
description: >-
  Run the ai-product-intelligence workbench: Research, Design, or Build modes
  for evidence-based AI product reverse engineering and portfolio projects.
  Use when the user says ai-product-intelligence, 产品研究工作台, Research 模式,
  Design 模式, Build 模式, or asks to research a product URL into research/product-NNN.
---

# ai-product-intelligence

本 Skill 驱动仓库 **ai-product-intelligence**（产品研究工作台）。先读仓库根目录 [`AGENTS.md`](../../../AGENTS.md)；细节在 `prompts/` 与 `templates/`。

若当前工作区不是该仓库：先 `cd` / 打开该仓库，或按用户给出的绝对路径写入 `research/`、`projects/`。

## 模式路由

| 用户意图 | 模式 | 动作 |
|----------|------|------|
| 研究 URL/产品名、逆向、竞品 | **Research** | 只读；写入 `research/product-NNN/` |
| 基于某研究做差异化设计 | **Design** | 读研究；写 `projects/project-NNN/`；不写代码 |
| PRD 已确认、实现 MVP | **Build** | 按 PRD 编码；真实闭环 |

未指定模式但给了产品 URL → 默认 **Research**。

## Research 清单

```
- [ ] 读 AGENTS.md + prompts/01,02,03,05,06
- [ ] 在 research/INDEX.md 分配 product-NNN
- [ ] 收集来源 → sources.md
- [ ] product-analysis / business-analysis / feature-matrix / opportunity
- [ ] 证据标签；未知标未知；不写业务代码
```

Research 必答（与用户口令对齐）：

1. 产品定位分析  
2. 用户需求分析  
3. 功能拆解  
4. 用户操作流程  
5. 商业模式分析  
6. 技术实现推测  
7. 竞品差异  
8. 可借鉴机会  

## Design 清单

```
- [ ] 读指定 research/product-NNN/
- [ ] 读 prompts/04；对照 AGENTS 能力画像
- [ ] 禁止整产品复制；机会不成立则否决
- [ ] 写 PRD / TECHNICAL_DESIGN / ROADMAP / README
- [ ] 停止，等待确认
```

## Build 清单

```
- [ ] 仅已确认范围
- [ ] 真实闭环；无假 API 数据
- [ ] 错误处理、测试、UI 三态
- [ ] 更新文档；可运行 Demo
```

## 证据标签（强制）

`已知事实` | `合理推测` | `未知信息` | `宣称/未验证`

禁止编造财务与规模数据。营销文案 ≠ 能力。

## 个人 Skill 镜像

也可安装到 `~/.cursor/skills/ai-product-intelligence/` 与 `~/.agents/skills/ai-product-intelligence/`，便于任意工作区触发；落盘路径仍指向本仓库的 `research/` 与 `projects/`。
