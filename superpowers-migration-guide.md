# Superpowers Skills 迁移指南

## 1. 打包（在 macOS 当前电脑）

```bash
cd ~/.claude/plugins/cache/superpowers-marketplace/superpowers
zip -r ~/Desktop/superpowers-skills-5.1.0.zip 5.1.0/
```

## 2. 恢复（在 Windows Git Bash 中执行）

将 zip 文件拷贝到新电脑，打开 Git Bash 执行：

```bash
mkdir -p ~/.claude/plugins/cache/superpowers-marketplace/superpowers
cd ~/.claude/plugins/cache/superpowers-marketplace/superpowers
unzip ~/Desktop/superpowers-skills-5.1.0.zip
```

## 3. 注册插件

编辑 `~/.claude/settings.json`（即 `C:\Users\<用户名>\.claude\settings.json`），在 `enabledPlugins` 字段中添加：

```json
"superpowers@superpowers-marketplace": true
```

完整示例（如果文件不存在则新建）：

```json
{
  "enabledPlugins": {
    "superpowers@superpowers-marketplace": true
  }
}
```

如果已有其他插件，只需在 `enabledPlugins` 对象里加一行即可，不要覆盖已有内容。

## 4. 重启 Claude Code

关闭并重新打开 Claude Code，使插件生效。

## 5. 验证

```bash
ls ~/.claude/plugins/cache/superpowers-marketplace/superpowers/5.1.0/skills/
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

如果新电脑安装了 Claude Code 并通过官方方式启用了 superpowers 插件，插件会自动下载到同一位置，无需手动迁移。
