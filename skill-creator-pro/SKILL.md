---
name: skill-creator-pro
description: 基于官方 Agent Skills 最佳实践和本地 skill-optimizer 原则，从零创建或重构高质量 Skill。适用于新建 Skill、重写现有 Skill、设计目录结构、安排 references/scripts/assets 边界、生成 frontmatter 与核心工作流，以及在一开始就避免后期重构成本的场景。
---

# Skill Creator Pro

## 作用

这个 Skill 用来从一开始就做出高质量 Skill。

它不是简单生成一个 `SKILL.md` 模板。
它的目标是：

- 一开始就把触发层写对
- 一开始就把目录分层做好
- 一开始就控制上下文负担
- 一开始就决定哪些该写进正文，哪些该下沉到参考文件
- 一开始就避免把 Skill 做成项目私货

## 根目录说明

- `SKILL.md`
  主创建流程和导航入口。
- `references/principles.md`
  创建 Skill 时必须遵守的官方原则适配版。
- `references/checklist.md`
  新建 Skill 的创建清单。
- `references/templates.md`
  常见目录模板、frontmatter 模板和结构模板。

## 创建流程

### 1. 先定义这个 Skill 到底解决什么问题

先回答：

- 它是给哪类任务用的
- 它最典型的触发场景是什么
- 它是在提供流程、知识、工具，还是三者组合
- 它更像通用 Skill 还是项目私有 Skill

如果这一步都说不清，不要急着建目录。

### 2. 再决定触发层

先写好 frontmatter：

- `name`
- `description`

要求：

- `name` 可发现、可迁移、不要太长
- `description` 用第三人称
- `description` 同时写清“做什么”和“什么时候用”
- 如果有典型触发词和场景，要写进去

### 3. 再决定自由度

先判断这个 Skill 适合：

- 高自由度：文字流程和启发式规则
- 中自由度：模板、伪代码、参数化脚本
- 低自由度：固定脚本、严格顺序命令

不要默认每个 Skill 都要脚本。
也不要默认所有 Skill 都只靠文字。

### 4. 再设计目录

常见可选一级目录：

- `references/`
- `scripts/`
- `assets/`
- `templates/`
- `knowledge/`
- `memory/`

原则：

- 只保留一级目录
- 目录用途必须在 `SKILL.md` 说明
- 不要做深层嵌套

### 5. 再写 `SKILL.md`

`SKILL.md` 应该只保留：

- 这个 Skill 做什么
- 什么时候用
- 根目录说明
- 核心工作流
- 硬规则
- 参考文件导航

不要把所有细节都塞进去。

### 6. 再补细节文件

如果 Skill 有较多细节，再补：

- `references/`：详细知识、模式、示例、约束
- `scripts/`：确实需要确定性执行的代码
- `assets/`：输出会用到的资源

### 7. 最后做一次创建后自检

最少检查：

- 触发层是否清楚
- 目录是否扁平
- 是否自包含
- 是否把细节和流程分开
- 是否写对了运行环境假设
- 是否需要验证闭环
- 是否需要考虑多模型可用性
- 是否创建了无关辅助文档

## 硬规则

- 不要先建目录再想用途
- 不要把 `SKILL.md` 写成百科全书
- 不要默认所有 Skill 都需要脚本
- 不要写死项目路径、用户画像、品牌私货
- 不要把 JSON 直接当主知识库
- 不要省略运行时和安全边界
- 不要额外创建 README、INSTALLATION、CHANGELOG 这类无关辅助文档

## 输出要求

创建一个新 Skill 时，至少产出：

- 合法 frontmatter
- 清晰的 `SKILL.md`
- 必要的一级目录
- 对应参考文件
- 可执行脚本（仅在确实需要时）

## 参考文件

- `references/principles.md`
- `references/checklist.md`
- `references/templates.md`
