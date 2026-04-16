# Skill Builder Kit

Two reusable skills for building better skills.

`skill-builder-kit` 提供两个可直接复用的 Skill：

- `skill-creator-pro`
- `skill-optimizer`

它们解决的是同一个问题的两个阶段：

- `skill-creator-pro`：从零创建高质量 Skill，或把零散 prompt / workflow 重构成正式 Skill
- `skill-optimizer`：审查并优化已有 Skill，把“能跑”提升为“长期可复用”

## Why This Exists

很多 Skill 不好用，不是因为模型不够强，而是因为 Skill 本身设计错了：

- 触发层写得太空，导致不容易被选中
- `SKILL.md` 太胖，什么都往里塞
- 目录和资源边界不清楚
- 运行时假设写错，迁移后就失效
- 没有验证闭环，只教“怎么做”，不教“怎么确认做对”

这两个 Skill 把一套稳定的方法论固化下来：

- 先写对触发层
- 再拆对结构层
- 再控制上下文负担
- 再决定哪些内容该进正文，哪些该下沉到参考层
- 再补上验证闭环、运行时假设和安全边界

## Included Skills

### `skill-creator-pro`

适合这些场景：

- 新建一个 Skill
- 重构一个写得很散的 Skill
- 设计 frontmatter、`SKILL.md`、`references/`、`scripts/` 的边界
- 在一开始就避免后期结构返工

### `skill-optimizer`

适合这些场景：

- Skill 已经能用，但越来越臃肿
- 触发不稳定，`description` 不够好
- `SKILL.md` 太长，参考资料和脚本边界混乱
- 想系统检查目录结构、运行时假设、安全边界和验证闭环

## Core Principles

- 先想触发层，再想正文内容
- `SKILL.md` 只放核心流程和导航，不做百科全书
- 详细资料下沉到 `references/`
- 只有真正需要确定性执行时才写 `scripts/`
- 自由度要和任务脆弱性匹配
- Skill 尽量自包含，不依赖项目私有路径
- 复杂任务要有验证闭环
- 运行时假设和安全边界要明确

## Install

把 `skill-creator-pro/`、`skill-optimizer/` 中的一个或两个复制到你的 Skills 目录即可。

常见位置：

- 项目级 Skills 目录
- 全局 Skills 目录
- 任意 skills-compatible agent 约定的 Skill 安装路径

## Example Prompts

- “使用 `skill-creator-pro`，帮我为这个数据标注流程创建一个高质量 Skill。”
- “使用 `skill-optimizer`，审查并优化我现在这个 Skill，重点看 description、目录分层和验证闭环。”
- “我想把这个项目里反复出现的 SOP 固化成 Skill，用 `skill-creator-pro` 帮我设计结构。”
- “我已经有一版 Skill，但迁移到别的仓库总出问题，用 `skill-optimizer` 帮我找出可迁移性问题。”

## Repository Structure

```text
skill-builder-kit/
├── skill-creator-pro/
│   ├── SKILL.md
│   └── references/
├── skill-optimizer/
│   ├── SKILL.md
│   └── references/
└── docs/
    └── blog-source-material.md
```

## About Us

我们不仅开源 Skill，也长期做企业 AI 能力落地。

如果你希望把这套方法进一步用到真实业务里，可以继续了解我们提供的服务：

- 企业 AI 咨询
- 定制化开发
- AI 技术培训
- OpenClaw 技术支持服务

我们更关注的不是“做一个能演示的 AI 功能”，而是把 AI 真正接进业务流程，形成可交付、可验证、可持续运营的系统能力。

![关于我们海报](docs/about-us/about-us-poster.png)

![OpenClaw 技术支持服务海报](docs/about-us/openclaw-services-poster.png)

- 官网：[official.ivheli.com](https://official.ivheli.com)
- 助理微信：`xmaiyjrgzs`（备注来意）

## License

MIT
