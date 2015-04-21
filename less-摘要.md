# less简介

Less是一个CSS预处理器，它扩充了CSS语言，增加了诸如变量、合成(mixin)、函数等功能，让CSS更易维护、方便制作主题和扩充。

作为CSS的一种扩展，less不仅完全兼容CSS语法，而且连新增的特性也是使用CSS语法，这样设计使得学习less很轻松，而且你可以在任何时候会退到CSS。

## Less的特性

### 变量

变量以@开头声明，变量同样可以做简单的数学运算。比如:

```
@nice-blue: #5B83AD;
@light-blue: @nice-blue + #111;
```
注意：由于变量只能定义一次，其本质就是“常量”。

less中的变量和其他编程语言一样，可以实现值的复用，同样它也有生命周期，也就是 Scope（开发人员惯称之为作用域），简单的讲就是局部变量还是全局变量的概念，查找变量的顺序是先在局部定义中找，如果找不到，则查找上级定义，直至全局。

### 合成(Mixins)

合成就是在一个规则中引入另一个已经被定义规则的属性，这有点像常见编程语言的继承，比如：

```
.bordered {
  border-top: dotted 1px black;
  border-bottom: solid 2px black;
}
#menu a {
  color: red;
  .bordered;
}
```
这样```.bordered```的属性就会出现在```#menu a```中。你在合成中同样可以使用```#ids```这种id级别的规则。

### 嵌套规则

less可以通过嵌套来把分散的层叠规则组合起来，这样更具程序的体系结构，比如：

```
#header {
  color: black;
}
#header .navigation {
  font-size: 12px;
}
#header .logo {
  width: 300px;
}
```
在less中可以这样写：

```
#header {
  color: black;
  .navigation {
    font-size: 12px;
  }
  .logo {
    width: 300px;
  }
}
```
合成中也可以使用嵌套，比如：

```
.clearfix {
  display: block;
  zoom: 1;
  
  &:after {
    content: " ";
    display: block;
    font-size: 0;
    height: 0;
    clear: both;
    visibility: hidden;
  }
}
```
上面合成语句中的符号```&```代表CSS规则中的父级的选择符。