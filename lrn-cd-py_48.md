## 附录 B. Python 快速参考

### 变量名

+   区分大小写

+   不能以数字开头

+   不能是 Python 关键字

+   允许—`name`, `my_name`, `my_1st_name`, `name2`

+   不允许—`13_numbers`, `print`

##### 字符串

| 描述 | 操作符 | 示例 | 输出 |
| --- | --- | --- | --- |
| 等于 | == | 'me' == 'ME' 'you' == 'you' | False True |
| 不等于 | != | 'me' != 'ME' 'you' != 'you' | True False |
| 小于 | < | 'A' < 'a' 'b' < 'a' | True False |
| 小于等于 | <= | 'Z' <= 'a' 'a' <= 'a' | True True |
| 大于 | > | 'a' > 'B' 'a' > 'z' | True False |
| 大于等于 | >= | 'a' >= 'a' 'a' >= 'z' | True False |
| 包含 | in | 'Go' in 'Gopher' 'py' in 'PYTHON' | True False |
| 长度 | len | len('program') len('') | 7 0 |

##### 字符串索引 `s = "Python 快速参考"`

| 索引/切片 | 结果 |
| --- | --- |
| s[0] | 'P' |
| s[-1] | 't' |
| s[6] | ' ' |
| s[2:10] | 'thon Che' |
| s[7:15:2] | 'CetS' |
| s[4:8:-1] | '' |
| s[13:3:-2] | 'SteCn' |
| s[::] | 'Python 快速参考' |
| s[::-1] | 'teehS taehC nohtyP' |

##### 列表 `L = ['hello', 'hi', 'welcome']`

| 切片 | 结果 |
| --- | --- |
| 索引/切片 | 与字符串相同 |
| L[0][0] | 'h' |
| len(L) | 3 |
| L.append([]) | ['hello', 'hi', 'welcome', []] |
| 'hi' in L | True |
| L[1] = 'bye' | ['hello', 'bye', 'welcome'] |
| L.remove('welcome') | ['hello', 'hi'] |

### 可变与不可变

+   不可变类型—整数、浮点数、字符串、布尔值。

+   可变类型—列表、字典。

+   在迭代时要注意修改。

### 字典

+   键不能是可变对象。

+   值可以是可变的或不可变的。
