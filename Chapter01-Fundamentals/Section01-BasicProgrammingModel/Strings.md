# 字符串
字符串是由一串字符(char类型的值)组成的。一个String类型的字面量包括一堆双引号和其中的字符，比如"hello, world"。String类型是java的一个数据类型，但不是原始数据类型。

## 字符串拼接
Java内置了一个串联String类型字符串的运算符(+)。拼接两个String类型的字符串得到要给新的字符串。

## 类型转换
Java的String类型内置了转换为各种原始数据类型的方法。Integer和Double库还包含了分别和String类型互相转化的静态方法。

public class Integer
* `static int parseInt(String s) 将字符串s转换为整数`
* `static String toString(int i) 将整数i转换为字符串`
public class Double
* `static double parseDouble(String s) 将字符串s转换为浮点数`
* `static String to String(double x) 将浮点数x转换为字符串` 

## 自动转换
Java在连接字符串的时候会自动将任意数据类型的转换为字符串：如果加号(+)的一个参数是字符串，那么Java会自动将其他参数都转换为字符串。

## 命令行参数
当你输入命令java和一个库名以及一系列字符串之后，Java系统会调用库的main()方法并将那一系列字符串变成一个数组作为参数传递给它。