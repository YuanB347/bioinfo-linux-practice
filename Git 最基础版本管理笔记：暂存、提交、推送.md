
## 1. 学习目标

理解 Git 是做什么的，并掌握最基础的版本管理流程：

- 初始化仓库
- 查看状态
- 暂存文件
- 提交版本
- 推送到远程仓库

---

## 2. Git 是什么

Git 是一个**版本管理工具**。

它的主要作用是：

- 记录文件改了什么
- 记录什么时候改的
- 记录是谁改的
- 保存每次重要修改的历史版本
- 如果改错了，可以回到之前的版本

可以简单理解成：

> Git = 管理文件历史的工具

---

## 3. 这一周要重点理解什么

本周不要求掌握 GitHub 协作，只要求：

1. 理解 Git 是用来做什么的
2. 完成一次最基础的版本管理

也就是掌握这条最小流程：

```text
修改文件 → 暂存 → 提交 → 推送
```

对应的 Git 命令是：

```text
git add → git commit → git push
```

---

## 4. 基本概念

## 4.1 仓库（repository）

仓库就是一个被 Git 管理的目录。

执行：

```bash
git init
```

之后，当前目录就会变成一个 Git 仓库。

Git 会在目录中创建一个隐藏文件夹：

```bash
.git
```

这个 `.git` 用来保存版本信息。

---

## 4.2 工作区

工作区就是你平时直接修改文件的地方。

例如：

```bash
echo "hello" > notes.txt
```

或者你用编辑器修改文件内容，都是在工作区操作。

---

## 4.3 暂存区

暂存区是“准备提交”的区域。

执行：

```bash
git add notes.txt
```

之后，文件修改就进入了暂存区。

可以理解成：

> 这部分修改我已经选好，准备放进下一个版本

---

## 4.4 提交（commit）

提交就是把暂存区中的内容正式保存成一个版本。

执行：

```bash
git commit -m "add notes"
```

之后 Git 就会记录一个新的版本。

---

## 4.5 远程仓库

远程仓库通常指 GitHub、GitLab 等平台上的仓库。

本地提交之后，如果还想把版本同步到远程，就需要执行：

```bash
git push
```

---

## 5. 最核心命令

| 命令 | 作用 |
|------|------|
| `git init` | 初始化仓库 |
| `git status` | 查看当前状态 |
| `git add` | 暂存文件 |
| `git commit -m "说明"` | 提交版本 |
| `git log` | 查看提交历史 |
| `git push` | 推送到远程仓库 |

---

## 6. 最小练习流程



---

### 6.1 创建练习目录

```bash
mkdir git_practice
cd git_practice
```

---

### 6.2 初始化 Git 仓库

```bash
git init
```

执行后，当前目录就开始被 Git 管理。

---

### 6.3 创建一个文件

```bash
echo "This is my first git practice." > notes.txt
```

查看文件内容：

```bash
cat notes.txt
```

---

### 6.4 查看当前状态

```bash
git status
```

此时 Git 会提示：

- 有一个新文件
- 这个文件还没有被跟踪

---

### 6.5 暂存文件

```bash
git add notes.txt
```

再次查看状态：

```bash
git status
```

这时会看到，文件已经进入暂存区。

---

### 6.6 提交版本

```bash
git commit -m "add notes.txt"
```

说明：

- `commit` 表示提交
- `-m` 后面跟的是本次提交说明

---

### 6.7 查看提交历史

```bash
git log
```

你会看到刚才生成的一条提交记录。

---

## 7. Git 用户身份设置

第一次提交时，Git 可能提示你设置用户名和邮箱。

例如：

```text
Please tell me who you are.
```

这时需要设置：

```bash
git config --global user.name "YourName"
git config --global user.email "you@example.com"
```

例如：

```bash
git config --global user.name "ZhangSan"
git config --global user.email "zhangsan@example.com"
```

查看是否设置成功：

```bash
git config --global --list
```

---

## 8. `git status` 的重要性

`git status` 是初学阶段最重要的命令之一。

它可以告诉你：

- 当前目录是不是 Git 仓库
- 哪些文件新建了
- 哪些文件修改了
- 哪些修改已经暂存
- 哪些修改还没有提交

建议在每个关键步骤后都看一次：

```bash
git status
```

---

## 9. `git add`：暂存

### 9.1 暂存单个文件

```bash
git add notes.txt
```

---

### 9.2 暂存当前目录下所有修改

```bash
git add .
```

说明：

- `.` 表示当前目录
- 会把当前目录中的修改一起加入暂存区

初学时建议先明确写文件名，方便理解。

---

## 10. `git commit`：提交

### 10.1 基本写法

```bash
git commit -m "提交说明"
```

例如：

```bash
git commit -m "add study notes"
```

---

### 10.2 提交说明应该怎么写

提交说明应尽量简单清楚，说明这次做了什么。

例如：

```bash
git commit -m "add notes.txt"
git commit -m "update study notes"
git commit -m "fix typo in notes"
```

不太推荐只写：

```bash
git commit -m "update"
```

因为不够清楚。

---

## 11. 修改后再次提交

Git 不是只能提交一次，而是可以不断记录新版本。

例如你第一次提交后，再修改文件：

```bash
echo "Git is a version control tool." >> notes.txt
```

查看状态：

```bash
git status
```

再次暂存：

```bash
git add notes.txt
```

再次提交：

```bash
git commit -m "add one more line to notes"
```

再查看历史：

```bash
git log
```

这时你会看到不止一条提交记录。

---

## 12. `git push`：推送到远程仓库

## 12.1 推送的前提

`git push` 只能在你已经配置好远程仓库的情况下使用。

也就是说：

- 你本地已经是 Git 仓库
- 你已经有至少一次提交
- 你已经关联了远程仓库（如 GitHub）

---

## 12.2 常见推送命令

```bash
git push
```

或者第一次推送常见写法：

```bash
git push -u origin main
```

有些环境可能是：

```bash
git push -u origin master
```

其中：

- `origin`：远程仓库名
- `main` / `master`：分支名

初学阶段先理解为：

> `git push` = 把本地提交同步到远程仓库

---

## 13. 一套完整示例

```bash
mkdir git_practice
cd git_practice
git init
echo "This is my first git practice." > notes.txt
git status
git add notes.txt
git status
git commit -m "add notes.txt"
git log
```

如果已经配置好了远程仓库，再执行：

```bash
git push
```

---

## 14. 典型状态变化流程

可以把 Git 的基础流程理解为下面这样：

### 第一步：新建或修改文件

```bash
echo "hello" > notes.txt
```

此时文件在工作区。

---

### 第二步：暂存

```bash
git add notes.txt
```

此时文件进入暂存区。

---

### 第三步：提交

```bash
git commit -m "add notes"
```

此时 Git 会创建一个正式版本。

---

### 第四步：推送

```bash
git push
```

此时本地提交会同步到远程仓库。

---

## 15. 常见错误与报错解释

## 15.1 `fatal: not a git repository`

报错示例：

```text
fatal: not a git repository (or any of the parent directories): .git
```

意思：

- 当前目录不是 Git 仓库
- 或者上级目录里也没有 `.git`

解决办法：

```bash
git init
```

或者进入正确的 Git 仓库目录。

---

## 15.2 `Please tell me who you are`

报错示例：

```text
Please tell me who you are.
```

意思：

- Git 提交时不知道你是谁
- 还没有设置 `user.name` 和 `user.email`

解决办法：

```bash
git config --global user.name "YourName"
git config --global user.email "you@example.com"
```

---

## 15.3 `fatal: empty ident name`

报错示例：

```text
fatal: empty ident name not allowed
```

意思：

- Git 的用户名为空
- 只有邮箱，没有名字

解决办法：

```bash
git config --global user.name "YourName"
git config --global user.email "you@example.com"
```

---

## 15.4 没提交就想推送

错误理解：

```bash
git push
```

如果你还没有 `commit`，通常无法正常推送。

正确顺序应是：

```bash
git add
git commit
git push
```

---

## 16. 初学者最容易混淆的地方

### `git add` 不是提交

- `git add`：只是暂存
- `git commit`：才是真正生成版本

---

### `git push` 不是本地保存

- 本地保存版本靠的是 `git commit`
- `git push` 是把本地版本上传到远程仓库

---

### `git status` 要经常看

不会时先执行：

```bash
git status
```

这是最好的习惯之一。

---

## 17. 记忆方法

可以这样记：

- `git add`：放进暂存区
- `git commit`：正式保存一个版本
- `git push`：上传到远程仓库

一句话总结：

> 改文件 → 暂存 → 提交 → 推送

---

## 18. 自测题

### 题目 1

把当前目录初始化为 Git 仓库。

答案：

```bash
git init
```

---

### 题目 2

查看当前仓库状态。

答案：

```bash
git status
```

---

### 题目 3

把 `notes.txt` 加入暂存区。

答案：

```bash
git add notes.txt
```

---

### 题目 4

提交并写说明“add notes”。

答案：

```bash
git commit -m "add notes"
```

---

### 题目 5

查看提交历史。

答案：

```bash
git log
```

---

### 题目 6

把本地提交同步到远程仓库。

答案：

```bash
git push
```

---

## 19. 总结

Git 是一个版本管理工具，用来记录文件历史。

本周最基础需要掌握的流程是：

```text
修改文件 → git add → git commit → git push
```

最核心的命令有：

```bash
git init
git status
git add 文件名
git commit -m "说明"
git log
git push
```

初学阶段最重要的是：

1. 理解 Git 是管理版本历史的工具
2. 理解 `add`、`commit`、`push` 的区别
3. 能自己完成一次最基础的版本管理流程
4. 养成经常看 `git status` 的习惯

---
