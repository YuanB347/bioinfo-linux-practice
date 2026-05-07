

## 1. 学习目标

掌握以下 5 个常用文本处理命令：

- `grep`
- `cut`
- `awk`
- `sort`
- `uniq`

理解它们的基本作用，并能用它们完成简单的文本搜索、提取、排序和去重操作。

---

## 2. 总体理解

这 5 个命令都是 Linux 中文本处理的基础工具。

| 命令 | 作用 | 简单理解 |
|------|------|----------|
| `grep` | 查找包含某个内容的行 | 找 |
| `cut` | 按分隔符提取指定列 | 切列 |
| `awk` | 按列处理和筛选文本 | 按列处理 |
| `sort` | 对文本内容排序 | 排序 |
| `uniq` | 去掉重复行或统计重复行 | 去重 |

可以简单记成：

- `grep`：找内容
- `cut`：切出某几列
- `awk`：按列分析和处理
- `sort`：把内容排好顺序
- `uniq`：去掉重复内容

---

## 3. 练习文件准备

先创建一个练习目录并建立测试文件。

```bash
mkdir text_process_practice
cd text_process_practice
cat > students.txt
```

输入以下内容：

```text
Tom 18 Math
Jerry 20 English
Tom 18 Math
Alice 19 Biology
Bob 21 Math
Lucy 18 English
```

输入完成后按：

```text
Ctrl + D
```

查看文件内容：

```bash
cat students.txt
```

---

## 4. `grep`

### 4.1 作用

`grep` 用来在文件中查找包含某个关键词的行。

### 4.2 基本用法

```bash
grep 关键词 文件名
```

例如：

```bash
grep Tom students.txt
```

输出：

```text
Tom 18 Math
Tom 18 Math
```

说明：

- `grep` 会查找所有包含 `Tom` 的行
- 输出的是整行，不只是关键词本身

---

### 4.3 更多示例

查找包含 `Math` 的行：

```bash
grep Math students.txt
```

查找包含 `English` 的行：

```bash
grep English students.txt
```

---

### 4.4 适用场景

- 在文本中查找某个名字
- 在日志中查找错误信息
- 在结果文件中查找某个基因或样本名

---

## 5. `sort`

### 5.1 作用

`sort` 用来对文本内容进行排序。

### 5.2 基本用法

```bash
sort 文件名
```

例如：

```bash
sort students.txt
```

说明：

- `sort` 默认按整行进行排序
- 一般按字典顺序排列

---

### 5.3 示例

如果有一个名字文件 `names.txt`：

```text
Tom
Jerry
Tom
Alice
Bob
Lucy
```

执行：

```bash
sort names.txt
```

输出：

```text
Alice
Bob
Jerry
Lucy
Tom
Tom
```

---

### 5.4 适用场景

- 对文件内容排序
- 为 `uniq` 做准备
- 对结果进行初步整理

---

## 6. `uniq`

### 6.1 作用

`uniq` 用来去掉重复的相邻行，或者统计重复次数。

### 6.2 基本用法

```bash
uniq 文件名
```

但是要注意：

> `uniq` 只能处理“相邻的重复行”。

所以通常需要先排序，再去重。

---

### 6.3 常见写法

```bash
sort names.txt | uniq
```

说明：

- 先排序
- 再去掉重复项

---

### 6.4 统计重复次数

```bash
sort names.txt | uniq -c
```

输出示例：

```text
1 Alice
1 Bob
1 Jerry
1 Lucy
2 Tom
```

说明：

- `-c` 表示统计每一行出现的次数

---

### 6.5 适用场景

- 去重
- 统计某些名称出现的频率
- 查看某列中有哪些唯一值

---

## 7. `cut`

### 7.1 作用

`cut` 用来按分隔符提取指定列。

### 7.2 基本用法

```bash
cut -d "分隔符" -f 列号 文件名
```

其中：

- `-d`：指定分隔符
- `-f`：指定要提取的列

---

### 7.3 示例文件准备

建立一个逗号分隔文件：

```bash
cat > scores.csv
```

输入：

```text
Tom,18,Math
Jerry,20,English
Alice,19,Biology
Bob,21,Math
```

按 `Ctrl + D` 结束。

---

### 7.4 示例

提取第 1 列：

```bash
cut -d "," -f 1 scores.csv
```

输出：

```text
Tom
Jerry
Alice
Bob
```

提取第 2 列：

```bash
cut -d "," -f 2 scores.csv
```

提取第 3 列：

```bash
cut -d "," -f 3 scores.csv
```

---

### 7.5 特点

- 适合处理分隔符清楚的文件
- 常见于 CSV、TSV 等结构化文件
- 如果文件是复杂空格分隔，`awk` 往往更灵活

---

## 8. `awk`

### 8.1 作用

`awk` 用来按列处理文本内容，是非常强大的文本处理工具。

初学时可以先把它理解为：

**按列读取每一行，然后打印、筛选或处理。**

---

### 8.2 基本用法

```bash
awk '{print $1}' 文件名
```

其中：

- `$1` 表示第 1 列
- `$2` 表示第 2 列
- `$3` 表示第 3 列
- 依此类推

---

### 8.3 示例

打印 `students.txt` 的第 1 列：

```bash
awk '{print $1}' students.txt
```

输出：

```text
Tom
Jerry
Tom
Alice
Bob
Lucy
```

打印第 2 列：

```bash
awk '{print $2}' students.txt
```

打印第 1 列和第 3 列：

```bash
awk '{print $1, $3}' students.txt
```

输出：

```text
Tom Math
Jerry English
Tom Math
Alice Biology
Bob Math
Lucy English
```

---

### 8.4 条件筛选

查找年龄大于 18 的行：

```bash
awk '$2 > 18' students.txt
```

输出：

```text
Jerry 20 English
Alice 19 Biology
Bob 21 Math
```

查找年龄大于 18 的姓名：

```bash
awk '$2 > 18 {print $1}' students.txt
```

输出：

```text
Jerry
Alice
Bob
```

---

### 8.5 特点

- 比 `cut` 更灵活
- 可以按列打印
- 可以加条件筛选
- 是后续深入学习文本处理的重要工具

---

## 9. 命令配合使用

这几个命令经常组合使用。

---

### 9.1 提取名字列

```bash
awk '{print $1}' students.txt
```

---

### 9.2 提取名字后排序

```bash
awk '{print $1}' students.txt | sort
```

---

### 9.3 提取名字后去重

```bash
awk '{print $1}' students.txt | sort | uniq
```

输出：

```text
Alice
Bob
Jerry
Lucy
Tom
```

---

### 9.4 统计每个名字出现次数

```bash
awk '{print $1}' students.txt | sort | uniq -c
```

输出：

```text
1 Alice
1 Bob
1 Jerry
1 Lucy
2 Tom
```

---

### 9.5 查找包含某课程的行

```bash
grep Math students.txt
```

---

### 9.6 找出年龄大于 18 的学生姓名

```bash
awk '$2 > 18 {print $1}' students.txt
```

---

## 10. 常见用途总结

| 需求 | 命令示例 |
|------|----------|
| 查找包含某关键词的行 | `grep Tom students.txt` |
| 取第 1 列 | `awk '{print $1}' students.txt` |
| 提取 CSV 第 2 列 | `cut -d "," -f 2 scores.csv` |
| 排序 | `sort students.txt` |
| 去重 | `sort names.txt | uniq` |
| 统计重复次数 | `sort names.txt | uniq -c` |

---

## 11. 基础练习流程

### 11.1 查看原始文件

```bash
cat students.txt
```

---

### 11.2 搜索关键词

```bash
grep Tom students.txt
grep Math students.txt
```

---

### 11.3 提取列

```bash
awk '{print $1}' students.txt
awk '{print $2}' students.txt
awk '{print $1, $3}' students.txt
```

---

### 11.4 条件筛选

```bash
awk '$2 > 18' students.txt
awk '$2 > 18 {print $1}' students.txt
```

---

### 11.5 排序与去重

```bash
awk '{print $1}' students.txt | sort
awk '{print $1}' students.txt | sort | uniq
awk '{print $1}' students.txt | sort | uniq -c
```

---

### 11.6 练习 `cut`

```bash
cut -d "," -f 1 scores.csv
cut -d "," -f 2 scores.csv
cut -d "," -f 3 scores.csv
```

---

## 12. 一套完整可直接练习的命令

```bash
mkdir text_process_practice
cd text_process_practice
cat > students.txt
```

输入：

```text
Tom 18 Math
Jerry 20 English
Tom 18 Math
Alice 19 Biology
Bob 21 Math
Lucy 18 English
```

按 `Ctrl + D` 保存。

然后继续：

```bash
cat students.txt
grep Tom students.txt
grep Math students.txt
sort students.txt
awk '{print $1}' students.txt
awk '{print $2}' students.txt
awk '{print $1, $3}' students.txt
awk '$2 > 18' students.txt
awk '$2 > 18 {print $1}' students.txt
awk '{print $1}' students.txt | sort
awk '{print $1}' students.txt | sort | uniq
awk '{print $1}' students.txt | sort | uniq -c
cat > scores.csv
```

输入：

```text
Tom,18,Math
Jerry,20,English
Alice,19,Biology
Bob,21,Math
```

按 `Ctrl + D` 保存。

继续：

```bash
cut -d "," -f 1 scores.csv
cut -d "," -f 2 scores.csv
cut -d "," -f 3 scores.csv
```

---

## 13. 常见错误

### 13.1 直接用 `uniq` 去重但没有先排序

错误理解：

```bash
uniq names.txt
```

问题：

- 如果重复项不相邻，`uniq` 不会全部去掉

更常见正确写法：

```bash
sort names.txt | uniq
```

---

### 13.2 `cut` 用错分隔符

例如文件是逗号分隔，却没写 `-d ","`：

```bash
cut -f 1 scores.csv
```

这样通常得不到预期结果。

正确写法：

```bash
cut -d "," -f 1 scores.csv
```

---

### 13.3 `awk` 中列号写错

- `$1` 是第 1 列
- `$2` 是第 2 列
- `$3` 是第 3 列

不要把 `$1` 和 `$2` 混淆。

---

### 13.4 `grep` 只会返回整行

`grep` 找到关键词后，输出的是整行，不只是关键词本身。

例如：

```bash
grep Tom students.txt
```

输出的是整行记录，而不是只输出 `Tom`。

---

## 14. 记忆方法

可以这样记：

- `grep`：找
- `cut`：切
- `awk`：按列处理
- `sort`：排
- `uniq`：去重

也可以记成一句话：

**先找内容（`grep`），再提列（`cut` / `awk`），然后排序（`sort`），最后去重（`uniq`）。**

---

## 15. 自测题

### 题目 1

找出 `students.txt` 中包含 `Tom` 的行。

答案：

```bash
grep Tom students.txt
```

---

### 题目 2

打印 `students.txt` 的第 1 列。

答案：

```bash
awk '{print $1}' students.txt
```

---

### 题目 3

打印 `students.txt` 的第 1 列和第 3 列。

答案：

```bash
awk '{print $1, $3}' students.txt
```

---

### 题目 4

找出年龄大于 18 的记录。

答案：

```bash
awk '$2 > 18' students.txt
```

---

### 题目 5

提取 `scores.csv` 的第 2 列。

答案：

```bash
cut -d "," -f 2 scores.csv
```

---

### 题目 6

把名字排序后去重。

答案：

```bash
awk '{print $1}' students.txt | sort | uniq
```

---

### 题目 7

统计每个名字出现的次数。

答案：

```bash
awk '{print $1}' students.txt | sort | uniq -c
```

---

## 16. 总结

这 5 个命令是 Linux 文本处理的基础：

- `grep`：查找关键词所在的行
- `cut`：按分隔符提取指定列
- `awk`：按列打印、筛选、处理文本
- `sort`：排序
- `uniq`：去重或统计重复行

最常用的基础写法有：

```bash
grep 关键词 文件名
sort 文件名
sort 文件名 | uniq
sort 文件名 | uniq -c
cut -d "," -f 1 文件名
awk '{print $1}' 文件名
awk '{print $1, $2}' 文件名
awk '$2 > 18' 文件名
```



---
