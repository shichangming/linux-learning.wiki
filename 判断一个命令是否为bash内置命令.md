### 判断一个命令是否为bash内置命令
> 1. 用户登录系统后会在后台自动运行一个bash程序，bash程序中默认就已经集成了一些命令，这些命令就是bash的内置命令（内部命令）是直接在内存中运行的。
> 2. 外部命令是存在于磁盘上的，运行的时候需要到 $PATH 定义的路径中去寻找，顺序是从前到后。如果有两个以上的路径中都包含同一个命令，只会第一个生效。


#### 返回具体路径的都是外部命令
<pre>
[root@centos6 ~]# type free
free is /usr/bin/free
[root@centos6 ~]# 
</pre>
#### 返回shell builtin的都是bash内部命令
<pre>
[root@centos6 ~]# type cd
cd is a shell builtin
[root@centos6 ~]# 
</pre>


