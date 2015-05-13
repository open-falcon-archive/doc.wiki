# 如何检查告警通路

有些朋友在搭建完falcon之后反映配置的报警没有生效，我们这里给出检查步骤

**1. agent**

检查agent配置的heartbeat和transfer是否设置了enabled: true，并确认heartbeat和transfer地址是否OK。修改agent配置中的debug: true，重启agent，看log是否正常

**2. transfer**

agent会把数据push给transfer模块，检查transfer的log，transfer的log在transfer目录的var子目录下。检查transfer配置的judge地址

**3. judge**

数据是在judge中做报警判断的，judge要做报警判断，需要拿到报警策略，检查judge中配置的hbs地址，hbs是从portal的db中读取的，所以要检查hbs中的db配置

judge提供了一个debug接口查看数据是否在内存中，比如我们看open-falcon-query01.bj这个机器的cpu.idle是否经过transfer的转发进入了judge的内存，可以：

```
curl 127.0.0.1:6081/history/open-falcon-query01.bj/cpu.idle
```

judge判断报警之后会把报警event写入redis，检查redis是否启动了

当然，还要确认judge的log是否正常

**4. alarm and sender**

alarm中配置的redis要和judge中配置的redis是一个地址，sender也是，sender中也要配置redis，也是judge的redis地址，这三个组件用了一个redis

查阅alarm的log，看是否有问题，里边有个warning，conf/app.conf不存在，这个warning不用关心

如果一切正常，alarm和sender的log中都可以看到报警信息

alarm的配置中有几个api配置，都是xxx.example.com的，那只是个例子，需要改成各个模块自己的实际地址

**5. portal**

检查Template和HostGroup是否绑定了，这个经常容易忘记
