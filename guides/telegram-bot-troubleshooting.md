# Telegram 机器人不回复、群里不能发言怎么办？｜KRG BOT

先判断消息停在哪一步。用普通测试账号私聊**自己创建的机器人**，发送 `/start`，再发一条不含个人信息的短消息。记下发送时间、聊天位置和收到的回复。

- **私聊没有启动菜单**　打开 [@KRGBOT](https://t.me/KRGBOT?start=ref_github) 的「我的机器人」，核对用户名和运行状态。若显示待启动，先查看页面提示。[检查机器人为什么不回复](https://krgbot.com/tutorials/telegram-bot-not-responding?utm_source=github&utm_medium=referral&utm_campaign=krgbot_guide)
- **有菜单，但客服没收到咨询**　先看下方的双向机器人测试。启动消息和普通咨询要分开验证。
- **只有群内操作无效**　核对群 ID、操作人的角色，以及机器人执行该操作所需的权限。测试规则请用单独的测试群。

## 双向机器人能收到私聊，为什么客户看不见客服的回复？

用两个测试账号分别发送「查询配送 A」和「查询库存 B」。客服只回复 A，内容用「收到 A」。这样既能查到漏回，也能发现串话。

| 接待方式 | 在哪里回复 | 正确结果 |
| --- | --- | --- |
| 未绑定客服群 | 所有者私聊里引用 A 的咨询通知 | A 收到一次，B 没收到 |
| 普通客服群 | 在群里引用 A 对应的消息 | 回复回到 A 的私聊 |
| 话题客服群 | 进入 A 对应的话题回复 | B 的话题中没有 A 的回复 |

若客服端根本没有 A 的消息，先检查绑定的是哪个群。若已经看到 A 的消息，先核对引用对象或话题，再查会话记录，避免连续补发。

[查看双向机器人接待模式](https://krgbot.com/bots/twoway?utm_source=github&utm_medium=referral&utm_campaign=krgbot_guide) · [按步骤定位回复失败](https://krgbot.com/bots/twoway/guide?utm_source=github&utm_medium=referral&utm_campaign=krgbot_guide#reply-diagnosis)

## 群管机器人验证通过后不能发言，或者广告删不掉？

在测试群中分开检查「谁能发言」和「哪条消息会被删除」。选一个普通成员账号，设置只用于演练的测试词 `示例拦截731`，动作选删除。

1. 通过入群验证后发「今天开会吗」。若仍然无法发送，检查群默认发言权限、该成员的限制状态，以及机器人能否限制成员。
2. 普通消息能发出后，单独发测试词。若消息仍在，检查规则所属群、启用状态、匹配方式和删除消息权限。
3. 再发「明天开会吗」。两条正常消息都应保留。记录结果后撤掉演练规则。

[查看群管机器人功能](https://krgbot.com/bots/community?utm_source=github&utm_medium=referral&utm_campaign=krgbot_guide) · [设置入群验证](https://krgbot.com/bots/community/guide?utm_source=github&utm_medium=referral&utm_campaign=krgbot_guide#join-verification) · [检查群规则](https://krgbot.com/bots/community/guide?utm_source=github&utm_medium=referral&utm_campaign=krgbot_guide#group-rule-check)

## 专群机器人改名没反应，其他群也会跟着变吗？

先区分单群操作和业务组共享设置。在一个独立测试群里记下原群名，确认机器人有修改群资料的权限。由有权限的管理员在目标群里**一次发送**下面两行。

```text
设置群名称
交接演练一群
```

核对改名的是预期群，再按同样格式恢复原名。若还要改欢迎语或地址图片，先核对业务组关联了哪些群。交班时逐群记录「原内容、预期内容、复核人」，避免只检查一个群就判断整组生效。

[查看专群机器人](https://krgbot.com/yiitd?utm_source=github&utm_medium=referral&utm_campaign=krgbot_guide) · [核对业务组](https://krgbot.com/yiitd/guide?utm_source=github&utm_medium=referral&utm_campaign=krgbot_guide#business-group) · [检查群消息](https://krgbot.com/yiitd/guide?utm_source=github&utm_medium=referral&utm_campaign=krgbot_guide#yiitd-messages)

## 其他七种常见情况

| 现象 | 先检查什么 | 具体步骤 |
| --- | --- | --- |
| 全能机器人所有者能接待，同事看不到咨询 | 用同事自己的账号核对客服模块和接待权限，避免直接授予全部管理权限 | [客服接待](https://krgbot.com/bots/support/guide?utm_source=github&utm_medium=referral&utm_campaign=krgbot_guide#support-daily-guide) |
| 验群机器人卡片上的联系方式过期 | 对照登记的群 ID 和官方联系方式，更新后从普通成员视角重新查看 | [验群卡片](https://krgbot.com/bots/groupguard/guide?utm_source=github&utm_medium=referral&utm_campaign=krgbot_guide#certificate) |
| 供需机器人投稿审核通过，频道却没显示 | 核对目标频道 ID、发布时间和投递记录，先别重复投稿 | [发布目标](https://krgbot.com/bots/supply/guide?utm_source=github&utm_medium=referral&utm_campaign=krgbot_guide#supply-targets) |
| 记账机器人查不到一笔收支 | 先按日期和所在群查，再加姓名或备注筛选，确认是否已有记录后再处理 | [查询账本](https://krgbot.com/bots/bookkeeping/guide?utm_source=github&utm_medium=referral&utm_campaign=krgbot_guide#query-ledger) |
| 报备机器人订单还在等待确认 | 核对订单编号、双方身份和当前确认进度，避免重复提交 | [报备状态](https://krgbot.com/bots/filing/guide?utm_source=github&utm_medium=referral&utm_campaign=krgbot_guide#filing-status) |
| 发卡机器人显示有货，某个规格却不能下单 | 核对具体规格、上架状态和可用库存，检查时停在下单确认前 | [商品与规格](https://krgbot.com/bots/card_shop/guide?utm_source=github&utm_medium=referral&utm_campaign=krgbot_guide#shop-setup) |
| 通知机器人倒计时没有重置 | 普通聊天和发送 /start 不会重置计时。核对上次点击「我很安全」的时间 | [报平安与超时提醒](telegram-check-in-bot.md) |

## 记录排查结果

可复制这一行给接班同事填写。请用代号代替客户姓名，不要公开 Token、管理密钥、卡密或真实订单截图。

> 时间和时区 ____ ｜ 产品 ____ ｜ 私聊或测试群 ____ ｜ 使用角色 ____ ｜ 操作 ____ ｜ 预期 ____ ｜ 实际 ____ ｜ 是否已还原 ____

[返回 KRG BOT 产品目录与多语言手册](../README.md)
