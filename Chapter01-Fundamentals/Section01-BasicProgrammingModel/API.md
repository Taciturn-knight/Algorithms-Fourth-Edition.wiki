# API
模块化编程的一个重要组成部分就是记录库方法的用法并提供其他人参考的文档

## Java 的数学函数的API（节选）
* `static double abs(double a)`
* `static double max(double a, double b)`
* `static double min(double a, double b)`
* `static double sin(double theta)`
* `static double cos(double theta)`
* `static double tan(double theta)`

## 编写自己的库
应该将自己编写的每一个程序当做一个以后可以重用的库。
* 编写用例，在实现中将计算过程分解成可控的部分。
* 明确静态方法哭和与之对应的API。
* 实现API和一个能够对方法进行对立测试的main()函数。
API的目的是将调用和实现分离：除了API中给出的信息，调用者不需要知道实现的其他细节，而实现也不应该考虑特殊的应用场景。