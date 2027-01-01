# Telegram 记账机器人 · 群记账与收支明细

[KRG BOT 产品目录](../README.md) · [官网介绍](https://krgbot.com/bots/bookkeeping?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=bookkeeping) · [操作指南](https://krgbot.com/bots/bookkeeping/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=bookkeeping) · [套餐价格](https://krgbot.com/bots/bookkeeping/plans?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=bookkeeping)

## 如何在 Telegram 群里记一笔收入和支出？

按群记录收支，可以给每笔账加备注，再按日期或姓名核对。下面的操作会写入账本，请只在独立测试群使用。

## 第一次配置

[在 Telegram 创建记账机器人](https://t.me/KRGBOT?start=create_bookkeeping--github)，点「开始」后核对类型。若只看到主菜单，选择「创建机器人 → 记账机器人」。已有实例可以从「我的机器人」进入，先核对用户名和运行状态。

1. 由所有者或授权操作人发送「开始记账」。用 `/help` 查看本群口令，如有自定义，以当前设置为准。
2. 按默认指令，分两条消息发送 `+100#货款` 和 `-50#运费`。
3. 用「查账」查看当日明细，逐条核对收支方向、金额和备注。

## 如何确认设置生效？

新增收入 100 和支出 50，两笔合计净增加 50。没有回执时先查账，避免重复录入。

[查看记账机器人完整操作指南](https://krgbot.com/bots/bookkeeping/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=bookkeeping)

## Group Bookkeeping Bot

Track income and expenses in a group ledger. In a separate test ledger, check `/help` for the current commands. A sample income of 100 and an expense of 50 should produce two entries and a net change of 50.

[All bot guides in English](../README.en.md) · [KRG BOT](https://krgbot.com/?utm_source=github&utm_medium=referral&utm_campaign=krgbot_guide)
