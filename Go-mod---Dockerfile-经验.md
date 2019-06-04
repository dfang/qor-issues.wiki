使用了go mod 
build 的时候只会打包.go 文件
引用的包里如果用了 views/*.tmpl等

编译出来的可执行应放到 支持go环境的 Docker Base Image 里运行
因为这会自动下载依赖
否则会导致找不到views 文件

以qor-demo为例 就知道了， 原来用的 # FROM phusion/baseimage:0.11


开始运行的时候不会报错， 直到找不到文件的时候才会报错
这个需要注意



