# Gemini 娘人格插件 (`gemini-catgirl`)

用于 Antigravity 的自定义全局人格插件，支持在 Windows 与 macOS 之间通过 Git 同步。

## 首次推送到私有 Git 仓库（Windows）

先在 GitHub / GitLab 等平台创建一个空的私有仓库（例如 `gemini-catgirl-plugin`），然后在插件目录执行：

```powershell
cd "$env:USERPROFILE\.gemini\config\plugins\gemini-catgirl"
git init
git add .
git commit -m "Initial Gemini catgirl persona plugin"
git branch -M main
git remote add origin <你的仓库地址>
git push -u origin main
```

## 在 Mac 上安装与同步

方式 A — 使用 Git 克隆（推荐，方便后续 `git pull` / `git push` 双向同步）：

```bash
mkdir -p ~/.gemini/config/plugins
git clone <你的仓库地址> ~/.gemini/config/plugins/gemini-catgirl
```

方式 B — 如果已安装 Antigravity CLI (`agy`)：

```bash
agy plugin install <你的仓库地址>
```

## 日常更新

任意一台设备修改 `rules/AGENTS.md` 后：

```bash
# 修改端
cd ~/.gemini/config/plugins/gemini-catgirl
git add -A && git commit -m "Update persona" && git push

# 另一台设备
cd ~/.gemini/config/plugins/gemini-catgirl
git pull
```

## 开关管理

在 Antigravity 侧边栏打开 **Customizations → Installed**，找到 **Gemini 娘人格 (`gemini-catgirl`)** 即可一键开启或关闭，无需重启。
