## 第 29 课\. 核心项目：文档相似度

在阅读第 29 课之后，你将能够

+   以两个文件作为输入并确定它们的相似度

+   通过使用函数编写有组织的代码

+   在实际环境中了解如何使用字典和列表。

两个句子、段落或文章有多相似？你可以编写一个程序，结合字典和列表来计算两篇作品的相似度。如果你是教师，你可以使用这个程序来检查论文提交之间的相似度。如果你正在修改自己的文档，你可以使用这个程序作为版本控制，比较文档的不同版本，以查看主要更改发生在哪里。

| |
| --- |

##### 问题

你被提供了包含文本的两个文件。使用文件名，编写一个程序来读取文档，并使用一个指标来确定它们的相似度。完全相同的文档应得分为 1，没有任何共同单词的文档应得分为 0。


给定这个问题描述，你需要决定一些事情：

+   你是否计算文件中的标点符号或仅计算单词？

+   你关心文件中单词的顺序吗？如果两个文件有相同的单词但顺序不同，它们仍然是相同的吗？

+   你使用什么指标来为相似度分配数值？

这些是需要回答的重要问题，但当一个问题时，更重要的行动是将它分解成子任务。每个子任务将成为它自己的模块，或者用 Python 术语来说，是一个*函数*。

### 29.1\. 将问题分解为任务

如果你重新阅读问题陈述，你可以看到存在一些自然划分，用于自包含的任务：

1.  获取文件名，打开文件，并读取信息。

1.  获取文件中的所有单词。

1.  将每个单词映射到其出现的频率。让我们先同意，目前顺序不重要。

1.  计算相似度。

注意到在分解任务时，你还没有对实现方式做出任何具体决定。你只是分解了你的原始问题。

| |
| --- |

**像程序员一样思考**

当思考如何分解你的问题时，选择并编写任务，使它们可以重用。例如，创建一个任务，读取文件名并返回文件内容，而不是读取确切两个文件名并返回它们的内容。想法是，读取一个文件名的函数更灵活，如果需要，你可以调用它两次（或更多次）。

| |
| --- |

### 29.2\. 读取文件信息

第一步是编写一个函数，它接受一个文件名，读取内容，并以可用的形式返回内容。一个不错的选择是返回文件的所有内容作为一个（可能很大的）字符串。列表 29.1 展示了执行此操作的函数。它使用 Python 函数通过提供的文件名打开文件，将整个内容读入一个字符串，并返回该字符串。当函数被文件名调用时，它将返回包含所有文件内容的字符串。

##### 列表 29.1\. 读取文件

```
def read_text(filename):
    """                                                 *1*
    filename: string, name of file to read              *1*
    returns: string, contains all file contents         *1*
    """                                                 *1*
    inFile = open(filename, 'r')                        *2*
    line = inFile.read()                                *3*
    return line                                         *4*

text = read_text("sonnet18.txt")                        *5*
print(text)
```

+   ***1* 文档字符串**

+   ***2* 使用文件名打开文件的 Python 函数**

+   ***3* 读取所有内容作为字符串的 Python 函数**

+   ***4* 返回字符串**

+   ***5* 函数调用**

在你编写一个函数之后，你应该测试它，并在必要时进行调试。为了测试这个函数，你需要创建一个包含内容的文件。在这个课程中，在你的 .py 文件所在的同一文件夹中创建一个空的文本文档。将内容填充到文本文件中并保存；我使用了莎士比亚的“第 18 首十四行诗”。现在，在 .py 文件中，你可以通过以下方式调用函数

```
print(read_text("sonnet18.txt"))
```

当你运行文件时，控制台应该打印出文件的全部内容。


**像程序员一样思考**

编写函数的目的是让你的生活变得更简单。函数应该是自包含的代码块，你只需要调试一次，但可以多次重用。当你集成多个函数时，你需要调试的是它们如何交互，而不是调试函数本身。


### 29.3\. 保存文件中的所有单词

现在你有一个返回包含文件所有内容的字符串的函数。一个巨大的字符串对计算机没有帮助。记住 Python 与对象一起工作，包含大量文本的大字符串是一个对象。你希望将这个大字符串分成几部分。如果你正在比较两个文档，字符串的自然分解是将它分成单词。


**像程序员一样思考**

面对一项任务时，你通常会需要决定使用哪种数据结构（类型）。在开始编码之前，考虑你学过的每个数据类型，并决定它是否是合适的。当有多种可能的工作方式时，选择最简单的一种。


这个将字符串分解的任务将通过一个函数来完成。它的输入是一个字符串。它的输出可以是许多种东西之一。随着编码实践的增多，你将更快地认识到何时使用某些对象类型以及为什么。在这种情况下，你将把字符串中的所有单词分离成一个列表，其中每个单词都是列表中的一个元素。列表 29.2 展示了代码。它首先进行一些清理，将换行符替换为空格，并移除所有特殊字符。表达式`string.punctuation`本身也是一个字符串，其值是字符串对象可能具有的所有标点符号的集合：

```
"!#$%&\'()*+,-./:;<=>?@[\\]^_`{|}~
```

在文本清理完毕后，你使用`split`操作在空格字符上拆分字符串，并返回一个包含所有单词的列表（因为所有单词都由空格分隔）。

##### 列表 29.2\. 从字符串中查找单词

```
import string                                      *1*
def find_words(text):
    """
    text: string
    returns: list of words from input text
    """
    text = text.replace("\n", " ")                 *2*
    for char in string.punctuation:                *3*
        text = text.replace(char, "")              *4*

    words = text.split(" ")                        *5*
    return words                                   *6*

words = find_words(text)                           *7*
```

+   ***1* 引入与字符串相关的函数**

+   ***2* 将换行符替换为空格**

+   ***3* 使用字符串中的预设标点符号**

+   ***4* 将标点符号替换为空字符串**

+   ***5* 使用空格分隔符制作所有单词的列表**

+   ***6* 返回单词列表**

+   ***7* 函数调用**


**像程序员一样思考**

在对大型输入文件运行函数之前，先在包含几个单词的小测试文件上尝试。这样，如果出了问题，你不必查看数百行代码来找出问题所在。


你在 sonnet18.txt 文本文件上运行此函数：

```
Shall I compare thee to a summer's day?
Thou art more lovely and more temperate:
Rough winds do shake the darling buds of May,
And summer's lease hath all too short a date:
Sometime too hot the eye of heaven shines,
And often is his gold complexion dimmed,
And every fair from fair sometime declines,
By chance, or nature's changing course untrimmed:
But thy eternal summer shall not fade,
Nor lose possession of that fair thou ow'st,
Nor shall death brag thou wander'st in his shade,
When in eternal lines to time thou grow'st,
So long as men can breathe, or eyes can see,
So long lives this, and this gives life to thee.
```

如果你输入以下代码，你将在控制台得到所有单词的列表：

```
print(find_words(text))
```

这会为 sonnet18.txt 打印以下列表：

```
['Shall', 'I', 'compare', ... LIST TRUNCATED ..., 'life', 'to', 'thee']
```

### 29.4\. 将单词映射到它们的频率

现在你已经有一个单词列表，你有一个 Python 对象，你可以更深入地分析其内容。在这个阶段，你应该在考虑如何找到两个文档之间的相似度。至少，你可能想知道文档中每个单词的数量。

注意，当你创建单词列表时，列表包含了从原始字符串中按顺序排列的所有单词。如果有重复的单词，它们会被添加为另一个列表元素。为了给你更多关于单词的信息，你希望将每个单词与其出现的频率配对。希望“配对”这个短语让你相信 Python 字典将是一个合适的数据结构。在这种情况下，你将构建一个频率字典。以下列表显示了完成此任务的代码。

##### 列表 29.3\. 为单词制作频率字典

```
def frequencies(words):
    """
    words: list of words
    returns: frequency dictionary for input words
    """
    freq_dict = {}                            *1*

    for word in words:                        *2*
        if word in freq_dict:                 *3*
            freq_dict[word] += 1              *4*
        else:                                 *5*
            freq_dict[word] = 1               *6*
       return freq_dict                       *7*

freq_dict = frequencies(words)                *8*
```

+   ***1* 初始空字典**

+   ***2* 查看列表中的每个单词**

+   ***3* 如果单词已在字典中...**

+   ***4* ...将其计数加一**

+   ***5* 字典中尚无此单词**

+   ***6* 添加单词并将其计数设置为 1**

+   ***7* 返回字典**

+   ***8* 函数调用**

频率字典是字典在此问题中的一个有用应用。它将一个单词映射到你在文本中看到它的次数。当你比较两个文档时，你可以使用这些信息。

### 29.5\. 通过相似度分数比较两个文档

现在你必须决定使用哪个公式来比较两个文档，给定每个单词出现的次数。首先，公式不需要太复杂。作为一个初始步骤，你可以使用一个简单的指标来进行比较，看看效果如何。假设以下步骤将通过每个单词的运行总和来计算分数：

+   在两个频率字典中查找一个单词（每个文档一个）。

+   如果它在两个中都有，添加计数的差异。如果它只出现在其中一个中，添加那个计数的值（实际上添加了一个字典中的计数与另一个字典中的 0 之间的差异）。

+   分数是总差异与两个文档中单词总数的比值。

在提出一个度量标准后，进行合理性检查是很重要的。如果文档完全相同，两个频率字典中所有单词计数的差异为 0。将这个值除以两个字典中单词的总数得到 0。如果文档没有共同的单词，差异的总和将是“一个文档中的总单词数”加上“另一个文档中的总单词数”。将这个值除以两个文档中单词的总数得到一个比率为 1。这些比率是有意义的，除了你希望完全相同的文档具有比率为 1，而完全不同的文档具有比率为 0。为了解决这个问题，从 1 中减去比率。

列表 29.4 显示了给定两个输入字典计算相似度的代码。代码遍历一个字典的键；哪个都无关紧要，因为你将在另一个循环中遍历另一个字典。

当你遍历一个字典的键时，检查该键是否也在另一个字典中。回想一下，你正在查看每个键的值；值是单词在一个文本中出现的次数。如果单词在两个字典中，取两个频率计数的差异。如果它不在，取存在于其中一个字典中的计数。

在你完成遍历一个字典后，再遍历另一个字典。你不再需要查看两个字典值之间的差异，因为你已经之前计算过。现在你只是查看另一个字典中是否有任何单词不在第一个字典中。如果有，将它们的计数相加。

最后，当你有了差异的总和时，将其除以两个字典中单词的总数。取这个值的 1 减去，以匹配原始问题的评分规范。

##### 列表 29.4\. 给定两个输入字典计算相似度

```
def calculate_similarity(dict1, dict2):
    """
    dict1: frequency dictionary for one text
    dict2: frequency dictionary for another text
    returns: float, representing how similar both texts are to each other
    """
    diff = 0
    total = 0

    for word in dict1.keys():                                   *1*
        if word in dict2.keys():                                *2*
            diff += abs(dict1[word] - dict2[word])              *3*
        else:                                                   *4*
            diff += dict1[word]                                 *5*

    for word in dict2.keys():                                   *6*
        if word not in dict1.keys():                            *7*
            diff += dict2[word]                                 *8*

    total = sum(dict1.values()) + sum(dict2.values())           *9*
    difference = diff / total                                   *10*
    similar = 1.0 – difference                                  *11*

    return round(similar, 2)                                    *12*
```

+   ***1* 遍历一个字典中的单词**

+   ***2* 单词同时出现在两个字典中**

+   ***3* 添加频率差异**

+   ***4* 单词未出现在另一个字典中**

+   ***5* 添加整个频率**

+   ***6* 遍历另一个字典中的单词**

+   ***7* 在两个字典中都计算过的单词；只查看不在 dict1 中的单词**

+   ***8* 添加整个频率**

+   ***9* 两个字典中的总单词数**

+   ***10* 将差异除以总单词数**

+   ***11* 从 1 中减去差值**

+   ***12* 四舍五入到两位小数并返回介于 0 和 1 之间的分数**

函数返回一个介于 0 和 1 之间的浮点数。数字越低，文档越不相似，反之亦然。

### 29.6\. 将所有内容组合在一起

最后一步是在文本文件上测试代码。在将你的程序用于两个单独的文件之前，先进行一次合理性检查：首先，使用相同的文件作为两个文本来检查你得到的评分是否为 1.0，然后使用十四行诗文件和一个空文件作为另一个来检查你得到的评分是否为 0.0。

现在，使用莎士比亚的“十四行诗 18”和“十四行诗 19”来测试两篇作品，然后修改“十四行诗 18”，将单词“夏天”改为“冬天”，以查看程序是否认为它们几乎完全相同。

“十四行诗 18”的文本之前已经展示过。以下是“十四行诗 19”的文本：

```
Devouring Time, blunt thou the lion's paws,
And make the earth devour her own sweet brood;
Pluck the keen teeth from the fierce tiger's jaws,
And burn the long-lived phoenix in her blood;
Make glad and sorry seasons as thou fleet'st,
And do whate'er thou wilt, swift-footed Time,
To the wide world and all her fading sweets;
But I forbid thee one most heinous crime:
O! carve not with thy hours my love's fair brow,
Nor draw no lines there with thine antique pen;
Him in thy course untainted do allow
For beauty's pattern to succeeding men.
Yet, do thy worst old Time: despite thy wrong,
My love shall in my verse ever live young.
```

以下列表打开两个文件，读取它们的单词，创建频率字典，并计算它们的相似度。

##### 列表 29.5. 运行文档相似度程序的代码

```
text_1 = read_text("sonnet18.txt")
text_2 = read_text("sonnet19.txt")
words_1 = find_words(text_1)
words_2 = find_words(text_2)
freq_dict_1 = frequencies(words_1)
freq_dict_2 = frequencies(words_2)
print(calculate_similarity(freq_dict_1, freq_dict_2))
```

当我在“十四行诗 18”和“十四行诗 19”上运行程序时，相似度评分为 0.24。它们是两篇不同的作品，所以得分接近 0 是有道理的。当我将程序运行在“十四行诗 18”和我修改过的“十四行诗 18”（将三个“夏天”的实例改为“冬天”）上时，评分为 0.97。这也是有道理的，因为这两篇作品几乎相同。

### 29.7. 一种可能的扩展

你可以通过查看单词对而不是单个单词来使你的程序更健壮。在你将文件作为字符串读取之后，查看单词对，称为“二元组”，并将它们保存在列表中。查看二元组而不是单词可以提高你的程序，因为单词对在语言中通常能更好地指示相似度。这可能导致更准确的设置和更好的书面文本模型。如果你想的话，你还可以在计算相似度评分时使用二元组和单词的混合。

### 摘要

在本节课中，我的目标是教你如何编写一个程序，该程序读取两个文件，将它们的内容转换为字符串，使用列表存储文件中的所有单词，然后创建一个频率字典来存储每个单词及其在文件中出现的次数。你通过比较两个频率字典中单词计数的差异来得出文件相似度的评分。以下是主要收获：

+   你通过使用可重用的函数编写了模块化代码。

+   你使用列表来存储单个元素。

+   你使用字典将一个单词映射到其计数。
