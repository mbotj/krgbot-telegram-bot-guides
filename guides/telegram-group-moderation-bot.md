# Telegram 群管机器人 · 入群验证与防广告

[KRG BOT 产品目录](../README.md) · [官网介绍](https://krgbot.com/bots/community?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=group-moderation) · [操作指南](https://krgbot.com/bots/community/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=group-moderation) · [套餐价格](https://krgbot.com/bots/community/plans?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=group-moderation)

## Telegram 群怎么拦截广告，又不误删正常聊天？

入群验证管的是新人能否发言，关键词过滤管的是发出的内容。把两种规则分开测试，容易查出是哪一步出了问题。

## 第一次配置

[在 Telegram 创建群管机器人](https://t.me/KRGBOT?start=create_community--github)，点「开始」后核对类型。若只看到主菜单，选择「创建机器人 → 群管机器人」。已有实例可以从「我的机器人」进入，先核对用户名和运行状态。

1. 在自己的测试超级群中把机器人设为管理员。按需授予「限制成员」和「删除消息」权限。
2. 私聊机器人发送 `/admin`，打开「群组管理」，按群 ID 选中测试群，进入「检查 → 检查群与权限」后启用群管理。
3. 先让普通成员完成验证并正常发言。再设置一个独特的测试词，分别发送普通消息和含测试词的消息。

## 如何确认设置生效？

正常消息保留，命中测试词的消息按规则处理。只能警告却无法删帖时，核对本群的删除消息权限。

## 入群验证、删广告和禁言分别需要什么权限？

| 测试任务 | 检查方式 | 如果没有生效 |
| --- | --- | --- |
| 新成员验证 | 用非管理员账号加入测试超级群，完成验证后发言 | 核对群 ID、入群验证开关和「限制成员」权限 |
| 关键词过滤 | 添加仅用于测试的词 `春风测试推广`，先发「今天有春风」，再发完整测试词 | 核对规则是否启用、匹配方式和触发身份 |
| 自动删除 | 将测试规则的处理动作设为删除，查看目标消息及处理记录 | 核对「删除消息」权限，只有警告动作时不会自动删帖 |
| 反刷屏 | 在测试群按配置的时间窗口与条数测试 | 检查测试账号是否豁免，按设置的处理动作核对结果 |

完成后停用测试规则。先在一个群里核验正常成员能聊天，再推广到其他群。

### 群管机器人与验群机器人有什么区别？

要审核入群、防广告或限制刷屏，使用群管。要让成员核对登记过的群资料和官方联系方式，查看[验群机器人](telegram-group-verification-bot.md)。团队还要接待私聊、管理账本或频道时，查看[全能机器人](telegram-all-in-one-bot.md)。

[查看群管机器人完整操作指南](https://krgbot.com/bots/community/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=group-moderation) · [入群验证与防广告教程](https://krgbot.com/tutorials/telegram-group-anti-spam?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=group-moderation)

## Group Moderation Bot

Verify new members and filter spam. Use a test supergroup. Verify that an ordinary member can speak after verification and that only the test keyword triggers moderation.

[All bot guides in English](../README.en.md) · [KRG BOT](https://krgbot.com/?utm_source=github&utm_medium=referral&utm_campaign=krgbot_guide)
