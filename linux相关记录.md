### 通用：命令+help 查看，如 `docker --help`
![linux目录结构](https://github.com/yiwonderful/NoteBookForPromote/blob/main/static/picture/linux%E7%9B%AE%E5%BD%95%E7%BB%93%E6%9E%84.jpg)
> 目录

>  

> /bin

> 存放二进制可执行文件(ls,cat,mkdir等)，常用命令一般都在这里。

> /etc

> 存放系统管理和配置文件

> /home

> 存放所有用户文件的根目录，是用户主目录的基点，比如用户user的主目录就是/home/user，可以用~user表示

>  

> /usr

> 用于存放系统应用程序，比较重要的目录/usr/local 本地系统管理员软件安装目录（安装系统级的应用）。这是最庞大的目录，要用到的应用程序和文件几乎都在这个目录。

> /usr/x11r6 存放x window的目录

> /usr/bin 众多的应用程序  

> /usr/sbin 超级用户的一些管理程序  

> /usr/doc linux文档  

> /usr/include linux下开发和编译应用程序所需要的头文件  

> /usr/lib 常用的动态链接库和软件包的配置文件  

> /usr/man 帮助文档  

> /usr/src 源代码，linux内核的源代码就放在/usr/src/linux里  

> /usr/local/bin 本地增加的命令  

> /usr/local/lib 本地增加的库

> /opt

> 额外安装的可选应用程序包所放置的位置。一般情况下，我们可以把tomcat等都安装到这里。

> /proc

> 虚拟文件系统目录，是系统内存的映射。可直接访问这个目录来获取系统信息。

> /root

> 超级用户（系统管理员）的主目录（特权阶级^o^）

> /sbin

> 存放二进制可执行文件，只有root才能访问。这里存放的是系统管理员使用的系统级别的管理命令和程序。如ifconfig等。

> /dev

> 用于存放设备文件。

> /mnt

> 系统管理员安装临时文件系统的安装点，系统提供这个目录是让用户临时挂载其他的文件系统。

> /boot

> 存放用于系统引导时使用的各种文件

> /lib

> 存放跟文件系统中的程序运行所需要的共享库及内核模块。共享库又叫动态链接共享库，作用类似windows里的.dll文件，存放了根文件系统程序运行所需的共享文件。

> /tmp

> 用于存放各种临时文件，是公用的临时文件存储点。

> /var

> 用于存放运行时需要改变数据的文件，也是某些大文件的溢出区，比方说各种服务的日志文件（系统启动日志等。）等。

> /lost+found

> 这个目录平时是空的，系统非正常关机而留下“无家可归”的文件（windows下叫什么.chk）就在这里

## rpm常用命令组合
rpm -i 安装软件包，i是install的意思，下面的-ivh是安装并显示安装过程
*  －ivh：安装显示安装进度–install–verbose–hash
*  －Uvh：升级软件包–Update；
*  －qpl：列出RPM软件包内的文件信息[Query Package list]；
*  －qpi：列出RPM软件包的描述信息[Query Package install package(s)]；
*  －qf：查找指定文件属于哪个RPM软件包[Query File]；
*  －Va：校验所有的RPM软件包，查找丢失的文件[View Lost]；
*  －e：删除包（erase）
> ps:rpm适用于所有环境，而yum要有本地yum源才可以使用。yum是上层管理工具，可以自动解决依赖性，而rpm是底层管理工具;目前接触的大多直接用yum源

***

## tar 命令记录
* z: gzip压缩
* c: 创建压缩包
* v: 显示打包压缩解压过程
* f: 指定文件名称
* t: 查看压缩包内容
* x: 解压
* X: 指定文件列表形式排除不需要打包压缩的文件或目录
* -exclude: 指定排除文件或目录不需要打包压缩的文件或目录（也可以用正则匹配/通配符等）
* -C: 解压到指定目录
> 一般用 `zcvf` 压缩 `xvf`解压缩,tar是打包，不是压缩,根据不同的文件 选择支持的gzip等包命令 解压和压缩！
必要参数列举说明：
* -A 新增压缩文件到已存在的压缩
* -B 设置区块大小
* -c 建立新的压缩文件
* -d 记录文件的差别
* -r 添加文件到已经压缩的文件
* -u 添加改变了和现有的文件到已经存在的压缩文件
* -x 从压缩的文件中提取文件
* -t 显示压缩文件的内容
* -z 支持gzip解压文件
* -j 支持bzip2解压文件
* -Z 支持compress解压文件
* -v 显示操作过程
* -l 文件系统边界设置
* -k 保留原有文件不覆盖
* -m 保留文件不被覆盖
* -W 确认压缩文件的正确性

***

## 查找文件或者命令所在路径
* 可以使用which命令和whereis命令
* `$ which grep`
* >  用来查看当前要执行的命令所在的路径。
* `$ whereis grep`
* > whereis 用来查看一个命令或者文件所在的路径
* > 差别：which返回的是 PATH路径中第一个命令(如 java)的位置，也就是java命令默认执行的位置;whereis 会得到很多条结果，因为这个命令把所有包含java（不管是文件还是文件夹）的路径都列了出来

## find和grep命令
> 区别：grep是根据文件的内容进行查找，会对文件的每一行按照给定的模式进行匹配查找。

> 　　　find是根据文件的属性进行查找，如文件名，文件大小，所有者，所属组，是否为空，访问时间，修改时间。
> 搜索的指令有 find,locate,whereis,which(find最全面,locate搜索linux本地数据库文件信息，whereis搜索程序名，which搜索环境变量下的命令，可判断是否存在此命令)
## 查看进程
* `ps -ef|grep xx`
* `ps aux|grep xx` 也为查看进程，区别点是展示的侧重点不同，根据需要选择

## netstat 查看网络状态
* -a (all) 显示所有选项，默认不显示LISTEN相关。
* -t (tcp) 仅显示tcp相关选项。
* -u (udp) 仅显示udp相关选项。
* -n 拒绝显示别名，能显示数字的全部转化成数字。
* -l 仅列出有在 Listen (监听) 的服务状态。

* -p 显示建立相关链接的程序名
* -r 显示路由信息，路由表
* -e 显示扩展信息，例如uid等
* -s 按各个协议进行统计
* -c 每隔一个固定时间，执行该netstat命令。

* LISTEN和LISTENING的状态只有用-a或者-l才能看到。

***


## 升级ssh过程中相关指令记录
* `rpm -qa|grep XX `查找rpm中对应的rpm包
* `rpm -ivh XX.rpm` (安装rpm包)
* `rpm -Uvh XX.rpm `(升级rpm包)
* `rpm -Uvh XX.rpm --nodeps`（安装时不检查依赖关系）
* `rpm -Uvh --oldpackage openssh-server-6.6.1p1-22.el7`（还原rpm包）
* `rpm -e XX.rpm`(卸载rpmb包，视情况可用--nodeps 后缀来不检查依赖卸载)
* mv sourcefile destineFile 移动文件，可以重命名（mv 为移动文件 cp为复制文件）
* curl -O http://IP/centos/centos7.repo 抓取浏览器文件到本地（可以解决因ssh连接失败，用http形式传文件）
* find / -name XX 查找文件（根据属性查找）
* tar zxvf XX.tar.gz(利用支持gzip的命令解压tar.gz文件内容)
* systemctl restart sshd(重启ssh服务)
* systemctl status sshd(查看状态详情)
* whereis XX(查找路径)
* yum install XX(利用yum源安装资源)


## Failed to start redis.service: Unit not found.
* `systemctl list-unit-files --type=service |grep "docker"`
>如果有的话：`systemctl daemon-reload`

## 查看内存及磁盘
**Linux 查看磁盘空间可以使用 df 和 du 命令**

```bash
df -h命令
显示内容参数说明：

Filesystem：文件系统
Size： 分区大小
Used： 已使用容量
Avail： 还可以使用的容量
Use%： 已用百分比
Mounted on： 挂载点　

相关命令：

df -hl：查看磁盘剩余空间
df -h：查看每个根路径的分区大小
du -sh [目录名]：返回该目录的大小
du -sm [文件夹]：返回该文件夹总M数
du -h [目录名]：查看指定文件夹下的所有文件大小（包含子文件夹）

du 的英文原义为 disk usage，含义为显示磁盘空间的使用情况，用于查看当前目录的总大小。
du 命令用于查看当前目录的总大小：

-s：对每个Names参数只给出占用的数据块总数。
-a：递归地显示指定目录中各文件及子目录中各文件占用的数据块数。若既不指定-s，也不指定-a，则只显示Names中的每一个目录及其中的各子目录所占的磁盘块数。
-b：以字节为单位列出磁盘空间使用情况（系统默认以k字节为单位）。
-k：以1024字节为单位列出磁盘空间使用情况。
-c：最后再加上一个总计（系统默认设置）。
-l：计算所有的文件大小，对硬链接文件，则计算多次。
-x：跳过在不同文件系统上的目录不予统计。
-h：以K，M，G为单位，提高信息的可读性。
```

## 上传文件
`rz 命令`,`rpm -qa XX(lrzsz)` 查看对应的命令包是否安装

