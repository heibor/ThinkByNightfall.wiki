mongoDB设计纲要
==

关联关系的`基数`:

1. `one-to-few` (一对少数)
2. `one-to-many` (一对多)
3. `one-to-squillions` (一对大量)

在设计`数据关系`时, 考虑如下两个因素:

1. `One to N`中的`N`是否需要单独存放;
2. 数据关系的基数(如上);

对于`One to N`的数据库方案, 有如下原则:

- `embedding`, 如果基数是`one-to-few`, 就没有必要在父对象的上下文之外去访问被嵌入的对象;
- `child-referencing`, 如果基数是`one-to-many`或N个对象需要独立存在就使用一个数组来引用这N个对象;
- `parent-referencing`, 如果基数是`one-to-squillions`, 就在N个对象中对one进行引用；

对于双向引用(`Two-Way Referencing`), 要能清楚的认识优缺点: 利于双向查找, 但是失去了操作的原子性.