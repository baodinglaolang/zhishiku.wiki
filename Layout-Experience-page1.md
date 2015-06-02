用datetime('now')往SQLite里插入当前时间或者sql中时间比较时,都会少8个小时,sqlite默认用的是格林威治时区,使用datetime('now','localtime')来获取我们当前时区的时间，或者用datetime('now','+8 hour'),因为中国使用的是东八区时间
strftime 也是这样的
