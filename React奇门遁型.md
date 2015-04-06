React
=====

##概念

- React通常用作MVC中的V。它是一个用于建立UI的JavaScript库,它常用于建立数据更迭频繁的大型应用。
- React实质就是建立可复用的组件。它通过虚拟DOM提供了一个更好的编程模型。
- React实现了一个灵活的数据流，它能够减少样板文件，并且比传统的数据绑定更简单。
- React组件实现了一个```render()```方法，它接收输入数据并返回要显示的内容。```render()```通过```this.props```访问传给组件的输入数据。
- React节点只会渲染一个根节点，如果你想返回多个节点，它们必须被封装到一个根节点中去。

##JSX

- JSX是一个JavaScript语法的扩展，它看上去类似于XML。它可用于被不同的预处理器把它翻译成标准的ECMAScript。React中JSX不是必须的，但是React推荐使用JSX，因为它用一个简明的语法来定义属性各异的结构树。客串的开发人员对它更熟悉，比如设计人员。
- JSX让你用HTML语法创建JavaScript对象。在浏览器中使用JSX的最简单的方法是使用```JSXTransformer```，但是在生产环境中不要这么用。通过```react-tools```可以把JSX编译成JavaScript代码。
- React可以渲染HTML标签(字符串)和React组件(类)。比如渲染一个HTML标签只需要在JSX中用小写的标签名:
```
var myDivElement = <div className="foo" />;
React.render(myDivElement, document.body);
```
要渲染一个React组件，只需创建一个大写字母开头的局部变量:
```
var MyComponent = React.createClass({/*...*/});
var myElement = <MyComponent someProperty={true} />;
React.render(myElement, document.body);
```
React的JSX使用大写和小写的转换来区分局部组件类和HTML标签。

*注意：因为JSX也是JavaScript，像class和for之类的标识符不被鼓励用作XML的属性名。React DOM组件希望DOM属性名能用className和htmlFor来替代。*

- 代码转换, React JSX会把类似XML的语法转换成真实的JavaScript代码。XML元素、属性以及子节点标签将被转换成传给```React.createElement```的参数。比如：
```
var Nav;
var app = <Nav color="blue" />;
```
将被转换成:
```
var app = React.createElement(Nav, {color: "blue"});
```
注意上面为了使用```<Nav />```，变量```Nav```必须在作用域中。当```displayName```的值是```undefined```的时候，JSX会通过变量赋值来推断一个类的```displayName```。比如:
```
// Input (JSX)
var Nav = React.createClass({});
// Output (JS): 转换后的JavaScript代码
var Nav = React.createClass({displayName: "Nav"});
```
*注意：JSX表达式总是会被转化成ReactElement。一种优化方法是在React.createElement中把ReactElement内联成对象文法来传递给转换代码。*

- (Namespaced Components)命名空间中的组件，如果你实现的组件中有很多孩子，那么命名空间中的组件就可以让你使用以其它组件作为属性的组件。比如:

```
var Form = MyFormComponent;
var App = (
  <Form>
    <Form.Row>
      <Form.Label />
      <Form.Input />
    </Form.Row>
  </Form>
);

```
这样，你只需要创建你的子组件”Sub-components”来作为主组件(main component)的属性:
```
var MyFormComponent = React.createClass({ … });

MyFormComponent.Row = React.createClass({ … });
MyFormComponent.Label = React.createClass({ … });
MyFormComponent.Input = React.createClass({ … });
```
当编译你的代码的时候，JSX将会处理这些属性:

```
var App = (
  React.createElement(Form, null,
    React.createElement(Form.Row, null,
      React.createElement(Form.Label, null),
      React.createElement(Form.Input, null)
    )
  )
);
```
*注意，该属性只在0.11及以后的版本可用*

- JavaScript表达式，要把JavaScript表达式作为属性值，需要把表达式用大括号对扩起来，而不是用双引号对。比如:
```
// JSX代码
var person = <Person name={window.isLoggedIn ? window.name : ‘’} />;
// 将会输出JS代码
var person = React.createElement(
  Person,
  {name: window.isLoggedIn ? window.name : ‘’}
);
```

- 孩子表达式(Child Expressions)，类似的，JavaScript表达式也可以被用来表示孩子:
```
// JSX代码
var content = <Container>{window.isLoggedIn ? <Nav /> : <Login />}</Container>;
// 将会输出JS代码
var content = React.createElement(
  Containter,
  null,
  window.isLoggedIn ? React.createElement(Nav) : React.createElement(Login)
);
```

- 注释，在JSX中添加注释很容易，因为注释也只是JavaScript表达式。当你在一个标签的孩子节点位置处写注释时，你需要把它放在大括号对里面。比如:
```
var content = (
  <Nav>
    {/* child comment, put {} around */}
    <Person
      /* multi
         line
         comment */
      name={window.isLoggedIn ? window.name : ‘’} // end of line comment
    />
  </Nav>
};
```

## JSX展开属性

- 不稳定的属性是负面的东西，如果你不知道你想设置哪些属性，你可以以后把它们临时添加到对象：
```
var component = <Component />;
component.props.foo = x; // bad
component.props.bar = y; // also bad
```
这是反模式的，它意味着以后我们不能帮你检查出正确的的属性类型。也就是说你的属性类型错误会以一个隐晦的错误棧追踪而结束。在这个点上，属性应该被考虑成稳定的。在其它地方改变属性对象会带来意想不到的后果，所以属性对象在那个点上最好是一个被冻结的对象。

- 展开属性，现在JSX提供了一个新的叫展开属性(spread attributes)的特性。
```
var props = {};
props.foo = x;
props.bar = y;
var component = <Component {…props} />;
```
你传入对象的属性会被拷贝到组件的属性中去。你可以这样使用多次，也可以把它和其他的属性组合到一起，指明属性的顺序很重要，后面的属性会覆盖前面的属性。比如:
```
var props = {foo: ‘default’};
var component = <Component {…prpos} foo={‘override’} />;
console.log(components.props.foo); // ‘override’
```

- 古怪的 … 记号，```…```操作符（或者叫展开操作符）已经在ES6中的数组里被支持了，在ES 7中甚至建议展开对象的其他属性。为了在JSX中提供一个清晰的语法，我们也采用了这些已支持的开发标准。

## 弄懂JSX

JSX有点像	HTML，但是它们还是有很多差别。

- HTML实体，在JSX中，你可以往文法字符中插入HTML实体，比如:
```
<div>First &middot; Second</div>
```
如果你想在动态内容中显示一个HTML实体，你将会遇到双逃逸问题，因为React逃逸了所有你将要显示的字符串，这样是为了防止免受XSS攻击。比如:
```
// Bad: It displays “First &middot; Second”
<div>{‘First &middot; Second’}</div>
```
有很多办法都可以规避这个问题，最简单的办法就是在JavaScript中直接写unicode字符，你需要确保文件是UTF-8编码格式，并且把必要的UTF-8编码指令传给浏览器。比如:
```
<div>{'First · Second'}</div>
```
还有一个更安全的方案是查找对应实体的unicode编码，然后在JavaScript字符串中使用它。比如:
```
<div>{‘First \u00b7 Second’}</div>
<div>{‘First ‘ + String.fromCharCode(183) + ‘ Second’}</div>
```
你还可以使用字符串和JSX元素的混合数组，比如:
```
<div>{[‘First ‘, <span>&middot;</span>, ‘ Second’]}</div>
```
最后，不要忘了你总是可以插入原生的HTML的:
```
<div dangerouslySetInnerHTML={{__html: ‘First $middot; Second’}} />
```

- 自定义HTML属性，如果你把HTML规范中未定义的属性传给了HTML元素，React就不会渲染它们。如果你想使用自定义属性，你的属性名应该加上```data-```前缀。比如:
```
<div data-custom-attribute=“foo” />
```
以```aria-```开始的Web可访问性属性可以被正常的渲染。比如:
```
<div aria-hidden={true} />
```

## DOM的差异

React实现了一个独立于浏览器的事件和DOM系统，这是出于性能和兼容浏览器的考虑，我们借此机会来清扫一下浏览器的DOM实现中的一些粗糙边角。

- 所有的DOM性质和属性(包括事件处理器)都是驼峰命名标准，这符合JavaScript风格的标准。我们故意破坏了这个规范，因为该规范没有一致性。比如，属性```data-*```和```aria-*```就遵从这个规范，但是它们却是全小写的。
- ```style```属性接收一个JavaScript对象而不是CSS字符串，该对象的属性以驼峰风格来命名。这同DOM```style```的JavaScript属性一致，他更高效，并且还能阻止XSS安全漏洞。
- 所有的事件对象都遵从W3C对象，并且所有的事件(包括submit)都按照W3C正确的冒泡。
- ```onChange```事件也与你的期望一致，当一个表单项目发生改变时，这个事件就会发出，这和传统的```blur```不太一样，这里我们没有遵循已有的浏览器行为，是因为相对于它的名字，```onChange```有一点用词不当，React依靠该事件来对用户的输入进行实时的响应。

## 互动和动态UI

- 事件处理和合成的事件，用React你可以简单地把你的事件处理器传递给一个驼峰命名的属性，这与你在常规的HTML中做的一样。React通过实现一个合成的事件系统来确保所有的事件都表现的同IE8及以上的浏览器相一致。如果你想把React用在触摸设备上，比如电话或平板上，你只需要简单的调用```React.initializeTouchEvents(true);```来激活对触摸事件的处理。
- 揭开引擎盖：自动绑定和事件代理。**自动绑定：**当在JavaScript中创建回调函数时，你通常需要绑定一个方法到它的实例上去，这样```this```的值才会正确，而在React中每个方法被自动地绑定到它的组件实例上，React会缓存这个被绑定的方法，这样提升了CPU和内存效率，也减少了代码量。**事件代理：**React并没有把事件处理器绑定到节点上面，当React启动时，它在顶层用一个单独的事件监听器监听所有的事件。当一个组件被挂载或卸载时，事件处理器也会从内部的映射中简单的被添加或移除。当事件发生时，React通过这个映射就知道怎么分发它，如果这个映射中没有事件处理器，React的事件处理器就什么也不做。
- 组件只是状态机，在React中，你只需简单的更新组件到状态，然后基于这个新的状态渲染一个新的UI，React会以最高效的方法来帮你更新DOM。
- 状态是怎样工作的？把数据的变动通知给React的常用方法是调用```setState(data, callback);```，该方法把```data```融合进了```this.state```，并且重新渲染组件。
