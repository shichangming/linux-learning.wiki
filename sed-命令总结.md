Welcome to the linux-learning wiki!


# sed 工具
### 编辑命令
    d: 删除模式空间匹配的行,并立即启用下一轮循环
    p: 打印当前模式空间的内容,追加到默认输出之后
    a: [\]text: 在指定行的后面追加文本(支持使用\n实现多行追加)
    i: [\]text: 在指定的行前面插入文本
    c: [\]text: 替换为单行或多行文本
    w: /path/somefile: 保存模式匹配的行至指定文件
    r: /path/somefile: 读取指定文件的文本至模式空间中匹配到的行后.
    =: 为模式空间中的行打印行号
    !: 模式空间中匹配行取反处理
    s///: 查找替换.支持使用其他分隔符, S@@@, s###

### 替换标记:
    g: 行内全局替换
    p: 显示替换成功的行
    w /PATH/TO/SOMEFILE: 将替换成功的行保存至文件中

### sed 示例
<pre>
sed '2p' /etc/httpd/conf/httpd.conf 
sed -n '2p' /etc/httpd/conf/httpd.conf 
sed -n '1,4p' /etc/httpd/conf/httpd.conf 
sed -n '/root/p' /etc/httpd/conf/httpd.conf 
sed -n '2,/root/p' /etc/httpd/conf/httpd.conf 
sed -n '/^$/=' /etc/httpd/conf/httpd.conf   显示空行行号
sed -n -e '/^$/p' -e '/^$/=' /etc/httpd/conf/httpd.conf 
sed '/root/a\superman' <file>  行后添加
sed '/root/i\superman' <file>  行前添加
sed '/root/c\superman' <file>  代替行
sed '/^$/d' <file>
sed '1,10d' <file>
nl /etc/httpd/conf/httpd.conf | sed '2,5d'
nl /etc/httpd/conf/httpd.conf | sed '2a tea'
sed s/test/mytest/g' <file>
sed -n 's/root/&superman/p' /etc/passwd  单词后
sed -n 's/root/superman&/p' /etc/passwd  单词前
sed -e 's/dog/cat/' -e 's/hi/lo/' pets
sed -i.back 's/dog/cat/g' pets
</pre>

### sed 取IP地址
<pre>
ifconfig eth0| sed -rn '2s/.*inet (.*)  netmask.*/\1/p'

ifconfig eth0 | sed -n '2p' | sed 's/^.* inet //;s/  net.*//'

ifconfig eth0 | sed -n '2p' | sed 's/^.* inet //' | sed 's/  net.*//'

ifconfig eth0 | sed -n '2p' | sed -e 's/^.* inet //' -e 's/  net.*//'

ifconfig eth0 | sed -n '2p' | sed -r 's/(.*inet )(.*)(  netmask.*)/\2/g'

ifconfig eth0 | sed -n '2p' | sed -r 's/(.*inet )([0-9\.]+)(.*)/\2/g'
</pre>

### awk 取IP地址
<pre>
ifconfig eth0 | awk -F "[ ]+" 'NR==2 {print $3}'
</pre>

### 修改 http 配置文件
#### 1.单行删除注释
<pre>
grep 'ServerName www.example.com' httpd.conf 
sed -i '/ServerName www.example.com/ s/#//' httpd.conf 
grep 'ServerName www.example.com' httpd.conf 
</pre>

#### 2.单行增加注释
<pre>
grep 'ServerName www.example.com' httpd.conf 
sed -i '/ServerName www.example.com/ s/\(.*\)/#\1/' httpd.conf
grep 'ServerName www.example.com' httpd.conf 
</pre>

#### 3.多行删除注释
<pre>
sed -i '/^#<Directory \/>/,/<\/Directory>/ s/#//g'  httpd.conf
grep -A 4 '<Directory />' httpd.conf 
</pre>

#### 4.多行增加注释
<pre>
sed -i '/^<Directory \/>/,/<\/Directory>/ s/^/#/g'  httpd.conf
grep -A 4 '<Directory />' httpd.conf 
</pre>

### 扩展正则表达式
<pre>
.
[^wang.]
abc*
.*
abc?  == ab  abc
abc+  == abc abccccc
a{n}
abc{n}
a{n,}
a{,n}
a{m,n}

a|b
a|bxy
(a|b)xy  == axy  bxy
</pre>

### 位置铆钉
<pre>
^    行首
$    行尾
\< 或 \b   单词的词首
\> 或 \b   单词的词尾
^[[:space:]]*$   一行中全是空格
</pre>

### sed中使用变量
<pre>
sed 中使用变量 要使用3个单引号 '''$USER'''
sed 's/bash/'''$USER'''/g' test
</pre>

### SED高级编辑命令
<pre>
P: 打印模式空间开端至\n 内容，并追加到默认输出之前
h: 把模式空间中的内容覆盖至保持空间
H: 把模式空间中的内容追加至保持空间中
g: 从保持空间取出数据覆盖至模式空间
G: 从保持空间取出数据追加至模式空间
x: 把模式空间中的内容与保持空间中的内容进行互换
n: 读取匹配到的行的下一覆盖至模式空间
N: 读取匹配到的行的下一行追加至模式空间
d: 删除模式空间中的行
D: 如果模式空间包含换行符，则删除直到第一个换行符的模式空间中的文本，
   并不会读取新的输入行，而使用合成的模式空间重新启动循环。
   如果模式空间不包含换行符，则会像发出d命令那样启动正常的新循环
</pre>

### 示例:【提示: 涉及到空间切换的时候会有隐式打印】
<pre>
sed -n 'n;p' file    # 打印偶数行
sed -n 'N;p' file    # 打印所有行
sed '1!G;h;$!d' file # 倒序显示文本内容，$!d是为了暂时清除模式空间中的内容，因为不加 -n是默认打印模式空间的内容，就会将每次迭代的待续都打印出来。
sed 'N;D' scm        # 打印最后一行
sed '$!N;$!D' file   # 打印最后两行
sed '$!d' file       # 打印最后一行【取费要放在匹配的后面】
sed 'G' file         # 在每行的后面打印空行（涉及到空间切换的时候会有隐式打印）
sed 'g' file         # 打印与文件行数相同的空行
sed '/^$/d;G' file   # 在每行的后面打印空行（涉及到空间切换的时候会有隐式打印）
sed 'n;d' file       # 打印奇数行（注意d这一步只对最新读入的行操作）
sed -n '1!G;h;$p' file   # 倒序打印
</pre>

### 通过体换的方式争端修改配置文件
<pre>
[root@linux-node1 ~]# cat test
1{
    11111
};
2{
    22222
};
3{
    33333
};
[root@linux-node1 ~]# sed -n  '/^2/,/};/p' test
2{
    22222
};
[root@linux-node1 ~]# 
[root@linux-node1 ~]# sed -e  '/^2/,/};/c\2{\n    44444\n};\ntest' test
1{
    11111
};
2{
    44444
};
test
3{
    33333
};
[root@linux-node1 ~]# 
[root@linux-node1 ~]# 
[root@linux-node1 ~]# sed -i '/^2/,/};/c\2{\n    44444\n};\ntest' test
[root@linux-node1 ~]# cat test
1{
    11111
};
2{
    44444
};
test
3{
    33333
};
[root@linux-node1 ~]#
</pre>

### 取系统版本号
<pre>
[root@linux-node1 ~]# sed -rn 's/.*release ([^.]+).*/\1/p' /etc/redhat-release 
7
[root@linux-node1 ~]#
</pre>

### 取文件夹的基名和文件夹名
<pre>
[root@linux-node1 ~]# echo "/etc" | sed -rn 's#(.*/)(.*)/?#\1#p'
/
[root@linux-node1 ~]# echo "/etc" | sed -rn 's#(.*/)(.*)/?#\2#p'
etc
[root@linux-node1 ~]# echo "/etc/sysconfig/network-scripts" | sed -rn 's#(.*/)(.*)/?#\1#p'
/etc/sysconfig/
[root@linux-node1 ~]# echo "/etc/sysconfig/network-scripts" | sed -rn 's#(.*/)(.*)/?#\2#p'
network-scripts
[root@linux-node1 ~]# 
</pre>



