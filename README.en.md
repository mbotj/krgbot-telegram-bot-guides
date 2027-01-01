# KRG BOT · Telegram bot guides

[简体中文](README.md) · [繁體中文（香港）](languages/zh-HK.md) · [繁體中文（台灣）](languages/zh-TW.md) · **English** · [Русский](languages/ru.md) · [Tiếng Việt](languages/vi.md) · [ไทย](languages/th.md) · [Bahasa Indonesia](languages/id.md) · [日本語](languages/ja.md) · [한국어](languages/ko.md) · [Español](languages/es.md) · [Français](languages/fr.md) · [Português](languages/pt.md) · [Türkçe](languages/tr.md) · [العربية](languages/ar.md) · [हिन्दी](languages/hi.md)

[简体中文](README.md) · [Website](https://krgbot.com/intl/en?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=english) · [Create a bot](https://t.me/KRGBOT?start=ref_github) · [Plans](https://krgbot.com/pricing?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=english)

Set up a Telegram bot without writing code. Choose a task, configure your bot in Telegram or the web dashboard, then test it in a private chat or a separate group.

**Try one task first.** Open the bot in Telegram and press Start. Review the selected product and any plan terms before confirming. [Set up a support inbox](https://t.me/KRGBOT?start=create_twoway--github) · [Test a group join request](https://t.me/KRGBOT?start=create_community--github) · [Set a check-in timer](https://t.me/KRGBOT?start=create_notify--github)

## Telegram group moderation bot or all-in-one bot?

[Group moderation bot](https://krgbot.com/intl/en/bots/community?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=en_community_compare) — For spam prevention, start with the moderation bot. Let a regular member complete verification, then compare a harmless message with one containing a test keyword.

[Universal bot](https://krgbot.com/intl/en/bots/support?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=en_support_compare) — Choose the all-in-one bot if the same team also handles support, bookkeeping or channel posts. Test a private question and reply with two accounts before granting other permissions.

## [Why didn’t the customer get my reply?](https://krgbot.com/intl/en/bots/twoway/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_help&utm_content=en_twoway#reply-diagnosis)

Use a second account to send `/start`, then send a separate question. In the support group, reply to that specific message. Only the account that asked should receive a single reply.

## [Can’t post after verifying?](https://krgbot.com/intl/en/bots/community/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_help&utm_content=en_community#join-verification)

Complete verification as a regular member in a test group. Send a normal message before trying a filter keyword. If the first message won’t send, check posting permissions first.

## Create your first bot

1. Open [@KRGBOT](https://t.me/KRGBOT?start=ref_github), send `/start`, and choose the type of bot you need.
2. Check your available slots. The free plan includes platform ads and slots are counted separately for each type.
3. Select Telegram’s native creation option when available. Choose a display name and a unique username ending in `bot`.
4. Check the bot’s status under My Bots and use a second account to try the relevant test below.

## Choose a bot and test it

### Customer Service Bot

Route private messages to a support team. Send a real question after `/start`. Reply to the forwarded message in the correct chat or customer topic and check that the sender gets one reply.

[Setup notes](guides/telegram-customer-service-bot.md) · [Product](https://krgbot.com/intl/en/bots/twoway?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=customer-service_en) · [Full guide](https://krgbot.com/intl/en/bots/twoway/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=customer-service_en) · [User guide](https://github.com/mbotj/telegram-two-way-bot-guide/blob/main/languages/en.md) · [Start setup in Telegram](https://t.me/KRGBOT?start=create_twoway--github)

### Group Moderation Bot

Verify new members and filter spam. Use a test supergroup. Verify that an ordinary member can speak after verification and that only the test keyword triggers moderation.

[Setup notes](guides/telegram-group-moderation-bot.md) · [Product](https://krgbot.com/intl/en/bots/community?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=group-moderation_en) · [Full guide](https://krgbot.com/intl/en/bots/community/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=group-moderation_en) · [User guide](https://github.com/mbotj/telegram-group-moderation-bot-guide/blob/main/languages/en.md) · [Start setup in Telegram](https://t.me/KRGBOT?start=create_community--github)

### All-in-One Telegram Bot

Combine support, moderation, ledgers and channel posts. Enable one module at a time. Give a teammate access to support, verify a test reply and check their role before adding channel or ledger duties.

[Setup notes](guides/telegram-all-in-one-bot.md) · [Product](https://krgbot.com/intl/en/bots/support?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=all-in-one_en) · [Full guide](https://krgbot.com/intl/en/bots/support/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=all-in-one_en) · [User guide](https://github.com/mbotj/telegram-all-in-one-bot-guide/blob/main/languages/en.md) · [Start setup in Telegram](https://t.me/KRGBOT?start=create_support--github)

### Group Bookkeeping Bot

Track income and expenses in a group ledger. In a separate test ledger, check `/help` for the current commands. A sample income of 100 and an expense of 50 should produce two entries and a net change of 50.

[Setup notes](guides/telegram-bookkeeping-bot.md) · [Product](https://krgbot.com/intl/en/bots/bookkeeping?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=bookkeeping_en) · [Full guide](https://krgbot.com/intl/en/bots/bookkeeping/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=bookkeeping_en) · [User guide](https://github.com/mbotj/telegram-bookkeeping-bot-guide/blob/main/languages/en.md) · [Start setup in Telegram](https://t.me/KRGBOT?start=create_bookkeeping--github)

### Listings and Submissions Bot

Review submissions and publish approved listings. Check the destination ID before publishing. Contributors can use `/submission` to check review status. Approval and delivery are separate steps.

[Setup notes](guides/telegram-listings-bot.md) · [Product](https://krgbot.com/intl/en/bots/supply?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=listings_en) · [Full guide](https://krgbot.com/intl/en/bots/supply/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=listings_en) · [User guide](https://github.com/mbotj/telegram-supply-bot-guide/blob/main/languages/en.md) · [Start setup in Telegram](https://t.me/KRGBOT?start=create_supply--github)

### Business Group Bot

Manage business groups, templates and roles. Use a dedicated test group before changing a shared template. Send the group name command and the new name as two lines of one message.

[Setup notes](guides/telegram-business-groups-bot.md) · [Product](https://krgbot.com/intl/en/yiitd?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=business-groups_en) · [Full guide](https://krgbot.com/intl/en/yiitd/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=business-groups_en) · [User guide](https://github.com/mbotj/telegram-dedicated-group-bot-guide/blob/main/languages/en.md) · [Start setup in Telegram](https://t.me/KRGBOT?start=create_yiitd--github)

### Order Tracking Bot

Track order status and confirmations from both parties. Check the numeric user ID, currency and available limit in the preview. A request to close an order still needs confirmation. This tool records activity and does not hold or transfer funds.

[Setup notes](guides/telegram-order-tracking-bot.md) · [Product](https://krgbot.com/intl/en/bots/filing?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=order-tracking_en) · [Full guide](https://krgbot.com/intl/en/bots/filing/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=order-tracking_en) · [User guide](https://github.com/mbotj/telegram-filing-bot-guide/blob/main/languages/en.md) · [Start setup in Telegram](https://t.me/KRGBOT?start=create_filing--github)

### Group Verification Bot

Verify group details and display official contacts. Compare the displayed group card with the registered group ID and contact details. For new-member challenges, choose the Group Moderation Bot instead.

[Setup notes](guides/telegram-group-verification-bot.md) · [Product](https://krgbot.com/intl/en/bots/groupguard?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=group-verification_en) · [Full guide](https://krgbot.com/intl/en/bots/groupguard/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=group-verification_en) · [User guide](https://github.com/mbotj/telegram-group-verification-bot-guide/blob/main/languages/en.md) · [Start setup in Telegram](https://t.me/KRGBOT?start=create_groupguard--github)

### Digital Delivery Bot

Manage a storefront and deliver digital goods. Compare the storefront with the merchant dashboard from a buyer account. Check stock, price and delivery method. Previewing an item does not test payment or delivery.

[Setup notes](guides/telegram-digital-delivery-bot.md) · [Product](https://krgbot.com/intl/en/bots/card_shop?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=digital-delivery_en) · [Full guide](https://krgbot.com/intl/en/bots/card_shop/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=digital-delivery_en) · [User guide](https://github.com/mbotj/telegram-card-shop-bot-guide/blob/main/languages/en.md) · [Start setup in Telegram](https://t.me/KRGBOT?start=create_card_shop--github)

### Check-in Notification Bot

Invite a trusted contact privately and wait for them to accept. Set a timer and agree on a test message. If you start a two-hour timer at 9:00 and tap “I'm safe” at 10:30, the new deadline is 12:30. Sending `/start` alone leaves the deadline unchanged. A check-in resets **all active timers**. Keep a separate way to reach your contact in case delivery fails.

[Product](https://krgbot.com/intl/en/bots/notify?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=en_notify) · [Set up a check-in](https://krgbot.com/intl/en/bots/notify/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=en_notify_steps#consent) · [Check delivery](https://krgbot.com/intl/en/bots/notify/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_help&utm_content=en_notify_delivery#delivery) · [Start setup in Telegram](https://t.me/KRGBOT?start=create_notify--github)

Never post a bot token, management key, customer data or inventory codes on GitHub. This repository contains user documentation only.

[Official channel](https://t.me/KrgNova) · [Community](https://t.me/KRGClub) · [Business inquiries](https://t.me/duyuesheng)
