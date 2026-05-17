# my-debug

> A 15-line Claude Code skill that forces systematic bug investigation.
> 一个强制 AI 按 5 阶段调 bug 的 Claude Code skill,只有 15 行核心。

## 这是什么 / What is this

`/investigate` 这类系统化调 bug skill 的**轻量替代品**。

从 [garrytan/gstack](https://github.com/garrytan/gstack) 的 `/investigate`(1037 行)剥皮提炼,只保留**真正决定调 bug 成功率**的 25 行核心,瘦身到 15 行可执行步骤。

不依赖 gstack 任何基础设施,可独立使用。

## 解决什么问题 / Why

普通对话调 bug 的常见失败模式:
- 直接修症状,根因没动,旧症状没了新症状冒出来
- 在错误的 hypothesis 上循环试错,3 次都没中还在猜第 4 次
- 跳过 `git log` 这一步,错过"昨天还好今天坏了 → 根因 100% 在最近改动里"的最强线索
- 没有强制的"先验证假设再动手"纪律

这个 skill 把上面的纪律写成强制流程:**没找到根因不准修**。

## 怎么装 / Install

```bash
git clone https://github.com/mabeibei-coser/my-debug.git ~/.claude/skills/my-debug
```

重启 Claude Code 一次(或者新开 session),然后:

- 显式触发:输 `/my-debug`
- 自动触发:说"调一下 bug" / "页面没反应" / "我都试了好几遍了" 等

## 5 阶段速览

| 阶段 | 动作 |
|---|---|
| **铁律** | 没找到根因之前,不准动手修 |
| **Phase 1 摸现场** | 读错误原文 / Grep 找嫌疑代码 / **`git log -20`** / 能否稳定复现 |
| **Phase 2 套模板** | 对照 6 种常见 bug(抢资源/空值/数据半截/外部挂了/环境不一致/缓存陈旧) |
| **Phase 3 先验证** | 塞一段 log 验证假设 / 3 次没中就 STOP |
| **Phase 4 修** | 最少行数,不顺手"优化" |
| **Phase 5 报告** | 症状 / 根因 / 修复(文件:行号) / 状态 |

完整内容见 [SKILL.md](SKILL.md)。

## 致谢 / Credits

方法论原型来自 [garrytan/gstack](https://github.com/garrytan/gstack) 的 `/investigate` skill。
本仓库是基于该方法论的独立轻量实现,不包含 gstack 基础设施(telemetry / learnings.jsonl / AskUserQuestion 规范等)。

## License

MIT
