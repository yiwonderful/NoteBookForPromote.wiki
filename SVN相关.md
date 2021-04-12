## 利用脚本删除svn文件
* `@echo on`
* `@rem 删除SVN版本控制目录`
* `@rem for /r . %%a in (.) do @if exist "%%a\.svn" @echo "%%a\.svn"`
* `@for /r . %%a in (.) do @if exist "%%a\.svn" rd /s /q "%%a\.svn"`
* `@echo completed`
* `@pause`

***
## svn 查看log访问不了提交记录的问题：
### solution:根据排查  一般是下载的版本不匹配 以及访问的权限不够

***
