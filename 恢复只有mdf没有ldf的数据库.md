```sql
exec sp_attach_single_file_db @dbname='数据库名', @physname='完整路径\库名.mdf'
```

运行结果：
```
文件激活失败。物理文件名称'C:\Program Files\Microsoft SQL Server\MSSQL11.MSSQLSERVER\MSSQL\DATA\AdventureWorks2012_Log.ldf'可能不正确。
新的日志文件 'D:\SQL\AdventureWorks2012_log.ldf' 已创建。
正在将数据库 'AdventureWorks2012' 从版本 705 转换为当前版本 869。
```


http://icarusli.iteye.com/blog/842047