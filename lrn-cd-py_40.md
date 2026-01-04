## 第 33 课\. 自定义类

阅读完第 33 课后，你将能够

+   向你的类中添加特殊的 Python 方法

+   在你的类中使用特殊运算符，如`+`、`-`、`/`和`*`

自从你编写了第一个 Python 程序以来，你一直在使用 Python 语言中定义的类。Python 语言中最基本的对象类型，称为*内置类型*，允许你在这些类型上使用特殊运算符。例如，你使用了`+`运算符在两个数字之间。你能够使用`[]`运算符索引字符串或列表。你能够在任何这些类型的对象上使用`print()`语句，以及列表和字典。


**考虑这一点**

+   列举五个可以在整数之间进行的操作。

+   列举两个字符串之间可以进行的操作。

+   列举一个可以在字符串和整数之间进行的操作。

答案：

+   `+, -, *, /, %`

+   `+`

+   `*`


每个操作都使用符号进行简写表示。然而，符号只是一个简写符号。每个操作实际上是一个方法，你可以定义它来与特定类型的对象一起工作。

### 33.1\. 重写特殊方法

对象上的每个操作都在类中以方法的形式实现。但你可能已经注意到，当你处理简单的对象类型，如`int`、`float`和`str`时，你使用了几个简写符号。这些简写符号就像在两个这样的对象之间使用`+`或`-`或`*`或`/`运算符一样。甚至像`print()`这样的操作，在括号中使用对象，也是类中方法的简写符号。你可以在自己的类中实现这样的方法，以便你可以在自己的对象类型上使用简写符号。

表 33.1 列出了一些特殊方法，但还有很多。请注意，所有这些特殊方法都以双下划线开始和结束。这是 Python 语言特有的，其他语言可能有不同的约定。

##### 表 33.1\. Python 中的几个特殊方法

| 类别 | 运算符 | 方法名 |
| --- | --- | --- |
| 数学运算 | + - * / | __add__ __sub__ __mul__ __truediv__ |
| 比较运算 | == < > | __eq__ __lt__ __gt__ |
| 其他 | print() **和** str() 创建一个对象——例如，some_object = ClassName() | __str__ __init__ |

要使特殊操作能够与你的类一起工作，你可以*重写*这些特殊方法。重写意味着你将在自己的类中实现该方法，并决定该方法将做什么，而不是由通用 Python 对象实现的默认行为。

首先创建一个新类型的对象，表示一个分数。一个分数有一个分子和一个分母。因此，`Fraction`对象的属性是两个整数。以下列表展示了`Fraction`类的基本定义。

##### 列表 33.1\. `Fraction`类的定义

```
class Fraction(object):
    def __init__(self, top, bottom):         *1*
        self.top = top                       *2*
        self.bottom = bottom                 *2*
```

+   ***1* 初始化方法接受两个参数。**

+   ***2* 使用参数初始化数据属性**

使用这个定义，你现在可以创建两个 `Fraction` 对象并尝试将它们相加：

```
half = Fraction(1,2)
quarter = Fraction(1,4)
print(half + quarter)
```

将 1/2 和 1/4 相加应该得到 3/4。但当你运行代码片段时，你得到这个错误：

```
TypeError: unsupported operand type(s) for +: 'Fraction' and 'Fraction'
```

这告诉你 Python 不知道如何将两个 `Fraction` 对象相加。这个错误是有意义的，因为你从未为 `Fraction` 对象类型定义过这个操作。

要告诉 Python 如何使用 `+` 操作符，你需要实现特殊方法 `__add__`（在名称 `add` 前后使用双下划线）。加法作用于两个对象：一个是调用该方法的对象，另一个是方法的参数。在方法内部，你通过引用两个对象的分子和分母来执行两个 `Fraction` 对象的加法，如下所示。

##### 列表 33.2\. 添加和乘法两个 `Fraction` 对象的方法

```
class Fraction(object):
    def __init__(self, top, bottom):
        self.top = top
        self.bottom = bottom
    def __add__(self, other_fraction):                          *1*
        new_top = self.top*other_fraction.bottom  +  \          *2*
                  self.bottom*other_fraction.top                *3*
        new_bottom = self.bottom*other_fraction.bottom          *4*
        return Fraction(new_top, new_bottom)                    *5*
    def __mul__(self, other_fraction):                          *6*
        new_top = self.top*other_fraction.top                   *6*
        new_bottom = self.bottom*other_fraction.bottom          *6*
        return Fraction(new_top, new_bottom)                    *6*
```

+   ***1* 定义特殊方法以实现两个 `Fraction` 对象之间的 + 操作符**

+   ***2* 使用反斜杠将行拆分为两行**

+   ***3* 从加法中计算分子**

+   ***4* 从加法中计算分母**

+   ***5* 返回一个新的 `Fraction` 对象，使用新的分子和分母创建**

+   ***6* 乘法两个 `Fraction` 对象的方法**


**快速检查 33.1**

> **Q1:**
> 
> 为 `Fraction` 对象编写一个方法，使用两个 `Fraction` 对象之间的 `-` 操作符。


### 33.2\. 覆盖 print() 以与你的类一起使用

现在你已经定义了 `Fraction` 对象之间的 `+` 操作符，你可以尝试之前的相同代码：

```
half = Fraction(1,2)
quarter = Fraction(1,4)
print(half + quarter)
```

这段代码不再报错。相反，它打印了对象的类型及其内存位置：

```
<__main__.Fraction object at 0x00000200B8BDC240>
```

但这根本没有任何信息量。你更希望看到分数的值！你需要实现另一个特殊函数，一个告诉 Python 如何打印你类型对象的函数。为此，你实现特殊方法 `__str__`，如下所示。

##### 列表 33.3\. 打印 `Fraction` 对象的方法

```
class Fraction(object):
    def __init__(self, top, bottom):
        self.top = top
        self.bottom = bottom
    def __add__(self, other_fraction):
        new_top = self.top*other_fraction.bottom  +  \
                  self.bottom*other_fraction.top
        new_bottom = self.bottom*other_fraction.bottom
        return Fraction(new_top, new_bottom)
    def __mul__(self, other_fraction):
        new_top = self.top*other_fraction.top
        new_bottom = self.bottom*other_fraction.bottom
        return Fraction(new_top, new_bottom)
    def __str__(self):                                   *1*
        return str(self.top)+"/"+str(self.bottom)        *2*
```

+   ***1* 定义打印 `Fraction` 对象的方法**

+   ***2* 返回一个字符串，要打印的内容**

现在，当你对一个 `Fraction` 对象使用 `print`，或者当你使用 `str()` 将你的对象转换为字符串时，它将调用 `__str__` 方法。例如，以下代码打印 `1/2` 而不是内存位置：

```
half = Fraction(1, 2)
print(half)
```

以下创建了一个值为 1/2 的字符串对象：

```
half = Fraction(1, 2)
half_string = str(half)
```


**快速检查 33.2**

> **Q1:**
> 
> 将 `Fraction` 对象的 `__str__` 方法更改为在一行上打印分子，在下一行打印两个破折号，在第三行打印分母。行 `print(Fraction(1,2))` 打印如下：
> 
> ```
> 1
> --
> 2
> ```


### 33.3\. 背后发生的事情

当你使用特殊操作符时，究竟发生了什么？让我们看看细节，以及当你添加两个 `Fraction` 对象时会发生什么：

```
half = Fraction(1,2)
quarter = Fraction(1,4)
```

考虑这一行：

```
half + quarter
```

它取第一个操作数`half`，并对其应用特殊方法`__add__`。这相当于以下代码：

```
half.__add__(quarter)
```

此外，每个方法调用都可以通过使用类名并显式地为`self`参数提供一个参数来重写。前面的行等价于以下代码：

```
Fraction.__add__(half, quarter)
```

尽管被称为*特殊方法*，但所有以双下划线开始和结束的方法都是普通方法。它们在对象上被调用，接受参数，并返回一个值。使它们特殊的是，还有另一种调用方法的方式。你可以使用特殊运算符（例如，数学符号）或使用相当知名的功能（例如，`len()`或`str()`或`print()`等）来调用它们。这种简写符号在其他人阅读代码时通常比阅读正式函数调用符号更直观。


**像程序员一样思考**

作为程序员，你应该有一个很好的目标，那就是让使用你定义的类的其他程序员的生活更轻松。这包括记录你的类和方法，以及在可能的情况下，实现特殊方法，以便其他人可以直观地使用你的类。

|  |

**快速检查 33.3**

以两种方式重写以下每一行：通过在对象上调用方法，以及通过使用类名调用方法。假设你开始于以下代码：

```
half = Fraction(1,2)
quarter = Fraction(1,4)
```

> **1**
> 
> `quarter * half`
> 
> **2**
> 
> `print(quarter)`
> 
> **3**
> 
> `print(half * half)`


### 33.4. 你可以用类做什么？

你已经看到了使用 Python 类创建自己的对象类型的细节和语法。本节将展示在某些情况下你可能想要创建的类的示例。

#### 33.4.1. 排程事件

假设你被要求排程一系列事件。例如，你将参加一个电影节，你想要安排你的日程表中的电影。

##### 不使用类

如果你没有使用类，你可以使用一个列表来保存你想要观看的所有电影。列表中的每个元素都是一个要观看的电影。关于电影的相关信息包括其名称、开始时间、结束时间，以及可能还有评论家的评分。这些信息可以作为列表的元素存储在元组中。注意，几乎立即列表就变得难以使用。如果你想要访问每部电影的评分，你将依赖于两次索引——首先索引电影列表，然后索引元组以检索评分。

##### 使用类

了解类之后，你可能会有把每个对象都变成类的冲动。在排程问题中，你可以创建以下类：

+   `Time` 类表示一个时间对象。此类对象将具有数据属性：小时（`int`）、分钟（`int`）和秒（`int`）。对此对象的操作可以是找出两个时间之间的差异，或者将其转换为总小时数、分钟数或秒数。

+   `Movie` 类表示一个电影对象。此类对象将具有数据属性：名称（`string`）、开始时间（`Time`）、结束时间（`Time`）和评分（`int`）。对此类的操作将是检查两个电影是否在时间上重叠，或者两个电影的评分是否很高。

使用这两个类，你可以抽象出在特定时间段内安排一系列电影的一些烦人细节。现在，你可以创建一个 `Movie` 对象列表。如果你需要索引列表（例如访问评分），你可以使用电影类中定义的命名方法。

##### 使用过多的类

理解有多少类太多是很重要的。例如，你可以创建一个类来表示 `Hour`。但这个抽象没有增加任何价值，因为它的表示将是一个整数，在这种情况下，你可以直接使用这个整数。

### 摘要

在本课中，我的目标是教你如何定义特殊方法，这些方法允许你使用多个对象并在你的对象类型上使用运算符。以下是主要收获：

+   特殊方法有特定的名称，并在名称前后使用双下划线。其他语言可能采用不同的方法。

+   特殊方法有简写符号。

让我们看看你是否掌握了这个...

> **Q33.1**
> 
> 编写一个方法，允许你在 `Circle` 和 `Stack` 上使用 `print` 语句。你的 `Stack` 的 `print` 应该以与 第 32 课 中的 `prettyprint` 相同的方式打印每个对象。你的 `Circle print` 应该打印字符串 `"circle: 1"`（或圆的半径是多少）。你必须实现 `Stack` 类和 `Circle` 类中的 `__str__` 方法。例如，以下行
> 
> ```
> circles = Stack()
> one_circle = Circle()
> one_circle.change_radius(1)
> circles.add_one(one_circle)
> two_circle = Circle()
> two_circle.change_radius(2)
> circles.add_one(two_circle)
> print(circles)
> ```
> 
> 应该打印这个：
> 
> ```
> |_ circle: 2 _|
> |_ circle: 1 _|
> ```
