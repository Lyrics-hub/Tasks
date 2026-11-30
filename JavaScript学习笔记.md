JavaScript学习笔记
# 一、JavaScript的概念
1.JavaScript简称JS。JavaScript是以一种轻量级、解释型、面向对象的脚本语言。它主要被设计用于在网页上实现动态效果，增加用户与网页的交互性。

2.作为一种客户端脚本语言，JavaScript可以直接嵌入HTML,并在浏览器中执行。所谓脚本语言，指的是它不具备开发操
作系统的能力，而是只用来编写控制其他大型应用程序的脚本

3.与HRML和CSS不同，JavaScript使得网页不再是静态的，而是可以根据用户的操作动态变化。
# 二、JS的语句、标识符
1.语句 JS的单位是行(LINE),也就是一行行一行的执行，一般情况下，每一行就是一个语句，以分号结尾。

2.标识符：指的是用来识别各种值的合法名称。最常见的标识符就是变量名。标识符是由字母、美元符号、下划线和数字组成，不能以数字开头（中文是合法的标识符，可以用作变量名，但是一般不推荐）

3.保留关键字（不用强行记忆）JavaScript 有一些保留字，不能用作标识符：arguments、break、case、catch、class、const、continue、debugger、default、delete、do、else、enum、eval、export、extends、false、finally、for、function、if、implements、import、in、instanceof、interface、let、new、null、package、private、protected、public、return、static、super、switch、this、throw、true、try、typeof、var、void、while、with、yield。
# 三、变量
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
# 四、JS的引入
## 1.嵌入到HTML文件中
```
<body>
    <script>
        var age = 20
    </script>
</body>
```
## 2.引入本地独立JS文件
```
<body>
    <script src="路径"> </script>
</body>
```
## 3.引入网络来源文件
```
<body>
    <script src="路径.js"> </script>
</body>
```
