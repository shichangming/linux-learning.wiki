### date 和 hwclock(clock)的使用

#### Linux的两种时钟
- 系统时钟：由Linux内核通过CPU的工作频率进行的
- 硬件时钟：主板

#### 相关命令
`date` 显示和设置系统时间
<pre>
date        # 查看当前系统当地时间
date -u     # 查看当前系统格林尼治时间
date --utc  # 查看当前系统格林尼治时间
date 010312302017.10            # 设置时间为2017年01月1日12点30分10秒
date -s '2016-07-08 09:10:11'   # 通过字符串设置时间
date -d '20170809 3:05:6'       # 通过字符串显示显示时间（不是当前的时间）
date +%s              # 显示当前时间点到1970年1月1日00:00:00的秒数
date -d @1509536033   # 显示当前时间点到1970年1月1日00:00:00的秒数1509536033转化为时间
date "+%Y-%m-%d %H:%M:%S"  # 格式化显示时间
date +%Y-%m-%d\ %H:%M:%S   # 同上（不使用引号就要用\将空格转译）
date -d @1509536033 "+%Y-%m-%d %H:%M:%S"  # 显示当前时间点到1970年1月1日00:00:00的秒数1509536033转化为时间并格式化显示
</pre>


`hwclock`，`clock`: 显示硬件时钟
<pre>
-s, --hctosys以硬件时钟为准，校正系统时钟
-w, --systohc以系统时钟为准，校正硬件时钟
</pre>

<pre>
# 将硬件时间覆盖系统时间
clock -s
hwclock -s
# 将系统时间覆盖硬件时间
clock -w
hwclock -w
</pre>

时区：`/etc/localtime`
实际上最终的文件是 `/usr/share/zoneinfo/Asia/Shanghai`

- centos6 上是文件
<pre>
[root@centos6 ~]# ll /etc/localtime 
-rw-r--r--. 6 root root 388 Mar 25  2016 /etc/localtime
</pre>
centos6 上手工修改时区
<pre>
[root@centos6 ~]# date
Mon Nov 12 13:34:09 CST 2018
[root@centos6 ~]# clock
Mon 12 Nov 2018 01:34:12 PM CST  -0.829320 seconds
[root@centos6 ~]# \cp /usr/share/zoneinfo/Asia/Istanbul /etc/localtime 
[root@centos6 ~]# date
Mon Nov 12 07:34:18 EET 2018
[root@centos6 ~]# clock
Mon 12 Nov 2018 07:34:19 AM EET  -0.235367 seconds
[root@centos6 ~]# \cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime 
[root@centos6 ~]# date
Mon Nov 12 13:34:24 CST 2018
[root@centos6 ~]# clock
Mon 12 Nov 2018 01:34:26 PM CST  -0.109811 seconds
[root@centos6 ~]#
</pre>

- centos7 上是一个软连接
<pre>
[root@centos7 ~]# ll /etc/localtime 
lrwxrwxrwx. 1 root root 35 Nov 11 17:44 /etc/localtime -> ../usr/share/zoneinfo/Asia/Shanghai
</pre>
centos7 上手工修改时区
<pre>
[root@centos7 ~]# date
Mon Nov 12 13:36:11 CST 2018
[root@centos7 ~]# rm -f /etc/localtime 
[root@centos7 ~]# date
Mon Nov 12 05:36:22 UTC 2018
[root@centos7 ~]# ln -s /usr/share/zoneinfo/Asia/Irkutsk /etc/localtime
[root@centos7 ~]# ll /etc/localtime 
lrwxrwxrwx. 1 root root 32 Nov 12 13:36 /etc/localtime -> /usr/share/zoneinfo/Asia/Irkutsk
[root@centos7 ~]# date
Mon Nov 12 13:36:56 +08 2018
[root@centos7 ~]# clock
Mon 12 Nov 2018 01:37:19 PM +08  -0.392559 seconds
[root@centos7 ~]# rm -f /etc/localtime 
[root@centos7 ~]# ln -s /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
[root@centos7 ~]# ll /etc/localtime 
lrwxrwxrwx. 1 root root 33 Nov 12 13:37 /etc/localtime -> /usr/share/zoneinfo/Asia/Shanghai
[root@centos7 ~]# 
[root@centos7 ~]# date
Mon Nov 12 13:37:45 CST 2018
[root@centos7 ~]# clock
Mon 12 Nov 2018 01:37:50 PM CST  -0.475161 seconds
[root@centos7 ~]# 
</pre>


显示日历：cal–y






