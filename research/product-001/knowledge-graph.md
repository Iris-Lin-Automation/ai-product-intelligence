# 知识图 — 飞书最佳实践库 & 两案例

> 节点 = 概念/实体；边 = 关系。标签：`事实` / `推测`。

## 1. 库级概念图

```mermaid
flowchart TB
  subgraph Feishu["飞书套件"]
    IM[即时消息]
    Bit[多维表格 Bitable]
    Auto[自动化流程]
    Perm[高级权限]
    Dash[仪表盘]
    Open[开放平台]
    Proj[飞书项目]
  end

  Lib[最佳实践库] -->|展示配方| Bit
  Lib -->|售前教育| Feishu
  CaseA[案例A 设计行销需求] --> Bit
  CaseA --> Auto
  CaseA --> Perm
  CaseA --> Dash
  CaseA --> IM
  CaseB[案例B 轻型招聘] --> Bit
  CaseB --> Auto
  CaseB --> Open
  CaseC[其他案例 仓/选址/质检…] --> Bit

  Pattern[共性模式 N+表+N] -.-> CaseA
  Pattern -.-> CaseB
  Pattern -.-> CaseC
```

**解读**：实践库不是产品本体，是 **套件能力的场景化说明书**（推测）。多维表格是绝大多数条目的中枢（事实）。

---

## 2. 案例 A — 实体关系图（ER）

```mermaid
erDiagram
  FORM_SUBMIT ||--o| DEMAND : "写入一条记录"
  DEMAND }o--|| DESIGNER_MAP : "按分区选负责设计"
  ZONE_PLANNER_MAP ||--o{ DEMAND : "分区参考"
  DEMAND ||--o| ATTACHMENT : "完成文件"
  DEMAND ||--o{ AUTOMATION_EVENT : "字段变更/定时触发"
  AUTOMATION_EVENT }o--|| IM_NOTIFY : "推送策划或设计师"
  DEMAND }o--|| DASHBOARD : "聚合统计"

  FORM_SUBMIT {
    string 图片尺寸
    date 需求日期
    file 附图参考
  }
  DEMAND {
    string 状态_完成与否
    person 负责设计
    text 设计备注
  }
```

### 概念节点表（A）

| 节点 | 类型 | 说明 | 证据 |
|------|------|------|------|
| 策划 | 角色 | 提需求、收交付物 | 事实 |
| 设计负责人 | 角色 | 分配设计师、看仪表盘 | 事实 |
| 设计师 | 角色 | 接单、上传文件、写备注 | 事实 |
| 表单 | 入口 | 规范字段、必填 | 事实 |
| 需求记录 | 实体 | 主数据 | 事实 |
| 映射表 | 配置 | 分区↔人 | 事实 |
| 自动化 | 规则引擎 | 5 条 | 事实 |
| 高级权限 | 策略 | 字段/行级 | 事实 |
| 仪表盘 | 只读视图 | 全局进度 | 事实 |

### 关系边（A）

| From | Rel | To | 证据 |
|------|-----|-----|------|
| 策划 | 提交 | 表单→需求记录 | 事实 |
| 负责人 | 分配 | 负责设计字段 | 事实 |
| 负责设计变更 | 触发 | 通知设计师 | 事实 |
| 完成文件上传 | 触发 | 通知策划 | 事实 |
| 到期且无附件 | 触发 | 提醒策划 | 事实 |
| 需求集 | 喂给 | 仪表盘 | 事实 |

---

## 3. 案例 B — 实体关系图（ER）

```mermaid
erDiagram
  JOB_REQ ||--o{ JOB_POSTING : "一条需求可落多条HC"
  JOB_POSTING ||--|| JOB_PROGRESS : "双向关联进度"
  JOB_POSTING ||--o{ CANDIDATE : "应聘岗位"
  JOB_PROGRESS ||--o{ CANDIDATE : "候选人信息/已入职"
  CANDIDATE ||--o{ INTERVIEW : "多轮面试"

  JOB_REQ {
    string 岗位名称
    int 需求人数
    date 期望到岗
    person 跟进HR
  }
  JOB_POSTING {
    string 招聘岗位
    string 城市
  }
  JOB_PROGRESS {
    string 当前状态
    int 已入职人数
  }
  CANDIDATE {
    string 简历评估
    string 面试进度
    string offer状态
  }
  INTERVIEW {
    string 面试阶段
    person 面试官
    string 结果
  }
```

### 管道语义（B）

```
编制意图(需求) → 对外HC(岗位) → 执行盘子(进度) → 人选(候选人) → 证据(面试)
```

每一层只回答一个问题，避免单表万能字段爆炸（推测：这是可迁移的数据建模原则）。

---

## 4. 跨案例「可迁移知识」图

```mermaid
mindmap
  root((表驱动工作流))
    入口
      表单必填
      扫码/链接
      外部系统写入
    状态机
      单选状态字段
      视图=过滤器
      看板=泳道
    事件
      字段变更
      定时扫描
      人工确认点
    权限
      角色
      行级本人记录
      字段白名单
    洞察
      仪表盘
      分组计数
    AI可插槽
      生成JD/摘要
      路由建议
      异常检测
```

**对作品集的含义**：AI 不是中枢；**表 + 状态 + 事件** 才是中枢，AI 挂在「生成 / 分类 / 提醒文案」插槽上（推测，对齐能力画像）。
