---
title: 设置说明
description: 介绍彩虹代刷组件的设置说明
keywords: [彩虹代刷, 组件, 设置说明, 插件, 使用文档, 第三方对接, ThirdDockV3, 异次元]
toc: content
group: 基础
order: 3
---

## 同步密钥

:::warning{title=注意}
建议同步密钥设置复杂一些，12位以上的大小写字母+数字混合，尽量不要带特殊字符，避免由于某些时候转码未能识别出来！
:::

- 同步商品地址（*新版废弃*）
网站域名/plugin/ThirdDockManage/api/sync/good?token=上面“同步秘钥”设置的值。如果想要每小时同步一次，则设置定时任务，每小时访问一下链接。
- 同步订单地址（*新版废弃*）
网站域名/plugin/ThirdDockManage/api/sync/order?token=上面“同步秘钥”设置的值。如果想要每小时同步一次，则设置定时任务，每小时访问一下链接
- 同步商品命令（**命令的方式！**）
php 项目根目录/app/Plugin/ThirdDockManage/run.php sync\:good 。能有效防止采集超时。如果想要每小时同步一次，则设置脚本命令，每小时执行一下脚本。php和目录之间有空格！
- 同步订单命令（**命令的方式！**）
php 项目根目录/app/Plugin/ThirdDockManage/run.php sync\:order 。能有效防止采集超时。如果想要每小时同步一次，则设置脚本命令，每小时执行一下脚本。php和目录之间有空格！


### 定时任务
- 网址方式
以宝塔控制面板为例，其它环境可以参照设置
![](https://pic.paomian.party/t36s5p02fzdd3rky7vt5fexc003jizo4.png)


点击宝塔左侧`计划任务`，即可添加任务，截图里“token=123456”的“123456”请修改为您设置的同步密钥


同步订单类似如上操作↑


- 命令方式（有效解决同步超时问题）
以宝塔控制面板为例，其它环境可以参照设置


![](https://pic.paomian.party/t36s5p02fzdd3rkymyczvudd00ml4nwl.png)


“/www/wwwroot/faka.wiki”请根据实际目录来修改
如果PHP装有多版本的，请设置默认PHP版本或者指定PHP某个版本的执行文件，例如：
“php” 修改成 “/www/server/php/80/bin/php”


*****


## 链接转换控件

:::warning{title=注意}
控件填写的内容，会进行链接转换，多个以英文逗号`,`隔开
:::

例如：douyin-link,kuaishou-zuopin-link
适合刷粉丝的商品类型，如果用户填写文字跟链接的，经过转换，最终结果会变成单链接🔗，提交到货源站去。


*****
## 采集增强模式


留空或填0则关闭，大于0则开启，如填4表示同时采集4个站点，请根据服务器配置酌情设置！(可能不支持虚拟主机，需操作“安装前提”那步骤！)


*****
## 展示库存
采集商品的同时同步库存数量，这个数据准确性跟站点有关
可能存在某些模版不支持！
*****
## 尝试修正商品详情
生成商品后，如果商品详情不在编辑器框内的，可开启此项，再次同步商品，程序会尝试修正
*****


## 邮件提醒
如果下单后需要邮件提交，则需注意：商品那边设置 联系方式为邮箱，发送邮件为否，不然会重复发送
管理员邮箱：支持多个邮件，每个以英文逗号`,`隔开
邮件模版说明：


> [info]以下模版支持变量：[order_id]为订单ID，[created_at]为订单创建时间，[ord_info]为订单填写内容，[ord_title]为订单标题（商品名称+数量），[product_name]为商品名称，[buy_amount]为购买数量，[ord_price]为订单价格，[web_name]为网站名称，[web_url]为网站地址。模版默认是独角数卡的发送模版（在此感谢独角数卡）


默认邮件通知模版示例：


- 卡密发货模版
![](https://pic.paomian.party/t36s5p02fzdd3rkz2qnph22e008b45a9.png)
- 待处理(管理员)模版
![](https://pic.paomian.party/t36s5p02fzdd3rl1k81sjs7f00dmmnsq.png)
- 待处理(用户)模版
![](https://pic.paomian.party/t36s5p02fzdd3rl200qoexdg00r8ehbu.png)
- 处理失败模版
![](https://pic.paomian.party/t36s5p02fzdd3rl2humk4iah007esxg0.png)
- 处理完成模版
![](https://pic.paomian.party/t36s5p02fzdd3rl2ullonq3i00vms761.png)


---
## 图床

:::warning{title=注意}
图床共两个输入项，一个是地址，一个是文件参数名。暂时未支持市面上全部的图床\~
:::

开启图床，将自动帮您把货源站的商品里的图片转成图床地址。


例如文件参数名为：file，则实际上请求为：
POST 您填的图床地址
file name：file
content： 图片


例如文件参数名为：url，则实际上请求为：
GET 您填的图床地址/?url=图片链接


---


