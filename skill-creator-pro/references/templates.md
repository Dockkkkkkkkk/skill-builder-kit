# 常用模板

## 1. 最小 Skill 模板

```text
skill-name/
├── SKILL.md
└── references/
    └── guide.md
```

适合：

- 主要提供流程和知识
- 不需要脚本

## 2. 知识库型 Skill 模板

```text
skill-name/
├── SKILL.md
├── references/
│   ├── rules.md
│   └── playbook.md
└── knowledge/
    ├── 00-index.md
    ├── topic-a.md
    └── topic-b.md
```

适合：

- 有摘要层和详细层
- 需要大量 Markdown 知识

## 3. 工具型 Skill 模板

```text
skill-name/
├── SKILL.md
├── references/
│   └── usage.md
└── scripts/
    └── run_task.py
```

适合：

- 存在脆弱、重复、确定性很强的操作

## 4. Frontmatter 模板

```yaml
---
name: your-skill-name
description: 基于明确场景提供某项能力。适用于具体任务、触发词和使用时机的描述。
---
```

## 5. `SKILL.md` 骨架模板

```markdown
---
name: your-skill-name
description: ...
---

# Skill Name

## 作用

## 什么时候用

## 根目录说明

## 工作流

## 硬规则

## 参考文件
```
