
## 1. 学习目标

掌握以下基础命令：

- `pwd`
- `ls`
- `cd`
- `mkdir`
- `cp`
- `mv`
- `rm`


---

## 2. 命令作用总览

| 命令 | 作用 | 简单理解 |
|------|------|----------|
| `pwd` | 显示当前所在目录 | 我现在在哪 |
| `ls` | 查看当前目录内容 | 这里有什么 |
| `cd` | 切换目录 | 进入/离开目录 |
| `mkdir` | 创建新目录 | 新建文件夹 |
| `cp` | 复制文件或目录 | 复制 |
| `mv` | 移动或重命名文件/目录 | 搬家 / 改名 |
| `rm` | 删除文件或目录 | 删除 |

---

## 3. 常用命令详解

### 3.1 `pwd`

显示当前工作目录。

```bash
pwd


示例输出：

```bash
/home/username/linux_basic_practice
```

说明：

- `pwd` 的意思是 **print working directory**
- 当你不知道自己当前在哪个目录时，可以先输入 `pwd`

---

### 3.2 `ls`

查看当前目录中的文件和文件夹。

```bash
ls
```

常见用法：

```bash
ls -l
ls -a
ls -lh
```

说明：

- `ls`：列出当前目录内容
- `ls -l`：显示详细信息
- `ls -a`：显示隐藏文件
- `ls -lh`：以更容易阅读的方式显示文件大小

---

### 3.3 `cd`

切换目录。

进入某个目录：

```bash
cd chapter1
```

返回上一级目录：

```bash
cd ..
```

回到家目录：

```bash
cd ~
```

说明：

- `cd` 的意思是 **change directory**
- `cd ..` 很常用，表示返回上一级目录
- `cd ~` 表示回到当前用户的家目录

---

### 3.4 `mkdir`

创建新目录。

```bash
mkdir chapter1
```

一次创建多个目录：

```bash
mkdir dirA dirB dirC
```

说明：

- `mkdir` 的意思是 **make directory**
- 它用来新建文件夹

---

### 3.5 `cp`

复制文件或目录。

复制文件：

```bash
cp a.txt b.txt
```

表示把 `a.txt` 复制成 `b.txt`

复制目录：

```bash
cp -r folder1 folder2
```

说明：

- `cp` 的意思是 **copy**
- 复制目录时通常需要加 `-r`
- `-r` 表示递归复制整个目录

---

### 3.6 `mv`

移动文件，或者给文件改名。

移动文件到某个目录：

```bash
mv a.txt data/
```

给文件改名：

```bash
mv oldname.txt newname.txt
```

说明：

- `mv` 的意思是 **move**
- 它有两个常见用途：
  - 移动文件或目录
  - 重命名文件或目录

---

### 3.7 `rm`

删除文件或目录。

删除文件：

```bash
rm a.txt
```

删除目录：

```bash
rm -r folder1
```

说明：

- `rm` 的意思是 **remove**
- 删除目录时常用 `rm -r`
- 这个命令要小心使用，因为删除后通常不容易恢复

---

## 4. 补充命令：`touch`


作用：创建空文件

```bash
touch notes.txt
```

说明：

- 如果想练习 `cp`、`mv`、`rm`，通常要先有一个文件
- `touch` 可以快速创建一个空文件，方便练习

---

## 5. 基础练习流程

### 5.1 创建练习目录

```bash
mkdir linux_basic_practice
cd linux_basic_practice
pwd
ls
```

---

### 5.2 创建目录并进入

```bash
mkdir chapter1
ls
cd chapter1
pwd
```

---

### 5.3 创建文件并查看

```bash
touch notes.txt
ls
```

---

### 5.4 复制文件

```bash
cp notes.txt notes_copy.txt
ls
```

---

### 5.5 重命名文件

```bash
mv notes_copy.txt report.txt
ls
```

---

### 5.6 创建备份目录并移动文件

```bash
mkdir backup
mv report.txt backup/
ls
ls backup
```

---

### 5.7 删除文件

```bash
rm notes.txt
ls
```

---

### 5.8 删除目录中的文件

```bash
rm backup/report.txt
ls backup
```

---

### 5.9 删除目录

```bash
rm -r backup
ls
```

---

### 5.10 返回上一级目录

```bash
cd ..
pwd
```

---

## 6. 一套完整可直接练习的命令

```bash
mkdir linux_basic_practice
cd linux_basic_practice
pwd
ls
mkdir chapter1
ls
cd chapter1
pwd
touch notes.txt
ls
cp notes.txt notes_copy.txt
ls
mv notes_copy.txt report.txt
ls
mkdir backup
mv report.txt backup/
ls
ls backup
rm notes.txt
ls
rm backup/report.txt
ls backup
rm -r backup
ls
cd ..
pwd
```

---

## 7. 自测题

### 题目 1

查看你当前所在的目录。

答案：

```bash
pwd
```

---

### 题目 2

查看当前目录里有什么内容。

答案：

```bash
ls
```

---

### 题目 3

创建一个名为 `study` 的目录。

答案：

```bash
mkdir study
```

---

### 题目 4

进入 `study` 目录。

答案：

```bash
cd study
```

---

### 题目 5

创建一个名为 `file1.txt` 的空文件。

答案：

```bash
touch file1.txt
```

---

### 题目 6

把 `file1.txt` 复制成 `file2.txt`。

答案：

```bash
cp file1.txt file2.txt
```

---

### 题目 7

把 `file2.txt` 改名为 `result.txt`。

答案：

```bash
mv file2.txt result.txt
```

---

### 题目 8

删除 `file1.txt`。

答案：

```bash
rm file1.txt
```

---

### 题目 9

返回上一级目录。

答案：

```bash
cd ..
```

---

### 题目 10

删除 `study` 目录。

如果目录为空：

```bash
rmdir study
```

如果目录不为空：

```bash
rm -r study
```

---

## 8. 学习方法

学习这些命令时，不要只背定义，建议采用“命令 + 立即检查结果”的方式。

例如：

```bash
mkdir test
ls
cd test
pwd
```

这样你可以马上看到：

- 目录是否创建成功
- 是否真的进入了目标目录
- 当前路径有没有变化

这种方式比死记硬背更有效。

---

## 9. 常见错误

### 9.1 把 `ls` 写成 `Is`

错误写法：

```bash
Is
```

正确写法：

```bash
ls
```

说明：

- `ls` 是小写字母 `l`
- 不是大写字母 `I`

---

### 9.2 忘记 Linux 区分大小写

例如：

```bash
cd Study
```

和

```bash
cd study
```

可能表示两个完全不同的目录。

说明：

- Linux 对大小写敏感
- 文件名和目录名必须写准确

---

### 9.3 删除命令用错

例如：

```bash
rm -r folder1
```

说明：

- 这个命令会删除整个目录及其内容
- 使用前一定要确认自己删的是正确目标

---

## 10. 速记版

可以这样记忆：

- `pwd`：我在哪
- `ls`：这里有什么
- `cd`：进入/离开目录
- `mkdir`：新建目录
- `cp`：复制
- `mv`：移动 / 改名
- `rm`：删除
- `touch`：创建空文件

---

## 11. 总结


1. `pwd`：先看自己在哪
2. `ls`：再看这里有什么
3. `cd`：切换到目标目录
4. `mkdir`：创建目录
5. `cp`：复制文件
6. `mv`：移动或重命名
7. `rm`：删除文件或目录


---
