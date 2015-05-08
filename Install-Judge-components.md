# mail-provider & sms-provider

监控系统产生报警事件之后需要发送报警邮件或者报警短信，各个公司可能有自己的邮件服务器，有自己的邮件发送方法；有自己的短信通道，有自己的短信发送方法。falcon为了适配各个公司，在接入方案上做了一个规范，需要各公司提供http的短信和邮件发送接口。

短信发送http接口：

```bash
method: post
params:
  - content: 短信内容
  - tos: 使用分号分隔的多个手机号
```

邮件发送http接口：

```bash
method: post
params:
  - content: 邮件内容
  - subject: 邮件标题
  - tos: 使用分号分隔的多个邮件地址
```

# sender

调用各个公司提供的mail-provider和sms-provider，按照某个并发度，从redis中读取邮件、短信并发送，alarm生成的报警短信和报警邮件都是直接写入redis即可，sender来发送。

```bash
cd $WORKSPACE/sender/
mv cfg.example.json cfg.json
# vi cfg.json
# redis地址需要和后面的alarm、judge使用同一个
# queue维持默认
# worker是最多同时有多少个线程玩命得调用短信、邮件发送接口
# api要给出sms-provider和mail-provider的接口地址
./control start
```

# UIC
UIC维护了人员联系信息，并且对人做了分组，每个分组我们称为一个Team。报警接收人都是配置为UIC中的team，不能配置为单个人，因为人员离职不好处理。更不能在报警策略中直接配置为手机号、邮箱，因为变更起来麻烦。我们在UIC统一维护这些信息，以后修改手机号、修改邮箱、修改组内的人，就有了一个维护中心了。

之前写过一篇文章介绍如何安装的，请移步：http://ulricqin.com/project/uic/

配置文件详解：

```bash
# 下面是数据库连接地址
jdbcUrl = jdbc:mysql://11.11.11.11/uic?characterEncoding=utf8&zeroDateTimeBehavior=convertToNull
user = uic
password = 
# 线上保留默认配置false即可
devMode = false
# memcached地址，提高查询速度
memcacheAddrs = 11.11.11.11:11211
# 控制是否可以注册，如果设置为false，则不能注册，需要管理员帮忙创建账号，那管理员账号从哪里来？
# 数据库初始化的时候创建root账号，root账号可以创建管理员
canRegister = true
# token功能未经测试，先留空
token =
```



# portal/hbs/judge/alarm