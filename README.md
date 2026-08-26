# 汇报型流程图设计 Skill

这是一个面向 Codex 的通用流程图设计 Skill，用于把复杂系统、业务流程、审批流、数据流或治理闭环转化为适合述职、汇报、评审和方案讲解的视觉材料。

它不提供固定画布或组件模板。Skill 会先提炼事实、语义关系和讲解路线，再根据当前内容选择构图方式与交付媒介。

## 适用场景

- 系统架构图
- 业务流程图
- 审批与权限流程
- 数据处理链路
- 治理与反馈闭环
- 需要按顺序讲解的汇报型视觉材料

不适用于普通装饰图片、严格 UML/BPMN 建模或以数据统计为主的图表。

## 安装

将仓库克隆到 Codex Skills 目录：

```bash
git clone https://github.com/BigDoggle/presentation-flow-diagram-skill.git \
  ~/.codex/skills/presentation-flow-diagram
```

重新打开 Codex 任务后即可使用。

## 使用示例

```text
使用 $presentation-flow-diagram，先从项目资料提炼事实、关系与讲解路线，
再根据汇报场景选择合适的构图和媒介，不要套用固定模板。
```

也可以直接描述任务，Codex 会在适用时自动调用该 Skill。

## 工作方法

Skill 的核心过程包括：

1. 核对源码、讲稿、文档和用户确认，建立事实模型；
2. 提炼实体、关系、约束、权重和可信度；
3. 设计适合现场讲解的叙事路线；
4. 从语义关系自由生成构图；
5. 根据编辑、缩放、交互和交付要求选择媒介；
6. 在真实观看环境中检查阅读、审美和导出效果。

布局、组件、颜色、尺寸和媒介都由当前任务决定，不预设三栏、四宫格、中心节点或统一卡片。

## 文件结构

```text
presentation-flow-diagram/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── content-modeling.md
    ├── delivery-review.md
    ├── medium-selection.md
    └── visual-grammar.md
```

- `SKILL.md`：适用范围、核心原则和完整工作流；
- `content-modeling.md`：事实包、语义图、叙事契约和信息预算；
- `visual-grammar.md`：自由构图、视觉层级、色彩和连线策略；
- `medium-selection.md`：HTML、SVG、PPT、图描述语言和位图的选择依据；
- `delivery-review.md`：阅读、审美和不同媒介的验收清单；
- `openai.yaml`：Codex 中的展示信息与默认提示词。

## 设计原则

- 现场事实优先于参考样式；
- 关系先于形状；
- 组件按需生成；
- 同一风格不等于同一结构；
- 图负责快速理解，讲稿负责展开细节；
- 视觉中心留给核心机制、关键转折或主要结果；
- 没有明确语义的连线和装饰应当删除。

## 许可证

本项目采用 MIT 许可证，详见 [LICENSE](LICENSE)。
