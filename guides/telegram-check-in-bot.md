# Telegram 通知机器人怎么设置报平安和超时提醒？

出门前可以和亲友约定一个时间。你在时限内点「我很安全」，倒计时重新开始。如果倒计时结束，机器人会向这条通知选定的收信人发送一次预先写好的消息。

[查看通知机器人](https://krgbot.com/bots/notify?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=notify_intro) · [分步操作](https://krgbot.com/bots/notify/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=notify_steps) · [返回选型表](../README.md)

## 可以免费创建吗？

每个账号有一个通知机器人的免费名额，免费版带平台广告。已有实例可以从「我的机器人」进入。需要再创建一台时，先查看[通知机器人套餐与免费名额](https://krgbot.com/bots/notify/plans?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=notify_plans)，可用套餐和价格以创建时的确认页为准。

## 第一次设置

1. 在 Telegram [创建通知机器人](https://t.me/KRGBOT?start=create_notify--github)，或在「我的机器人」找到已有实例。私聊自己的机器人并发送 `/start`。
2. 点「邀请收信人」，私下把一次性链接交给对方。链接 24 小时内有效。等对方同意接收，再核对 Telegram 数字 ID。
3. 点「新建通知」，选好收信人，依次输入天、小时、分钟，中间用空格分开。比如 `2 0 30` 表示两天零三十分钟。
4. 写好消息，确认收信人、内容和时限后再开始计时。第一次演练可以写「这是一条约好的测试消息，收到后请告诉我」。发送中的消息无法撤回。

## 什么时候会发出通知？

假设只启用一条时限为 2 小时的通知，全程使用同一时区。

| 时间 | 操作 | 预计到期时间 |
| --- | --- | --- |
| 09:00 | 确认并开始计时 | 11:00 |
| 10:00 | 打开后台或发送 `/start` | 仍为 11:00 |
| 10:30 | 点「我很安全」 | 延至 12:30 |
| 12:30 | 期间未再报平安 | 到期后检查投递状态 |

**同时开了几条通知时，点一次「我很安全」会重置全部已启用的倒计时。** 各条通知仍按自己的时限计时。演练前先核对现有通知，避免影响原有安排。

## 收信人没有收到怎么办？

| 现象 | 排查步骤 |
| --- | --- |
| 找不到收信人 | [检查邀请](https://krgbot.com/bots/notify/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_help&utm_content=notify_consent#consent)是否过期、已使用或尚未同意 |
| 预计时间到了，倒计时还在走 | 核对[输入的时限](https://krgbot.com/bots/notify/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_help&utm_content=notify_delay#delay)和上次点击「我很安全」的时间 |
| 已经到期，对方说没收到 | 先看[投递状态](https://krgbot.com/bots/notify/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_help&utm_content=notify_delivery#delivery)，通过其他渠道确认对方是否屏蔽了机器人 |

网络中断或屏蔽可能导致消息无法送达。请保留其他联系方式。不要公开邀请链接、收信人资料或私人消息。

[English check-in guide](https://krgbot.com/intl/en/bots/notify/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=notify_en) · [星轨使用指南](https://yimadui.com/guide/krg-notify-guide?utm_source=github&utm_medium=referral&utm_campaign=krgbot_guides)
