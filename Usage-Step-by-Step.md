系统搭建好了，应该如何用起来，这节给大家逐步介绍一下

# 查看监控数据

我们说agent只要部署到机器上，并且配置好了heartbeat和transfer就自动采集数据了，我们就可以去dashboard上面搜索监控数据查看了。dashboard是个web项目，浏览器访问之。左侧输入endpoint搜索，endpoint是什么？应该用什么搜索？对于agent采集的数据，endpoint都是机器名，去目标机器上执行`hostname`，看到的输出就是endpoint，拿着hostname去搜索。

搜索到了吧？嗯，选中前面的复选框，点击“查看counter列表”，可以列出隶属于这个endpoint的counter，counter是什么？`counter=${metric}/sorted(${tags})`，metric和tags也不知道是什么？请参阅[这里](https://github.com/open-falcon/doc/wiki/HostGroup-Design-and-Tags-Usage)

假如我们要查看cpu.idle，在counter搜索框中输入cpu并回车。看到cpu.idle了吧，点击，会看到一个新页面，图表中就是这个机器的cpu.idle的近一小时数据了，想看更长时间的？右上角有个小三角，展开菜单，可以选择更长的时间跨度

![dashboard](http://7xiumq.com1.z0.glb.clouddn.com/img-dashboard.png)
![cpu.idle](http://7xiumq.com1.z0.glb.clouddn.com/img-cpu-idle.png)