```sql

SELECT Getdate()                        AS 默认返回的时间数据, 
       Datepart(YEAR, Getdate())        AS 年, 
       Datepart(MONTH, Getdate())       AS 月, 
       Datepart(DAY, Getdate())         AS 日, 
       Datepart(DAYOFYEAR, Getdate())   AS 本年一月一号至今的天数, 
       Datepart(WEEK, Getdate())        AS 第n周, 
       Datepart(WEEKDAY, Getdate())     AS 星期几（对应数字） 
       --星期几 = 对应数字  
       --星期日 = 1  
       --星期一 = 2  
       --星期二 = 3  
       --星期三 = 4  
       --星期四 = 5  
       --星期五 = 6  
       --星期六 = 7  
       , 
       Datename(WEEKDAY, Getdate())     AS 星期几, 
       Datepart(HOUR, Getdate())        AS 时, 
       Datepart(MINUTE, Getdate())      AS 分, 
       Datepart(SECOND, Getdate())      AS 秒, 
       Datepart(MILLISECOND, Getdate()) AS 毫秒 

```

输出▼

| 默认返回的时间数据        | 年   | 月  | 日  | 本年一月一号至今的天数   | 第n周 | 星期几（对应数字）   | 星期几 | 时  | 分  | 秒  | 毫秒 |
| ----------------------- | ---- | --- | --- | ---------------------- | ----- | ------------------ | ------| --- | --- | --- | ---- |
| 2017-10-26 13:26:31.043 | 2017 | 10  | 26  | 299                    | 43    | 5                  | 星期四 | 13  | 26  | 31  | 43   |

[SQL Server - 把星期一(周一)当作每个星期的开始在一年中求取周数](http://www.cnblogs.com/biwork/p/3546728.html)