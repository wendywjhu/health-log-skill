# AI 健康日志 Skill

这是一个给 Codex / Claude Code 这类 AI Agent 使用的个人健康日志 Skill。

它解决的问题不是“不会写日志”，而是很难长期、稳定、结构化地记录身体信息。身体不舒服的时候，打开文件、找日期、建表格、想分类、补时间、调整顺序，这些小动作都会变成阻力。这个 Skill 把重复整理工作交给 AI：你只需要像聊天一样描述当天发生的事，它会整理成按日期保存的 Markdown 健康日志。

## 能记录什么

- 饮食
- 服药和补剂
- 饮水
- 运动
- 排便
- 体重
- 身体感受和情绪

每天生成一个 Markdown 文件，同一天的记录写进同一个表格，并按时间排序。文件可以直接用 Obsidian 打开阅读，也方便后续让 AI 汇总、分析，或整理成问诊摘要。

## 使用场景

例如你可以直接说：

```text
今天 10 点吃了一个水煮蛋，下午喝了 300ml 水，17 点吃了补剂。
```

Skill 会拆成结构化记录，写入当天日志：

```markdown
| 时间 | 类型 | 描述 |
| --- | --- | --- |
| 10:00 | 饮食 | 水煮蛋一个 |
| 下午 | 饮水 | 300ml水 |
| 17:00 | 服药 | 补剂 |
```

## 安装到 Codex

1. 将 `health-log/` 文件夹复制到：

```text
~/.codex/skills/health-log/
```

2. 复制示例配置：

```text
health-log/config.example.md -> health-log/config.md
```

3. 修改 `config.md` 里的 `storage_folder`，建议指向你的 Obsidian 仓库中的一个健康日志目录。

## 安装到 Claude Code

1. 将 `health-log/` 文件夹复制到：

```text
~/.claude/skills/health-log/
```

2. 同样复制并修改 `config.example.md` 为 `config.md`。

3. 使用时可以让 Claude 自动触发，或手动调用：

```text
/health-log 今天 10 点吃了一个水煮蛋，下午喝了 300ml 水
```

## 隐私提醒

健康日志属于敏感个人数据。建议优先保存在本地，尤其是自己的 Obsidian 仓库里。不要把包含真实本地路径、真实健康记录或私人配置的 `config.md` 上传到公开仓库。

AI 不能替代医生，也不能直接诊断。这个 Skill 的价值是帮助你把事实记录完整、把变化整理清楚，并在需要时准备更清晰的问诊材料。
