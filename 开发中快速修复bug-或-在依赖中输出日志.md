# 开发中快速修复bug或在源码中输出日志

在优化qor-example的过程中，有的时候需要修改一些引用的包。

比如修复 qor/auth 的那个bug。

经过测试有以下几种方式：

## fork 大法

1. fork qor/auth 和 一切引用了qor/auth的，此例中需要fork qor/auth 和 qor/auth_themes 两个repo
2. 在fork的repo中修复问题，加新特性
3. qor-example中所有引用qor/auth 的替换成你fork后的repo, 即 github.com/username/auth

## go mod vendor 

`go mod vendor` 可以go.mod 中引用的所用repo 都copy 项目中的vendor文件夹, copy 之后再修改

其实你vendor中只需要留你修改的库就可以了

由于go mod vendor 命令只支持vendor（copy)所有的，没有参数支持copy一个repo，所以可以运行go mod vendor 之后， 自己去vendor中删除不需要的

这里需要注意的是 go mod vendor 并不会copy repo中所有的文件，有的时候会有些小问题，可以借助这个小工具[vend](https://github.com/nomad-software/vend)，也可以自己去 $GOPATH/pkg/中找，然后手动copy

## go mod edit --replace old@version=new@version

old@version 可以去go.mod 中 copy

测试:

试着删除vendor 中qor/admin/views/index.tmpl 文件中的 qor-page__header， 看看效果， 列表页面里 actions 那一行是不是没了  
或者删除layout.tmpl 中的内容， 刷新页面 看看效果


vendor 之后 go run 或build 的时候都要加上 -mod=vendor

```
go run -mod=vendor main.go
go build -mod=vendor main.go
```