# 输入输出
Java程序可以从命令行参数或者一个名为标准输入流的抽象字符流中获得输入，并将输出写入另一个名为标准输出流的字符流中 。

## 标准输出
一般来说，系统会将标准输出打印到终端窗口。print()方法会将它的参数放到标准输出中；println()方法会添加一个换行符。

## 格式化输出
printf()方法接受两个参数。第一个参数是一个格式字符串，描述了第二个参数应该如何在输出中被转换成一个字符串。最简单的格式字符串的第一个字符是%并紧跟一个字符表示的转换代码。

在%和转换代码之间可以插入一个整数来表示转换之后的值的宽度，即输出字符串的长度。默认情况下，转换后会在字符串的左边添加空格以达到所需要的宽度，如果我们想在右边加入空格则应该使用负宽度。

在宽度之后我们还可以插入一个小数点以及一个数值来指定转换后的double值保留的小数位数(精度)或是String字符串所截取饿的长度。

格式字符串中的转换代码和对应参数的类型必须要匹配。

### StdOut用例
本小节实现的代码：[RandomSeq](https://github.com/Taciturn-knight/Algorithms-Fourth-Edition/blob/master/Chapter01-Fundamentals/Section01-BasicProgrammingModel/RandomSeq.java)

## 标准输入
标准输入流最重要的特点是这些值会在你的程序读取它们之后消失。只要程序读取了一个值，它就不能回退并再次读取它。

### StdIn用例
本小节实现的代码：[Average](https://github.com/Taciturn-knight/Algorithms-Fourth-Edition/blob/master/Chapter01-Fundamentals/Section01-BasicProgrammingModel/Average.java)

## 重定向与管道
使用">"和"<"可以将它的标准输出重定向至一个文件。文件的内容既可以永久保存也可以在之后作为另一个程序的输入：

`% java RandomSeq 1000 100.0 200.0 > data.txt`

这条命令指明标准输出流不是被打印至终端窗口，而是被写入一个叫做data.txt的文件。这里不需要改变RandomSeq的任何内容，它使用的是标准输出的抽象，因此它不会因为我们使用了该抽象的另一种不同的实现而受到影响。

`% java Average < data.txt`

"<"号是一个提示符，它告诉操作系统读取文本文件data.txt作为输入流而不是在终端窗口中等待用户输入。

将一个程序的输出重定向为另一个程序的输入叫做管道。

`% java RandomSeq 1000 100.0 200.0 | java Average`

## 标准绘图库
本小节实现的代码：[LogDraw](https://github.com/Taciturn-knight/Algorithms-Fourth-Edition/blob/master/Chapter01-Fundamentals/Section01-BasicProgrammingModel/LogDraw.java)

本小节实现的代码：[RandomArrayDraw](https://github.com/Taciturn-knight/Algorithms-Fourth-Edition/blob/master/Chapter01-Fundamentals/Section01-BasicProgrammingModel/RandomArrayDraw.java)

本小节实现的代码：[OrderedArrayDraw](https://github.com/Taciturn-knight/Algorithms-Fourth-Edition/blob/master/Chapter01-Fundamentals/Section01-BasicProgrammingModel/OrderedArrayDraw.java)