# Telegram 全能机器人 · 客服协作与群管理

[KRG BOT 产品目录](../README.md) · [官网介绍](https://krgbot.com/bots/support?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=all-in-one) · [操作指南](https://krgbot.com/bots/support/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=all-in-one) · [套餐价格](https://krgbot.com/bots/support/plans?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=all-in-one)

## 什么时候需要把客服和群运营放在一起？

同一支团队既接待咨询，又要管理群组、审核账目或发布频道消息时，可以用一台全能机器人。只需要收发私聊时，双向机器人更容易上手。

## 第一次配置

[在 Telegram 创建全能机器人](https://t.me/KRGBOT?start=create_support--github)，点「开始」后核对类型。若只看到主菜单，选择「创建机器人 → 全能机器人」。已有实例可以从「我的机器人」进入，先核对用户名和运行状态。

1. 所有者私聊发送 `/admin`，确认已经启用的模块。先从客服接待开始。
2. 为一名同事开通接待权限，用测试账号发送一条咨询，让同事领取并回复。
3. 用同事账号检查能看到的菜单。需要频道运营时，再单独绑定测试频道，预览第一条帖子。

## 如何确认设置生效？

测试咨询能得到回复，接待成员只有所需权限。看不到某个模块时，先核对启用状态和角色授权。

## 一个 Telegram 机器人如何同时处理客服、群管理和记账？

例如，一个社群有两位客服、一位群管理员和一位记账员。所有者可以先在测试群接入客服，再按工作内容分配权限。先查看当前实例已启用的模块。

| 谁来试 | 第一次做什么 | 怎样判断成功 |
| --- | --- | --- |
| 客服 | 用另一个账号发送「咨询甲」，在客服群引用对应通知回复 | 提问账号只收到一次回复，其他会话没有串消息 |
| 群管理员 | 在已授权的测试群启用一个测试关键词 | 普通聊天保留，只有测试词触发规则 |
| 记账员 | 打开测试账本，核对可见范围和审核权限 | 只能查看授权账本，不必写入正式账目 |
| 频道运营 | 选择测试频道并预览帖子，停在发布之前 | 预览中目标和内容正确，草稿没有被发布 |

在话题群接待时，先核对管理话题权限。只需要群内防广告时，查看[群管机器人配置表](telegram-group-moderation-bot.md)。只需要转接客户私聊时，查看[双向机器人](telegram-customer-service-bot.md)。

[查看全能机器人完整操作指南](https://krgbot.com/bots/support/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=all-in-one)

## All-in-One Telegram Bot

Combine support, moderation, ledgers and channel posts. Enable one module at a time. Give a teammate access to support, verify a test reply and check their role before adding channel or ledger duties.

[All bot guides in English](../README.en.md) · [KRG BOT](https://krgbot.com/?utm_source=github&utm_medium=referral&utm_campaign=krgbot_guide)
