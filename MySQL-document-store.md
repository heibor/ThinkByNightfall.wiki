## document and collection

* document表示`JSON`对象;
* collection是document的集合，共享一系列索引;

| name | description |
| ---- | ---- |
| db | 当前数据库方案中的全局变量 |
| db.getCollections() | 返回当前数据库方案中的collection列表 |
| db.name.add() | 往一个collection中插入document |
| db.name.find() | 从collection中返回一个或多个document |
| db.name.modify() | 更新collection中的文档 |
| db.name.remove() | 删除collection中的文档 |
| db.createCollection() | 创建一个collection |
| session.dropCollection() | 删除一个collection |