# MotionGlove 协作者开发指南

> 适用对象：已被邀请为 **MotionGlove** 仓库协作者的成员。
> 仓库地址：<https://github.com/Spindr1fty/MotionGlove>
> 默认分支：`main`（已开启分支保护，**不能直接 push**，必须走分支 + Pull Request）

本文按"第一次加入 → 拉代码 → 开发 → 提交 → 推送 → 开 PR → 合并后"的顺序，把每一步都写清楚。遇到报错先看文末的「常见报错」和「速查表」。

---

## 目录

1. [开始之前：确认权限与安装 Git](#1-开始之前确认权限与安装-git)
2. [首次配置：告诉 Git 你是谁](#2-首次配置告诉-git-你是谁)
3. [把仓库拉到本地](#3-把仓库拉到本地)
4. [分支：所有改动都在分支上做](#4-分支所有改动都在分支上做)
5. [开发和自检](#5-开发和自检)
6. [提交到本地仓库](#6-提交到本地仓库)
7. [推送到 GitHub](#7-推送到-github)
8. [创建 Pull Request](#8-创建-pull-request)
9. [Review、修改与同步 main](#9-review修改与同步-main)
10. [PR 合并之后](#10-pr-合并之后)
11. [解决冲突（详细）](#11-解决冲突详细)
12. [撤销、暂存等常用操作](#12-撤销暂存等常用操作)
13. [哪些东西不要提交](#13-哪些东西不要提交)
14. [常见报错与解决](#14-常见报错与解决)
15. [行为约定](#15-行为约定)
16. [速查表](#16-速查表)
17. [不想用命令行？GUI 方式](#17-不想用命令行gui-方式)

---

## 1. 开始之前：确认权限与安装 Git

### 1.1 接受邀请

邀请不会自动生效。收到邀请后：

1. 打开 <https://github.com/notifications>，找到 **repository invitation** 通知，点 **Accept invitation**；
2. 或者打开 <https://github.com/Spindr1fty/MotionGlove>，如果页面上方有邀请提示，点接受。

验证是否已有权限：打开仓库主页，能看到 **Issues / Pull requests** 标签，并且能切换或新建分支，就说明已经是协作者。如果只是普通公开访问者，仓库也能看到，但不能推送分支。

> 仓库是 Public（公开），不加入协作者也能看代码、提 issue；但**要推送代码，必须先接受协作者邀请**。

### 1.2 安装 Git

- Windows：到 <https://git-scm.com/download/win> 下载安装，一路默认即可；
- 已装过的话，在 PowerShell 里确认：

```powershell
git --version
```

看到类似 `git version 2.x.x` 即可。

可选的图形工具：VS Code（推荐）或 GitHub Desktop，见第 17 节。

### 1.3 检查网络

能打开 GitHub 网页、能 `git clone` 即可。公司网络或代理环境见第 14 节的网络相关条目。

---

## 2. 首次配置：告诉 Git 你是谁

在你的电脑上执行一次即可（全局配置）：

```powershell
git config --global user.name "你的名字或GitHub用户名"
git config --global user.email "你GitHub账号绑定的邮箱"
```

**这两项很重要**：Git 用它们标记每次提交的作者。如果邮箱没有绑定到你的 GitHub 账号，你的提交在 GitHub 上不会显示是你的头像和名字，也不算进贡献。

### 关于邮箱隐私

仓库是公开的，提交历史里能看到邮箱。如果不想暴露真实邮箱：

1. 打开 GitHub **Settings → Emails**；
2. 勾选 **Keep my email addresses private**；
3. 把页面显示的 GitHub noreply 地址填给 Git，形如
   `12345678+你的用户名@users.noreply.github.com`：

```powershell
git config --global user.email "12345678+你的用户名@users.noreply.github.com"
```

检查配置是否正确：

```powershell
git config --global --list
```

### 首次认证

第一次 `git push` 时，Windows 自带的 Git Credential Manager 通常会弹出浏览器窗口，让你登录 GitHub 并授权。**登录你被邀请的那个 GitHub 账号**，授权完成后凭证会被记住，后续 push 不再询问。

如果弹出的是"用户名 / 密码"输入框，密码处要填 **Personal Access Token**（在 GitHub Settings → Developer settings → Personal access tokens 生成，勾选 `repo` 权限），而不是账号密码。

---

## 3. 把仓库拉到本地

选一个放项目的目录（不要放在桌面或中文路径里更容易少踩坑，非必须）：

```powershell
cd D:\Projects
git clone https://github.com/Spindr1fty/MotionGlove.git
cd MotionGlove
```

克隆后进入目录，应该能看到 `README.md`、`LICENSE`、`.gitignore` 等文件。

确认远程地址：

```powershell
git remote -v
```

应显示 `origin  https://github.com/Spindr1fty/MotionGlove.git`。

> 你是协作者，**直接 clone 主仓库**即可，不需要 Fork。

---

## 4. 分支：所有改动都在分支上做

`main` 是稳定分支，已开启保护规则：

- 不能直接 push 到 `main`，必须通过 Pull Request；
- 不能删除 `main`；
- 禁止 force push（强推）。

所以每次做新东西，**先从最新的 main 开一个自己的分支**：

```powershell
# 先确保在 main 并同步最新代码
git checkout main
git pull

# 新建并切换到分支
git checkout -b feature/sensor-driver
```

`-b` 表示"新建并切换"。新版本 Git 也可以用：

```powershell
git switch -c feature/sensor-driver
```

### 分支命名建议

| 前缀 | 场景 | 示例 |
|---|---|---|
| `feature/` | 新功能 | `feature/sensor-driver`、`feature/gesture-model` |
| `fix/` | 修 bug | `fix/imu-drift` |
| `docs/` | 文档 | `docs/update-readme` |
| `refactor/` | 重构（不改功能） | `refactor/uart-module` |
| `test/` | 补测试 | `test/driver-tests` |

一个分支只做一件事，名字尽量能看出内容。

确认自己在哪个分支：

```powershell
git branch
```

带 `*` 的就是当前分支。**提交前养成习惯看一眼。**

---

## 5. 开发和自检

正常写代码、改文件即可。改完先自查：

```powershell
git status        # 看哪些文件被修改 / 新增 / 删除
git diff          # 看具体改了什么（还没暂存的）
git diff --staged # 看已经暂存的改动
```

提交前逐项确认：

- [ ] 改动只和这个分支的任务有关，没有夹带无关文件；
- [ ] 没有把数据、日志、构建产物、虚拟环境提交进去；
- [ ] 没有密码、token、`.env` 等敏感信息；
- [ ] 代码能正常跑 / 至少没有明显语法错误；
- [ ] 新增了文件的话，确认它确实需要进版本管理。

---

## 6. 提交到本地仓库

### 6.1 暂存文件

推荐精确添加你真正改过的文件：

```powershell
git add src/sensor_driver.py
```

改了很多文件又都确认要提交时，可以：

```powershell
git add .
```

只想添加已跟踪文件的修改、不包含新文件：

```powershell
git add -u
```

### 6.2 提交

```powershell
git commit -m "feat: 添加手套串口数据读取"
```

### 6.3 提交信息怎么写

建议统一用前缀，方便阅读历史：

| 前缀 | 含义 |
|---|---|
| `feat:` | 新功能 |
| `fix:` | 修复 bug |
| `docs:` | 文档、注释 |
| `refactor:` | 重构，不改变外部行为 |
| `test:` | 测试相关 |
| `chore:` | 杂项（依赖、配置、脚本等） |

好的例子：

```text
feat: 添加 IMU 数据采集模块
fix: 修复串口断开后无法重连的问题
docs: 补充硬件接线说明
refactor: 拆分手势识别预处理逻辑
```

不好的例子：`update`、`修改`、`1`、`asdf`。

需要写详细说明时，可以加正文（PowerShell 里用多个 `-m`）：

```powershell
git commit -m "fix: 修复串口断开后无法重连的问题" -m "原因是重连时没有释放旧句柄，现在在异常处理里显式关闭。"
```

### 6.4 少量多次提交

建议把工作拆成若干个小的、能说清目的的提交，而不是最后一次性提交所有东西。这样 review 和回退都更容易。

查看最近的提交历史：

```powershell
git log --oneline -10
```

---

## 7. 推送到 GitHub

首次推送这个分支：

```powershell
git push -u origin feature/sensor-driver
```

`-u` 会把本地分支和远程分支关联起来。以后在同一个分支上，只需：

```powershell
git push
```

推送成功后，GitHub 的仓库页面通常会出现 **Compare & pull request** 按钮。

### 推送失败时先判断

- 报 `protected branch` / `GH006` / `refusing to allow`：你正在往 `main` 推。用 `git branch` 确认分支，切到功能分支再推。
- 报 `Permission denied` / `403`：没接受邀请，或登录的不是被邀请的账号，见第 14 节。
- 报 `rejected ... fetch first`：分支落后于远程，先同步，见第 9、11 节。

**不要使用 `git push --force`**。规则集已禁止强推，而且强推会覆盖别人的历史。

---

## 8. 创建 Pull Request

推送功能分支后，在 GitHub 上：

1. 打开仓库 <https://github.com/Spindr1fty/MotionGlove>；
2. 页面上方点 **Compare & pull request**；或进入 **Pull requests → New pull request**；
3. 确认方向：**base** 是 `Spindr1fty/MotionGlove` 的 `main`，**compare** 是你的功能分支；
4. 填写标题和描述，点 **Create pull request**。

### PR 描述模板

```markdown
## 做了什么
- 添加了手套串口数据读取模块
- 增加采样率配置

## 为什么
- 需要为后续手势识别提供原始数据

## 怎么验证
- [ ] 在 Windows + Python 3.x 下运行 `python src/main.py`，能收到数据
- [ ] 断电重连后能自动恢复

## 需要特别注意
- 依赖新增了 pyserial，记得 pip install
```

标题建议和提交信息风格一致，例如 `feat: 添加 IMU 数据采集模块`。

### PR 的注意事项

- **一个 PR 只做一件事**，改动尽量小，几百行以内最好 review；
- 没写完可以先点 **Create draft pull request**，完成后转成正式 PR；
- 可以在右侧 **Reviewers** 里指定队友或仓库 owner；
- 描述里写清"怎么验证"，方便别人 review。

创建后不要反复重建 PR。后续修改直接推到同一分支，PR 会自动更新。

---

## 9. Review、修改与同步 main

### 9.1 根据 review 意见修改

在**同一个功能分支**上改代码，然后：

```powershell
git add .
git commit -m "fix: 按 review 意见调整采样率默认值"
git push
```

PR 会自动出现新提交，不需要重新开 PR。

### 9.2 如果 main 有了新提交

别人合并了别的 PR 后，你的分支可能落后于 `main`。合并前需要把 main 合进你的分支：

```powershell
git checkout main
git pull
git checkout feature/sensor-driver
git merge main
```

如果提示冲突，按第 11 节处理；没有冲突则直接：

```powershell
git push
```

GitHub 的 PR 页面有时也会显示 **Update branch** 按钮，点它也可以把 main 合进你的 PR 分支。

> 用 `merge` 而不是 `rebase`：push 过的分支再 rebase 需要强推，而仓库禁止 force push。团队内保持简单即可。

### 9.3 等待合并

PR 合并由 owner 或具备权限的队友操作。合并方式可能是 Merge / Squash / Rebase（取决于仓库设置）。**合并前你的改动不在 main 里。**

---

## 10. PR 合并之后

合并完成后，更新本地 main 并清理已合并的分支：

```powershell
git checkout main
git pull
git branch -d feature/sensor-driver
```

如果 Git 提示分支"未完全合并"而你知道它已在远端合并：

```powershell
git branch -D feature/sensor-driver
```

顺便清理远程已删除分支的本地引用：

```powershell
git fetch --prune
```

然后从最新的 `main` 开始下一个任务：

```powershell
git checkout -b feature/next-task
```

---

## 11. 解决冲突（详细）

冲突发生在：**你改的文件和别人改的是同一处，Git 无法自动决定保留哪边**。常见于 `git merge main` 或 `git pull` 时。

### 11.1 现象

```text
Auto-merging src/sensor_driver.py
CONFLICT (content): Merge conflict in src/sensor_driver.py
Automatic merge failed; fix conflicts and then commit the result.
```

### 11.2 处理步骤

1. 看哪些文件冲突：

```powershell
git status
```

2. 打开标记为 `both modified` 的文件，找到类似内容：

```text
<<<<<<< HEAD
采样率 = 100
=======
采样率 = 200
>>>>>>> main
```

3. 手动编辑成最终想要的结果，并**删除** `<<<<<<<`、`=======`、`>>>>>>>` 这几行标记。比如决定用 200：

```text
采样率 = 200
```

4. 标记为已解决并提交：

```powershell
git add src/sensor_driver.py
git commit
git push
```

> 如果用的是 VS Code，冲突文件里会有 **Accept Current Change / Accept Incoming Change / Accept Both Changes** 按钮，点选后保存，再执行同样的 `git add` + `commit` + `push`。

### 11.3 原则

- 不确定怎么合并时，**先问改动那部分的同学**，不要闭眼选一边把别人的代码删了；
- 冲突处理完最好重新跑一遍代码 / 测试；
- 一次只解决一个文件，`git status` 确认没有遗留冲突。

### 11.4 如果 `git pull` 说本地改动会被覆盖

先把当前改动提交，或临时暂存：

```powershell
git stash push -m "临时保存"
git pull
git stash pop
```

---

## 12. 撤销、暂存等常用操作

> 以下操作多在本地，没 push 的提交随便试验；已经 push 的共享分支要谨慎。

| 目的 | 命令 |
|---|---|
| 丢弃某个文件未提交的改动（**不可恢复**） | `git restore 文件名` |
| 取消暂存（文件改动还在） | `git restore --staged 文件名` |
| 查看当前分支状态 | `git status` |
| 查看最近提交 | `git log --oneline --graph --decorate -10` |
| 查看所有分支（含远程） | `git branch -a` |
| 临时保存当前改动 | `git stash push -m "说明"` |
| 恢复暂存的改动 | `git stash pop` |
| 查看 stash 列表 | `git stash list` |
| 只修改最近一次提交的信息（**未 push**） | `git commit --amend -m "新信息"` |
| 漏了文件，补进最近一次提交（**未 push**） | `git add 漏掉的文件` 然后 `git commit --amend --no-edit` |
| 切换分支 | `git checkout 分支名` |
| 删除本地分支（已合并） | `git branch -d 分支名` |

### 误在 main 上提交了怎么办（还没 push）

```powershell
git checkout -b feature/忘记开的分支   # 把当前提交带到新分支
git checkout main
git reset --hard origin/main          # 让本地 main 回到和远程一致
git checkout feature/忘记开的分支
```

`git reset --hard` 会丢弃本地 main 上未推送的改动，确定不需要了再执行；有疑问先在群里问。

### 不要做的事

- 不要在共享分支上 `git reset --hard`、`git rebase` 后强推；
- 不要用 `git push --force` / `--force-with-lease` 绕过规则；
- 不要用网页"上传文件"直接往 main 塞代码，仍要走 PR；
- 不要把自己电脑的 `.venv/`、`build/`、个人配置提交上去。

---

## 13. 哪些东西不要提交

仓库公开且使用 MIT 协议，提交记录会长期保留。以下内容不要进 Git：

| 类型 | 例子 |
|---|---|
| 原始采集数据、数据集 | `data/raw/`、大 CSV、bag 文件、视频 |
| 日志 | `*.log` |
| 构建产物、可执行文件 | `build/`、`*.o`、`*.elf`、`*.bin`、`*.exe` |
| 虚拟环境和依赖缓存 | `.venv/`、`venv/`、`__pycache__/`、`.pio/` |
| IDE 个人配置 | `.vscode/`、`.idea/` |
| 系统文件 | `.DS_Store`、`Thumbs.db` |
| 密钥、密码、token | `.env`、`*.pem`、任何含密钥的文件 |

仓库根目录的 `.gitignore` 已经覆盖了上表的大部分。若你有新的需要忽略的类型，可以在自己的分支里修改 `.gitignore`，走 PR 合并。

**真的需要共享数据或大模型权重吗？** 不要直接 commit。先用 Git LFS 或网盘/对象存储，并在 README 里记录下载方式。不确定的话先问 owner。

**不小心提交了密钥或大文件**（且还没 push）：用 `git restore --staged 文件` 取消暂存、从工作区删除或改成正确版本，再重新提交；如果已经 push 了，立刻告知 owner，可能需要清理历史并更换密钥。

---

## 14. 常见报错与解决

| 报错 / 现象 | 原因 | 解决办法 |
|---|---|---|
| `Please tell me who you are` | 没配置 Git 身份 | 执行第 2 节的 `git config --global user.name/user.email` |
| `Permission denied (publickey)` 或 `403` | 用 SSH 但没配 key，或没权限 | 把远程地址换成 HTTPS：`git remote set-url origin https://github.com/Spindr1fty/MotionGlove.git`；并确认已接受邀请 |
| `remote: Permission to Spindr1fty/MotionGlove.git denied to 别人的账号` | 登录了错误的 GitHub 账号 | 打开 Windows 凭据管理器，删除 `git:https://github.com` 相关凭据，再 push 重新登录正确账号；或 `git remote set-url origin https://用户名@github.com/...` 指定账号 |
| 一直弹出登录 / 提示输入密码 | 凭据未保存或被清除 | 授权浏览器登录；若是密码框，填 Personal Access Token，不是账号密码 |
| `fatal: not a git repository` | 当前目录不在仓库里 | `cd` 回 `MotionGlove` 目录再执行 |
| `fatal: a branch named 'xxx' already exists` | 分支已存在 | 用 `git checkout xxx` 切过去，或换个分支名 `git checkout -b xxx-2` |
| `error: pathspec '...' did not match any file(s)` | `git add`/`checkout` 的文件名或分支名写错、或文件不存在 | 用 `git status` 核对名字；Windows 下注意路径分隔符和拼写 |
| `Updates were rejected because the remote contains work that you do not have locally` / `non-fast-forward` | 远程有本地没有的提交（别人先推了） | 在 main 上 `git pull`；在功能分支上把 main 合进来（第 9 节） |
| `protected branch hook declined` / `GH006: Protected branch update failed` | 直接推到了受保护的 main | 用 `git branch` 确认分支，切到 `feature/...` 分支再推；main 只能通过 PR 更新 |
| `error: Your local changes to the following files would be overwritten by merge` | 本地有未提交改动 | 先 `git commit`，或 `git stash` 后 `git pull` 再 `git stash pop` |
| `CONFLICT (content): Merge conflict in ...` | 合并冲突 | 按第 11 节手动解决后 `git add` + `git commit` |
| `warning: LF will be replaced by CRLF` | Windows 换行符提示 | 无害，可忽略；保持仓库现有换行风格即可 |
| `fatal: refusing to merge unrelated histories` | 两个仓库历史没有共同祖先（例如把 GitHub 生成的 README 和本地 init 的仓库硬合） | 先确认是不是正确的仓库；正常情况下 clone 下来再开发不会出现。确实需要时用 `git pull origin main --allow-unrelated-histories` 并谨慎处理冲突 |
| `Everything up-to-date` 但 GitHub 没变化 | 没产生新提交，或提交在了别的分支 | `git status`、`git log --oneline -3` 看当前分支和提交；确认推送的是有改动的那个分支 |
| push 卡住 / 网络超时 | 网络或代理问题 | 检查网络；公司代理需配置 `git config --global http.proxy ...`（具体问管理员），或换手机热点重试 |
| 提交显示的头像/名字不对 | 邮箱没绑定 GitHub 账号 | 修正 `git config --global user.email` 为绑定邮箱或 noreply 地址；后续提交即可，历史提交不追溯（除非重写历史） |
| 不确定当前状态 | — | `git status`；`git branch -vv`；`git log --oneline --graph --all -10` |

---

## 15. 行为约定

1. **不在 `main` 上直接提交**，先开分支，再 PR。
2. **一个分支、一个 PR 只做一件事**，描述写清楚；改动尽量小。
3. **不要强推、不要删除别人的分支**，不要绕过规则集。
4. **提交前看 `git status`**，别把临时文件、数据、日志、密钥带进去。
5. **动到大文件结构或公共接口前先说一声**，多人改同一批文件时提前协调，减少冲突。
6. **PR 合并后更新本地 main** 再开下一个分支，避免用旧代码继续开发。
7. 不确定的事在群里问，不要猜着操作共享历史。

---

## 16. 速查表

```powershell
# ----- 第一次 -----
git config --global user.name "你的名字"
git config --global user.email "你的GitHub绑定邮箱"
git clone https://github.com/Spindr1fty/MotionGlove.git
cd MotionGlove

# ----- 每次开始新任务 -----
git checkout main
git pull
git checkout -b feature/xxx

# ----- 开发中 -----
git status
git diff
git add 文件名              # 或 git add .
git commit -m "feat: 说明"
git push -u origin feature/xxx   # 之后直接 git push

# ----- 开 PR -----
# 浏览器打开仓库 → Compare & pull request → base: main, compare: feature/xxx → Create

# ----- 同步 main 到功能分支 -----
git checkout main
git pull
git checkout feature/xxx
git merge main
git push

# ----- PR 合并后 -----
git checkout main
git pull
git branch -d feature/xxx
git fetch --prune
```

状态与历史：

```powershell
git status
git branch
git branch -a
git log --oneline --graph --decorate -10
git diff
git diff --staged
git stash push -m "临时保存"   ; git stash pop
```

---

## 17. 不想用命令行？GUI 方式

命令行的步骤本质上就是下面这些按钮，用哪种都行，流程不变。

### VS Code

1. 启动页点 **Clone Git Repository**，粘贴 `https://github.com/Spindr1fty/MotionGlove.git`，选择本地目录；
2. 打开后看左下角当前分支，点它 → **Create new branch from...** → 基于 `main` 新建 `feature/xxx`；
3. 改代码，左侧 **Source Control** 面板里：
   - 暂存（Stage）要提交的文件；
   - 写提交信息，点 **Commit**；
   - 点 **Publish Branch**（首次）或 **Sync Changes**；
4. 到 GitHub 网页开 PR（或安装 GitHub Pull Requests 插件在编辑器里开）；
5. review 后继续在同一个分支提交、push；合并后切回 main 并 **Pull**。

### GitHub Desktop

1. **File → Clone repository**，选 `Spindr1fty/MotionGlove`；
2. **Current branch → New branch**，基于 main 创建 `feature/xxx`；
3. 改代码后在左侧勾选文件、填写 Summary，点 **Commit to feature/xxx**；
4. 点 **Push origin**；
5. 点 **Create Pull Request** 到浏览器完成；
6. 合并后在 **Fetch origin / Pull** 更新 main。

> 建议优先学命令行：出问题时更容易看懂报错和搜索解决办法。GUI 只是同一套 Git 操作的外壳。

---

*最后更新：2026-12-29。如果仓库规则（审批人数、合并方式等）调整，以仓库页面和 owner 的最新通知为准。*
