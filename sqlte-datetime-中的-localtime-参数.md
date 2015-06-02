用datetime('now')往SQLite里插入当前时间或者查询比较的时候,都会少8个小时,sqlite默认用的是格林威治时区,可以使用datetime('now','localtime')来获取系统当前设置时区的时间，或者用datetime('now','+8 hour'),因为中国使用的是东八区时间
strftime,datetime参数中的localtime 代表的是'系统时间的时区'.
