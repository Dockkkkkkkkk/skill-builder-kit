# 常见模式与反模式

## 一、推荐模式

### 1. 渐进式加载

适合大多数 Skill：

```text
skill/
├── SKILL.md
├── references/
│   ├── principles.md
│   ├── examples.md
│   └── api-reference.md
└── scripts/
    └── validate.py
```

特点：

- frontmatter 负责触发
- `SKILL.md` 负责工作流
- `references/` 负责细节
- `scripts/` 负责确定性动作

### 2. 摘要层 + 详细层

适合知识库型 Skill：

```text
skill/
├── SKILL.md
├── references/
│   ├── rules.md
│   ├── playbooks.md
│   └── knowledge-summary.md
├── knowledge/
│   ├── 00-index.md
│   ├── topic-a.md
│   └── topic-b.md
```

优点：

- 平时先读摘要层
- 需要时再下钻
- Agent 可以直接搜 Markdown

### 3. 按变体拆参考文件

适合多框架、多平台、多领域 Skill：

```text
skill/
├── SKILL.md
└── references/
    ├── aws.md
    ├── gcp.md
    └── azure.md
```

核心不是把所有平台知识塞进正文，而是让 `SKILL.md` 告诉 Agent 什么时候读哪一份。

### 4. 工作流 + 验证闭环

适合容易出错的任务：

```markdown
任务进度：
- [ ] 分析输入
- [ ] 执行脚本
- [ ] 验证结果
- [ ] 修复错误
- [ ] 再次验证
```

核心价值：

- 防止跳步骤
- 防止“做完但没核验”

### 5. 自由度分层

- 高自由度：代码评审、内容分析、策略判断
- 中自由度：模板化报告、参数化脚本、可配置生成
- 低自由度：数据库迁移、危险文件操作、固定顺序脚本

不是越低越好。
是要和任务脆弱性匹配。

## 二、反模式

### 1. 把 `SKILL.md` 写成百科全书

问题：

- 上下文负担大
- 重要流程被埋
- 难维护

更好的做法：

- 主文件只保留核心工作流和导航
- 细节放 `references/`

### 2. 关键资料放 Skill 外面

反例：

- `docs/...`
- `workspace/...`
- 本机私有路径
- 外部 JSON

问题：

- 一迁移就坏

### 3. 只有规则，没有打法

反例：

- 只列“应该更简洁”“应该更安全”
- 但不告诉 Agent 具体怎么改

更好的做法：

- 同时提供判断原则和修复动作

### 4. 用 JSON 直接当主知识库

问题：

- 可读性差
- 检索差
- 对 Agent 不友好

更好的做法：

- Markdown 为主
- JSON 为辅

### 5. 为了搜索而写脚本

反例：

- `search_kb.py`
- `find_rules.py`

问题：

- 增加维护负担
- 替代了简单命令行能力

更好的做法：

- 能 `rg` 就 `rg`
- 真有复杂结构化需求再写脚本

### 6. 目录嵌套太深

反例：

```text
references/
└── kb/
    └── official/
        └── articles/
```

问题：

- 发现成本高
- 引用复杂
- 容易形成链式加载

### 7. 默认信任外部内容

反例：

- 直接把外部网页、接口内容、第三方 Skill 当真
- 不检查运行时边界

问题：

- 容易引入安全风险

### 8. 验证缺席

反例：

- 只告诉 Agent 执行
- 完全不告诉它怎么确认成功

问题：

- 输出不稳
- 失败难定位
