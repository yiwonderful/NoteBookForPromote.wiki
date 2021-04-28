## location 路径问题
> location 带'/'
* 则指明路由为目录，直接找寻root路径 该目录下的文件
> location 不带'/'
* 则指明路由为文件或目录，先找寻root路径下该文件，若没有找到 则当作目录
* _ps:带有多层相同目录名称下可能用到这个差别_（可以认为多层相同的目录=location名称+root目录，即root目录少一层）
* `location /qyhapp {`
* `root D:/code/12-30dp/qyhdp;`
* `index  index.html index.htm;`
* `}`

# 基本命令
* `nginx -s stop`	        fast shutdown
* `nginx -s quit`        graceful shutdown
* `nginx -s reload`	changing configuration, starting new worker processes with a new configuration, graceful shutdown of old worker processes
* `nginx -s reopen`	re-opening log files