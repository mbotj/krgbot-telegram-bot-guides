# 创建 Telegram 机器人后，怎样确认它真的能用？

先找一个私密测试群或一位同意配合的同事。点开下面的入口会进入 KRG 的创建流程。创建完成后，记下新机器人的用户名，接下来的测试都在自己的机器人里做。

## 客服回复会不会串到另一个会话？

[创建双向客服机器人](https://t.me/KRGBOT?start=create_twoway--github) · [客服接待设置](https://krgbot.com/tutorials/telegram-customer-service?utm_source=github&utm_medium=referral&utm_campaign=first_test)

1. 让甲和乙各自私聊你的机器人，分别发「蓝色 17」和「绿色 28」。
2. 在客服群引用甲的消息回复「请确认 17」。如果使用话题模式，先进入甲的话题。
3. 请两人分别检查私聊。甲应收到回复，乙不应收到。再交换顺序测试一次。

如果两人都没有收到，请先核对接待群和机器人用户名，再看[双向接待排查](telegram-customer-service-bot.md)。

## 群管会不会误拦正常提问？

[创建群管机器人](https://t.me/KRGBOT?start=create_community--github) · [入群验证和防广告设置](https://krgbot.com/bots/community/guide?utm_source=github&utm_medium=referral&utm_campaign=first_test)

用普通成员账号完成入群验证，先发「这周活动在哪里报名？」。然后在测试群临时添加一条只匹配「测试拦截词702」的规则，分别发送完整测试词和「测试问题702」。检查命中结果是否符合你的设置。测试后移除这条临时规则。

如果验证通过后两条正常问题也发不出去，先[核对群权限](https://krgbot.com/tutorials/telegram-group-permissions?utm_source=github&utm_medium=referral&utm_campaign=first_test)。

## 发卡店铺显示缺货，该查哪一栏？

[创建发卡机器人](https://t.me/KRGBOT?start=create_card_shop--github) · [商品规格和库存指南](https://krgbot.com/bots/card_shop/guide?utm_source=github&utm_medium=referral&utm_campaign=first_test)

在测试店铺建立「月版」和「年版」两个规格，只给月版导入测试库存。从买家视角依次选年版和月版，对照后台的可售数量。两个规格都显示缺货时，先检查商品是否上架、有效导入行数和库存归属。检查展示时无需付款。

## 报平安倒计时有没有重置？

[创建通知机器人](https://t.me/KRGBOT?start=create_notify--github) · [通知与收信人指南](https://krgbot.com/bots/notify/guide?utm_source=github&utm_medium=referral&utm_campaign=first_test)

只启用一条约好的测试通知。假设 14:00 开始两小时倒计时，14:30 点「我很安全」，下一次到期时间应为 16:30。打开聊天或发送 /start 不会重置。核对后暂停测试通知，避免打扰收信人。紧急联络请另备可靠渠道。

[返回十款机器人选型表](../README.md) · [核对免费名额和创建条件](https://krgbot.com/tutorials/telegram-bot-free?utm_source=github&utm_medium=referral&utm_campaign=first_test)
