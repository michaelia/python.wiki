http://note.youdao.com/noteshare?id=a62f480b24f4d5b81da00f5c3d256f54
文字链接比较好看
1、python处理时间的time、datetime以及calendar等等
2、python表示时间的方式：时间戳、格式化的时间字符串、元祖(struct_time 共九种元素)
3、时间元组（localtime()、gmtime()）
     
下标属性表示意义0tm_year4位数年1tm_mon月2tm_mday日3tm_hour小时4tm_min分钟5tm_sec秒6tm_wday一周的第几日7tm_yday一年的第几日8tm_isdst夏令时（ -1, 0, 1, -1是决定是否为夏令时
的旗帜

 python常用函数-time：
time.time():返回时间戳
time.localtime( [secs] ):返回时间元组
time.gmtime([secs]):返回UTC时区（0时区）的时间元组
time.mktime(t)：将一个时间 元组变成时间戳
time.strptime():把时间字符串转化为时间元组:formattime = time.strptime(stime,"%Y-%m-%d %H:%M:%S") 
time.strftime():把时间元组转化为格式化的字符串，具体有format决定：time.strftime("%Y-%m-%d %H:%M:%S",  formatTime) 




datatime 模块使用;
旗下模块：datetime.date:日期类   datetime.time:时间类  datetimedalta:表示时间间隔   datetime.tzinfo:时区有关的信息

常用函数：
datetime.date.today():获取今天的日期
datetime.datetime.now():返回对应日期的时间元组
datatime.date.fromtimestamp(t):将时间戳转化为date类型的时间
   分别表示年、月、日，都是datetime.date类的 
      eg，import datetime
              t = datetime.datetime.now() 
       #获取现在的年份
       print t.year
       #获取现在月份 
       print t.month 
       #获取今天是本月的第几天 print t.day
date.replace():用参数给定的年月日代替的对象中的属性
     eg,     t = datetime.datetime.now() 
print t 
 #替换日
  tomorrow = t.replace(day = 29)
 print tomorrow    


date.isoweekday():返回一周的星期几
date.strftime(fmt):返回自定义的格式时间字符串
    eg：#coding=utf-8
   import datetime
  	 now = datetime.datetime.now()
print now
otherStyleTime = now.strftime("%Y-%m-%d %H:%M:%S")
print otherStyleTime


date的时间换算： dateNow = dateOld + timedelta
     eg、在今天的日期上再加10天：print today + timedelta(days = 10)

datetime模块中的date对象获取时、分、秒的方法  date.hour 、date.minute、date.second、date.microsecond

time.isoformat:返回时间格式，HH:MM:SS的时间字符串表示
    eg、from datetime import *
tm = time(23, 46, 10)
print tm
tm1 = tm.isoformat()
print tm1


calendar模块
calendar.day_name:星期的全称 (Monday,tuesday)
calendar.isleap(yead):判断是否是润年