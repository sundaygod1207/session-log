# Claude Code Session Log

一个 Claude Code 技能（Skill），自动记录每次会话做了什么，按天归档到 Obsidian 知识库。

## 功能

- **自动回顾**：调用后自动从对话上下文提炼本次会话做了什么
- **结构化日志**：做了什么 → 决策 → 涉及文件 → 待办，一目了然
- **按天归档**：一天一个 `.md` 文件，追加不覆盖
- **Obsidian 兼容**：使用 `[[维基链接]]` 链接工具和项目

## 安装

将 `SKILL.md` 复制到你的 Claude Code skills 目录：

```bash
# Claude Code
cp SKILL.md ~/.claude/skills/session-log/SKILL.md
```

## 使用

在 Claude Code 会话中说以下任意触发词：

- `记日志`
- `工作日志`
- `记录一下`
- `session log`
- `/session-log`

Skill 会自动回顾本次会话，生成日志条目并写入当天的日志文件。

## 日志格式

```markdown
# 2026-07-31 工作日志

## 14:30 工具名 — 一句话概述
- **做了什么**: 具体操作1；操作2；操作3
- **决策**: 决策内容和原因
- **涉及**: 关键文件或目录
- **待办**: 未完成的事项
```

## 补充命令

| 命令 | 功能 |
|------|------|
| `看日志` | 列出最近的日志文件 |
| `日志摘要` | 生成本周/月摘要 |
| `搜日志 <关键词>` | 在所有日志中搜索 |

## 配置

日志默认写入 `知识库/日志/YYYY-MM-DD.md`，可根据需要修改 `SKILL.md` 中的路径。

## 许可

MIT License

## 联系

- 手机/微信：17600560007
- GitHub：[@sundaygod1207](https://github.com/sundaygod1207)
