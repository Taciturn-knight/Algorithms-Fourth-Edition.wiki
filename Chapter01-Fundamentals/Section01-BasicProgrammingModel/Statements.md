# 语句
## 声明语句
声明语句将一个变量名和一个类型在编译时关联起来。Java需要我们用声明语句指定变量的名称和类型。Java是一种强类型语言，Java编译器会检查类型的一致性。

## 赋值语句
赋值语句将（由一个表达式定义的）某个数据类型的值和一个变量关联起来。赋值语句的左侧必须是单个变量，右侧可以是能够得到相应类型值的任意表达式。

## 条件语句
`if(<boolean expression>){<block statements>}`这种描述方式是一种叫做 **模板** 的形式记法。当布尔表达式的值位真时代码段的语句才会被执行。
```
if(<boolean expression>){
    <block statements>
}else{
    <block statements>
}
```

## 循环语句
```
while(<boolean expression>){
   <block statements>
}
```
当布尔表达式为真时，执行代码段。

## break 与 continue 语句
* **break语句** ，立即从循环中退出
* **continue语句** ，立即开始下一轮循环
