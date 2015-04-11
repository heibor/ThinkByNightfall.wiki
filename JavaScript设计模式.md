Name
====

***JavaScript Pattern***

Table of Contents
=================

* [Anti-pattern](#anti-pattern)
* [Categories of Design Pattern](#categories)
* [Constructor](#constructor)
* [Module Pattern](#module)
* [The Singleton Pattern](#singleton)
* [The Observer Pattern](#observer)

Anti-pattern
============

**反模式**(*Anti-Pattern*)都是一些糟糕的设计, **JavaScript**中常见的**反模式**有如下情况:

* 在全局上下文中定义大量的变量而导致污染了全局命名空间;
* 把字符串传到*setTimeout*或*setInterval*中通过```eval()```调用来作为定时触发的动作;
* 修改```Object```类的**prototype**(这是一个非常糟的反模式);
* 在一个内联表单(*inline form*)中使用**JavaScript**, 因为这样写太僵硬;
* 使用```document.writer```(在XHTML中它不会起效),其实使用```document.createElement```是操纵本地DOM的最佳选择;

Categories
==========

这里我们主要回顾三种常见类型的设计模式:

* **创建模式**(*Creational Design Patterns*): 处理对象的创建机制, 使对象能够更好地适应工作的环境;
* **结构模式**(*Structural Design Patterns*): 关心对象的组合, 提供简单的方法能够知晓不同对象间的联系, 当系统发生变化时, 这种模式力保结构调整的最小化;
* **行为模式**(*Behavioral Design Patterns*): 聚焦于改善和简化系统中不同对象间的通信;

三种类型的模式具体可做如下分类:

1. **创建模式** - 基于创建一个对象概念

    **Class**
    >   *Factory Method* 将会产生基于某些按照接口定义的数据或事件派生而来的类的实例;

    **Object**
    >   *Abstract Factory* 创建几个类家族中某个类的实例, 无需关心该类具体是什么类;

    >   *Builder* 把对象的构造和它的表述分离, 总是创建同样类型的对象;

    >   *Prototype* 一个用于拷贝或克隆的完全初始化了的实例;

    >   *Singleton* 只有一个可全局访问的实例的类;

2. **结构模式** - 基于建立一系列关联对象的想法

    **Class**
    >   *Adapter* 匹配不同类(*class*)的接口, 这样各个类可以一起工作而无需理会那些不相容的接口;

    **Object**
    >   *Adapter* 匹配不同类(*class*)的接口, 这样各个类可以一起工作而无需理会那些不相容的接口;

    >   *Bridge* 将一个对象的接口和它的实现进行分离, 这样两者可以相对独立的做想做的改动;

    >   *Composite* 由几个可组合的对象合成的一个结构, 这使得整个对象在体系上更为灵活;

    >   *Decorator* 往对象上动态地添加可选择的处理动作;

    >   *Facade* 隐藏了整个子系统复杂度的单个类;

    >   *Flyweight* 用于高效共享来自于别处的信息的颗粒化的实例(fine-grained instance);

    >   *Proxy* 一个表示真实对象的占位符对象;

3. **行为模式** - 基于对象协同工作
    **Class**
    >   *Interpreter* 在应用中用语言元素来匹配目标语言的语法;

    >   *Template Method* 先在一个方法中创建一个算法的外壳, 然后把确切的动作委托给子类;

    **Object**
    >   *Chain of Responsibility(*响应链*)* 在对象链的对象间(可以是不同的对象)传递请求来找到需要处理该请求的对象;

    >   *Command* 把一个请求命令封装为一个对象来启用请求、记录请求日志或排队请求, 并且对未处理的请求提供错误处理;

    >   *Iterator* 无需了解集合的内部工作来按顺序访问集合中的元素;

    >   *Mediator(*调制器*)* 像调制解调器一样在不同的类间定义简单的通信以避免不同的类间相互引用;

    >   *Memento(*纪念品*)* 捕获一个对象的内部状态以便稍后能还原它;
    
    >   *Observer* 把变动通告给一系列的类确保这些类都能一起响应的一种方法;

    >   *State* 当一个类的状态发生改变时改变它的行为;

    >   *Strategy* 把一个算法封装在一个类中, 以此来将各种逻辑选择与它们的实现分离;

    >   *Visitor* 把一个新的操作加到一个类上却不改变该类;


Constructor
===========

* 创建对象

**JavaScript**中创建对象的方法有三种:
```
// Each of the following options will create a new empty object:
var newObject = {};

// or
var newObject = Object.create( Object.prototype );

// or
var newObject = new Object();
```
把键值对(key-value)赋值给对象有四种方法:
```
// ECMAScript 3 compatible approaches

// 1. Dot syntax

// Set properties
newObject.someKey = "Hello World";

// Get properties
var value = newObject.someKey;

// 2. Square bracket syntax

// Set properties
newObject["someKey"] = "Hello World";

// Get properties
var value = newObject["someKey"];

// ECMAScript 5 only compatible approaches
// For more information see: http://kangax.github.com/es5-compat-table/

// 3. Object.defineProperty

// Set properties
Object.defineProperty( newObject, "someKey", {
    value: "for more control of the property's behavior",
    writable: true,
    enumerable: true,
    configurable: true
});

// If the above feels a little difficult to read, a short-hand could
// be written as follows:

var defineProp = function ( obj, key, value ){
  var config = {
    value: value,
    writable: true,
    enumerable: true,
    configurable: true
  };
  Object.defineProperty( obj, key, config );
};

// To use, we then create a new empty "person" object
var person = Object.create( Object.prototype );

// Populate the object with properties
defineProp( person, "car",  "Delorean" );
defineProp( person, "dateOfBirth", "1981" );
defineProp( person, "hasBeard", false );

console.log(person);
// Outputs: Object {car: "Delorean", dateOfBirth: "1981", hasBeard: false}

// 4. Object.defineProperties

// Set properties
Object.defineProperties( newObject, {
  "someKey": {
    value: "Hello World",
    writable: true
  },
  "anotherKey": {
    value: "Foo bar",
    writable: false
  }
});

// Getting properties for 3. and 4. can be done using any of the
// options in 1. and 2.
```
稍后我们将会看到这些方法甚至可以被用于继承, 比如:
```
// Create a race car driver that inherits from the person object
var driver = Object.create( person );

// Set some properties for the driver
defineProp(driver, "topSpeed", "100mph");
// Get an inherited property (1981)
console.log( driver.dateOfBirth );
// Get the property we set (100mph)
console.log( driver.topSpeed );
```
定义构造函数时, 一定要明晰哪些属性或方法是需要共享的, 把这些需要共享的属性或方法放到**prototype**中是好的设计模式.

Module
======

**Module(*模块*)**是每个健壮的应用的所必须的体系组成部分, 它保证项目的代码单元清晰能被清晰和有序的组织.

**JavaScript**提供了几种实现模块的方法:

    * 模块模式 (The Module pattern)
    * 对象标记文法 (Object literal notation)
    * AMD模块
    * CommonJS模块
    * ECMAScript调和模块 (ECMAScript Harmony modules)

其中模块模式是基于对象标记文法的.

**对象文法(Object Literals)**

**对象文法**把所有的属性以键值对的形式放到一个打括号对中. 它不需要用```new```关键字初始化, 但是在对象块解析的时候它不能被使用. **对象文法**的主要作用就是封装和组织代码.

**模块模式(*The Module Pattern*)**

在传统的软件工程里面, **模块模式**最初被用来为类提供私有和共有属性(方法)的封装.

在**JavaScript**中, **模块模式**用于模拟类的概念, 比如在单个对象中的*共有*和*私有*的方法或变量, 这样在一定程度上减少了命名冲突的可能性.

**模块模式**有一个特点, 就是一个匿名函数被执行后会返回一个*对象*. 这种模式有点类似于被调用的函数式表达式(*functional expression*), 只不过被返回的是对象而不是函数. 这种模式对私有属性的封装是因为**JavaScript**是函数作用域而非块级作用, 这多亏了闭包.

**模块模式的变种**

**混合导入(*Import mixins*)**

这个变种允许我们把全局变量以参数的形式传入匿名函数中, 我们可以在模块的作用域中对这些变量取别名. 比如:
```
// Global module
var myModule = (function ( jQ, _ ) {
    function privateMethod1(){
        jQ(".container").html("test");
    }

    function privateMethod2(){
        console.log( _.min([10, 5, 100, 2, 1000]) );
    }

    return {
        publicMethod: function(){
            privateMethod1();
        }
    };
    // Pull in jQuery and Underscore
})( jQuery, _ );

myModule.publicMethod();
```
上例中, 模块的作用域里看见的将不是jQuery, 而是jQ. 对模块本身而言, 这是一种降低对全局变量依赖的方法.

**缺点**

1. 在**模块模式**中, 当我们需要改变私有/共有成员的可视化角色(比如将私有的变成公有的)时, 代码的改动可能会有点大.
2. 如果我们而后往模块对象上动态追加方法时, 我们将不能访问模块中的私有成员.
3. 对私有成员做单元测试几乎不可能, 对私有成员的扩展也很难.


**展示模块模式(*The Revealing Module Pattern*)**

**展示模块模式**是**模块模式**的一个变种, 它返回的对象只是对匿名函数作用域封装的私有变量、函数的引用, 这样就对私有属性进行了暴露. 它降低了匿名函数内部对*对象文法*的依赖. 比如:
```
var myRevealingModule = (function () {
        var privateCounter = 0;

        function privateFunction() {
            privateCounter++;
        }

        function publicFunction() {
            publicIncrement();
        }

        function publicIncrement() {
            privateFunction();
        }

        function publicGetCount(){
            return privateCounter;
        }

        // Reveal public pointers to
        // private functions and properties
        return {
            start: publicFunction,
            increment: publicIncrement,
            count: publicGetCount
        };
    })();

myRevealingModule.start();
```

**优点**

这种模式的语法更具一致性. 更容器识别模块的共有属性和方法.

**缺点**

无补丁(*no-patch*)规则是这个模式的主要缺点. 如果模块的公有方法需要在外部打补丁, 但是该方法有被模块的私有函数引用, 那么这时你会发现你打的补丁不会在模块内部的调用关系中生效. 因此**展示模式**比**模块模式**要脆弱得多.

Singleton
=========

**单例模式**把类实例限制在单个对象上. 在**JavaScript**中, 单例通过一个能被公共访问命名空间来实现, 这个命名空间提供了一个可以访问单例的入口. 比如:
```
var mySingleton = (function () {
    // Instance stores a reference to the Singleton
    var instance;

    function init() {
        // Singleton
        // Private methods and variables
        function privateMethod() {
            console.log( "I am private" );
        }

        var privateVariable = "Im also private";

        var privateRandomNumber = Math.random();

        return {
            // Public methods and variables
            publicMethod: function () {
                console.log( "The public can see me!" );
            },

            publicProperty: "I am also public",

            getRandomNumber: function() {
                return privateRandomNumber;
            }
        };
    };

    return {
        // Get the Singleton instance if one exists
        // or create one if it doesn't
        getInstance: function () {
            if ( !instance ) {
                instance = init();
            }

            return instance;
        }
    };
})();

var myBadSingleton = (function () {
    // Instance stores a reference to the Singleton
    var instance;

    function init() {
        // Singleton
        var privateRandomNumber = Math.random();

        return {
            getRandomNumber: function() {
                return privateRandomNumber;
            }
        };
    };

    return {
        // Always create a new Singleton instance
        getInstance: function () {
            instance = init();
            return instance;
        }
    };
})();

// Usage:
var singleA = mySingleton.getInstance();
var singleB = mySingleton.getInstance();
console.log( singleA.getRandomNumber() === singleB.getRandomNumber() ); // true

var badSingleA = myBadSingleton.getInstance();
var badSingleB = myBadSingleton.getInstance();
console.log( badSingleA.getRandomNumber() !== badSingleB.getRandomNumber() ); // true

// Note: as we are working with random numbers, there is a
// mathematical possibility both numbers will be the same,
// however unlikely. The above example should otherwise still
// be valid.
```
上例中最关键的是要判断单例对象是否已初始化, 如果已初始化则直接返回, 通过调用```mySingleton.getInstance()```我们就获取了单例对象.

**单例模式**的可用性应满足如下条件:

    * 该实例必须对应一个类, 它的所有使用者(*client*)必须通过一个普遍熟知的方法来访问;
    * 当这个独占的实例应该被子类扩展的时候, 它的使用者(*client*)应该不用修改代码就能使用上这个已被扩展的实例;

针对上述的第二点, 代码可以这样组织:
```
mySingleton.getInstance = function() {
    if ( this._instance === null ) {
        if ( isFoo() ) {
            this._instance = new FooSingleton();
        } else {
            this._instance = new BasicSingleton();
        }
    }

    return this._instance;
};
```
这样, ```getInstance```就有点像*Factoroy*,  我们也无需因为对单例对象进行了拓展而改变太多代码.

要注意*单例*和*静态*的类(对象)实例是不同的: 虽然*单例*也可以通过*静态实例*实现, 但是它不能被惰性(*lazily*)构造, 这样在不需要单例对象的时候, 也会占用内存空间.

如果你有一个可被初始化的静态对象, 你也要像**单例模式**那样保证只初始化一次以避免该对象被使用时导致内存膨胀.

在实践中, **单例模式**通常在需要跨系统和其他对象协作时很有用. 比如:
```
var SingletonTester = (function () {
    // options: an object containing configuration options for the singleton
    // e.g var options = { name: "test", pointX: 5};
    function Singleton( options )  {
        // set options to the options supplied
        // or an empty object if none are provided
        options = options || {};

        // set some properties for our singleton
        this.name = "SingletonTester";
        this.pointX = options.pointX || 6;
        this.pointY = options.pointY || 10;
    }

    // our instance holder
    var instance;

    // an emulation of static variables and methods
    var _static  = {
    name:  "SingletonTester",

    // Method for getting an instance. It returns
        // a singleton instance of a singleton object
        getInstance:  function( options ) {
            if( instance  ===  undefined )  {
                instance = new Singleton( options );
            }

            return  instance;
        }
    };

    return  _static;
})();

var singletonTest  =  SingletonTester.getInstance({
    pointX:  5
});

// Log the output of pointX just to verify it is correct
// Outputs: 5
console.log( singletonTest.pointX );
```

有迹象表明系统中的模块通常会紧紧地耦合在一起, 有的逻辑也可能会跨越代码库(*codebase*)中的很多部分. **单例模式**可能更难测试, 因为问题可能隐藏在很多依赖性的后面. 这也充分说明**单例模式**有增加耦合的负面作用. 所以任何设计模式都不能过度使用(*overuse*).

Observer
========

**观察者模式**是一个对象(通常叫*subject*)维护着一个相依赖的观察者(*observer*)的对象列表, 该对象(*subject*)会把任意的状态改变通知到观察者. 当*subejct*不希望某个观察者再收到通知时, 它可以从观察者列表中把这个观察者对象移除.

**观察者模式**的结构组件做如下描述:

    * Subject: 维护观察者列表, 帮助添加或删除观察者;
    * Observer:
    * ConcreteSubject:
    * ConcreteObserver:
