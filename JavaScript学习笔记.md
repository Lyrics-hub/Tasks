# JavaScript学习笔记
## 一、JavaScript的概念
1.JavaScript简称JS。JavaScript是以一种轻量级、解释型、面向对象的脚本语言。它主要被设计用于在网页上实现动态效果，增加用户与网页的交互性。

2.作为一种客户端脚本语言，JavaScript可以直接嵌入HTML,并在浏览器中执行。所谓脚本语言，指的是它不具备开发操
作系统的能力，而是只用来编写控制其他大型应用程序的脚本

3.与HRML和CSS不同，JavaScript使得网页不再是静态的，而是可以根据用户的操作动态变化。
## 二、JS的语句、标识符
1.语句 JS的单位是行(LINE),也就是一行行一行的执行，一般情况下，每一行就是一个语句，以分号结尾。

2.标识符：指的是用来识别各种值的合法名称。最常见的标识符就是变量名。标识符是由字母、美元符号、下划线和数字组成，不能以数字开头（中文是合法的标识符，可以用作变量名，但是一般不推荐）

3.保留关键字（不用强行记忆）JavaScript 有一些保留字，不能用作标识符：arguments、break、case、catch、class、const、continue、debugger、default、delete、do、else、enum、eval、export、extends、false、finally、for、function、if、implements、import、in、instanceof、interface、let、new、null、package、private、protected、public、return、static、super、switch、this、throw、true、try、typeof、var、void、while、with、yield。
## 三、变量
 1.可以变化的量叫做变量。这个量可能会改变，所以需要给他一个变量名来代表他，这样通过找变量名就可以确定这个量。打个比方，变量本质可以看作停车位，变量名可以看作车位编号，而具体变化的数据就是车辆。（通过变量名找到数据并使用）

 2.变量的重新赋值：变量名不变，但是里面的数据内容是可以变化的。打比方，超市的停车位，车位编号是不变的，但是里面的车辆，只要是来此超市购物的人都可以停，也就是说里面的车辆是可以变化的。

3.变量提升：JS引擎的工作方式是，先解析代码，获取所有被声明的变量，然后再一行一行的运行。这造成的结果。就是所有的变量的声明语句，都会被提升得到代码的头部，这就叫做变量提升。例如：

 - 正常情况：
  ```
  var num =10;
  console.log(num)
  ```
 - 如果写反了：
  ```
  console.log (num);
  var num=10;
  ```
  这样虽然写反了。但是却不会报错，只会输出undefined无定义。

 - 因为实际运行的时候，是按照这种顺序来运行的：
  ```
  var num;
  console.log(num);
  num=10;
  ```
  这个过程就叫做变量提升。
## 四、JS的引入
### 1.嵌入到HTML文件中
```
<body>
    <script>
        var age = 20
    </script>
</body>
```
### 2.引入本地独立JS文件
```
<body>
    <script src="路径"> </script>
</body>
```
### 3.引入网络来源文件
```
<body>
    <script src="路径.js"> </script>
</body>
```
## 五、JS注释与常见输出方式
### 1.注释：源码中注释是不被引擎所注释的，JS有两种注释方式：一种是单行注释，另一种是多行注释，放在/和//之间；注释内容不会执行。
- 单行注释：
```
//这是单行注释
```
- 多行注释：
```
/*
这是
多行
注释
*/
```
- 嵌入在HTML文件中的注释
```
<!-- 注释 -->
```
- 注释的快捷键：ctrl+/，再按一下就快速解除注释
### 2.JS输出方式
- alert（“要输出的内容”）,输出在弹出窗。例如
```
alert("你好")
```
![alt text](image-20.png)
- document.write("要输出的内容")，输出在页面
- console.log("要输出的内容")，输出在控制台。例如：![alt text](image-21.png)
## 六、数据类型
### 1. 数据类型分类：
- 基本数据类型（原始类型）
  - 数值：就是数字。```var age = 20;```    
  - 字符串:被双引号或者单引号包裹的值。例如：
 ```var name1 = "iwen"```
```var name2 = '你好'```
  - 布尔值:计算机是由0和1组成，0代表false，1代表true。也就是布尔值只有两个值，true和false。一般用于逻辑运算和判断。
- （引用数据类型）复合类型：一个对象往往是多个原始数据类型的值的合成，可以看作是一个存放各种值的容器。例如：
```
var user = {
    name:"你好"，
    age；20，
    learn：true
}
```
- 特殊值： null、undefined，一般看为特殊值
## 七、运算符
### 1.type of运算符：用于判断基本数据类型
- 数值返回number
```
var age=20；
console.log(typeof age);
```
运行之后在控制台中就可以判断出数据类型是是number![alt text](image-22.png)
- 字符串返回string
```
var name=lucy;
console.log(typeof name);
```
![alt text](image-23.png)
- 布尔值返回boolean
```
var flag=true;
console.log(typeof flag);
```
![alt text](image-25.png)
- 对象返回object
```
var user={};
console.log(typeof user);
```
![alt text](image-26.png)
- null 和 undefined 的区别

    - null 与 undefined 都可以表示“没有”，含义非常相似。将一个变量赋值为 undefined 或 null，语法效果几乎没区别。既然含义与用法都差不多，为什么要同时设置两个这样的值？
    - 因为null一般代表对象为“没有”
    - 而undefined一般代表数值为”没有”
### 2.算术运算符
- 加减乘除运算符：就是基本的数学运算的效果
```
var num1 = 100
var num2 = 10

console.log(num1 + num2)
console.log(num1 - num2)
console.log(num1 * num2)
console.log(num1 / num2)
```
![alt text](image-27.png)
- 取余运算符
```
var num1 = 100
var num2 = 10

console.log(num1 % num2)
```

![alt text](image-28.png)
- 自增和自减的运算符
    - 将运算子首先转化为数值，在其基础上进行加一或者减一
    ```
    var number=20;
    console.log(++number);
    console.log(--number);
    ```
    ![](image-29.png)
  
    
    - 放在变量之前，会先进行自增或自减操作，再打印。例如：
    ```
    var number = 10
    console.log(number++);
    console.log(number);
    ```
    
    ![alt text](image-30.png)
    - 放在变量之后，先打印，再进行自增或自减操作。
### 3.赋值运算符：用于给变量赋值
- 等号=：最常见的赋值运算符。例如：
```
var x=1；
var x=y；
```
把1赋值给变量x，再将变量y的值赋给x

- 赋值运算符还能和算术运算符结合：

    - x += y 等价于 x = x + y
    - x -= y 等价于 x = x - y
    - x *= y 等价于 x = x * y
    - x /= y 等价于 x = x / y
    - x %= y 等价于 x = x % y
### 4.比较运算符：用于比较两个值的大小，然后返回一个布尔值，表示是否满足的条件
- 举例：
```
var num1=10;
var num2=20;
console.log(num1>num2);
```
![
](image-31.png)
- JS一共提供了八个比较运算符
    - <：小于运算符
    - \>：大于运算符
  -  <=：小于或等于运算符
    - \>=：大于或等于运算符
    - ==：相等运算符
    - ===：严格相等运算符(要比较数值本身和数据类型)
    - !=：不相等运算符
    - !==：严格不相等运算符
### 5.布尔运算符
- 取反运算符：
    - 对于布尔值取反:!true 为false，!false为true
    - 对于非布尔值取反：undefined
null、false、0、 NaN、空字符串以上这六个取反为true，其余为false
- 且运算符&&：多个条件都要满足，才能返回true，有一个条件不满足，就返回会false。打比方：一个人一直做好事，只要做了一件坏事，别人就会认为说这个人很虚伪，就会不认可。例如：
```console.log(10 < 20 && 10 > 5);```输出true
- 或运算符||：满足一个条件即可。打比方：如果一个人一直做坏事，突然有一天做了好事，别人就会认为这个人要改邪归正了，就会对他改观。例如：```console.log(10 < 20 || 10 < 5); ```输出true
## 八、条件语句
### 1.if语句
- if语句语法规范：
```
if (布尔值){
    语句；
}
```
布尔值往往由一个条件表达式产生，必须放在圆括号中。例如：
```
var num1=10;
var num2=20;
if (num1<num2){
    console("num1小，num2大");
}
```
这里的布尔值是true，所以正常输出括号里的内容

- 注意分别=是赋值，而==才是比较！
### 2.if else语句
- 基本结构：if后面还可以跟一个else代码块，用于表示不满足条件时，所要执行的代码。
```
if(布尔值){
    满足条件时执行的语句
}else{
    不满足条件时执行的语句
}
```
- 举例：
 ```
var flag=true；
if(flag){
    console.log("我是孙悟空")；
}else{
     console.log("不，你是六耳猕猴")。
}
```
![alt text](image-32.png)

- 多个if else连接。第一个如果不对，就继续向下执行，知道符合条件。例如：
```
var day = 3; // 周四
if(day === 0){
    console.log("今天星期一");
}else if(day === 1){
    console.log("今天星期二");
}else if(day === 2){
    console.log("今天星期三");
}else if(day === 3){
    console.log("今天星期四");
}else if(day === 4){
    console.log("今天星期五");
}else if(day === 5){
    console.log("今天星期六");
}else{
    console.log("今天星期日");
}
```
![alt text](image-33.png)

- if else嵌套：if...else的匹配规则为，if总是找离他最近的一个else。例如：
```
var eat = true;
var food = "热干面";

if(eat){
    if(food === "热干面"){
        console.log("热干面");
    }else{
        console.log("煎饼");
    }
}else{
    console.log("不吃饭");
}
```
![alt text](image-34.png)
### 3.switch语句：多个if else连在一起时，可以用switch
- 基本结构：
```
var day = 3;
switch(day){
    case 0:
        console.log("今天星期一");
        break;
    case 1:
        console.log("今天是星期二");
        break;
    case 2:
        console.log("今天星期三");
        break;
    case 3:
        console.log("今天星期四");
        break
    case 4:
        console.log("今天星期五");
        break;
    case 5:
        console.log("今天星期六");
        break;
    default:
        console.log("今天星期日");
        break;
}
```
- 注意：每个case代码块内部的break不能少，否则会接下去执行下一个case代码块，而不是跳出switch结构。例如：
```
var x = 2;
switch(x){
    case 1:
        console.log("x=1");
    case 2:
        console.log("x=2");
    case 3:
        console.log("x=3");
    default:
        console.log("x值未知");
}
```
会输出"x=2""x=3""x值未知"