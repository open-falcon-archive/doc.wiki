# 理念相关

##### Q: Falcon-Agent是否支持Windows平台？

A: Falcon-Agent只能跑在Linux相关平台上，不支持Windows、Mac


# 安装相关

##### Q: Python项目中的config.py问题

Falcon中有几个Python项目，都提供了config.py，打开你会发现，每个config.py最下面会有这么四行：

```python
try:
    from frame.local_config import *
except Exception, e:
    print "[warning] %s" % e
```

这个意思是说，在实际部署的时候，我们可以在config.py同级目录放置一个local_config.py，来覆盖config.py的各项配置。为什么这么做呢？因为对于一个项目而言，可能会有开发环境、测试环境、线上环境，不同的环境有不同的配置。这种配置维护方式就可以将config.py作为一个示例提交到版本仓库，各个不同的环境`cp config.py local_config.py`，删除最后四行，然后改成所需配置即可，比较方便。

##### Q: UIC使用的tomcat的配置文件到底怎么配置

tomcat的配置文件主要是conf目录下的server.xml，主要关注三个地方，一个是端口，一个URIEncoding，一个是uic的web目录路径，给个例子：
![uic-tomcat](http://7xiumq.com1.z0.glb.clouddn.com/img-tomcat.png)

例子中的docBase是`/home/work/uic/uic/web`，怎么有两层uic？因为我线上是这样放置的：`/home/work`下`mkdir uic`，然后在`/home/work/uic`下放置了jdk、tomcat、uic源码，uic的源码中才有web目录，所以我的配置中有两层uic

# 使用相关