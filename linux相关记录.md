### 通用：命令+help 查看，如 `docker --help`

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