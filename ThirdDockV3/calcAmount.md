---
title: 接管金额计算(实验性)
description: 接管金额计算的配置页面，用于设置商品会员等级价格
keywords: [接管金额, 商品, 会员等级, 价格设置, 插件, 使用文档, 第三方对接, ThirdDockV3, 异次元]
toc: content
group: 进阶
order: 1
---

## **商品会员等级价格设置**


:::warning{title=注意}
异次元版本需高于1.0.4 ！！！

(暂时与商品的配置参数可能存在冲突，开启需自测)

开关位于插件设置：

![](https://pic.paomian.party/t36s5p02fzdd3rnjsudpvtak00x38i8b.png)
:::


选中商品，点击修改：
![](https://pic.paomian.party/t36s5p02fzdd3rnkc4vsg10l00vm4s94.png)


在想要的等级上，点击⚙，配置参数如下：
![](https://pic.paomian.party/t36s5p02fzdd3rnko6zqrq4m00qq5ndq.png)



固定模版为：
```
[third_dock]
mode=
value=
```


:::info{title=说明}
- mode：加价模式，1是普通金额加价；2是百分比加价；3是阶梯复杂加价
- value：内容值。如果是1，则是成本价+value；如果是2，则是成本价\*（1+value）；如果是3，则根据规则来，例如：阶梯格式：50@%@0.1|60@+\@5 表示成本价小于等于50的，按百分比0.1加价；成本价小于等于60的按普通金额5加价；多个条件以第一个符合条件优先
:::

