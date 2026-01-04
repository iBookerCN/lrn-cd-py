## 第 23 课：综合项目：分析你的朋友

在阅读完第 23 课后，你将能够

+   编写一个函数来逐行读取文件

+   将文件中的数字和字符串保存到变量中

+   编写一个函数来分析存储的信息

你到目前为止看到的两种输入数据的方式是：(1) 在你的程序中预定义变量，或者(2) 要求用户逐个输入数据。但是，当用户有很多信息要输入到你的程序中时，你不能期望他们实时输入。让他们以文件的形式提供信息通常很有用。

计算机擅长快速进行大量计算。计算机的一个自然用途是编写程序，可以从文件中读取大量数据，并对这些数据进行简单的分析。例如，你可以将 Microsoft Excel 电子表格中的数据导出为文件，或者你可以下载数据（如天气或选举数据）。在你得到一个以某种方式结构的文件后，你可以使用对该结构的了解来编写一个程序，以顺序读取和存储文件中的信息。在你的程序中存储的数据，你可以分析它（例如，找到平均值、最大值/最小值和重复项）。

除了复习本单元的概念外，本课还将向你展示如何从文件中读取数据。


##### 问题

编写一个程序，从文件中读取特定格式的输入，包括你所有朋友的姓名和电话号码。你的程序应该存储这些信息并以某种方式分析它们。例如，你可以根据电话号码的区号显示用户朋友居住的地区，以及他们居住的州的数量。


### 23.1\. 读取文件

你将编写一个名为 `read_file` 的函数，用于遍历每一行，并将每行的信息放入变量中。

#### 23.1.1\. 文件格式

此函数假设用户以以下格式提供信息，每行包含不同的信息：

```
Friend 1 name
Friend 1 phone number
Friend 2 name
Friend 2 phone number
<and so on>
```

每条信息都在单独的一行上，这意味着你的程序将在每行的末尾有一个换行符。Python 有一种处理这种格式的方法，你很快就会看到。知道了这个格式，你可以逐行读取文件。你将每行存储在元组中，从第一行开始。然后，你将每行的另一部分，从第二行开始，存储在另一个元组中。元组看起来像这样：

```
(Friend 1 name, Friend 2 name, <and so on>)
(Friend 1 phone, Friend 2 phone, <and so on>)
```

注意，在索引 0 处，两个元组都存储有关朋友 1 的信息；在索引 1 处，两个元组都存储有关朋友 2 的信息，依此类推。

你必须逐行阅读。这应该会触发使用循环逐行遍历的想法。循环将文件中的每一行作为字符串读取。

#### 23.1.2\. 换行符

每一行的末尾都有一个特殊的隐藏字符，即换行符。该字符的表示为 `\n`。为了看到这个字符的效果，请在你的控制台中输入以下内容：

```
print("no newline")
```

控制台打印出短语`no newline`然后给你提示再次输入。现在输入以下内容：

```
print("yes newline\n")
```

现在你看到打印内容和下一个提示之间有一个额外的空行。这是因为反斜杠和字母*n*的特殊字符组合告诉 Python 你想要一个新行。

#### 23.1.3\. 删除换行符

当你从文件中读取一行时，该行包含你看到的所有字符以及换行符。你想要存储除那个特殊字符之外的所有内容，因此需要在存储信息之前将其删除。

因为每行你读取的都是一个字符串，所以你可以使用字符串方法。最简单的事情就是将`\n`的每个出现替换为空字符串“”。这将有效地删除换行符。

以下列表显示了如何将换行符替换为空字符串，并将结果保存到变量中。

##### 列表 23.1\. 删除换行符

```
word = "bird\n"                                      *1*
print(word)                                          *2*
word = word.replace("\n", "")                        *3*
print(word)                                          *4*
```

+   ***1* 创建一个值包含换行符的字符串的变量**

+   ***2* 打印带有额外换行的单词**

+   ***3* 将换行符替换为空字符串，并将结果赋值回同一变量**

+   ***4* 不打印额外行**


**像程序员一样思考**

对一个程序员来说直观的，可能对另一个程序员来说就不直观。通常，编写一段代码的方式不止一种。面对编写一行代码的情况，在编写自己的代码之前，浏览 Python 文档以查看你可以使用哪些函数。例如，列表 23.1 使用字符串上的`replace`方法将换行符替换为空格字符。Python 文档中还有一个适合使用的函数：`strip`。`strip`函数会从字符串的开始和结束处删除所有实例的特定字符。以下两行做的是同样的事情：

```
word = word.replace("\n", "")
word = word.strip("\n")
```


#### 23.1.4\. 使用元组存储信息

现在每行都清理了换行符，你剩下的是纯数据，作为字符串。下一步是将它存储在变量中。因为你会有一组数据，你应该使用一个元组来存储所有名称，另一个元组来存储所有电话号码。 

每次你在一行中读取信息时，将新信息添加到元组中。记住，将一个项目添加到元组中会给你一个包含旧信息的元组，你刚刚添加的项目位于元组的末尾。现在你有了旧元组中的所有信息，加上你刚刚读取的那行中的新信息。图 23.1 显示了文件中的哪些行存储在哪个元组中。在下一节中，你将看到相应的代码。

##### 图 23.1\. 输入数据包含数据行。第一行是朋友的姓名，第二行是朋友的电话号码。第三行是你第二个朋友的姓名，第四行是他们的电话号码，以此类推。从第一行开始，每隔一行取出来，存储你朋友的所有姓名到一个元组中。从第二行开始，取所有电话号码，并将它们存储到另一个单独的元组中。

![](img/23fig01.jpg)

#### 23.1.5\. 返回内容

你正在编写一个函数，该函数执行简单的读取文件、组织信息和返回组织信息的任务。现在你有了两个元组（一个包含所有姓名，另一个包含所有电话号码，如图 23.1 所示），返回一个元组元组，如下所示：

```
((Friend1 Name, Friend2 Name, ...), (Friend1 phone, Friend2 phone, ...))
 ---------------------------------  -----------------------------------
          one tuple                               other tuple
```

你必须返回一个元组元组，因为函数只能返回一个东西。回想一下第 21 课，返回一个包含多个元素的元组可以让你绕过这个限制！

以下列表显示了读取数据的函数代码。函数`read_file`接受一个文件对象；你将在本课的后面看到这意味着什么。它遍历文件中的每一行，并去除行中的换行符。如果你正在查看偶数行，你将添加到你的姓名元组中。如果你正在查看奇数行，你将添加到你的电话号码元组中。在这两种情况下，请注意你正在添加一个单元素元组，因此需要在括号中添加一个额外的逗号。最后，该函数返回一个元组元组，以便你可以传递从文件中解析出的信息。

##### 列表 23.2\. 从文件中读取姓名和电话号码

```
def read_file(file):
    """                                                           *1*
    file, a file object                                           *1*
    Starting from the first line, it reads every 2 lines          *1*
    and stores them in a tuple.                                   *1*
    Starting from the second line, it reads every 2 lines         *1*
    and stores them in a tuple.                                   *1*
    Returns a tuple of the two tuples.                            *1*
    """                                                           *1*
    first_every_2 = ()                                            *2*
    second_every_2 = ()                                           *2*
    line_count = 0                                                *3*
    for line in file:                                             *4*
        stripped_line = line.replace("\n", "")                    *5*
        if line_count%2 == 0:                                     *6*
            first_every_2 += (stripped_line,)                     *7*
        elif line_count%2 == 1:                                   *8*
            second_every_2 += (stripped_line,)                    *9*
        line_count += 1                                           *10*
    return (first_every_2, second_every_2)                        *11*
```

+   ***1* 文档字符串**

+   ***2* 空元组用于姓名和电话号码**

+   ***3* 行号计数器**

+   ***4* 遍历每一行**

+   ***5* 移除换行符**

+   ***6* 奇数行**

+   ***7* 添加到姓名元组**

+   ***8* 偶数行**

+   ***9* 添加到电话号码元组**

+   ***10* 增加行号**

+   ***11* 返回元组元组**

### 23.2\. 清理用户输入

现在你有了用户给你提供的信息，在两个元组中：一个元组包含人名，另一个元组包含电话号码。

你从未指定电话号码的格式，因此用户可以有一个包含任何格式的电话号码的文件；用户可能有破折号、括号、空格或任何其他奇怪的字符。在你分析这些数字之前，你必须将它们转换成一致的形式。这意味着移除所有特殊字符，并保留所有数字。

这似乎是一个适合函数的工作。函数 `sanitize` 通过使用你学过的 `replace` 方法来替换所有特殊字符为空字符串 “”。下面的列表显示了可能的实现。你遍历每个字符串，并替换掉可能出现在电话号码中的不必要的字符。在移除破折号、空格和括号后，将清理后的电话号码（作为一个字符串）放入你返回的新元组中。

##### 列表 23.3\. 从电话号码中移除空格、破折号和括号

```
def sanitize(some_tuple):
    """
    phones, a tuple of strings
    Removes all spaces, dashes, and open/closed parentheses
    in each string
    Returns a tuple with cleaned up string elements
    """
    clean_string = ()                            *1*
    for st in some_tuple:
        st = st.replace(" ", "")
        st = st.replace("-", "")                 *2*
        st = st.replace("(", "")                 *2*
        st = st.replace(")", "")                 *2*
        clean_string += (st,)                    *3*
    return clean_string                          *4*
```

+   ***1* 将不必要的字符替换为空字符串**

+   ***2* 空元组**

+   ***3* 将清理后的数字添加到新元组**

+   ***4* 返回新元组**

### 23.3\. 测试和调试到目前为止的工作

更大的任务剩余部分是对这些数据进行分析。在继续之前，进行一些测试（如果需要，进行调试）以确保你编写的两个函数能够很好地协同工作。

到目前为止，你编写了两个执行一些有趣任务的函数。回想一下，函数只有在更大程序中的某个地方被调用时才会运行。现在你将编写代码将这些函数集成在一起。

#### 23.3.1\. 文件对象

当你与文件一起工作时，你必须创建文件 *对象*。与其他你迄今为止看到的对象一样，Python 知道如何与这些文件对象一起工作以执行专门的操作。例如，在你编写的 `read_file` 函数中，你能够写 `for line in file` 来遍历特定文件对象中的每一行。

#### 23.3.2\. 使用名字和电话号码写入文本文件

在 Spyder 中创建一个新文件。按照 `read_file` 期望的格式输入几行数据。从名字开始；在下一行，输入一个电话号码，然后是另一个名字，然后是另一个电话号码，依此类推。例如，

```
Bob
000 123-4567
Mom Bob
(890) 098-7654
Dad Bob
321-098-0000
```

现在将文件保存为 friends.txt 或你想要的任何其他名称。确保将文件保存在你编写的 Python 程序所在的同一文件夹中。这个文件将被你的程序读取，因此它是一个纯文本文件。

#### 23.3.3\. 打开文件进行读取

你通过打开一个文件名来创建文件对象。你使用一个名为 `open` 的函数，该函数接受一个包含你想要读取的文件名的字符串。文件必须位于你的 .py 程序文件所在的同一文件夹中。

列表 23.4 展示了如何打开一个文件，运行你编写的函数，并检查函数是否返回正确的结果。你使用 `open` 函数打开一个名为 friends.txt 的文件。这创建了一个文件对象，它是函数 `read_file()` 的参数。`read_file()` 返回一个元组的元组。你将返回值存储在两个元组中：一个用于名字，一个用于电话号码。

你可以通过将电话号码元组作为参数调用 `sanitize` 函数来测试你的函数是否工作。在每一步，你都可以打印变量并查看输出是否符合你的预期。

##### 列表 23.4\. 从文件中读取名字和电话号码

```
friends_file = open('friends.txt')                    *1*
(names, phones) = read_file(friends_file)             *2*

print(names)                                          *3*
print(phones)                                         *3*
clean_phones = sanitize(phones)                       *4*

print(clean_phones)                                   *5*
friends_file.close()                                  *6*
```

+   ***1* 打开文件**

+   ***2* 调用函数**

+   ***3* 打印给用户的输出**

+   ***4* 检查你的函数是否工作**

+   ***5* 打印给用户的输出**

+   ***6* 关闭文件**

在编写更多代码之前，逐个测试函数是一个好习惯。偶尔，你应该测试以确保从一个函数的输出传递到另一个函数的输入的数据能够很好地协同工作。

### 23.4\. 重复使用函数

函数的伟大之处在于它们的可重用性。你不需要为特定类型的数据编写它们；例如，如果你编写了一个添加两个数字的程序，你可以调用该函数来添加表示温度、年龄或重量的两个数字。

你已经编写了一个读取数据的函数。你使用该函数读取并存储名字和电话号码到两个元组中。你可以重用该函数来读取以相同格式组织的数据集。

因为用户将给你电话号码，假设你有一个包含区号及其所属州的文件。这个文件中的行将与包含人名和电话号码的文件格式相同：

```
Area code 1
State 1
Area code 2
State 2
<and so on>
```

map_areacodes_states.txt 文件的前几行如下：

```
201
New Jersey
202
Washington D.C.
203
Connecticut
204
<and so on>
```

使用这个文件，你可以调用相同的函数 `read_data` 并存储返回的值：

```
map_file = open('map_areacodes_states.txt')
(areacodes, places) = read_file(map_file)
```

### 23.5\. 分析信息

现在是时候将所有东西组合在一起了。你已经收集了所有数据并将它们存储到变量中。你现在拥有的数据如下：

+   人的名字

+   每个名字对应的电话号码

+   区号

+   对应区号的州

#### 23.5.1\. 规范

编写一个名为 `analyze_friends` 的函数，它接受你的四个元组：第一个是朋友的姓名，第二个是他们的电话号码，第三个是所有区号，第四个是对应区号的地点。

函数打印信息。它不返回任何内容。假设文件中给出的朋友如下：

```
Ana
801-456-789
Ben
609 4567890
Cory
(206)-345-2619
Danny
6095648765
```

然后该函数将打印以下内容：

```
You have 4 friends!
They live in ('Utah', 'New Jersey', 'Washington')
```

注意，尽管你有四个朋友，但其中两个住在同一个州，所以你将只打印唯一的州。以下是你将要编写的函数的文档字符串：

```
def analyze_friends(names, phones, all_areacodes, all_places):
    """
    names, a tuple of friend names
    phones, a tuple of phone numbers without special symbols
    all_areacodes, a tuple of strings for the area codes
    all_places, a tuple of strings for the US states
    Prints out how many friends you have and every unique
    state that is represented by their phone numbers.
    """
```

#### 23.5.2\. 辅助函数

分析信息的任务足够复杂，你应该编写辅助函数。*辅助函数*是帮助另一个函数完成任务的功能。

##### 唯一的区号

你将要编写的第一个辅助函数是 `get_unique_area_codes`。它不接受任何参数，并返回一个只包含唯一区号的元组，顺序不限。换句话说，它不会在区号元组中重复区号。

列表 23.5 显示了该函数。这个函数将嵌套在 `analyze_friends` 函数中。因为它嵌套，所以这个函数知道 `analyze_friends` 给出的所有参数。这包括 `phones` 元组，这意味着你不需要再次将此元组作为参数传递给 `get_unique_area_codes`。

函数遍历 `phones` 中的每个数字，只查看前三位数字（区号）。它跟踪到目前为止看到的所有区号，并且只有当它不在其中时，才将其添加到唯一的区号元组中。

##### 列表 23.5\. 仅保留唯一区号的辅助函数

```
def get_unique_area_codes():
    """

    Returns a tuple of all unique area codes in phones
    """

    area_codes = ()                                 *1*
    for ph in phones:                               *2*
        if ph[0:3] not in area_codes:               *3*
            area_codes += (ph[0:3],)                *4*

    return area_codes
```

+   ***1* 元组用于包含唯一的区号**

+   ***2* 遍历每个区号，变量 phones 是 analyze_friends 的参数**

+   ***3* 检查区号是否已存在**

+   ***4* 将唯一代码元组与单元素元组连接**

##### 将区号映射到州

`analyze_friends` 函数的两个输入是包含区号和州的元组。现在你想使用这些元组将每个唯一的区号映射到其对应的州。你可以编写另一个函数来完成这个任务；将其命名为 `get_states`。该函数接收一个区号元组并返回一个与每个区号对应的州元组。这个函数也嵌套在 `analyze_friends` 函数内部，因此它将知道传递给 `analyze_friends` 的所有参数。

列表 23.6 展示了如何做到这一点。你使用循环遍历每个区号。对于有效的区号，你现在必须确定给定区号在区号元组中的位置。你使用元组的 `index` 方法来获取这个值。回想一下，区号元组和州元组是一一对应的（这就是我们在从文件中读取它们时创建它们的方式）。你使用从区号元组获得的索引在州元组的相同位置查找州。

一个好的程序员会预见用户输入可能出现的任何问题，并尝试优雅地处理它们。例如，有时用户可能会输入一个无效的区号。你可以通过编写类似“如果你给我一个无效的区号，我将将其与名为 BAD AREACODE 的州关联”的代码来预见这种情况。

##### 列表 23.6\. 从唯一区号查找州的辅助函数

```
def get_states(some_areacodes):
    """

    some_areacodes, a tuple of area codes
    Returns a tuple of the states associated with those area codes
    """

    states = ()
    for ac in some_areacodes:
        if ac not in all_areacodes:                 *1*
            states += ("BAD AREACODE",)
        else:
            index = all_areacodes.index(ac)         *2*
            states += (all_places[index],)          *3*
    return states
```

+   ***1* 用户给出了一个无效值；变量 all_areacodes 是 analyze_friends 的参数**

+   ***2* 查找区号在元组中的位置**

+   ***3* 使用位置查找州**

这就是 `analyze_friends` 函数嵌套的辅助函数的全部内容。现在你可以使用它们，使得 `analyze_friends` 函数内部的代码简单易读，如下面的列表所示。你只需调用辅助函数并打印它们返回的信息。

##### 列表 23.7\. `analyze_friends` 函数的主体

```
def analyze_friends(names, phones, all_areacodes, all_places):
    """

    names, a tuple of friend names
    phones, a tuple of phone numbers without special symbols
    all_areacodes, a tuple of strings for the area codes
    all_places, a tuple of strings for the US states
    Prints out how many friends you have and every unique
    state that is represented by their phone numbers.
    """

    def get_unique_area_codes():
        """
        Returns a tuple of all unique area codes in phones
        """
        area_codes = ()
        for ph in phones:
            if ph[0:3] not in area_codes:
                area_codes += (ph[0:3],)

        return area_codes

    def get_states(some_areacodes):
        """
        some_area_codes, a tuple of area codes
        Returns a tuple of the states associated with those area codes
        """
        states = ()
        for ac in some_areacodes:
            if ac not in all_areacodes:
                states += ("BAD AREACODE",)
            else:
                index = all_areacodes.index(ac)
                states += (all_places[index],)
        return states

    num_friends = len(names)                               *1*
    unique_area_codes = get_unique_area_codes()            *2*
    unique_states = get_states(unique_area_codes)          *3*

    print("You have", num_friends, "friends!")             *4*
    print("They live in", unique_states)                   *5*

                                                           *6*
```

+   ***1* 朋友数量**

+   ***2* 仅保留唯一的区号**

+   ***3* 获取与唯一区号对应的州**

+   ***4* 打印朋友数量**

+   ***5* 打印唯一的州**

+   ***6* 没有返回值**

程序的最后一步是读取两个文件，调用分析数据的函数，然后关闭文件。以下列表显示了这一过程。

##### 列表 23.8\. 读取文件、分析内容和关闭文件的命令

```
friends_file = open('friends.txt')                              *1*
(names, phones) = read_file(friends_file)                       *2*
areacodes_file = open('map_areacodes_states.txt')               *1*
(areacodes, states) = read_file(areacodes_file)                 *2*

clean_phones = sanitize(phones)                                 *3*
analyze_friends(names, clean_phones, areacodes, states)         *4*

friends_file.close()                                            *5*
areacodes_file.close()                                          *5*
```

+   ***1* 在程序相同的目录中打开文件**

+   ***2* 使用相同的函数读取两个不同的数据集**

+   ***3* 标准化电话数据**

+   ***4* 调用执行大部分工作的函数**

+   ***5* 关闭文件**

### 摘要

在本课中，我的目标是教您如何处理分析您朋友数据的问题。您编写了一些专门执行特定任务的函数。一个函数从文件中读取数据。您使用了该函数两次：一次读取姓名和电话号码，另一次读取区号和州。另一个函数通过从电话号码中删除不必要的字符来清理数据。最后一个函数分析了您从文件中收集的数据。该函数包含两个辅助函数：一个用于从一组区号中返回唯一的区号，另一个将唯一的区号转换为相应的州。以下是主要收获：

+   您可以在 Python 中打开文件以处理其内容（读取字符串形式的行）。

+   函数对于组织代码很有用。您可以重复使用您编写的任何函数，并使用不同的输入。

+   您应该经常测试您的函数。编写一个函数并立即测试它。当您有几个函数时，请确保它们能很好地协同工作。

+   如果嵌套函数只与特定任务相关，而不是整个程序，则可以在其他函数内部嵌套函数。
