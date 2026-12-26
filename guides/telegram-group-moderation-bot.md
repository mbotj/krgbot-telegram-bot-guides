# Telegram 群管机器人 · 入群验证与防广告

[KRG BOT 产品目录](../README.md) · [官网介绍](https://krgbot.com/bots/community?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=group-moderation) · [操作指南](https://krgbot.com/bots/community/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=group-moderation) · [套餐价格](https://krgbot.com/bots/community/plans?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=group-moderation)

## Telegram 群怎么拦截广告，又不误删正常聊天？

入群验证管的是新人能否发言，关键词过滤管的是发出的内容。把两种规则分开测试，容易查出是哪一步出了问题。

## 第一次配置

打开 [@KRGBOT](https://t.me/KRGBOT)，选择「创建机器人 → 群管机器人」。已有实例可以从「我的机器人」进入，先核对用户名和运行状态。

1. 在自己的测试超级群中把机器人设为管理员。按需授予「限制成员」和「删除消息」权限。
2. 私聊机器人发送 `/admin`，打开「群组管理」，按群 ID 选中测试群，进入「检查 → 检查群与权限」后启用群管理。
3. 先让普通成员完成验证并正常发言。再设置一个独特的测试词，分别发送普通消息和含测试词的消息。

## 如何确认设置生效？

正常消息保留，命中测试词的消息按规则处理。只能警告却无法删帖时，核对本群的删除消息权限。

[查看群管机器人完整操作指南](https://krgbot.com/bots/community/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=group-moderation) · [入群验证与防广告教程](https://krgbot.com/tutorials/telegram-group-anti-spam?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=group-moderation)

## Group Moderation Bot

Verify new members and filter spam. Use a test supergroup. Verify that an ordinary member can speak after verification and that only the test keyword triggers moderation.

[All nine bots in English](../README.en.md) · [KRG BOT](https://krgbot.com/)
