### 取消centos系统的登录界面输入密码
编辑文件 `/etc/gdm/custom.conf`
在 `[daemon]` 段下面添加
<pre>
AutomaticLoginEnable=True
AutomaticLogin=root
</pre>
修改后的文件如下：
<pre>
[root@centos6 ~]# cat /etc/gdm/custom.conf 
# GDM configuration storage

[daemon]
AutomaticLoginEnable=True
AutomaticLogin=root
[security]

[xdmcp]

[greeter]

[chooser]

[debug]

[root@centos6 ~]# 

</pre>

重启后系统图形界面会自动以root用户登录到系统。

