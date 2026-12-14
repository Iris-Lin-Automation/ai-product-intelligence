# ai-product-intelligence

长期复用的 **AI 产品研究工作台**——不是 Prompt 收藏夹。

用公开证据逆向拆解产品（定位、需求、功能、商业模式、技术推测），再设计差异化方案，最终落到可演示的工程作品集。

## 工作流（三模式）

| 模式 | 做什么 | 产出落点 |
|------|--------|----------|
| **Research** | 只读研究目标产品 | `research/product-NNN/` |
| **Design** | 基于研究报告做差异化产品设计 | `projects/project-NNN/` |
| **Build** | 按已确认 PRD 实现 MVP | `projects/project-NNN/` 代码与文档 |

Agent 入口：先读 [`AGENTS.md`](AGENTS.md)，再按模式加载 `prompts/`。

## 目录

```text
ai-product-intelligence/
├── AGENTS.md                 # Agent 总协议
├── prompts/                  # 分阶段研究/设计规范
├── research/                 # 每产品一份研究卷宗
├── templates/                # 可复用表格与模板
├── projects/                 # 从机会长出的产品方案与实现
└── .cursor/skills/           # 可迁移 Skill（换模型可读）
```

## 快速开始

**Research（Codex / Cursor / 任意 Agent）：**

```text
请阅读 AGENTS.md 和 prompts 目录中的研究规范。
当前任务：研究 <产品 URL 或名称>
暂时不要编写代码。
按 Research 模式完成分析，报告保存到 research/product-NNN/。
所有结论需要来源；未知必须标记未知。
```

**Design：**

```text
请阅读 research/product-NNN/ 下的研究报告。
结合 capability profile，设计差异化产品。不要直接复制竞品。
先输出 PRD 级方案，暂时不要写代码，等待确认。
```

**Build：**

```text
根据已确认的 PRD 与 TECHNICAL_DESIGN 实现 MVP。
优先真实业务闭环；禁止虚假 API 数据冒充结果。
```

## 作品集叙事（建议 7 段）

1. Market Research  
2. Competitive Analysis  
3. Product Strategy  
4. Technical Architecture  
5. Product Demo  
6. Engineering Challenges  
7. Results & Limitations  

详见 `prompts/06-portfolio-evaluation.md`。

## 对外 Case Study（招聘方 / 合作伙伴）

| Case | 一句话 | 入口 |
|------|--------|------|
| **product-001** 飞书最佳实践库 | 拆「N×N→表驱动工作流」，映射到询盘工单 / 客户门户；先拓扑后 AI | [`research/product-001`](./research/product-001/) |

## 证据规则（摘要）

- `已知事实` / `合理推测` / `未知信息` / `宣称/未验证`
- 禁止编造用户数、收入、转化率
- 机会不成立时明确否决，不强行推荐开发

## License

MIT
