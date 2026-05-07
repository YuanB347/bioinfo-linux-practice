
## 1. 学习目标

理解并掌握：

- 什么是绝对路径
- 什么是相对路径
- 二者的区别
- `.`、`..`、`~` 的含义
- 如何在终端中用路径配合 `cd`、`ls` 等命令进行操作

---

## 2. 什么是路径

在 Linux 中，**路径**就是文件或目录的位置描述。

例如：

```bash
/home/jeffrey/study/chapter1

这个路径表示：

- 从根目录 `/` 开始
- 进入 `home`
- 再进入 `jeffrey`
- 再进入 `study`
- 再进入 `chapter1`

简单理解：  
**路径就是“地址”。**

---

```

## 3. 绝对路径

### 3.1 定义

**绝对路径**是从**根目录 `/`** 开始写的完整地址。

凡是**以 `/` 开头**的路径，通常就是绝对路径。

例如：

```bash
/home/jeffrey/study/chapter1
```

```bash
/etc/hosts
```

### 3.2 特点

绝对路径的特点：

- 从根目录 `/` 开始
- 地址完整
- 不依赖你当前所在的位置
- 无论你现在在哪，只要路径正确，都可以直接访问目标

---

### 3.3 示例

进入某个目录：

```bash
cd /home/jeffrey/study/chapter1
```e/jeffrey/study/chapter1
```


查看某个目录内容：

```bash
ls /home/jeffrey/study


复制某个文件：

```bash
cp /home/jeffrey/a.txt /home/jeffrey/backup/
```

---

## 4. 相对路径

### 4.1 定义

**相对路径**不是从 `/` 开始写，而是**相对于当前目录**来说的路径。

也就是说，相对路径依赖于你现在所在的位置。

---

### 4.2 特点

相对路径的特点：

- 不一定以 `/` 开头
- 依赖当前工作目录
- 写法通常更短
- 适合在当前目录附近操作文件和目录

---

### 4.3 示例

假设当前目录是：

```bash
/home/jeffrey
```

如果想进入：

```bash
/home/jeffrey/study/chapter1
```

可以写：

```bash
cd study/chapter1
```

这里的 `study/chapter1` 就是相对路径。

---

## 5. 绝对路径与相对路径的区别

| 项目 | 绝对路径 | 相对路径 |
|------|----------|----------|
| 起点 | 根目录 `/` | 当前目录 |
| 是否依赖当前位置 | 不依赖 | 依赖 |
| 写法特点 | 通常较长，以 `/` 开头 | 通常较短，不一定以 `/` 开头 |
| 使用场景 | 想精确定位某个位置 | 在当前目录附近操作更方便 |

---

## 6. 例子对比

假设当前目录是：

```bash
/home/jeffrey
```

目标目录是：

```bash
/home/jeffrey/study/chapter1
```

### 用绝对路径进入

```bash
cd /home/jeffrey/study/chapter1
```

### 用相对路径进入

```bash
cd study/chapter1
```

这两种写法都能到同一个目录。

区别在于：

- 第一种写法写的是完整地址
- 第二种写法是从当前目录出发写的

---

## 7. 当前目录的概念

相对路径必须依赖“当前目录”。

查看当前目录的命令：

```bash
pwd
```

例如输出：

```bash
/home/jeffrey/study
```

这表示你当前就在 `/home/jeffrey/study` 这个目录中。

所以你写相对路径时，一定要先知道自己当前在哪。

---

## 8. 常见特殊符号

### 8.1 `.` 表示当前目录

```bash
.
```

意思是当前目录本身。

例如：

```bash
ls .
```

表示查看当前目录内容。

```bash
cp a.txt ./backup/
```

表示把当前目录中的 `a.txt` 复制到当前目录下的 `backup` 文件夹中。

---

### 8.2 `..` 表示上一级目录

```bash
..
```

意思是当前目录的上一级目录。

例如：

```bash
cd ..
```

表示返回上一级目录。

如果当前在：

```bash
/home/jeffrey/study/chapter1
```

执行：

```bash
cd ..
```

就会回到：

```bash
/home/jeffrey/study
```

---

### 8.3 `../目录名`

表示先回到上一级，再进入某个目录。

例如当前在：

```bash
/home/jeffrey/study/chapter1
```

想进入：

```bash
/home/jeffrey/study/chapter2
```

可以写：

```bash
cd ../chapter2
```

解释：

- `..`：回到 `study`
- `chapter2`：再进入 `chapter2`

---

### 8.4 `~` 表示家目录

```bash
~
```

表示当前用户的家目录。

例如：

```bash
cd ~
```

通常等价于：

```bash
cd /home/jeffrey
```

如果当前用户名是 `jeffrey`，那么 `~` 就代表：

```bash
/home/jeffrey
```

---

## 9. 如何判断一个路径是绝对路径还是相对路径

### 判断方法

看它是不是以 `/` 开头。

### 例子

绝对路径：

```bash
/home/jeffrey/study
```

```bash
/usr/bin
```

```bash
/etc/hosts
```

相对路径：

```bash
study
```

```bash
study/chapter1
```

```bash
../chapter2
```

```bash
./a.txt
```

---

## 10. 学习路径时的思路

每次看到一个路径问题，先问自己两个问题：

### 问题 1：我现在在哪？

用命令查看：

```bash
pwd
```

### 问题 2：我要去哪里？

明确你的目标目录或目标文件。

然后再判断：

- 如果想直接写完整地址，用**绝对路径**
- 如果想从当前位置一步一步走过去，用**相对路径**

---

## 11. 入门练习

### 11.1 创建练习目录

```bash
mkdir -p path_practice/study/chapter1
mkdir -p path_practice/study/chapter2
cd path_practice
pwd
```

---

### 11.2 练习绝对路径

无论当前在哪，都进入 `chapter1`：

```bash
cd /home/jeffrey/path_practice/study/chapter1
pwd
```

> 注意：这里的用户名 `jeffrey` 要改成你自己的用户名。

---

### 11.3 练习相对路径

假设当前在：

```bash
/home/jeffrey/path_practice
```

进入 `chapter1`：

```bash
cd study/chapter1
pwd
```

---

### 11.4 练习 `..`

假设当前在：

```bash
/home/jeffrey/path_practice/study/chapter1
```

返回上一级：

```bash
cd ..
pwd
```

进入同级目录 `chapter2`：

```bash
cd chapter2
pwd
```

或者一步完成：

```bash
cd ../chapter2
pwd
```

---

## 12. 常见命令中的路径用法

### 12.1 `cd`

使用绝对路径：

```bash
cd /home/jeffrey/study
```

使用相对路径：

```bash
cd study
```

---

### 12.2 `ls`

查看绝对路径目录内容：

```bash
ls /home/jeffrey/study
```

查看相对路径目录内容：

```bash
ls study
```

查看当前目录：

```bash
ls .
```

---

### 12.3 `cp`

复制文件时也可以用路径。

例如：

```bash
cp /home/jeffrey/a.txt /home/jeffrey/backup/
```

或者如果当前目录就在 `/home/jeffrey`：

```bash
cp a.txt backup/
```

---

### 12.4 `mv`

移动文件时同样可以配合路径使用。

```bash
mv /home/jeffrey/a.txt /home/jeffrey/study/
```

或者：

```bash
mv a.txt study/
```

---

## 13. 常见错误

### 13.1 不知道当前目录就乱写相对路径

相对路径依赖当前位置。

所以写相对路径前，最好先输入：

```bash
pwd
```

---

### 13.2 把绝对路径写漏了 `/`

错误写法：

```bash
cd home/jeffrey
```

这通常不是绝对路径。

正确写法：

```bash
cd /home/jeffrey
```

---

### 13.3 不会使用 `..`

写很长的路径，其实可以用 `..` 简化。

例如从：

```bash
/home/jeffrey/study/chapter1
```

去：

```bash
/home/jeffrey/study/chapter2
```

不必重新写完整路径，可以直接写：

```bash
cd ../chapter2
```

---

### 13.4 混淆 `.` 和 `..`

- `.` 表示当前目录
- `..` 表示上一级目录

不要混淆。

---

## 14. 记忆方法

可以这样记：

- **绝对路径**：完整地址，从 `/` 开始
- **相对路径**：从当前目录出发的地址
- **`.`**：当前目录
- **`..`**：上一级目录
- **`~`**：家目录

---

## 15. 速记版

### 绝对路径

- 从 `/` 开始
- 完整地址
- 不依赖当前位置

例如：

```bash
/home/jeffrey/study/chapter1
```

### 相对路径

- 从当前目录开始
- 依赖当前位置
- 通常更短

例如：

```bash
study/chapter1
```

### 特殊符号

- `.`：当前目录
- `..`：上一级目录
- `~`：家目录

---

## 16. 总结


1. **绝对路径**：从 `/` 开始写完整地址
2. **相对路径**：从当前目录开始写地址
3. **不会时先用 `pwd` 看自己在哪**

学习路径最好的方法不是只看定义，而是多在终端里练习：

- 先 `pwd`
- 再 `ls`
- 再用 `cd` 练绝对路径和相对路径
- 多练 `..`、`.` 和 `~`



---
