因为qor是在go mod 出来之前就开发了的， 目前对go mod 的支持不太好。

测试方法:

```
go mod init
go mod tidy

删掉 $GOPATH/src/github.com/qor， 如果不删掉 go run main.go 进/admin 是没有问题的 但是用了go mod，线上是没有这个文件夹的

浏览器打开 http://localhost:7000/admin

```

会报panic error

```
2019/06/02 13:03:26 "GET http://localhost:7000/admin HTTP/1.1" from [::1]:57001 - panic: runtime error: invalid memory address or nil pointer dereference
```

原因在于 https://github.com/qor/admin/blob/master/admin.go#L102


### related issues:

-  https://github.com/golang/go/issues/32384  
- [Fix template not found](https://github.com/dfang/qor-issues/wiki/%E5%BC%80%E5%8F%91%E4%B8%AD%E5%BF%AB%E9%80%9F%E4%BF%AE%E5%A4%8Dbug-%E6%88%96-%E5%9C%A8%E4%BE%9D%E8%B5%96%E4%B8%AD%E8%BE%93%E5%87%BA%E6%97%A5%E5%BF%97)


go mod vendor
vend 或 modvendor -copy="**/*.tmpl, **/*.js, **/*.css"
能解决模板确实的问题但会导致vendor 文件夹巨大， 400多兆

main.go
中compileTemplates 貌似没有把编译qor/admin/views的


### 折中的解决方案

所以在qor支持go mod之前 比较好的解决办法是 手动copy qor/admin/views 内所有的views文件 到
qor/qor-example/app/views/qor 中, 

app/views/qor 文件夹不大，只有 4~5M 左右



 



