# skills-ez

`skills-ez` 是一个面向 AI 编程工具的 Skills 资源仓库。目前仓库内包含 `skill-optimizer` 技能包，用于系统化评估、诊断和优化 AI Skill，帮助提升 Skill 的触发准确性、执行稳定性和工程可维护性。

## 项目概览

当前项目不是传统应用程序，而是一个 Markdown 驱动的 Skill 规范与模板集合。它适用于 Claude Code、Trae IDE、Cursor、Codex 等支持 Skill 机制的 AI 编程工具。

核心能力包括：

- 评估 Skill 的边界、输入输出、执行步骤、失败策略和职责单一性
- 诊断 Skill 不触发、误触发或执行效果差的问题
- 提供 Skill 编写模板与评估检查清单
- 通过按需加载 `references/` 规则文件减少上下文占用

## 目录结构

```text
skills-ez/
├── .claude/
│   └── settings.json
└── skill-optimizer/
    ├── SKILL.md
    ├── assets/
    │   └── templates/
    │       ├── evaluation-checklist.md
    │       └── skill-template.md
    └── references/
        ├── acceptance.md
        ├── evaluation.md
        ├── principles.md
        ├── troubleshooting.md
        └── workflow.md
```

## skill-optimizer

`skill-optimizer` 是本仓库的核心技能包，定位为“AI Skill 架构师与质量审核专家”。它主要处理以下场景：

- 用户要求评估、审查、检查或优化某个 Skill
- 用户提供 `SKILL.md` 并希望获得改进建议
- 用户反馈 Skill 不触发、误触发或执行效果不佳
- 用户需要按照 Anthropic Skills 规范改造已有 Skill

### 核心文件

| 文件 | 作用 |
|------|------|
| `skill-optimizer/SKILL.md` | 技能入口文件，定义角色、触发条件、工作流和输出规范 |
| `skill-optimizer/references/principles.md` | Skill 设计核心原则，如原子性、边界明确、结构化输入输出 |
| `skill-optimizer/references/evaluation.md` | 五维度评分模型与评估标准 |
| `skill-optimizer/references/troubleshooting.md` | Skill 触发失败或效果不佳时的问题诊断规则 |
| `skill-optimizer/references/workflow.md` | 完整优化迭代流程 |
| `skill-optimizer/references/acceptance.md` | 优化后的验收标准 |
| `skill-optimizer/assets/templates/skill-template.md` | 新 Skill 编写模板 |
| `skill-optimizer/assets/templates/evaluation-checklist.md` | Skill 评估检查清单 |

## 使用方式

### 评估一个 Skill

在支持 Skill 的 AI 编程工具中加载本仓库后，可以直接提出类似请求：

```text
帮我评估这个 SKILL.md 写得怎么样
```

工具会读取目标 Skill 内容，并按照五个核心维度输出结构化评估报告：

- 边界明确性
- 输入输出结构化
- 步骤可执行性
- 失败策略完备性
- 职责单一性

### 诊断 Skill 问题

当某个 Skill 不触发或效果不稳定时，可以描述具体现象：

```text
这个 Skill 为什么总是不触发？帮我定位原因
```

`skill-optimizer` 会优先参考 `references/troubleshooting.md`，从触发条件、结构、指令和示例等角度排查问题。

### 创建新的 Skill

创建新 Skill 时，可以从模板开始：

```text
skill-optimizer/assets/templates/skill-template.md
```

建议复制模板后补充以下内容：

- 正向触发条件与反向触发条件
- 输入参数定义与校验规则
- 3 到 10 步可执行工作流
- 固定输出格式
- 失败策略
- 黄金路径、边界场景和异常场景示例

## 评估标准

`skill-optimizer` 使用五维度评分模型，每个维度 1 到 5 分：

| 维度 | 关注点 |
|------|--------|
| 边界明确性 | 触发条件是否客观、清晰、可观测 |
| 输入输出结构化 | 输入参数、默认值、输出格式是否明确 |
| 步骤可执行性 | 每一步是否具体、可验证、可执行 |
| 失败策略完备性 | 是否覆盖输入缺失、依赖失败、格式错误、权限不足等异常 |
| 职责单一性 | 是否只解决一个明确问题，是否避免大杂烩式设计 |

## 维护建议

- 保持每个 `SKILL.md` 小于 500 行，复杂规则放入 `references/` 按需加载
- 避免在 Skill 中硬编码绝对路径，优先使用相对路径
- 每次优化 Skill 前先补充或确认评测用例
- 保持触发条件使用客观关键词，避免“复杂”“重要”等主观描述
- 新增模板或规则时，同步更新对应的检查清单

## 适用范围

本仓库适合用于：

- 维护团队内部的 AI Skill 规范
- 审查第三方或自定义 `SKILL.md`
- 沉淀可复用的 Skill 模板
- 建立 Skill 质量评估与验收流程

## 许可证

当前仓库未声明许可证。如需对外发布或用于商业分发，建议先补充明确的开源许可证。