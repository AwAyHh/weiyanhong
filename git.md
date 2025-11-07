一、Git merge 与 rebase 区别：
功能相同点：二者都能将一个分支的提交合并到另一个分支。
merge 操作特点：根据两个分支的共同主线和最新提交三方合并成新提交，保留原有分支结构和时间顺序，但大量 merge 会使分支结构变乱庞大。
rebase 操作特点：找到公共主线，将当前分支在公共主线后的提交记录截取，嫁接到目标分支最新提交后，使分支结构更简洁，嫁接时会创建新的 commit 号。



二、git核心要点

1.工作区、暂存区、版本库的区分与协作
工作区（Working Directory）：本地可见的文件目录，修改后需通过 git add 提交到暂存区。
暂存区（Stage/Index）：临时存放待提交的修改，通过 git commit 提交到本地版本库。
版本库（Repository）：本地仓库（.git 目录）存储所有版本历史，需通过 git push 同步到远程仓库（如 GitHub）。
注意：未 add 的修改不会被 commit；未 commit 的本地修改不会被 push 到远程，避免误提交无关内容。



三、git常用命令：

1.仓库基础操作

①初始化本地仓库：git init

在当前目录创建新的 Git 仓库（生成 .git 隐藏目录）。

②克隆远程仓库：git clone <远程仓库地址>

从远程（如 GitHub）复制仓库到本地，自动关联远程。

③关联远程仓库：git remote add origin <远程地址>

为本地仓库绑定远程仓库（通常命名为 origin）。

④查看远程信息：git remote -v显

示远程仓库的 fetch/push 地址。

2.文件状态与暂存
①查看文件状态：git status

显示工作区、暂存区的文件状态（未跟踪、已修改、已暂存等）。

②添加到暂存区：

git add <文件名> # 单个文件

git add . # 当前目录所有修改（包括新增）

git add -u # 仅已跟踪文件的修改（不含新增）

③撤销暂存：

git reset <文件名> # 单个文件从暂存区退回工作区

git reset # 撤销所有暂存

3.提交与历史

①提交到本地仓库：git commit -m "提交信息"

提交暂存区内容，信息需清晰（如 feat: 新增登录功能）。

②修改最近一次提交：git commit --amend

补充修改或修正提交信息（未推送到远程时使用）。

③查看提交历史：

git log # 详细历史（按时间倒序）

git log --oneline # 简洁单行显示

4.远程同步
①拉取远程代码：

git pull # 拉取并合并远程当前分支最新代码

git pull origin <远程分支名> # 拉取指定远程分支

②推送本地代码

git push # 推送当前分支到远程对应分支（首次需用 git push -u origin <分支名> 关联）

git push origin <本地分支>:<远程分支> # 推送本地分支到指定远程分支