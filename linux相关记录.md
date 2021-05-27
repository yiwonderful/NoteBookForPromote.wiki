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
* f: 接着压缩
* t: 查看压缩包内容
* x: 解压
* X: 指定文件列表形式排除不需要打包压缩的文件或目录
* -exclude: 指定排除文件或目录不需要打包压缩的文件或目录（也可以用正则匹配/通配符等）
* -C: 解压到指定目录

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

## 查看进程
* `ps -ef|grep xx`