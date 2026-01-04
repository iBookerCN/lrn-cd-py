## 第 36 课：测试和调试你的程序

在阅读第 36 课之后，你将能够

+   使用 unittest 库

+   为你的程序编写测试

+   高效地调试你的程序

很可能你不会在第一次尝试时就编写出一个完美的程序。通常，你会编写代码，用几个输入测试它，对其进行修改，然后再次测试，重复这个过程，直到程序按预期运行。

| |
| --- |

**考虑以下内容**

回顾你到目前为止的编程经验。当你编写一个程序并且它不起作用时，你会做些什么来修复它？

答案：

查看错误消息（如果有），看看是否有像行号这样的线索可以指引我找到问题所在。在特定位置放置`print`语句。尝试不同的输入。

| |
| --- |

### 36.1. 使用 unittest 库

Python 有许多库可以帮助你围绕你的程序创建测试结构。当你有包含不同函数的程序时，测试库特别有用。一个测试库随 Python 安装一起提供，Python 3.5 的文档可在[`docs.python.org/3.5/library/unittest.html`](https://docs.python.org/3.5/library/unittest.html)找到。

要创建一组测试，你需要创建一个代表该组测试的类。该类内部的方法代表不同的测试。你想要运行的每个测试都应该以`test_`作为前缀，然后是任何方法名。以下列表包含定义了两个简单测试并运行它们的代码。

##### 列表 36.1：简单的测试套件

```
import unittest                              *1*

class TestMyCode(unittest.TestCase):         *2*
    def test_addition_2_2(self):             *3*
        self.assertEqual(2+2, 4)             *4*
    def test_subtraction_2_2(self):          *5*
        self.assertNotEqual(2-2, 4)          *6*

unittest.main()                              *7*
```

+   ***1* 导入 unittest 库**

+   ***2* 用于执行测试套件类的类**

+   ***3* 测试 2 + 2 是否等于 4 的方法**

+   ***4* 测试检查 2 + 2 是否等于 4，通过断言 2 + 2 和 4 相等**

+   ***5* 测试 2 - 2 是否不等于 4 的方法**

+   ***6* 测试检查 2 - 2 是否不等于 4，通过断言 2 - 2 和 4 不相等**

+   ***7* 运行你在测试套件类中定义的测试**

代码打印以下内容：

```
Ran 2 tests in 0.001s
OK
```

这是预期的，因为第一个测试检查 2 + 2 是否等于 4，这是正确的。第二个测试检查 2 - 2 是否不等于 4，这也是正确的。现在假设通过以下更改使其中一个测试为`False`：

```
def test_addition_2_2(self):
        self.assertEqual(2+2, 5)
```

现在测试检查 2 + 2 是否等于 5，这是`False`。再次运行测试程序现在会打印以下内容：

```
FAIL: test_addition_2_2 (__main__.TestMyCode)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "C:/Users/Ana/.spyder-py3/temp.py", line 5, in test_addition_2_2
    self.assertEqual(2+2, 5)
AssertionError: 4 != 5

----------------------------------------------------------------------
Ran 2 tests in 0.002s

FAILED (failures=1)
```

这条消息充满了信息。它告诉你以下内容：

+   哪个测试套件失败了：`TestMyCode`

+   哪个测试失败了：`test_addition_2_2`

+   测试中失败的哪一行：`self.assertEqual(2+2, 5)`

+   为什么它失败了，通过比较它得到的价值和预期的价值：`4 != 5`

以这种方式比较值有点愚蠢。显然，你永远不会需要检查 2 + 2 是否等于 4。你通常需要测试具有更多实质性的代码；通常，你想要确保函数做正确的事情。你将在下一节中看到如何做到这一点。

| |
| --- |

**快速检查 36.1**

> **Q1:**
> 
> 填写以下每一行：
> 
> ```
> class TestMyCode(unittest.TestCase):
>     def test_addition_5_5(self):
>         # fill this in to test 5+5
>     def test_remainder_6_2(self):
>         # fill this in to test the remainder when 6 is divided by 2
> ```


### 36.2. 将程序与测试分离

你应该将你作为程序编写的一部分代码与编写来测试程序的代码解耦。解耦强化了模块化的概念，即你将代码分离到不同的文件中。这样，你可以避免在程序本身中添加不必要的测试命令。

假设你有一个文件包含 列表 36.2 中显示的两个函数。一个函数检查一个数是否为素数（只能被 1 和它本身整除，且不等于 1），并返回 `True` 或 `False`。另一个返回一个数的绝对值。这些函数的实现中都有错误。在进一步阅读如何编写测试之前，你能找出这些错误吗？

##### 列表 36.2\. 包含要测试的函数的文件，命名为 funcs.py

```
def is_prime(n):
    prime = True
    for i in range(1,n):
        if n%i == 0:
            prime = False
    return prime

def absolute_value(n):
    if n < 0:
        return -n
    elif n > 0:
        return n
```

在一个单独的文件中，你可以编写单元测试来检查你编写的函数是否按预期运行。你可以创建不同的类来组织与不同函数对应的测试套件。这是一个好主意，因为你应该为每个函数编写多个测试，确保尝试各种输入。为每个编写的函数编写测试被称为 *单元测试*，因为你是通过单独测试每个函数的行为来进行的。


##### 定义

*单元测试* 是一系列测试，用于检查实际输出是否与函数的预期输出匹配。


为一个方法编写单元测试的常见方式是使用 Arrange Act Assert 模式：

+   *Arrange*—设置对象及其值以传递给正在接受单元测试的函数

+   *Act*—使用之前设置的参数调用函数

+   *Assert*—确保函数的行为符合预期

以下列表显示了在 funcs.py 中对函数进行单元测试的代码。类 `TestPrime` 包含与 `is_prime` 函数相关的测试，类 `TestAbs` 包含与 `absolute_value` 函数相关的测试。

##### 列表 36.3\. 包含测试的文件，命名为 test.py

```
import unittest                                    *1*
import funcs                                       *2*

class TestPrime(unittest.TestCase):                *3*
    def test_prime_5(self):                        *4*
        isprime = funcs.is_prime(5)                *5*
        self.assertEqual(isprime, True)            *6*
    def test_prime_4(self):
        isprime = funcs.is_prime(4)
        self.assertEqual(isprime, False)
    def test_prime_10000(self):
        isprime = funcs.is_prime(10000)
        self.assertEqual(isprime, False)

class TestAbs(unittest.TestCase):
    def test_abs_5(self):
        absolute = funcs.absolute_value(5)
        self.assertEqual(absolute, 5)
    def test_abs_neg5(self):
        absolute = funcs.absolute_value(-5)
        self.assertEqual(absolute, 5)
    def test_abs_0(self):
        absolute = funcs.absolute_value(0)
        self.assertEqual(absolute, 0)

unittest.main()
```

+   ***1* 引入 unittest 类和函数**

+   ***2* 引入在 funcs.py 中定义的函数**

+   ***3* 一个类用于一组测试**

+   ***4* 一个测试，方法名描述了测试的目的**

+   ***5* 从 funcs.py 文件中调用 is_prime 函数，参数为 5，并将返回值赋给 isprime**

+   ***6* 添加测试以检查函数调用结果是否为 True**

运行此代码显示它运行了六个测试并发现了两个错误：

```
FAIL: test_abs_0 (__main__.TestAbs)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "C:/Users/Ana/test.py", line 24, in test_abs_0
    self.assertEqual(absolute, 0)
AssertionError: None != 0

======================================================================
FAIL: test_prime_5 (__main__.TestPrime)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "C:/Users/Ana/test.py", line 7, in test_prime_5
    self.assertEqual(isprime, True)
AssertionError: False != True

----------------------------------------------------------------------
Ran 6 tests in 0.000s

FAILED (failures=2)
```

根据这些信息，你可以修改 funcs.py 中的函数来尝试修复它们。这里提供的信息告诉你哪些测试失败了：`test_abs_0` 和 `test_prime_5`。你现在可以回到你的函数并尝试修复它。这个过程被称为 *调试*，将在下一节中讨论。


**像程序员一样思考**

使用描述性的方法名称对于在测试失败时提供快速、一目了然的信息是有用的。你可以包括函数名称、输入，以及可能的一个或两个词的描述，说明它正在测试什么。

| |
| --- |

重要的是要逐步进行更改。每次你进行更改时，你应该通过运行 tests.py 再次运行测试。你这样做是为了确保你为修复一个问题所做的任何更改不会导致另一个问题出现。

| |
| --- |

**快速检查 36.2**

> **Q1:**
> 
> 修改列表 36.2 中的代码以修复两个错误。每次更改后，运行 tests.py 以查看你是否已修复错误。

| |
| --- |

#### 36.2.1. 测试类型

unittest 库有多种测试可以执行，不仅仅是使用`assertEqual`检查一个值是否等于另一个值。完整的列表可以在库的文档中找到。花点时间浏览一下这个列表。

| |
| --- |

**快速检查 36.3**

在查看测试列表时，以下哪种情况最合适？

> **1**
> 
> 检查一个值是否为`False`
> 
> **2**
> 
> 检查一个值是否在列表中
> 
> **3**
> 
> 检查两个字典是否相等

| |
| --- |

### 36.3. 调试你的代码

调试代码的过程在某种程度上是一种艺术形式，因为没有一个特定的公式来指导如何进行。这个过程在你有一组失败的测试之后开始。这些测试为你提供了一个在代码中查找的位置和具体条件；你给一个函数提供了一组输入，该函数给出了你预期的输出。

通常，调试的一个暴力解决方案是最有效的；这意味着系统地查看每一行，并使用笔和纸来记录值。从导致测试失败的原因开始，假装你是计算机，执行每一行。写下分配给每个变量的值，并问问自己这是否正确。一旦你发现从你期望的值中计算出的错误值，你很可能已经找到了错误发生的地方。现在，你需要根据你所学到的知识来找出错误发生的原因。

当你逐行跟踪程序时，一个常见的错误是假设简单的代码行是正确的，特别是如果你正在调试自己的代码。对每一行都持怀疑态度。假装你正在向一个对编程一无所知的人解释你的代码。这个过程被称为*橡皮鸭调试*，这意味着你向一个真实（或想象）的橡皮鸭或任何其他非生命物体解释你的代码。这迫使你用普通的英语而不是编程术语来解释代码，并让你告诉你的助手每一行代码试图完成什么。

#### 36.3.1. 使用工具帮助你逐步执行代码

已经设计了许多工具来帮助你使调试过程更容易。Spyder 内置了一个调试器。这个名字有点误导，因为它不会为你进行调试。相反，它会随着你每一步的操作为你打印变量值。当变量的值不是你期望的时，你仍然需要自己确定代码中哪一行是错误的。你可以对任何你写的代码使用调试器。

你可以使用 Spyder 调试器来识别列表 36.2 中显示的代码的问题，使用列表 36.3 中创建的测试。你知道有两个测试失败了：`test_abs_0`和`test_prime_5`。你应该分别单独调试每一个。

现在，你将调试`test_abs_0`。图 36.1 显示了在打开 tests.py 后你的 Spyder 编辑器应该看起来是什么样子。你左边有编辑器，右下角是 IPython 控制台，右上角是变量浏览器。

##### 图 36.1. 调试窗口截图

![](img/36fig01_alt.jpg)

第一步是在你的代码中设置一个断点（图 36.1 中的#1）。断点表示代码中的一个位置，你希望在这里停止执行以便检查值。因为测试`test_abs_0`失败了，所以在那个方法的第一行设置一个断点。你可以在想要设置断点的行的左侧双击区域来插入一个断点；会出现一个点。

然后，你可以以调试模式开始运行程序。这是通过点击带有蓝色箭头和两条垂直线的按钮来完成的（图 36.1 中的#2）。现在控制台会显示代码的前几行和一个箭头，----->，指示要执行哪一行：

```
----> 1 import unittest
      2 import funcs
      3
      4 class TestPrime(unittest.TestCase):
      5     def test_prime_5(self):
```

点击蓝色双箭头（图 36.1 中的#4）以转到你设置的断点。现在，控制台显示了你在代码中的位置：

```
     21         self.assertEqual(absolute, 5)
     22     def test_abs_0(self):
1--> 23         absolute = funcs.absolute_value(0)
     24         self.assertEqual(absolute, 0)
     25
```

你想进入函数中查看为什么`absolute`的值不是 0 并且这个测试失败了。点击带有小蓝色箭头并指向三条水平线的按钮以“进入”函数（图 36.1 中的#3）。现在你已经在函数调用内部了。你的变量浏览器窗口应该显示`n`的值是 0，控制台显示你已经进入了函数调用：

```
      6     return prime
      7
----> 8 def absolute_value(n):
      9     if n < 0:
     10         return -n
```

如果你再点击两次“进入”按钮，它将带你到那一行

```
      9     if n < 0:
     10         return -n
---> 11     elif n > 0:
     12         return n
     13
```

在这一点上，你可以看到问题所在。`if`语句没有执行，因为`n`是 0。`else`语句也没有执行，因为`n`是 0。你很可能已经找到了问题，现在可以通过点击蓝色方块退出调试。函数返回`None`，因为没有处理当`n`为 0 时程序应该做什么的情况。


**快速检查 36.4**

使用调试器调试其他失败的测试用例`test_prime_5`：

> **1**
> 
> 在适当的行设置一个断点。
> 
> **2**
> 
> 运行调试器；转到断点。
> 
> **3**
> 
> 进入函数调用，并继续逐步通过程序，直到看到问题。

| |
| --- |

### 摘要

在本节课中，我的目标是教你们测试和调试的基础知识，并让你们在导入和使用库方面有更多的实践机会。我展示了如何使用 unittest 库来组织测试，以及将代码与测试框架分离的重要性。你们使用调试器逐步执行了代码。

看看你是否掌握了这个...

> **Q36.1**
> 
> 这里有一个有问题的程序。编写单元测试并尝试调试它：
> 
> ```
> def remove_buggy(L, e):
>     """
>     L, list
>     e, any object
>     Removes all e from L.
>     """
>     for i in L:
>         if e == i:
>             L.remove(i)
> ```
