# eGit 平台使用手册

面向 Git 初学者的快速入门指南。平台地址：**https://egit.efunds.com.cn**

---

## 1. 基本概念（先读这一节）

| 概念 | 说明 |
|------|------|
| **仓库（Repository）** | 存放项目代码的远程目录，相当于「云端项目文件夹」 |
| **克隆（Clone）** | 把远程仓库完整下载到本地 |
| **提交（Commit）** | 在本地保存一次代码变更记录 |
| **推送（Push）** | 把本地提交上传到远程仓库 |
| **拉取（Pull）** | 从远程仓库下载他人最新提交并合并到本地 |
| **分支（Branch）** | 独立开发线，常用 `main` 或 `master` 作为主分支 |

**典型工作流：** 克隆 → 修改代码 → 提交 → 推送 → 他人拉取。

---

## 2. 登录与账号

1. 浏览器打开 https://egit.efunds.com.cn
2. 使用公司账号登录（通常对接 LDAP/统一认证，首次登录会自动创建账号）
3. 右上角头像可进入 **设置**，配置显示名称、邮箱、SSH 公钥等

> **邮箱很重要**：Git 提交记录会显示你的邮箱，建议在 eGit 设置里填写与公司一致的邮箱。

---

## 3. 创建仓库

1. 登录后，点击右上角 **「+」** → **「新建仓库」**
2. 填写：
   - **仓库名称**：英文小写 + 连字符，如 `my-project`
   - **可见性**：私有（仅授权成员可见）/ 内部（登录用户可见）/ 公开
   - 可选：勾选「使用自述文件初始化仓库」（会自带一个 `README.md`）
3. 点击 **「创建仓库」**

创建完成后，页面会显示仓库地址，形如：

```
https://egit.efunds.com.cn/你的用户名/my-project.git
```

---

## 4. 把代码拉到本地

### 4.1 安装 Git

- Windows：安装 [Git for Windows](https://git-scm.com/download/win)
- macOS：`brew install git` 或安装 Xcode Command Line Tools
- Linux：`sudo apt install git`（Debian/Ubuntu）

终端执行 `git --version` 确认安装成功。

### 4.2 首次配置（每台电脑做一次）

```bash
git config --global user.name "你的姓名"
git config --global user.email "你的公司邮箱"
```

### 4.3 克隆仓库

在 eGit 仓库页面点击 **「克隆」**，复制 HTTPS 地址，在终端执行：

```bash
cd ~/projects          # 进入你想放代码的目录
git clone https://egit.efunds.com.cn/owner/repo.git
cd repo
```

首次克隆 HTTPS 地址时，按提示输入 eGit 用户名和密码（或访问令牌）。

### 4.4 已有本地项目，关联远程仓库

```bash
cd my-local-project
git init
git remote add origin https://egit.efunds.com.cn/owner/repo.git
git add .
git commit -m "初始提交"
git push -u origin main
```

> 若远程默认分支是 `master`，把 `main` 换成 `master`。

---

## 5. 日常开发：改代码、提交、推送

```bash
# 1. 开始工作前，先拉取最新代码
git pull

# 2. 修改文件后，查看变更
git status

# 3. 把要提交的文件加入暂存区
git add .                    # 添加所有变更
git add src/main.go          # 或只添加指定文件

# 4. 提交到本地
git commit -m "修复登录页面的样式问题"

# 5. 推送到远程
git push
```

**常用分支操作：**

```bash
git checkout -b feature/login    # 创建并切换到新分支
git push -u origin feature/login # 首次推送新分支
git checkout main                # 切回主分支
git merge feature/login          # 合并分支（或在网页上提 Pull Request）
```

---

## 6. 在网页上维护仓库

进入仓库后，常用页签：

| 页签 | 用途 |
|------|------|
| **代码** | 浏览文件、在线编辑、查看提交历史 |
| **议题（Issues）** | 记录 Bug、需求、任务 |
| **合并请求（Pull Request）** | 代码评审与合并（协作核心） |
| **设置** | 仓库描述、分支保护、协作者、Webhooks 等 |

**编辑文件：** 打开某个文件 → 点击铅笔图标 → 修改 → 填写提交说明 → 提交。

**删除仓库：** 设置 → 最底部「删除本仓库」（需 Owner 权限，操作不可恢复）。

---

## 7. 迁移仓库（从 GitHub / GitLab 等迁入）

适用于把外部平台的仓库搬到 eGit。

1. 登录 eGit → 右上角 **「+」** → **「迁移外部仓库」**
2. 填写：
   - **克隆地址**：源仓库的 HTTPS/SSH 地址，如 `https://github.com/org/repo.git`
   - **仓库名称**：在 eGit 上的名称
   - **认证信息**：若源仓库是私有的，填写用户名和 Token
3. 选择可见性，点击 **「迁移仓库」**

迁移会复制代码、分支、标签；Issues、PR 等是否迁移取决于平台能力，以页面提示为准。

> 内网迁移若遇网络限制，请联系平台管理员确认迁移白名单配置。

---

## 8. 与他人协作

### 8.1 添加协作者（小团队常用）

1. 进入仓库 → **设置** → **协作者**
2. 输入对方 eGit 用户名，选择权限级别：
   - **读取**：只能看和克隆
   - **写入**：可以推送代码
   - **管理员**：可改设置、加人、删仓
3. 对方会收到邀请，接受后即可访问

### 8.2 通过组织（团队）管理（推荐稍大团队）

1. 创建 **组织**（右上角「+」→「新建组织」）
2. 在组织下创建仓库，或把个人仓库 **转移** 到组织
3. 在组织 **团队** 里批量加人，给团队分配仓库权限

### 8.3 Pull Request 协作流程（推荐）

```
开发者：建分支 → 推送 → 网页发起 Pull Request
评审者：在 PR 页面看 Diff、留言
负责人：审查通过后点击「合并」
开发者：本地 git pull 同步主分支
```

这比多人直接往 `main` 推送更安全，也便于代码评审。

---

## 9. 权限说明（速查）

| 角色 | 能做什么 |
|------|----------|
| **读取** | 克隆、拉取、查看代码和 Issues |
| **写入** | 以上 + 推送、创建分支、开 PR |
| **管理员** | 以上 + 改仓库设置、管理协作者、删分支 |
| **Owner（组织/个人）** | 最高权限，含转移/删除仓库 |

**私有仓库**：未授权用户无法访问（访问会显示 404，这是正常的安全设计）。

**分支保护**（设置 → 分支 → 添加保护规则）：可禁止直接推送到 `main`，强制走 Pull Request + 评审。

---

## 10. 认证方式（HTTPS 与 SSH）

### HTTPS（上手简单）

克隆/推送时用 eGit 用户名 + **访问令牌（Token）** 作为密码。

生成 Token：头像 → **设置** → **应用** → **生成令牌**，勾选 `read_repository` / `write_repository` 权限。

### SSH（免重复输密码，推荐长期使用）

```bash
# 1. 生成密钥（一路回车即可）
ssh-keygen -t ed25519 -C "你的邮箱"

# 2. 复制公钥
cat ~/.ssh/id_ed25519.pub

# 3. 粘贴到 eGit：设置 → SSH / GPG 密钥 → 添加密钥

# 4. 用 SSH 地址克隆
git clone git@egit.efunds.com.cn:owner/repo.git
```

---

## 11. 常见问题

**Q：推送时提示 `rejected`（非快进）？**  
A：远程有你没有的提交。先 `git pull`（有冲突则解决冲突后再提交），再 `git push`。

**Q：不小心提交了敏感信息（密码、密钥）？**  
A：立即轮换该密钥，并联系仓库管理员；不要只依赖 `git revert`，历史记录里可能还在。

**Q：克隆私有仓库提示 404？**  
A：检查是否已登录、是否被加入协作者/团队、仓库名和路径是否拼写正确。

**Q：`git pull` 和 `git fetch` 有什么区别？**  
A：`fetch` 只下载不合并；`pull` = `fetch` + 合并。日常用 `pull` 即可。

---

## 12. 一张图串起来

```
┌─────────────┐     clone/pull      ┌──────────────────┐
│  本地电脑    │ ◄────────────────── │  eGit 远程仓库    │
│  git commit │ ────── push ──────► │  egit.efunds...  │
└─────────────┘                     └──────────────────┘
                                           ▲
                                    PR / 协作者 / 权限
                                           │
                                    ┌──────┴──────┐
                                    │  团队成员    │
                                    └─────────────┘
```

---

## 需要帮助？

- 平台问题：联系 eGit 平台管理员
- Git 命令： [Pro Git 中文版](https://git-scm.com/book/zh/v2)（选读前几章即可）
