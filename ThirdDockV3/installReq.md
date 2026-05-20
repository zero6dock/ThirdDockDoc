---
title: 安装前提
description: 介绍安装ThirdDockV3插件的前提条件,包括PHP配置要求和环境要求
keywords: [ThirdDockV3, 安装前提, PHP配置, 环境要求, 插件, 使用文档, 第三方对接, 异次元]
toc: content
group: 基础
order: 1
---

:::warning{title=注意}
💡 由于插件使用到了协程来处理复杂的工作流程，故需要PHP配置取消禁用`pcntl_`系列的函数。

(注：管理插件1.1.0版本起，如未开采集增强模式，则这步骤可以忽略)
:::

## 环境


### 1. 宝塔


#### 1.1 检查环境


打开`软件商店`，已安装里面找到 `PHP 8.*`，点击 设置


![](https://pic.paomian.party/t36s5p02fzdd3rjizfapun5300hlg1td.png)


如果在禁用函数里找到 `pcntl_ `开头的函数，则需要下一步删除操作


#### 1.2 修改环境


![](https://pic.paomian.party/t36s5p02fzdd3rjjhe9ongx40090kczr.png)


点击`配置文件`搜索 “disable_functions”，在出来的结果里，把`pcntl_`开头的函数删除掉，类似一下结果：


```
...
disable_functions = passthru,exec,system,putenv,chroot,chgrp,chown,shell_exec,popen,proc_open,ini_alter,ini_restore,dl,openlog,syslog,readlink,symlink,popepassthru,imap_open,apache_setenv
...
```


修改保存后，需要重启下PHP


### 2.其它


查找当前环境下PHP的配置文件地址，通常php.ini的位置在: /etc目录下或/usr/local/lib目录下


找到后，参照上面1.2的步骤，搜索“disable_functions”，找到内容并相应修改，保存后重启php-fpm。
