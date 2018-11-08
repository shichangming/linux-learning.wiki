### 计算器 bc 使用

#### 乘方
- 命令行
<pre>
[root@linux-node1 ~]# echo 2^64 | bc
18446744073709551616
</pre>
- 标准输入
<pre>
[root@linux-node1 ~]# bc
bc 1.06.95
Copyright 1991-1994, 1997, 1998, 2000, 2004, 2006 Free Software Foundation, Inc.
This is free software with ABSOLUTELY NO WARRANTY.
For details type `warranty'. 
2^64
18446744073709551616
</pre>

#### 进制转换
> bc默认输入、输出都是十进制，改变进制需要通过 ibase=<进制>；obase=<进制> 指定

##### 十进制转二进制
- 命令行
<pre>[root@linux-node1 ~]# echo 'ibase=2;11111111' | bc
255
</pre>

- 标准输入
<pre>
[root@linux-node1 ~]# bc
bc 1.06.95
Copyright 1991-1994, 1997, 1998, 2000, 2004, 2006 Free Software Foundation, Inc.
This is free software with ABSOLUTELY NO WARRANTY.
For details type `warranty'. 
ibase=2
11111111
255
</pre>

##### 二进制转十进制
- 命令行
<pre>
[root@linux-node1 ~]# echo 'obase=2;255' | bc
11111111
</pre>

- 标准输入
<pre>
[root@linux-node1 ~]# bc
bc 1.06.95
Copyright 1991-1994, 1997, 1998, 2000, 2004, 2006 Free Software Foundation, Inc.
This is free software with ABSOLUTELY NO WARRANTY.
For details type `warranty'. 
obase=2
255
11111111
</pre>

##### 二进制与八进制之间的转换
- 命令行
<pre>
[root@linux-node1 ~]# echo 'ibase=2;obase=8;11111111' | bc
377
</pre>
- 标准输入
<pre>
[root@linux-node1 ~]# bc
bc 1.06.95
Copyright 1991-1994, 1997, 1998, 2000, 2004, 2006 Free Software Foundation, Inc.
This is free software with ABSOLUTELY NO WARRANTY.
For details type `warranty'. 
ibase=2;obase=8
11111111
377
</pre>

##### 十进制转八进制
- 命令行
<pre>
[root@linux-node1 ~]# echo 'obase=8;255' | bc
377
</pre>
- 标准输入
<pre>
[root@linux-node1 ~]# bc
bc 1.06.95
Copyright 1991-1994, 1997, 1998, 2000, 2004, 2006 Free Software Foundation, Inc.
This is free software with ABSOLUTELY NO WARRANTY.
For details type `warranty'. 
obase=8
255
377
</pre>

##### 十进制转十六进制
- 命令行
<pre>
[root@linux-node1 ~]# echo 'obase=16;255' | bc
FF
</pre>
- 标准输入
<pre>
[root@linux-node1 ~]# bc
bc 1.06.95
Copyright 1991-1994, 1997, 1998, 2000, 2004, 2006 Free Software Foundation, Inc.
This is free software with ABSOLUTELY NO WARRANTY.
For details type `warranty'. 
obase=16
255
FF
</pre>












