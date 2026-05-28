# Superpowers Skills 迁移指南

## 打包（在当前电脑）

```bash
cd ~/.claude/plugins/cache/superpowers-marketplace/superpowers
zip -r ~/Desktop/superpowers-skills-5.1.0.zip 5.1.0/
```

## 恢复（在新电脑）

```bash
mkdir -p ~/.claude/plugins/cache/superpowers-marketplace/superpowers
cd ~/.claude/plugins/cache/superpowers-marketplace/superpowers
unzip ~/Desktop/superpowers-skills-5.1.0.zip
```

## 验证

```bash
ls ~/.claude/plugins/cache/superpowers-marketplace/superpowers/5.1.0/docs/superpowers/
```

应输出 14 个技能目录：

```
brainstorming               dispatching-parallel-agents
executing-plans              finishing-a-development-branch
receiving-code-review        requesting-code-review
subagent-driven-development  systematic-debugging
test-driven-development      using-git-worktrees
using-superpowers            verification-before-completion
writing-plans                writing-skills
```

## 备注

如果新电脑安装了 Claude Code 并启用了 superpowers 插件，插件会自动下载到同一位置，无需手动迁移。
