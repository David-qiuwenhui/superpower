# Superpowers Skills 离线迁移指南

> 适用场景：已有 superpowers 的电脑（macOS），给 Windows 电脑离线安装

## 1. 打包（在 macOS 当前电脑）

```bash
cd ~/.claude/plugins/cache/superpowers-marketplace/superpowers
zip -r ~/Desktop/superpowers-skills-5.1.0.zip 5.1.0/
```

## 2. 传输到 Windows

把 zip 文件传到 Windows，以下任选一种：

| 方式 | 操作 |
|------|------|
| U 盘 / 移动硬盘 | 直接拷贝 zip 文件 |
| 微信 / QQ 传文件 | 发给自己 |
| 网盘中转 | 上传到百度网盘 / OneDrive / 微云，Windows 端下载 |
| 局域网 SMB 共享 | macOS: 系统设置 → 通用 → 共享 → 文件共享 → 添加桌面文件夹 |

## 3. 解压到插件目录（Windows Git Bash）

```bash
mkdir -p ~/.claude/plugins/cache/superpowers-marketplace/superpowers
cd ~/.claude/plugins/cache/superpowers-marketplace/superpowers
# 将 zip 文件放到桌面后解压
unzip ~/Desktop/superpowers-skills-5.1.0.zip
```

验证目录结构：

```
~/.claude/plugins/cache/superpowers-marketplace/superpowers/
└── 5.1.0/
    ├── manifest.json
    └── skills/
        ├── brainstorming/
        ├── executing-plans/
        └── ...
```

## 4. 注册插件（三处配置）

在 Windows 上编辑以下三个文件（如果文件不存在就新建）。

### 4.1 启用插件 — settings.json

文件路径：`C:\Users\<用户名>\.claude\settings.json`

在 `enabledPlugins` 中加一行：

```json
"superpowers@superpowers-marketplace": true
```

### 4.2 注册 marketplace 来源 — known_marketplaces.json

文件路径：`C:\Users\<用户名>\.claude\plugins\known_marketplaces.json`

在 JSON 对象中追加：

```json
"superpowers-marketplace": {
  "source": {
    "source": "github",
    "repo": "obra/superpowers-marketplace"
  }
}
```

### 4.3 注册已安装插件 — installed_plugins.json

文件路径：`C:\Users\<用户名>\.claude\plugins\installed_plugins.json`

在 `plugins` 对象中追加（`installPath` 用 Windows 绝对路径，反斜杠转义为 `\\`）：

```json
"superpowers@superpowers-marketplace": [
  {
    "scope": "user",
    "installPath": "C:\\Users\\<你的用户名>\\.claude\\plugins\\cache\\superpowers-marketplace\\superpowers\\5.1.0",
    "version": "5.1.0"
  }
]
```

## 5. 重启 Claude Code

关闭并重新打开 Claude Code，使插件生效。

## 6. 验证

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

- 如果将来 Windows 电脑恢复了 GitHub 访问，可以直接运行 `claude plugin install superpowers` 让 Claude Code 自动管理更新
- 插件版本 5.1.0 对应 git commit `a98c5dfc9de0df5318f4980d91d24780a566ee60`，更新时需重新打包
