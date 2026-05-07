

## 1. 学习目标

理解并掌握以下内容：

- 什么是前台任务和后台任务
- `nohup` 的基本作用和用法
- `screen`、`tmux`、`zellij` 的用途
- 如何在断开终端后让任务继续运行
- 如何创建、断开、重新连接会话

---

## 2. 这部分内容在学什么

这部分的核心问题是：

> 当你在 Linux 终端里运行一个耗时很长的任务时，如果你关闭终端、退出 SSH 或网络断开，任务怎么继续跑？

例如：

```bash
python analysis.py
```

如果这是一个运行很久的程序，你直接在普通终端里启动它，然后关闭窗口，程序通常也会跟着终止。

所以需要学习一些工具来解决这个问题。

---

## 3. 一句话区分这些工具

| 工具 | 作用 | 简单理解 |
|------|------|----------|
| `nohup` | 让某个命令在终端断开后继续运行 | 保命令 |
| `screen` | 创建可断开、可恢复的终端会话 | 保会话 |
| `tmux` | 创建可断开、可恢复的终端会话 | 保会话 |
| `zellij` | 现代化的终端会话管理工具 | 保会话 |

可以简单记成：

- `nohup`：保的是“命令”
- `screen` / `tmux` / `zellij`：保的是“终端会话”

---

## 4. 前台运行与后台运行

### 4.1 前台运行

例如：

```bash
python analysis.py
```

这个程序会占用当前终端。  
你一般要等它跑完，才能继续输入别的命令。

如果这时关闭终端，程序通常也会结束。

---

### 4.2 后台运行

把任务放到后台后，终端还能继续使用。

例如：

```bash
sleep 300 &
```

说明：

- `sleep 300` 会等待 300 秒
- `&` 表示把这个任务放到后台运行

但是仅仅加 `&` 不一定能保证你关闭终端后任务还活着。  
因此长期任务通常还要结合 `nohup` 或 `tmux` 使用。

---

## 5. `nohup`

### 5.1 作用

`nohup` 的意思可以理解为：

**no hang up**  
即：即使终端挂断，命令也继续运行。

---

### 5.2 基本用法

```bash
nohup 命令 &
```

例如：

```bash
nohup python analysis.py &
```

说明：

- `nohup`：避免命令随着终端退出而终止
- `&`：放到后台运行

---

### 5.3 输出文件

如果没有指定输出位置，程序输出通常会写到：

```bash
nohup.out
```

可以查看：

```bash
cat nohup.out
```

或者：

```bash
less nohup.out
```

---

### 5.4 常见写法

更常见的形式是：

```bash
nohup python analysis.py > run.log 2>&1 &
```

说明：

- `> run.log`：把标准输出写入 `run.log`
- `2>&1`：把错误输出也写到同一个文件
- `&`：后台运行

初学阶段可以先把它整体记住，不必马上深究所有符号。

---

### 5.5 示例

### 示例 1：简单后台运行

```bash
nohup sleep 120 &
```

### 示例 2：保存输出到日志文件

```bash
nohup sleep 120 > sleep.log 2>&1 &
```

---

### 5.6 查看是否还在运行

可以用：

```bash
ps -ef | grep sleep
```

或者：

```bash
ps -ef | grep analysis.py
```

如果还能看到对应进程，说明任务还在运行。

---

### 5.7 适用场景

- 只想让某个命令持续运行
- 不需要返回原来的终端界面继续操作
- 适合简单、单独的长任务

---

## 6. `screen`

### 6.1 作用

`screen` 是一个终端会话管理工具。  
它可以创建一个“可断开、可恢复”的终端会话。

意思是：

- 你可以在 `screen` 里运行程序
- 暂时离开这个会话
- 之后再重新连接回来

---

### 6.2 基本用法

启动一个 `screen` 会话：

```bash
screen
```

---

### 6.3 断开会话

在 `screen` 中按：

```text
Ctrl + a
然后按 d
```

说明：

- 先按住 `Ctrl` 再按 `a`
- 松开后按 `d`
- 会话会断开，但里面的任务会继续运行

---

### 6.4 查看会话列表

```bash
screen -ls
```

---

### 6.5 重新连接会话

```bash
screen -r
```

如果有多个会话，可能需要指定会话编号。

---

### 6.6 适用场景

- 服务器上运行长任务
- 需要回来继续看程序运行情况
- 老系统或老服务器环境中非常常见

---

## 7. `tmux`

### 7.1 作用

`tmux` 和 `screen` 类似，也是一个终端复用器。  
它允许你创建、断开、重新连接会话。

很多现代 Linux 用户和服务器更常用 `tmux`。

---

### 7.2 为什么常用 `tmux`

`tmux` 比 `nohup` 更灵活，因为：

- 不只是让程序继续跑
- 还能保留一个完整的终端环境
- 以后可以回到原来的会话继续操作

---

### 7.3 创建会话

最简单写法：

```bash
tmux
```

更常见的是给会话命名：

```bash
tmux new -s work
```

这里：

- `new`：新建会话
- `-s work`：会话名字叫 `work`

---

### 7.4 在会话中运行命令

例如：

```bash
python analysis.py
```

或者：

```bash
sleep 300
```

---

### 7.5 断开会话

在 `tmux` 中按：

```text
Ctrl + b
然后按 d
```

说明：

- 先按 `Ctrl+b`
- 松开后按 `d`
- 这样就会从当前 `tmux` 会话中退出，但会话本身还在

---

### 7.6 查看会话列表

```bash
tmux ls
```

---

### 7.7 重新连接会话

```bash
tmux attach -t work
```

其中 `work` 是会话名。

---

### 7.8 最小练习流程

创建会话：

```bash
tmux new -s study
```

运行一个测试命令：

```bash
sleep 300
```

断开会话：

```text
Ctrl+b d
```

查看会话：

```bash
tmux ls
```

重新进入会话：

```bash
tmux attach -t study
```

---

### 7.9 适用场景

- 长时间运行分析流程
- 远程服务器上持续工作
- 需要中途断开连接后再回来
- 同时管理多个任务

---

## 8. `zellij`

### 8.1 作用

`zellij` 也是一个终端会话管理工具，定位和 `tmux` 类似。

它通常被认为：

- 界面更现代
- 使用体验更友好
- 对新用户比较直观

但并不是所有系统都默认安装。

---

### 8.2 基本理解

如果已经理解了 `screen` 和 `tmux`，那么可以把 `zellij` 看成同类工具：

- 都可以创建可恢复的终端会话
- 都适合长任务运行
- 都适合远程服务器工作

---

---

## 9. 这几个工具的区别

| 工具 | 保留什么 | 是否能回来继续操作原终端 | 典型用途 |
|------|----------|--------------------------|----------|
| `nohup` | 命令本身 | 不行 | 只想让命令继续跑 |
| `screen` | 终端会话 | 可以 | 老牌会话管理 |
| `tmux` | 终端会话 | 可以 | 现代常用会话管理 |
| `zellij` | 终端会话 | 可以 | 更现代的会话管理 |

---

## 10. 应该怎么选择

### 只想让一个程序继续运行

用：

```bash
nohup 命令 &
```

例如：

```bash
nohup python analysis.py > run.log 2>&1 &
```

---

### 想以后回来继续看、继续操作

用：

- `tmux`
- `screen`
- `zellij`

其中初学者更推荐先学：

```bash
tmux
```

---

## 11. 基础练习

### 11.1 `nohup` 练习

```bash
nohup sleep 120 > sleep.log 2>&1 &
```

查看日志：

```bash
cat sleep.log
```

查看进程：

```bash
ps -ef | grep sleep
```

---

### 11.2 `tmux` 练习

创建会话：

```bash
tmux new -s mytest
```

运行命令：

```bash
sleep 120
```

断开会话：

```text
Ctrl+b d
```

查看会话列表：

```bash
tmux ls
```

重新连接：

```bash
tmux attach -t mytest
```

---

### 11.3 `screen` 练习

启动：

```bash
screen
```

运行命令：

```bash
sleep 120
```

断开：

```text
Ctrl+a d
```

查看会话：

```bash
screen -ls
```

重新连接：

```bash
screen -r
```

---

## 12. 现在最值得优先记住的命令

### `nohup`

```bash
nohup 命令 &
nohup 命令 > run.log 2>&1 &
```

---

### `tmux`

```bash
tmux new -s 会话名
tmux ls
tmux attach -t 会话名
```

断开快捷键：

```text
Ctrl+b d
```

---

### `screen`

```bash
screen
screen -ls
screen -r
```

断开快捷键：

```text
Ctrl+a d
```

---

## 13. 常见错误

### 13.1 只加 `&` 但没有用 `nohup`

例如：

```bash
python analysis.py &
```

这会放到后台，但如果终端关闭，程序不一定能继续运行。

对于真正的长期任务，更常见的是：

```bash
nohup python analysis.py > run.log 2>&1 &
```

---

### 13.2 忘记日志文件

运行长期任务时，最好把输出写入日志文件：

```bash
nohup python analysis.py > run.log 2>&1 &
```

这样以后出错时可以看日志。

---

### 13.3 忘记 `tmux` / `screen` 的断开快捷键

- `tmux`：`Ctrl+b d`
- `screen`：`Ctrl+a d`

这是最重要的基础操作之一。

---

### 13.4 会话断开后不知道怎么回来

`tmux`：

```bash
tmux ls
tmux attach -t 会话名
```

`screen`：

```bash
screen -ls
screen -r
```

---

## 14. 记忆方法

可以这样记：

- `nohup`：保命令
- `screen`：保终端
- `tmux`：保终端
- `zellij`：保终端

也可以这样理解：

- `nohup`：把任务丢出去自己跑
- `tmux` / `screen` / `zellij`：给你留一个随时能回来的工作房间

---

## 15. 自测题

### 题目 1

让 `analysis.py` 在后台运行，并且退出终端后继续执行。

答案：

```bash
nohup python analysis.py > run.log 2>&1 &
```

---

### 题目 2

查看 `tmux` 当前有哪些会话。

答案：

```bash
tmux ls
```

---

### 题目 3

创建一个名为 `study` 的 `tmux` 会话。

答案：

```bash
tmux new -s study
```

---

### 题目 4

在 `tmux` 中如何暂时离开但不关闭会话？

答案：

```text
Ctrl+b d
```

---

### 题目 5

重新连接到名为 `study` 的 `tmux` 会话。

答案：

```bash
tmux attach -t study
```

---

### 题目 6

在 `screen` 中如何断开会话？

答案：

```text
Ctrl+a d
```

---

## 16. 总结

这部分内容的核心是学会管理长期运行任务。

### 如果只是想让程序继续跑

用：

```bash
nohup 命令 > run.log 2>&1 &
```

### 如果想以后回来继续看终端、继续操作

用：

- `tmux`
- `screen`
- `zellij`

其中初学阶段最推荐优先掌握：

1. `nohup`
2. `tmux`

最重要的入门结论是：

- `nohup`：保命令
- `tmux` / `screen` / `zellij`：保会话



---
