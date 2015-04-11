Name
====

***JS面向对象***

Table of Contents
=================

* [Name](#name)
* [Synopsis](#synopsis)
* [Prototypes](#prototypes)
* [Inheritance and Constructors](#inheritance)

Synopsis
========

**JavaScript**中的**类**通过构造函数(constructor function)定义. 每个构造函数都有会关联一个**prototype**对象, 这个**prototype**对象会被该类的所有类实例*共享*. **JavaScript**中类的继承也是通过*构造器*和*prototypes*来实现.

判断一个对象是否是一个类的实例用*instanceof*操作符. *instanceof*仅仅用来比较来自同一个 JavaScript 上下文的自定义对象, 如果用来比较内置类型, 将会和typeof一样用处不大.

**JavaScript**中调用构造函数时会自动创建一个新对象并把它绑定到*this*关键字上. 另外, 如果该构造器没有通过**return**返回值, 构造器默认会返回*this*. 如果不通过*new*关键字来构造类对象, 可以通过对代码架桥来转到对构造器的调用. e.g.:

```
function Shape(x, y) {
    if (!this)
        return new Shape(x, y);

    this.x = x;
    this.y = y;
}
```
                    
prototypes
==========

每个对象都有一个隐含的属性, 也就是**prototype**. 当**JavaScript**查找一个属性时, 它先在对象本身查找, 如果在对象身上不能找到, 他就会到对象的**prototype**中查找. 如果在**prototype**中找到该属性, **Javascript**就像原对象包含有该属性一样的返回. 每个函数也隐含一个**prototype**属性, 当一个函数被当作构造器调用时, 函数的**prototype**属性的值就会被作为新创建对象的**prototype**.
```
let shape = new Shape(2, 3);
Object.getPrototypeOf(shape) == Shape.prototype; // => true
```
一个类的所有实例都拥有相同的**prototype**. 因此可以看出**prototype**是类实例间共享属性的理想场所.

Inheritance
===========

因为**JavaScript**本身并不支持继承, 但是我们可以通过在构造器中初始化父类来巧妙的实现继承. 比如我们想定义一个*Circle*类来继承*Shape*类.
