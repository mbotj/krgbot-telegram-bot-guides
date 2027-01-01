<p align="center"><img src="krg-robot.png" width="124" alt="KRG BOT"></p>

# KRG BOT · 10 款 Telegram 机器人的选型与操作指南

**简体中文** · [繁體中文（香港）](languages/zh-HK.md) · [繁體中文（台灣）](languages/zh-TW.md) · [English](README.en.md) · [Русский](languages/ru.md) · [Tiếng Việt](languages/vi.md) · [ไทย](languages/th.md) · [Bahasa Indonesia](languages/id.md) · [日本語](languages/ja.md) · [한국어](languages/ko.md) · [Español](languages/es.md) · [Français](languages/fr.md) · [Português](languages/pt.md) · [Türkçe](languages/tr.md) · [العربية](languages/ar.md) · [हिन्दी](languages/hi.md)

[English guide](README.en.md) · [访问官网](https://krgbot.com/?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=home) · [在 Telegram 创建机器人](https://t.me/KRGBOT?start=ref_github) · [查看套餐价格](https://krgbot.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=pricing)

用 Telegram 和网页后台就能搭建自己的机器人，无需编程。比如，让客服在群里回复客户私聊，让新成员通过验证后再发言，或让店铺自动交付数字商品。

**先试一个场景**　[双向客服](https://t.me/KRGBOT?start=create_twoway--github) · [入群验证](https://t.me/KRGBOT?start=create_community--github) · [报平安提醒](https://t.me/KRGBOT?start=create_notify--github)

打开 Telegram 后点「开始」，核对机器人类型和套餐再确认。[创建后用这四组测试检查效果](guides/telegram-bot-first-test.md)

**按需求直达**　[免费创建机器人](https://krgbot.com/tutorials/telegram-bot-free?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=quick_create) · [客服收不到私聊](guides/telegram-customer-service-bot.md) · [拦截群广告](guides/telegram-group-moderation-bot.md) · [检查发卡库存](guides/telegram-digital-delivery-bot.md) · [设置报平安倒计时](guides/telegram-check-in-bot.md)

**[下载 Telegram 机器人操作速查手册（PDF，10 页）](https://github.com/mbotj/krgbot-telegram-bot-guides/releases/download/quickstart-zh-v1.0/KRG-BOT-Telegram-Quickstart-ZH.pdf)**　PDF 收录 9 款机器人，点击目录可跳到对应页面。通知机器人另有[在线教程](guides/telegram-check-in-bot.md)。

**遇到问题？** [私聊不回复、入群后不能发言、专群改名无效等 10 种情况的排查步骤](guides/telegram-bot-troubleshooting.md)

**下载 Excel 模板**　[专群交接台账](https://github.com/mbotj/krg-bot-dedicated-handover/releases/tag/v1.0.0) · [群管规则测试集](https://github.com/mbotj/krg-bot-moderation-test-cases/releases/tag/v1.0.0) · [客服排班表](https://github.com/mbotj/krg-bot-support-roster/releases/tag/v1.0.0) · [发卡库存核对表](https://github.com/mbotj/krg-bot-card-inventory/releases/tag/v1.0.0)

## 供需机器人和专群机器人怎么选？

看你想把什么交给机器人处理。**一条稿件要发到多个频道**，选供需机器人。**一套设置要给多个群使用**，选专群机器人。

| 你要完成的事 | 先试这一步 |
| --- | --- |
| [供需机器人 · 投稿审核](guides/telegram-listings-bot.md) | 投稿人在私聊发送 `/submission` 查看进度。管理员按目标频道核对投递结果。 |
| [专群机器人 · 业务组与改名](guides/telegram-business-groups-bot.md) | 在测试业务组关联目标群。改名时把指令和新群名放在同一条消息的两行里。 |

例如，发布一条招聘信息，先核对审核状态、发布频道和展示时长。如果要给几个项目群分别安排负责人、统一欢迎语，则先核对业务组和群 ID。

## Telegram 群管机器人和全能机器人有什么区别？

| 管理目标 | 如何验证设置生效 |
| --- | --- |
| [群管机器人 · 入群验证和防广告](guides/telegram-group-moderation-bot.md) | 用普通成员账号完成验证，再分别发送正常消息和测试关键词。检查只有测试词触发拦截。 |
| [全能机器人 · 客服、记账和频道分工](guides/telegram-all-in-one-bot.md) | 让客服回复一条测试咨询，核对客服、记账员和频道编辑能打开哪些模块。 |

只想管理入群、禁言和广告，先看[群管机器人权限说明](https://krgbot.com/bots/community?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-CN_community_compare)。同一团队还要处理私聊、账本和频道，再看[全能机器人的团队设置](https://krgbot.com/bots/support?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-CN_support_compare)。

准备上线前，可以用[三条测试消息核对客服转接与群管拦截](https://yimadui.com/guide/telegram-support-or-group-bot?utm_source=github&utm_medium=referral&utm_campaign=krgbot_readme)，分别检查私聊回复、正常发言和关键词匹配。

## 10 款 Telegram 机器人怎么选？

点击机器人名称查看配置示例和检查方法。已有机器人可以直接打开对应的官网指南。

| 机器人 | 适合做什么 | 详细步骤 | Telegram |
| --- | --- | --- | --- |
| [双向机器人](guides/telegram-customer-service-bot.md) | 多人客服、私聊转接、客服群引用回复 | [官网指南](https://krgbot.com/bots/twoway/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=customer-service) · [多语言手册](https://github.com/mbotj/telegram-two-way-bot-guide) | [创建](https://t.me/KRGBOT?start=create_twoway--github) |
| [群管机器人](guides/telegram-group-moderation-bot.md) | 入群验证、防广告、反刷屏、群公告 | [官网指南](https://krgbot.com/bots/community/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=group-moderation) · [多语言手册](https://github.com/mbotj/telegram-group-moderation-bot-guide) | [创建](https://t.me/KRGBOT?start=create_community--github) |
| [全能机器人](guides/telegram-all-in-one-bot.md) | 客服协作、群管理、团队记账、抽奖和频道运营 | [官网指南](https://krgbot.com/bots/support/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=all-in-one) · [多语言手册](https://github.com/mbotj/telegram-all-in-one-bot-guide) | [创建](https://t.me/KRGBOT?start=create_support--github) |
| [记账机器人](guides/telegram-bookkeeping-bot.md) | 群记账、收支明细、按姓名查账、账单导出 | [官网指南](https://krgbot.com/bots/bookkeeping/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=bookkeeping) · [多语言手册](https://github.com/mbotj/telegram-bookkeeping-bot-guide) | [创建](https://t.me/KRGBOT?start=create_bookkeeping--github) |
| [供需机器人](guides/telegram-listings-bot.md) | 供需信息发布、自助投稿、审核、频道投递 | [官网指南](https://krgbot.com/bots/supply/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=listings) · [多语言手册](https://github.com/mbotj/telegram-supply-bot-guide) | [创建](https://t.me/KRGBOT?start=create_supply--github) |
| [专群机器人](guides/telegram-business-groups-bot.md) | 业务组、专群改名、地址图片、人员分工 | [官网指南](https://krgbot.com/yiitd/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=business-groups) · [多语言手册](https://github.com/mbotj/telegram-dedicated-group-bot-guide) | [创建](https://t.me/KRGBOT?start=create_yiitd--github) |
| [报备机器人](guides/telegram-order-tracking-bot.md) | 订单报备、群额度、双方确认和进度跟踪 | [官网指南](https://krgbot.com/bots/filing/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=order-tracking) · [多语言手册](https://github.com/mbotj/telegram-filing-bot-guide) | [创建](https://t.me/KRGBOT?start=create_filing--github) |
| [验群机器人](guides/telegram-group-verification-bot.md) | 群资料核验、认证卡片、官方联系方式、欢迎预设 | [官网指南](https://krgbot.com/bots/groupguard/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=group-verification) · [多语言手册](https://github.com/mbotj/telegram-group-verification-bot-guide) | [创建](https://t.me/KRGBOT?start=create_groupguard--github) |
| [发卡机器人](guides/telegram-digital-delivery-bot.md) | 自动发卡、数字商品、库存管理、订单交付 | [官网指南](https://krgbot.com/bots/card_shop/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=digital-delivery) · [多语言手册](https://github.com/mbotj/telegram-card-shop-bot-guide) | [创建](https://t.me/KRGBOT?start=create_card_shop--github) |
| [通知机器人](guides/telegram-check-in-bot.md) | 邀请亲友接收消息、手动报平安、超时发送通知 | [官网指南](https://krgbot.com/bots/notify/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=notify) · [倒计时示例](guides/telegram-check-in-bot.md#什么时候会发出通知) | [创建](https://t.me/KRGBOT?start=create_notify--github) |

**群管和验群怎么选？** 要拦截广告、验证新人，选群管。要让成员核对群名、图片和官方联系方式，选验群。

**双向和全能怎么选？** 只需要多人客服，先用双向。客服团队还要管群、记账、运营频道，再考虑全能。

## 报备、记账和发卡怎么选？

- 需要按订单号核对双方确认进度，选**报备机器人**。
- 想按姓名或备注查群收支，选**记账机器人**。
- 需要按商品规格管理库存、核对订单交付，选**发卡机器人**。

## 第一次免费创建 Telegram 机器人

1. 打开 [@KRGBOT](https://t.me/KRGBOT?start=ref_github)，发送 `/start`，点「创建机器人」并选择类型。
2. 查看该类型的免费名额和套餐说明。有名额时选择「免费套餐」，按提示进入 Telegram 原生创建。
3. 填写显示名称和唯一用户名。例如，显示名称可以是「小店客服」，用户名在 `bot` 前填自己的前缀。
4. 回到「我的机器人」核对用户名和运行状态，用另一个账号发送 `/start`，再按上表中的示例测试具体功能。

免费名额按账号和机器人类型分别计算，免费版带平台广告。显示名额已用完时，先在「我的机器人」查看同类型实例。可用名额与价格以创建时的确认页为准。

[免费克隆和用户名填写说明](https://krgbot.com/tutorials/telegram-bot-free?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=free) · [已有机器人如何接入](https://krgbot.com/tutorials?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=tutorials)

## 常见问题

- [Telegram 机器人不回复怎么办？](https://krgbot.com/tutorials/telegram-bot-not-responding?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=troubleshooting) 先确认用户名和运行状态，再区分私聊无响应还是只有群里无响应。
- [群机器人需要哪些管理员权限？](https://krgbot.com/tutorials/telegram-group-permissions?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=permissions) 按实际用途授权，删除消息、限制成员和修改群资料各有对应权限。
- [Telegram 群如何防广告？](https://krgbot.com/tutorials/telegram-group-anti-spam?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=moderation) 先在测试群分别验证普通消息和测试关键词。
- [多人怎么接待同一位客户？](https://krgbot.com/tutorials/telegram-customer-service?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=service) 先确定客服群接待模式，再测试引用回复。

> 请勿在 GitHub、群聊或求助截图中公开机器人 Token、管理密钥、客户信息或商品卡密。本仓库只提供 KRG BOT 产品使用文档。

[官方频道](https://t.me/KrgNova) · [官方群组](https://t.me/KRGClub) · [商务合作](https://t.me/duyuesheng)


[星轨精选 · 使用指南](flowkit/guides.md)
