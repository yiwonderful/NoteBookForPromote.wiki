## 基本安装
* Windows 下安装
* 下载地址：https://github.com/tporadowski/redis/releases。
* 命令：`redis-server.exe redis.windows.conf`
* Windows版的Redis有2个配置文件，一个是：redis.windows.conf，另一个是redis.windows-service.conf。如果不指定配置文件，默认读取的是redis.windows-service.conf.

***
## 以服务器的形式运行
* 安装 `redis-server --service-install redis.windows.conf --loglevel notice --service-name testredis`
* 卸载 `redis-server --service-uninstall  --service-name testredis`

***
## 基本操作
* 进入命令行界面 `redis-cli ` 输入用户/密码，认证后既可查询redis存储数据