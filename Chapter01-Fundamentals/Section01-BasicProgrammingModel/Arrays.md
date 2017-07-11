# 数组
数组能够**顺序存储类型相同**的多个数据。如果我们有N个值，它们的编号则为0至N-1。在Java中这种数组被称为*一维数组*。
## 创建并初始化数组
在Java中创建一个数组需要三步：
* 声明数组的名字和类型
* 创建数组
* 初始化数组元素

完整模式
```
double[] a; //声明数组
a = new double[N];  //创建数组
for(int i = 0; i < N; i++)
    a[i] = 0.0; //初始化数组
```

## 简化写法
在一个Java数组中double类型的变量的默认初始化都是0.0。
```
double[] a = new double[N];
int[] a = {1,2,2,3,5,6};
```

## 使用数组
在声明并创建数组之后，在代码的任何地方都能通过数组名之后的方括号中的索引来访问其中的元素。Java会自动进行边界检查——如果你创建了一个大小为N的数组，但使用了一个小于0或者大于N-1的索引访问它，程序会因为运行时抛出ArrayIndexOutOfBoundsExecption异常而终止。

本小节实现的代码：[UseArray](https://github.com/Taciturn-knight/Algorithms-Fourth-Edition/blob/master/Chapter01-Fundamentals/Section01-BasicProgrammingModel/UseArray.java)

## 起别名
如果我们将一个数组变量赋予另一个变量，那么两个变量将会指向统一数组。

## 二维数组
在Java中二维数组就是一维数组的数组。二维数组可以是参差不齐的。二维数组a[ ][ ]的第i行第j列元素可以写作a[i][j]。声明二维数组需要两对方括号。