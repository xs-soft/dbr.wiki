### Insert操作
***
常规插入
```go
dbr.InsertInto("表名").Columns("字段1","字段2").
		Values("值1","值2").Values("值1","值2").Exec()
```