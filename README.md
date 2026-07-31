# Session Log

Claude Code 会话工作日志 Skill。每次说完"记日志"，自动回顾本次会话做了什么，生成结构化日志，按天归档。

## 安装

把 `SKILL.md` 放到 Claude Code 的 skills 目录：

```bash
mkdir -p ~/.claude/skills/session-log
cp SKILL.md ~/.claude/skills/session-log/SKILL.md
```

重启 Claude Code 即生效。

## 使用

### 触发词

在会话中任意时刻说以下任意一句即可：

| 触发词 | 说明 |
|--------|------|
| `记日志` | 最常用 |
| `工作日志` | 同义 |
| `记录一下` | 口语化 |
| `session log` | 英文触发 |
| `/session-log` | 斜杠命令 |

### 工作流程

1. 你调用触发词
2. Claude 回顾本次会话内容
3. 自动生成结构化日志条目
4. 写入当天日志文件（`知识库/日志/YYYY-MM-DD.md`）
5. 如果当天已有日志，追加在后面

### 补充命令

| 命令 | 功能 |
|------|------|
| `看日志` | 查看最近日志文件 |
| `日志摘要` | 生成本周/月摘要 |
| `搜日志 <关键词>` | 在所有日志中搜索 |

## 日志格式

```markdown
# 2026-07-31 工作日志

## 14:30 工具名 — 一句话概述
- **做了什么**: 具体操作1；操作2；操作3
- **决策**: 决策内容和原因
- **涉及**: 关键文件或目录
- **待办**: 未完成的事项

---

## 17:00 另一个项目 — 修了XXBug
- **做了什么**: 定位到空指针问题；加了空值检查
- **决策**: 用Optional而非if-null，更符项目风格
- **涉及**: `src/service.py`, `tests/test_service.py`
- **待办**: 无
```

## 配置

### 修改日志目录

编辑 `SKILL.md`，找到这段改为你的路径：

```
E:\知识库\日志\YYYY-MM-DD.md
```

### 自动记日志（Stop 钩子）

在 Claude Code 的 `settings.json` 中添加 Stop 钩子，每次会话结束自动记日志：

```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "cd ~ && claude -p \"/session-log\" --output-format text --max-turns 3 2>&1"
          }
        ]
      }
    ]
  }
}
```

这样不用手动说"记日志"，退出时自动搞定。

## FAQ

### Q: 和 git log 有什么区别？
git log 看代码改动，日志看**为什么**改——决策、思路、待办。两者互补。

### Q: 日志写在哪里？
默认 `知识库/日志/` 目录，一天一个 `.md` 文件。可以改成任意目录。

### Q: 一天多次调会覆盖吗？
不会。追加模式，每次用 `---` 分隔，后调用的追加在末尾。

### Q: 能跨会话记录吗？
能。同一个日志文件跨会话追加，一天的所有工作集中在一个文件里。

### Q: 需要联网吗？
不额外联网。Skill 文件在本地，Claude 从对话上下文提炼内容。

### Q: 支持其他 AI 工具吗？
目前只支持 Claude Code。Copilot/Gemini 用户可参考 SKILL.md 自行适配。

### Q: 为什么不用自动 SessionStart？
Claude Code 没有原生 Start 钩子。可以用上面的 Stop 钩子变通——结束前自动记。

## 许可

MIT License

## 联系

- 手机/微信：**17600560007**
- GitHub：[@sundaygod1207](https://github.com/sundaygod1207)
- 仓库：https://github.com/sundaygod1207/session-log
