# GitHub 仓库创建指南

## 📋 前置准备

在开始之前，请确保：
1. ✅ 你有 GitHub 账号（没有就去 https://github.com 注册）
2. ✅ 本地已配置 Git 用户信息（已完成）
3. ✅ 项目已初始化并提交（已完成）

## 🚀 创建 GitHub 仓库

### 方式1：使用 GitHub 网页界面（推荐）

#### 步骤1：登录 GitHub
访问 https://github.com 并登录

#### 步骤2：创建新仓库
1. 点击右上角 `+` 按钮
2. 选择 `New repository`
3. 填写仓库信息：
   - **Repository name**: `transcript-formatter`
   - **Description**: `视频逐字稿智能整理工具 - 从原始逐字稿到精美文稿的完整解决方案`
   - **可见性**: 选择 Public 或 Private（建议 Public）
   - **不要勾选** "Add a README file"（我们已有）
   - **不要勾选** "Add .gitignore"（我们已有）
   - **不要勾选** "Choose a license"（我们已有）

4. 点击 `Create repository`

#### 步骤3：推送代码到 GitHub

创建仓库后，GitHub 会显示推送指令。**选择 "…or push an existing repository from the command line"**，然后运行：

```bash
cd ~/transcript-formatter-project

# 添加远程仓库（替换 YOUR_USERNAME 为你的 GitHub 用户名）
git remote add origin https://github.com/YOUR_USERNAME/transcript-formatter.git

# 推送代码
git branch -M main
git push -u origin main
```

#### 步骤4：验证

访问 `https://github.com/YOUR_USERNAME/transcript-formatter` 查看你的仓库！

---

### 方式2：使用 GitHub CLI（gh）

如果你安装了 `gh` 命令行工具，可以一键创建：

```bash
# 安装 gh CLI（如果未安装）
# macOS:
brew install gh

# 登录
gh auth login

# 创建仓库并推送
cd ~/transcript-formatter-project
gh repo create transcript-formatter --public --source=. --remote=origin --push
```

---

## 🎯 推送成功后

### 仓库地址
```
https://github.com/YOUR_USERNAME/transcript-formatter
```

### Git 克隆地址
```bash
# HTTPS
git clone https://github.com/YOUR_USERNAME/transcript-formatter.git

# SSH（如果配置了 SSH 密钥）
git clone git@github.com:YOUR_USERNAME/transcript-formatter.git
```

---

## 📝 后续操作

### 1. 添加仓库描述

在 GitHub 仓库页面：
1. 点击 `Settings` 标签
2. 在 `Repository name` 下方添加描述：
   ```
   视频逐字稿智能整理工具 - 从原始逐字稿到精美文稿的完整解决方案
   ```

### 2. 添加主题标签

在 `Settings` → `General` → `Topics` 添加：
```
transcript, video-processing, nlp, text-processing, python, automation, productivity
```

### 3. 设置可见性

如果选择 Public，其他人可以：
- ✅ 查看和 star 你的项目
- ✅ Fork 你的项目
- ✅ 提交 Issue 和 Pull Request

如果选择 Private，只有你可以访问。

### 4. 启用功能（可选）

在 `Settings` → `General` → `Features`：
- [ ] Issues（问题追踪）
- [ ] Discussions（讨论区）
- [ ] Actions（CI/CD）
- [ ] Wiki（文档）
- [ ] Projects（项目管理板）

---

## 🔄 日常使用

### 拉取最新代码
```bash
git pull origin main
```

### 提交更改
```bash
git add .
git commit -m "描述你的更改"
git push origin main
```

### 创建新分支
```bash
git checkout -b feature/new-feature
# ... 做一些更改 ...
git add .
git commit -m "Add new feature"
git push origin feature/new-feature
```

---

## 🏷️ 版本标签

创建版本标签：

```bash
# 创建标签
git tag -a v2.0.0 -m "Release version 2.0.0"

# 推送标签
git push origin v2.0.0

# 推送所有标签
git push origin --tags
```

在 GitHub 上，标签会自动创建 Release。

---

## 📊 查看仓库统计

访问：
```
https://github.com/YOUR_USERNAME/transcript-formatter/graphs
```

可以查看：
- Commits（提交记录）
- Contributors（贡献者）
- Traffic（访问量）
- Clones（克隆次数）

---

## ❓ 常见问题

### Q: 推送时提示 "Permission denied"
**A:** 检查：
1. 仓库名称是否正确
2. 用户名是否正确
3. 是否有访问权限

### Q: 推送时要求输入用户名和密码
**A:** GitHub 现在需要使用 Personal Access Token：
1. 访问 https://github.com/settings/tokens
2. 生成新的 Token（选择 `repo` 权限）
3. 使用 Token 代替密码

### Q: 如何删除仓库？
**A:** Settings → General → 滚动到最底 → 点击 "Delete this repository"

---

**创建完成后，你的项目链接会是这样：**
```
https://github.com/YOUR_USERNAME/transcript-formatter
```

**分享给其他人时，他们可以这样使用：**
```bash
git clone https://github.com/YOUR_USERNAME/transcript-formatter.git
cd transcript-formatter
python3 scripts/transcript_processor_v2.py your_transcript.txt
```

---

**准备好了吗？去 GitHub 创建仓库吧！🚀**
