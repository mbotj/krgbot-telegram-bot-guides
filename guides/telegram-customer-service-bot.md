# Telegram 双向机器人 · 多人客服与私聊转接

[KRG BOT 产品目录](../README.md) · [官网介绍](https://krgbot.com/bots/twoway?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=customer-service) · [操作指南](https://krgbot.com/bots/twoway/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=customer-service) · [套餐价格](https://krgbot.com/bots/twoway/plans?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=customer-service)

## 如何让多个客服回复同一个 Telegram 私聊入口？

客户只需私聊一个机器人。个人接待时，所有者可以直接引用通知回复。团队接待时，把咨询转到客服群或分配到客户话题。

## 第一次配置

[在 Telegram 创建双向机器人](https://t.me/KRGBOT?start=create_twoway--github)，点「开始」后核对类型。若只看到主菜单，选择「创建机器人 → 双向机器人」。已有实例可以从「我的机器人」进入，先核对用户名和运行状态。

1. 所有者私聊自己的机器人，发送 `/admin`，查看「客服群设置」。未绑定客服群时，先在所有者私聊里测试。
2. 用另一个账号发送 `/start`，再单独发送「我想了解配送时间」。只发送启动指令无法验证转接。
3. 在接待端引用这条咨询回复「今天发货」。如果用了话题模式，先进入这位客户的话题。

## 如何确认设置生效？

客户只收到一次回复，网页收件箱能找到对应会话。没有收到时先查会话记录，再检查客服群发言权限。

[查看双向机器人完整操作指南](https://krgbot.com/bots/twoway/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=customer-service) · [多人接待教程](https://krgbot.com/tutorials/telegram-customer-service?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=customer-service)

## Customer Service Bot

Route private messages to a support team. Send a real question after `/start`. Reply to the forwarded message in the correct chat or customer topic and check that the sender gets one reply.

[All bot guides in English](../README.en.md) · [KRG BOT](https://krgbot.com/?utm_source=github&utm_medium=referral&utm_campaign=krgbot_guide)
