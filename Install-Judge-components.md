# mail-provider & sms-provider

监控系统产生报警事件之后需要发送报警邮件或者报警短信，各个公司可能有自己的邮件服务器，有自己的邮件发送方法；有自己的短信通道，有自己的短信发送方法。falcon为了适配各个公司，在接入方案上做了一个规范，需要各公司提供http的短信和邮件发送接口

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

# portal/hbs/judge/alarm/sender/uic