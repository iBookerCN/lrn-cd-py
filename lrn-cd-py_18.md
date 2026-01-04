## 第 15 课. 期末项目：选择你的冒险

在阅读第 15 课之后，您将能够

+   编写一个选择你自己的冒险程序的代码

+   使用分支设置程序中的路径

这个期末项目是有些开放式的。

| |
| --- |

##### 问题

您将使用条件语句和分支来创建一个故事。在每一个场景中，用户将输入一个单词。这个单词将告诉程序继续跟随哪个路径。您的程序应该处理用户可能选择的所有可能路径，但不需要处理任何意外的用户输入。

| |
| --- |

您将看到的演练是许多可能之一；在您的剧情中尽可能有创意！

### 15.1\. 概述游戏规则

在获取用户输入时，您应该意识到他们可能不会按照规则来玩。在您的程序中，指定您期望他们做什么，并警告他们任何其他行为可能会使程序结束。

一个简单的`print`语句就足够了，如下面的列表所示。

##### 列表 15.1\. 获取用户输入

```
print("You are on a deserted island in a 2D world.")
print("Try to survive until rescue arrives!")
print("Available commands are in CAPITAL letters.")           *1*
print("Any other command exits the program")                  *2*
print("First LOOK around...")
```

+   ***1* 如何玩**

+   ***2* 非预期行为关闭程序。**

根据程序规则，您必须处理任何大写字母输入的分支。程序开始时只有一个选项，以帮助用户习惯这种输入格式。

### 15.2\. 创建不同的路径

程序的一般流程如下：

+   告诉用户他们的选择。

+   获取用户输入。

+   如果用户输入了选择 1，打印一条消息。对于这条路径，如果用户现在有更多选择，指出选择，获取输入，等等。

+   否则，如果用户选择了选项 2，打印另一条消息。对于这条路径，如果用户现在有更多选择，指出选择，获取输入，等等。

+   等等，对于有多少选择就有多少。对于每条路径，如果用户现在有更多选择，指出选择，获取输入，等等。

您将使用嵌套条件在路径内创建子路径。一个简单的程序在列表 15.2 中展示。它只深入两个条件；一个嵌套条件在另一个内部。用户在运行程序一次时最多可以做出两个选择。

代码列表首先要求用户输入。然后它通过一个针对关键字`LOOK`的条件来确保用户理解游戏的规则。如果用户输入了其他任何内容，它会显示一条消息，指出允许的命令以及用户将看到的内容。第一个条件检查用户是否输入了`LOOK`。如果用户确实这样做了，代码会再次获取用户输入，并处理两种可能性：用户输入了`LEFT`或`RIGHT`。代码为这些选择打印不同的消息。

##### 列表 15.2\. 只有一个选择的冒险

```
do = input(":: ")                                                  *1*
if do == "LOOK":                                                   *2*
    print("You are stuck in a sand ditch.")
    print("Crawl out LEFT or RIGHT.")

    do = input(":: ")                                              *3*
    if do == "LEFT":                                               *4*
        print("You make it out and see a ship!")
        print("You survived!")
    elif do == "RIGHT":                                            *5*
        print("No can do. That side is very slippery.")
        print("You fall very far into some weird cavern.")
        print("You do not survive :(")
else:                                                              *6*
    print("You can only do actions shown in capital letters.")
    print("Try again!")
```

+   ***1* 用户输入**

+   ***2* 如果用户输入 LOOK 的条件**

+   ***3* 用户查看后的用户输入**

+   ***4* 检查用户是否输入 LEFT 的条件**

+   ***5* 检查用户是否输入 RIGHT 的条件**

+   ***6* 一个提醒用户只能输入特定命令的块**

程序中的两个选择听起来并不有趣。你可以为不同的场景添加更多选择。

### 15.3\. 更多的选择？当然，请！

一个“选择你的冒险”游戏应该有不止一个或两个选择。使用许多嵌套条件来创建许多子路径通过代码。你可以使冒险变得容易或困难，例如，在代码中的 20 条可能路径中，可能只有一条通向生存。

图 15.1 展示了一个可能的代码结构。决策由用户输入一个单词来标记。根据选择的单词，用户将看到该路径的新情况。用户将继续做出选择，直到达到最终结果。

##### 图 15.1\. 箱子代表用户的选项。箱子下面的文本代表情况。灰色箭头显示已做出选择的路径。到笑脸或哭脸的虚线黑色线条代表程序的结束，表示生存与否。在五种可能的结果中，只有一种通向生存。

![](img/15fig01.jpg)

以下列表提供了与 图 15.1 相关的代码。只有一条路径通向生存。用户必须输入 LEFT，然后 CRAB，然后 YES，然后 TREE，然后 NO。任何其他选择都会导致显示用户在岛上丧生的文本。

##### 列表 15.3\. 一个可能的“选择你的冒险”代码

```
print("You are stuck in a sand ditch.")
print("Crawl out LEFT or RIGHT.")

do = input(":: ")
if do == "LEFT":                                                  *1*
    print("You see a STARFISH and a CRAB on the sand.")
    print("And you're hungry! Which do you eat?")

    do = input(":: ")
    if do == "STARFISH":                                          *2*
        print("Oh no! You immediately don't feel well.")
        print("You do not survive :(")

    elif do == "CRAB":                                            *3*
        print("Raw crab should be fine, right? YES or NO.")

        do = input(":: ")
        if do == "YES":                                           *4*
            print("Ok, You eat it raw. Fingers crossed.")
            print("Food in your belly helps you see a TREE.")

            do = input(":: ")
            if do == "TREE":                                      *5*
                print("It's a coconut tree! And you're thirsty!")
                print("Do you drink the coconut water? YES OR NO.")

                do = input(":: ")
                if do == "YES":                                   *6*
                    print("Oh boy. Coconut water and raw crab don't mix.")
                    print("You do not survive :(")

                elif do == "NO":                                  *6*
                    print("Good choice.")
                    print("Look! It's a rescue plane! You made it! \o/")

        elif do == "NO":                                          *7*
            print("Well, there's nothing else left to eat.")
            print("You do not survive :(")

elif do == "RIGHT":                                               *8*
    print("No can do. That side is very slippery.")
    print("You fall very far into some weird cavern.")
    print("You do not survive :(")
```

+   ***1* 首选**

+   ***2* 为 *1* 的 if 分支的选择**

+   ***3* 选项为 *1* 的 elif 分支**

+   ***4* 嵌套选择，为 *3* 的 if 分支**

+   ***5* 没有选择，只有一种可能性**

+   ***6* 为 *5* 的选择**

+   ***7* 为 *3* 的 elif 分支的嵌套选择**

+   ***8* 首选**

### 摘要

在本节课中，我的目标是教会你如何使用条件语句编写一个程序，用户可以通过选择来尝试在程序开始时概述的场景中生存下来。为了创建用户在已经做出选择后可以做出的不同选择的路径，你使用了嵌套条件。以下是主要收获：

+   条件语句为用户提供选择。

+   嵌套条件在做出一个选择后提供另一组选择是有用的。
