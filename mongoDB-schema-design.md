mongoDB设计纲要
===

关联数据库和文档数据库的对应关系:

```
table  - collection
row    - document
column - field
joins  - Embedded documents, linking
```

mongoDB不支持复杂的事物处理，却提供动态数据方案的建立。

关联关系
--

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

冗余设计
--

相对于关系数据库, mongoDB数据库不支持复杂的事物操作, 一旦发生数据冗余, 这在并发操作时可能会增加系统的复杂度.

冗余设计主要考虑`读写比例`的因素, 有时把冗余字段放在父对象中，有时把冗余字段放在子对象中. 一旦出现数据冗余, 更新`(update)`操作必然会占据更多的计算资源.
