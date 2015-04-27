# less简介

less是一个CSS预处理器，它扩充了CSS语言，增加了诸如变量、合成(mixin)、函数等功能，让CSS更易维护、方便制作主题和扩充。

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

less中的变量也存在变量替换的概念，这是一种泛义的多态，比如：

```
@fnord: "I am fnord.";
@var: "fnord";
content: @@var;
```
解析后的内容成了这样：

```
content: "I am fnord.";
```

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

合成还有另一种形式叫*混入参数(parametric mixins)*，less也支持这种特性，比如：

```
.borderRadius(@radius) {
  -moz-border-radius: @radius;
  -webkit-border-radius: @radius;
  border-radius: @radius;
}
#header {
  .borderRadius(10px);
}
.btn {
  .borderRadius(5px);
}
```
合成的参数还可以指定一个默认值，比如：

```
.borderRadius(@radius:5px) {
  border-radius: @radius;
}
.btn {
  .borderRadius;
}
```
像JavaScript中有一个arguments一样，合成也有一个```@arguments```变量，当合成中引用这个参数时，表示引用参数表中的所有变量，这样能帮你省去很多代码。比如：

```
.boxShadow(@x:0, @y:0, @blur:1px, @color:#000) {
  -moz-box-shadow: @arguments;
  -webkit-box-shadow: @arguments;
  box-shadow: @arguments;
}
#header {
  .boxShadow(2px, 2px, 3px, #F36);
}
```
注意less定义的规则在编译时是不会翻译成CSS的规则的，它只会在被引用的地方把对应的属性值转译到对应的规则中。也就是说如果定义的less规则不被使用，那么编译后它不会出现在最终的CSS文件，这可以按定义和实例的角度去理解，如果只有定义而无实例，那么最终不会分配存储空间。

less提供了命名空间，这样可以避免命名冲突，比如：

```
#mynamespace {
  .home { ... }
  .user { ... }
}
```
这样我们就定义了一个名为mynamespace的命名空间，比如我们要使用user这个选择器的时候，我们可以这样使用：#mynamespace>.user。

### 嵌套规则

less可以通过嵌套来把分散的层叠规则组合起来，这样更具程序的体系结构，比如：

```css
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
从另一个角度思考合成，合成其实也是一种嵌套，它允许将一个类嵌入到另一个类中，简单的说，合成其实是规则级别的复用。

合成中也可以绑定伪选择符(pseudo-selector)，比如：

```css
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

### 模式匹配和导引表达式

某些情况想根据传入的参数来改变混合的默认呈现，比如：

```css
.mixin (dark, @color) {
  color: darken(@color, 10%);
}
.mixin (light, @color) {
  color: lighten(@color, 10%);
}
.mixin (@_, @color) {
  display: block;
}
```
如果运行：

```
@switch: light;

.class {
  .mixin(@switch, #888);
}
```
最终生成的CSS将会是：

```
.class {
  color: #a2a2a2;
  display: block;
}
```

### 导引

当我们想根据表达式匹配而非数值和参数进行匹配时，导引就非常有用，```when```关键字可定义导引序列，比如：

```less
.mixin(@a) when(lightness(@a) >= 50%) {
  background-color: black;
}
.mixin(@a) when(lightness(@a) < 50%) {
  background-color: white;
}
.mixin(@a) {
  color: @a;
}
```
接下来我们运行代码```.class1 { .mixin(#ddd) }```会得到：

```css
.class1 {
  background-color: black;
  color: #ddd;
}
```

### 运算及函数

CSS中充斥着大量的数值，比如color，margin和padding等，这些数值在某些情况下是有一定关系的，less提供的运算功能恰恰就把这种关系表现得淋漓尽致。

less除了能对数值进行加减乘除运算外，还专门针对**color**提供了一组操纵函数：

```less
lighten(@color, 10%); // return a color which is 10% lighter than @color
darken(@color, 10%); // return a color which is 10% darker than @color
saturate(@color, 10%); // return a color 10% more saturated than @color
desaturate(@color, 10%); // return a color 10% less saturated than @color
fadein(@color, 10%); // return a color 10% less transparent than @color
fadeout(@color, 10%); // return a color 10% more transparent than @color
spin(@color, 10); // return a color with 10 degree larger in hue than @color
spin(@color, -10); // return a color with 10 degree smaller hue than @color
```

Less定义的运算特性使得它非常适合用来进行**响应式设计**，因为响应式设计的核心是*CSS 3媒体查询*，less却能为这种查询结果的规则提供非常简单的书写表达。