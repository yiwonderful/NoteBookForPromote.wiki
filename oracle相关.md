## 添加用户（随着用户的创建，自动产生与用户同名的schema） 
* `CREATE USER "TESTER" PROFILE "DEFAULT" IDENTIFIED BY "TESTER" DEFAULT TABLESPACE "TESTDATA" TEMPORARY TABLESPACE "TESTTEMP" ACCOUNT UNLOCK;`
* 赋权（说实话，这些权限是开发中使用的权限，如果用户生产环境，请自行对于用户创建相应的系统权限）
* 据说生产环境下，只是connect resource这样的角色就可以了。 
* `GRANT "CONNECT" TO "TESTER";` 
* `GRANT "RESOURCE" TO "TESTER";` 
* `GRANT "DBA" TO "TESTER"; `
* `GRANT "EXP_FULL_DATABASE" TO "TESTER"; `
* `GRANT "IMP_FULL_DATABASE" TO "TESTER"; `
* 删除用户：例如创建了一个用户 A，要删除它可以这样做 
* `connect sys/密码 as sysdba; `
* `drop user A cascade;`//就这样用户就被删除了
* 用户修改密码，解锁
* `ALTER USER "SCOTT" IDENTIFIED BY "*******" `
* `ALTER USER "SCOTT" ACCOUNT UNLOCK `
* 1.查看所有用户： 
* `select * from dba_user; `
* `select * from all_users;` 
* `select * from user_users; `
* 2.查看用户系统权限： 
* `select * from dba_sys_privs; `
* `select * from all_sys_privs; `
* `select * from user_sys_privs;` 
* 3.查看用户对象权限： 
* `select * from dba_tab_privs; `
* `select * from all_tab_privs;` 
* `select * from user_tab_privs;` 
* 4.查看所有角色： 
* `select * from dba_roles;` 
* 5.查看用户所拥有的角色： 
* `select * from dba_role_privs;` 
* `select * from user_role_privs; `
* Oracle中新建用户名 
* 连接ORACLE数据库: 
* 1、在Oracle Database Assistant中建立自己的数据库； 
* 2、在Oracle Net8 Easy config中建立连接与自己的数据库的连接，取一个service名，IP：为本地IP 127.0.0.1,database sid为你所建立的 
* 数据库的SID,用户名为：system,密码：manager或是自己设的密码; 
* 3、在SQLPLUS中连接自己的数据库，用户名为：system,密码：manager或是自己设的密码,tom:你刚建立的service名. 
* 4、显示当前连接用户:show user; 
* 5、新建用户并授权：sql>create user tom identified by 密码; 
* sql> grant connect,resource to tom;//授权 
* 注：授权还有：create any procedure,select any dictionary(登陆oem需要),select any table等. 
* 6、在sqlplus中用刚建立的用户：tom/密码，连接； 
* 7、建立表空间。 
* 数据库的初始化参数文件:init+实例名.ora文件,编辑此文件中的内容,可以改变数据库使用的方法和分配的资源. 
* 启动ORACLE数据库,在DOS方式下运行svrmgr30,然后输入connect internal,密码为:oracle,再输入startup即可. 
* 表空间的建立:storage manager 
* 回滚段可在storage manager中建立 
* 启动oracle数据库 
* 在DOS窗口下,输入svrmgr30,启动服务器管理器,输入connect internal,输入密码oracle,输入shutdown,关闭数据库,输入startup,启动数据库. 
* 1. Oracle安装完成后的初始口令?10g以后安装的时候选高级，密码都可以自己设置，呵呵，scott/tiger是不变的。 
* 　　 internal/oracle 
* 　　 sys/change_on_install 
* 　　 system/manager 
* 　　 scott/tiger 
* 　　 sysman/oem_temp 
* 建立表空间 
* create tablespace test1 datafile 'd:tabletest1.dbf' size 1M; 
* 创建名为wjq的用户，其缺省表空间为test1。在SQL*PLUS以SYS用户连接数据库,运行以下脚本。 
* create user wjq identified by password default tablespace test1; 
* 以用户wjq连接sqlplus 
* 建立表:CREATE TABLE t1(empno NUMBER(5) PRIMARY KEY, ename VARCHAR2(15) NOT NULL, job VARCHAR2(10), mgr NUMBER(5),hiredate 
* DATE DEFAULT (sysdate), sal NUMBER(7,2), comm NUMBER(7,2)); 
* 建立表T2并指定此表的表空间为test1:CREATE TABLE t2(empno NUMBER(5) PRIMARY KEY,ename VARCHAR2(15) NOT NULL, 
* job VARCHAR2(10),mgr NUMBER(5),hiredate DATE DEFAULT (sysdate),sal NUMBER(7,2),comm NUMBER(7,2)) TABLESPACE test1; 
* 插入记录:insert into t1 values(101,'wang','it',25,'',20,20);

***
## partition by关键字是分析性函数的一部分，它和聚合函数不同的地方在于它能返回一个分组中的多条记录，而聚合函数一般只有一条反映统计值的记录，partition by用于给结果集分组，如果没有指定那么它把整个结果集作为一个分组，分区函数一般与排名函数一起使用。
* `select *,row_number() over(order by Score desc) as Sequence from Student;`
* `select *,row_number() over(partition by Grade order by Score desc) as Sequence from Student;`
* --处理两个时间之间的差值，并转化为天，分，秒
* a.
* select round(to_number(t.规定完成时间-sysdate)*24)剩余时间,t.规定完成时间,t.* from 投诉业务表 t where t.案件记录号=190549 order by t.立案时间 desc;

* b.
* select ceil((t.规定完成时间-sysdate)*24)剩余时间,t.规定完成时间,t.* from 投诉业务表 t where t.案件记录号=190549 order by t.立案时间 desc;
* select floor((t.规定完成时间-sysdate)*24)剩余时间,t.规定完成时间,t.* from 投诉业务表 t where t.案件记录号=190549 order by t.立案时间 desc;

* c.
* select to_char(extract(day from numtodsinterval(t.规定完成时间 - sysdate,'day')))||'天',
* to_char(extract(hour from numtodsinterval(t.规定完成时间-sysdate,'day')))||'小时',
* to_char(extract(minute from numtodsinterval(t.规定完成时间-sysdate,'day')))||'分钟',
* to_char(round(to_number (extract(second from numtodsinterval(t.规定完成时间-sysdate,'day')))))||'秒',t.规定完成时间,t.* from 投诉业务表 t where t.案件记录号=190549 order by t.立案时间 desc;

* 输出语句到output中，便于查看：
* `DBMS_OUTPUT.PUT_LINE(v_querysql);`
* os:v_querysql为对应语句

* --修改字段类型
* `alter table Z_PERMISSION_AUTHORITY rename column  TYPE to TYPE1;`
* `alter table Z_PERMISSION_AUTHORITY add TYPE VARCHAR2(100);`
* `update  Z_PERMISSION_AUTHORITY set TYPE = to_char(TYPE1);`
* `commit;`

* `alter table Z_PERMISSION_AUTHORITY drop column TYPE1;`

## 行转列，与列转行
* pivot函数：行转列函数：
* 　　语法pivot(任一聚合函数 for 需专列的值所在列名 in (需转为列名的值))；
* unpivot函数：列转行函数：
* 　　语法：unpivot(新增值所在列的列名 for 新增列转为行后所在列的列名 in (需转为行的列名))；
* 执行原理：将pivot函数或unpivot函数接在查询结果集的后面。相当于对结果集进行处理。

***

## 对空间数据进行操作:
* `select  g.pcode,to_char(regexp_replace(sdo_util.to_gmlgeometry(g.geometry),'</?[^>]*>|nbsp;|&','')) as ORDINATES from hwg g;`
* (因直接查询，运行程序内的方法，不支持空间字段，故转换下返回)

## 1.尝试加载 Oracle 客户端库时引发 BadImageFormatException。如果在安装 32 位 Oracle 客户端组件的情况下以 64 位模式运行，将出现此问题。
* solution：
* 1.两种客户端和plsql都安装
* 2.对应客户端 权限network service权限 

***

## 记录被另一个用户锁住
* 查询是否有被锁住的进程：
* `select object_id,session_id,locked_mode from v$locked_object;`
* 找出对应的sid,serial#:
* `select t2.username,t2.sid,t2.serial#,t2.logon_time `
* `from v$locked_object t1,v$session t2 `
* `where t1.session_id=t2.sid order by t2.logon_time; `
* 清理(杀死)锁住的进程:
* `alter system kill session 'sid,serial#'; `


***

## 执行function 等待超时，ora-04021
* 查看锁定对象
* `select * from dba_ddl_locks where name ='BOX_QUERYSQL';`
* 清理(杀死)锁住的进程:
* `alter system kill session 'sid,serial#'; `

***
## 闪回机制，回退数据
`select * from sf_attr_info as of timestamp to_timestamp('2022-06-17 09:40:00', 'yyyy-mm-dd hh24:mi:ss');`

`alter table sf_attr_info enable row movement;`

`flashback table sf_attr_info to timestamp TO_TIMESTAMP('20220617 09:40:00','YYYYMMDD HH24:MI:SS');`

`alter table sf_attr_info disable row movement`

***
## order by 指定数据
`select rclx as "name", count(rclx) as "num" from sys_rcxx`
`group by rclx`
`order by DECODE(rclx,'两院院士',1`
`               ,'国家级人才工程',2`
`               ,'省级人才工程',3`
`               ,'市级人才工程',4`
`               ,'区级人才工程',5)`