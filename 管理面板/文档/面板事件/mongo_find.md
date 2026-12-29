# mongo_find

面板事件：查询集合文档。参数 `{database, collection, filter?, sort?, limit?, skip?}`（`filter` 缺省 `{}`、`limit` 缺省 50）；返回 `{status:"ok", documents, total, database, collection}`。