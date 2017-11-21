最近由于公司项目需要尝试组件化开发，多个项目依赖于一个公共Library，于是尝试搭建了本地私服，记录下过程。

## Nexus 

1. Nexus下载

Nexus的官网地址是http://www.sonatype.com/download-oss-sonatype

解压安装后，可以在安装目录下看到两个文件夹，主要是Nexus运行环境和存储Library。上传的Library会存放在上图storage下对应的文件夹中。
命令行cd到nexus-2.12.0-01/bin目录下，

2. 启动Nexus

`./nexus start `

访问 http://localhost:8081/nexus/
默认用户名admin，密码admin123
![](http://o8ra1yomr.bkt.clouddn.com/2175738-763ddfdc65a9d8eb.png)
3. 创建仓库

Repositories,点击Add,选择Hosted Repository添加私有仓库

![](http://o8ra1yomr.bkt.clouddn.com/2175738-c0a087937e6528ca.png)

填写如下信息

![](http://o8ra1yomr.bkt.clouddn.com/2175738-2a496787ed7a0e78.png)

4. 上传jar
进入后台上传包，可以设置分组等信息

![](http://o8ra1yomr.bkt.clouddn.com/20160812134406026.png)


