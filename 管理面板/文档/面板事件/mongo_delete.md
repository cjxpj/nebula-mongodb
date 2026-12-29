# mongo_delete

面板事件：删除文档。参数 `{database, collection, filter, many?}`，`many` 为 `true` 时删除多条（缺省 `true`）；返回 `{status:"ok", resultText}`。