# Lua思考

## 内存管理

Lua通过时时地运行垃圾收集器来回收无用的对象来自动管理内存。但是全局变量(即使你的程序从未使用它)不会被视为垃圾。与此类似，存放在表或数组里的东西也不会被视为垃圾，即便是它们被声明在局部作用域中。在这两种情况下，你需要把它们设为```nil```它们所占据动内存才会被垃圾收集器回收。

对```corona```中的显示对象(```display object```)进行垃圾回收需要额外的步骤，你必须先用```object:removeSelf()```或```display.remove(object)```从显示体系(display hierarchy)中把对象删除，然后你必须把它的引用设为```nil```。比如：

```lua
myObject:removeSelf()
...OR...
display.remove(myObject)

myObject = nil
```