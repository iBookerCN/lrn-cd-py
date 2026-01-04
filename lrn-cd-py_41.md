## 第 34 课。综合项目：卡片游戏

在阅读第 34 课之后，你将能够

+   使用类构建更复杂的程序

+   使用他人创建的类来改进你的程序

+   允许用户玩战争牌局的简单版本

当你创建自己的对象类型时，你可以组织更大的程序，使其更容易编写。与函数一起引入的模块化和抽象原则也适用于类。类用于封装一组属性和行为，这些属性和行为对一组对象是通用的，以便对象可以在程序中一致地使用。

使用类的一个常见初始程序是模拟与用户玩某种游戏。

| |
| --- |

##### 问题

你想模拟玩战争牌局。每一轮，玩家将从一副牌中抽一张牌并比较牌面。牌面较高的玩家赢得该轮，并将他们的牌交给另一玩家。经过多轮比赛后，当牌堆为空时，确定赢家。赢家是手中牌较少的人。你将创建两种类型的对象：`Player` 和 `CardDeck`。在定义了这些类之后，你将编写代码来模拟两个玩家之间的游戏。你将首先询问用户的姓名，然后创建两个 `Player` 对象。两位玩家将使用同一副牌。然后，你将使用 `Player` 和 `CardDeck` 类中定义的方法来自动模拟轮次并确定赢家。

| |
| --- |

### 34.1. 使用现有的类

预先构建到 Python 语言中的对象始终可供你在程序中使用；这些对象如 `int`、`float`、`list` 和 `dict`。但许多其他类已经被其他程序员编写，并且可以用来增强你程序的功能。你不需要在代码文件中键入它们的类定义，而是可以使用一个 `import` 语句将另一个类的定义引入到你的文件中。这样，你可以创建该类型的对象，并在你的代码中使用该类的功能。

你在卡片游戏中想要使用的一个有用的类是 `random` 类。你可以使用以下方式引入随机类定义：

```
import random
```

现在，你可以创建一个可以执行随机数操作的对象。你可以在类名上使用点符号，如第 31 课中提到的，并调用你想要使用的方法以及它期望的任何参数。例如，

```
r = random.random()
```

这会给你一个介于 0（包括）和 1（不包括）之间的随机数，并将其绑定到变量 `r`。这里还有一个例子：

```
r = random.randint(a, b)
```

这行代码会给你一个介于 `a` 和 `b`（包括）之间的随机整数，并将其绑定到变量 `r`。现在考虑这一行：

```
r = random.choice(L)
```

它会从列表 `L` 中随机选择一个元素并将其绑定到变量 `r`。

### 34.2. 详细说明游戏规则

在开始编码之前的第一步是理解你希望程序如何运行，以及具体的游戏规则是什么：

+   为了简化，假设一副牌包含四种花色，每种花色都有 2 到 9 的牌。在表示牌时，使用 `"2H"` 表示红心 2，`"4D"` 表示方片 4，`"7S"` 表示黑桃 7，`"9C"` 表示梅花 9，依此类推。

+   玩家有一个名字（字符串）和一副牌（列表）。

+   游戏开始时，询问两名玩家的名字并将它们设置好。

+   每轮游戏，向每位玩家的手中各添加一张牌。

+   比较刚刚添加到每位玩家手中的牌：首先按数字比较，如果相同，则按黑桃 > 红心 > 方片 > 梅花排序。

+   持有较大牌的玩家从手中移除该牌，持有较小牌的玩家拿走该牌并将其添加到自己的手中。

+   当牌堆为空时，比较玩家手中的牌数；牌数较少的玩家获胜。

您将定义两个类：一个用于 `Player`，另一个用于 `CardDeck`。

### 34.3. 定义 `Player` 类

玩家由名字和手牌定义。名字是一个字符串，手牌是一个字符串列表，代表牌。创建 `Player` 对象时，您需要提供一个名字作为参数，并假设他们手中没有牌。

第一步是定义 `__init__` 方法，告诉 Python 如何初始化一个 `Player` 对象。知道您有一个 `Player` 对象的两个数据属性，您还可以编写一个方法来返回 `Player` 的名字。这在上面的列表中显示。

##### 列表 34.1. `Player` 类的定义

```
class Player(object):
    """ a player """
    def __init__(self, name):
        """ sets the name and an empty hand """
        self.hand = []                            *1*
        self.name = name                          *2*
    def get_name(self):                           *3*
        """ Returns the name of the player """    *3*
        return self.name                          *3*
```

+   **1* 将手设为一个空列表**

+   **2* 在创建 `Player` 对象时将传入的字符串设置为名字**

+   **3* 一个返回玩家名字的方法**

现在，根据游戏规则，玩家还可以向手中添加一张牌并从手中移除一张牌。请注意，您需要检查添加的牌是否有效，确保其值不是 `None`。为了检查玩家手中的牌数并确定获胜者，您还可以添加一个方法来告诉您手中的牌数。以下列表显示了这三个方法。

##### 列表 34.2. `Player` 类的定义

```
class Player(object):
    """ a player """
    # methods from Listing 34.1
    def add_card_to_hand(self, card):                               *1*
        """ card, a string
            Adds valid card to the player's hand """
        if card != None:
            self.hand.append(card)                                  *1*
    def remove_card_from_hand(self, card):                          *2*
        """ card, a string
            Remove card from the player's hand """
        self.hand.remove(card)                                      *2*
    def hand_size(self):                                            *3*
        """ Returns the number of cards in player's hand """
        return len(self.hand)                                       *3*
```

+   **1* 向手中添加一张牌将其添加到列表中，并且只添加具有有效数字和花色的牌。**

+   **2* 从手中移除一张牌找到该牌并将其从列表中移除。**

+   **3* 手的大小返回列表中的元素数量。**

### 34.4. 定义 `CardDeck` 类

`CardDeck` 类将代表一副牌。牌堆有 32 张牌，每种花色（黑桃、红心、方片、梅花）都有 2 到 9 的牌。以下列表显示了如何初始化对象类型。将只有一个数据属性，即牌堆中所有可能牌的列表。每张牌都用一个字符串表示；例如，红心 3 的形式为 `"3H"`。

##### 列表 34.3. `CardDeck` 类的初始化

```
class CardDeck(object):
    """ A deck of cards 2-9 of spades, hearts, diamons, clubs """
    def __init__(self):
        """ a deck of cards (strings e.g. "2C" for the 2 of clubs)
            contains all cards possible """
        hearts = "2H,3H,4H,5H,6H,7H,8H,9H"                             *1*
        diamonds = "2D,3D,4D,5D,6D,7D,8D,9D"                           *1*
        spades = "2S,3S,4S,5S,6S,7S,8S,9S"                             *1*
        clubs = "2C,3C,4C,5C,6C,7C,8C,9C"                              *1*
        self.deck = hearts.split(',')+diamonds.split(',')  +  \        *2*
                    spades.split(',')+clubs.split(',')
```

+   **1* 创建一副牌中所有可能牌的字符串**

+   **2* 在逗号处分割长字符串，并将所有牌（字符串）添加到牌堆列表中。**

在你决定使用包含牌组中所有卡片的列表来表示牌组之后，你可以开始实现这个类的相关方法。这个类将使用 `random` 类来随机选择玩家将使用的卡片。一个方法将返回牌组中的一张随机卡片；另一个方法将比较两张卡片并告诉你哪一张更高。

##### 列表 34.4\. `CardDeck` 类中的方法

```
import random

class CardDeck(object):
    """ A deck of cards 2-9 of spades, hearts, diamonds, clubs """
    def __init__(self):
        """ a deck of cards (strings e.g. "2C" for the 2 of clubs)
            contains all cards possible """
        hearts = "2H,3H,4H,5H,6H,7H,8H,9H"
        diamonds = "2D,3D,4D,5D,6D,7D,8D,9D"
        spades = "2S,3S,4S,5S,6S,7S,8S,9S"
        clubs = "2C,3C,4C,5C,6C,7C,8C,9C"
        self.deck = hearts.split(',')+diamonds.split(',') \
                    + spades.split(',')+clubs.split(',')
    def get_card(self):
        """ Returns one random card (string) and
            returns None if there are no more cards """
        if len(self.deck) < 1:                                 *1*
            return None                                        *1*
        card = random.choice(self.deck)                        *2*
        self.deck.remove(card)                                 *3*
        return card                                            *4*
    def compare_cards(self, card1, card2):
        """ returns the larger card according to
            (1) the larger of the numbers or, if equal,
            (2) Spades > Hearts > Diamonds > Clubs """
        if card1[0] > card2[0]:                                *5*
            return card1                                       *5*
        elif card1[0] < card2[0]:                              *6*
            return card2                                       *6*
        elif card1[1] > card2[1]:                              *7*
            return card1                                       *7*
        else:                                                  *7*
            return card2                                       *7*
```

+   ***1* 如果牌组中没有更多卡片，则返回 None。**

+   ***2* 从牌组列表中随机选择一张卡片**

+   ***3* 从牌组列表中移除卡片**

+   ***4* 返回卡片的值（字符串）**

+   ***5* 检查卡片号码值，如果更高则返回第一张卡片**

+   ***6* 检查卡片号码值，如果更高则返回第二张卡片**

+   ***7* 当卡片号码值相等时，使用花色。**

### 34.5\. 模拟牌局

在你定义了帮助你模拟牌局的对象类型之后，你可以编写使用这些类型的代码。

#### 34.5.1\. 设置对象

第一步是设置游戏，创建两个 `Player` 对象和一个 `CardDeck` 对象。你要求输入两位玩家的名字，为每位玩家创建一个新的 `Player` 对象，并调用设置名字的方法。这将在下面的列表中展示。

##### 列表 34.5\. 初始化游戏变量和对象

```
name1 = input("What's your name? Player 1: ")           *1*
player1 = Player(name1)                                 *2*

name2 = input("What's your name? Player 2: ")
player2 = Player(name2)

deck = CardDeck()                                       *3*
```

+   ***1* 获取玩家 1 的用户输入名字**

+   ***2* 创建一个新的 `Player` 对象**

+   ***3* 创建一个新的 `CardDeck` 对象**

在初始化你将在游戏中使用的对象之后，你现在可以模拟游戏了。

#### 34.5.2\. 模拟游戏中的回合

一局游戏由许多回合组成，并持续到牌组为空。可以计算出玩家将玩多少轮；如果每位玩家在每一轮都抽一张牌，而牌组中有 32 张牌，那么将有 16 轮。你可以使用 `for` 循环来计数回合，但 `while` 循环也是实现回合的可接受方式。

在每一轮中，每位玩家都会得到一张牌，所以对牌组调用 `get_card` 方法两次，一次为每位玩家。然后，每个玩家对象调用 `add_card_to_hand`，将牌组返回的随机卡片添加到他们的手中。

然后，两位玩家至少都有一张牌，需要考虑两种情况：

+   游戏结束，因为牌组已空。

+   牌组中仍然有卡片，玩家必须比较并决定谁给对方一张牌。

当游戏结束时，你通过在每个玩家对象上调用 `hand_size` 来检查手牌的大小。手牌更大的玩家输，然后你退出循环。

如果游戏还没有结束，你需要通过在包含两名玩家牌的牌组上调用 `compare_cards` 方法来决定哪位玩家拥有较大的牌。返回值是较大的牌，如果数值相等，花色将决定哪张牌更重。如果较大的牌与 `player1` 的牌相同，`player1` 需要将牌给 `player2`。在代码中，这对应于 `player1` 调用 `remove_card_from_hand` 和 `player2` 调用 `add_card_to_hand`。当较大的牌与 `player2` 的牌相同时，也会发生类似的情况。请参阅以下列表。 

##### 列表 34.6\. 模拟游戏回合的循环

```
name1 = input("What's your name? Player 1: ")
player1 = Player(name1)
name2 = input("What's your name? Player 2: ")
player2 = Player(name2)
deck = CardDeck()

while True:
    player1_card = deck.get_card()
    player2_card = deck.get_card()
    player1.add_card_to_hand(player1_card)
    player2.add_card_to_hand(player2_card)

    if player1_card == None or player2_card == None:                    *1*
        print("Game Over. No more cards in deck.")
        print(name1, " has ", player1.hand_size())
        print(name2, " has ", player2.hand_size())
        print("Who won?")
        if player1.hand_size() > player2.hand_size():                   *2*
            print(name2, " wins!")                                      *2*
        elif player1.hand_size() < player2.hand_size():                 *3*
            print(name1, " wins!")                                      *2*
        else:                                                           *4*
            print("A Tie!")                                             *4*
        break                                                           *5*

    else:                                                               *6*
        print(name1, ": ", player1_card)
        print(name2, ": ", player2_card)
        if deck.compare_cards(player1_card,player2_card)==player1_card: *7*
            player2.add_card_to_hand(player1_card)                      *8*
            player1.remove_card_from_hand(player1_card)                 *9*
        else:
            player1.add_card_to_hand(player2_card)
            player2.remove_card_from_hand(player2_card)
```

+   ***1* 游戏结束，因为至少有一名玩家没有更多的牌**

+   ***2* 检查手牌的大小，player2 胜出，因为他们手中的牌更少**

+   ***3* 检查手牌的大小，player1 胜出，因为他们手中的牌更少**

+   ***4* 玩家拥有相同数量的牌，因此是平局**

+   ***5* 当一名玩家获胜或出现平局时，break 语句会退出 while 循环。**

+   ***6* 游戏可以继续，因为手中仍有牌需要比较**

+   ***7* 比较玩家之间的牌，返回的是较大的牌**

+   ***8* 较大的牌属于 player1，因此将 player1 的牌添加到 player2 的手中**

+   ***9* 较大的牌属于 player1，因此从 player1 的手中移除其牌。**

### 34.6\. 使用类实现模块化和抽象

实现这个游戏是一项庞大的任务。如果不将问题分解成更小的子任务，编写游戏代码会很快变得杂乱无章。

使用对象和面向对象编程，你还成功地进一步模块化了你的程序。你将代码分离成不同的对象，并为每个对象提供一组数据属性和一组方法。

使用面向对象编程还允许你分离两个主要思想：创建组织代码的类，以及使用这些类来实现玩游戏的代码。在模拟游戏玩法时，你能够一致地使用相同类型的对象，从而产生整洁且易于阅读的代码。这抽象了对象类型及其方法实现的具体细节，并且你能够使用方法的文档字符串来决定在模拟过程中哪些方法是合适的。

### 概述

在本课中，我的目标是教你如何编写一个更大的程序，该程序使用其他人创建的类来改进你的程序，以及如何创建自己的类并使用它们来玩游戏。

类定义的代码只需要编写一次。它决定了你的对象的整体属性以及你可以对这些对象执行的操作。此代码不操作任何特定的对象。游戏玩法本身的代码（不包括类定义的代码）很简单，因为你正在创建对象并在适当的对象上调用方法。

这种结构将描述一个对象是什么以及它能做什么的代码与使用这些对象来完成各种任务的代码分开。这样，你就可以隐藏一些不必要的编码细节，这些细节对于实现游戏玩法并不需要知道。
