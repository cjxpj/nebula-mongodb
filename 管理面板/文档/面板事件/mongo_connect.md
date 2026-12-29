# mongo_connect

面板事件：创建并保存 MongoDB 实时连接。参数 `{address, database?}`；返回 `{status:"ok", connected, address, database}`，连接失败返回 `{status:"error", error}`。