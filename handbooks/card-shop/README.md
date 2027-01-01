# Telegram 发卡机器人 · 商品库存、自动发卡与订单查询

**简体中文** · [English](languages/en.md) · [العربية](languages/ar.md) · [Español](languages/es.md) · [Français](languages/fr.md) · [हिन्दी](languages/hi.md) · [Bahasa Indonesia](languages/id.md) · [日本語](languages/ja.md) · [한국어](languages/ko.md) · [Português](languages/pt.md) · [Русский](languages/ru.md) · [ไทย](languages/th.md) · [Türkçe](languages/tr.md) · [Tiếng Việt](languages/vi.md) · [繁體中文（香港）](languages/zh-HK.md) · [繁體中文（台灣）](languages/zh-TW.md)

通过 Telegram 展示商品，在网页商家后台管理分类、卡密库存、订单、发货和店铺余额。

[产品官网](https://krgbot.com/bots/card_shop?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=card_shop_zh-CN) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [机器人总目录](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/README.md)

## 买家需要登录商家后台吗？

买家私聊店铺机器人，在 Telegram 内查看商品、充值并使用店铺余额下单。商家后台用于管理商品和订单。排查时先确认买家打开的是同一家店，再分别核对充值记录和商品订单，避免把余额到账当成订单已交付。

[查看机器人内的购买流程](https://krgbot.com/bots/card_shop/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=zh_checkout#shop-checkout) · [核对充值和发货](https://krgbot.com/bots/card_shop/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=zh_payments#shop-payments)

## 商品已录入，买家却找不到

1. 管理员私聊自己的机器人发送 `/admin`，确认店铺名称。检查商品所在分类、上架状态及对应规格的可用库存。
2. 用测试账号发送 `/start`，按买家看到的分类进入商品详情，核对说明、价格与交付方式。演练到此即可，无需付款。
3. 如果是付款后未收到商品，按订单编号核对支付回执与交付记录。不要在群聊或公开截图里展示真实卡密。

## 怎样检查数字商品交付准备情况？

1. 在商家后台准备一个测试分类，填写商品说明，核对规格和价格。
2. 核对商品对应的库存和交付说明。演练只用无价值的样例，避免在公开截图中展示真实卡密。
3. 预览买家看到的商品信息，演练无需付款。遇到交付争议，按订单编号核对支付回执和交付数量，再决定后续操作。

[查看首次配置和排查步骤](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/guides/telegram-digital-delivery-bot.md)

## 功能介绍

- 管理商品、分类和交付库存，卡密、账号和链接等按商品配置补货。卡密支持 TXT 或 CSV 批量导入。
- 查看订单和发货状态，按权限处理售后和发货重试。
- 按店铺独立管理收款渠道、订单与余额流水。

## 操作指南

### 1. 日常业务操作

在母体选择可用的免费名额或付费套餐后，选择 Telegram 原生创建，或用自己的 BotFather Token 接入。

### 2. 消息与设置

使用母体发放的本店管理密钥登录商家后台，再配置商品、库存、角色和收款渠道。

### 3. 核对与权限

在订单和余额流水中核对处理结果。Telegram 内数字商品结账当前关闭。

## 常见问题

### 可以用其他机器人的密钥登录吗？

请使用本实例密钥。每台机器人的数据和权限独立，所有者按团队分工授权。

### 保存设置会立即发送消息吗？

保存更新配置；核对启用状态、目标、预览和所需的发送确认后，再检查实际投递记录。
