# KRG BOT · 建立你的專屬 Telegram 機器人

[简体中文](../README.md) · [繁體中文（香港）](../languages/zh-HK.md) · **繁體中文（台灣）** · [English](../README.en.md) · [Русский](../languages/ru.md) · [Tiếng Việt](../languages/vi.md) · [ไทย](../languages/th.md) · [Bahasa Indonesia](../languages/id.md) · [日本語](../languages/ja.md) · [한국어](../languages/ko.md) · [Español](../languages/es.md) · [Français](../languages/fr.md) · [Português](../languages/pt.md) · [Türkçe](../languages/tr.md) · [العربية](../languages/ar.md) · [हिन्दी](../languages/hi.md)

[KRG BOT](https://krgbot.com/intl/zh-TW?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_home_product) · [建立機器人](https://t.me/KRGBOT?start=ref_github)

集中回覆客戶私訊、自動驗證新成員、記錄收支，收款後自動傳送卡號與密碼。

## Telegram 群管機器人和全能機器人怎麼選？

[群管機器人](https://krgbot.com/intl/zh-TW/bots/community?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_community_compare) — 想攔截群組廣告，先選群管機器人。請一般成員完成入群驗證，再分別傳送一般訊息和測試關鍵字，確認過濾結果。

[全能機器人](https://krgbot.com/intl/zh-TW/bots/support?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_support_compare) — 如果還要分派客服對話、核對團隊帳目或經營頻道，可以選全能機器人。先用兩個帳號測試收發訊息，再依職務設定權限。

## [客戶收不到回覆？](https://krgbot.com/intl/zh-TW/bots/twoway/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_help&utm_content=zh-TW_twoway#reply-diagnosis)

用另一個帳號傳送 `/start`，再另外傳一則詢問。到客服群組引用該訊息回覆，確認只有提問的帳號收到一次回覆。

## [新成員通過驗證後還是無法發言？](https://krgbot.com/intl/zh-TW/bots/community/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_help&utm_content=zh-TW_community#join-verification)

在測試群組用一般成員帳號完成驗證，先傳送普通訊息，再測試關鍵字。若第一則也無法送出，請先檢查發言權限。

## 機器人產品

### [雙向機器人](https://krgbot.com/intl/zh-TW/bots/twoway?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_twoway_product)

透過私聊、客服群和網頁工作臺接待客戶，集中管理雙向訊息、團隊權限、歡迎訊息與自定義鍵盤。每臺機器人獨立管理客戶和業務資料。

[操作指南](https://github.com/mbotj/telegram-two-way-bot-guide/blob/main/languages/zh-TW.md) · [接收並回覆第一條客戶訊息](https://krgbot.com/intl/zh-TW/bots/twoway/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_twoway_steps#replies)

客戶訊息與回覆：未繫結客服群時，所有者可在私聊中引用對應客戶通知回覆。繫結後可在普通群引用回覆，或在對應客戶話題回覆；網頁收件箱也可處理諮詢。

### [群管機器人](https://krgbot.com/intl/zh-TW/bots/community?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_community_product)

為 Telegram 群組設定入群驗證、歡迎語、關鍵詞過濾和禁言。將機器人新增為群管理員後，可以在 Telegram 私聊或網頁後台設定各群規則，並檢視群公告投遞結果。

[操作指南](https://github.com/mbotj/telegram-group-moderation-bot-guide/blob/main/languages/zh-TW.md) · [驗證群規則並排查誤攔截](https://krgbot.com/intl/zh-TW/bots/community/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_community_steps#group-rule-check)

群組接入與權限檢查。

### [全能機器人](https://krgbot.com/intl/zh-TW/bots/support?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_support_product)

將客戶服務、團隊記帳、免費抽獎、頻道與運營工具集中在一個機器人中，透過 Telegram 和專屬 Web 工作臺管理日常業務；各模組按實際啟用狀態與成員權限使用。

[操作指南](https://github.com/mbotj/telegram-all-in-one-bot-guide/blob/main/languages/zh-TW.md) · [綁定客服群和分配接待權限](https://krgbot.com/intl/zh-TW/bots/support/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_support_steps#team-support)

客戶私聊接待：接收客戶發來的諮詢，在關聯客服群或網頁收件箱跟進與回覆。

### [記帳機器人](https://krgbot.com/intl/zh-TW/bots/bookkeeping?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_bookkeeping_product)

在群內記錄收入、支出和姓名帳單，透過獨立網頁後台查詢帳本、管理權限與機器人設定。

[操作指南](https://github.com/mbotj/telegram-bookkeeping-bot-guide/blob/main/languages/zh-TW.md) · [按時間、姓名查詢帳單並導出](https://krgbot.com/intl/zh-TW/bots/bookkeeping/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_bookkeeping_steps#query-ledger)

收入、支出、姓名和備註記帳，支援計算後記帳。

### [供需機器人](https://krgbot.com/intl/zh-TW/bots/supply?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_supply_product)

透過 Telegram 自助釋出供需廣告，在專屬 Web 後台管理模板、規則、稽核、投遞及運營訊息；每個克隆實例獨立管理使用者和收款。

[操作指南](https://github.com/mbotj/telegram-supply-bot-guide/blob/main/languages/zh-TW.md) · [配置投稿模板、審核、價格和展示時間](https://krgbot.com/intl/zh-TW/bots/supply/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_supply_steps#supply-rules)

自助投稿：按釋出模板填寫正文，根據開關新增媒體與連結按鈕，預覽後提交。

### [專群機器人](https://krgbot.com/intl/zh-TW/yiitd?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_yiitd_product)

透過獨立 Telegram 機器人及專屬網頁工作臺，管理業務組、供需人員、交易確認和群訊息。

[操作指南](https://github.com/mbotj/telegram-dedicated-group-bot-guide/blob/main/languages/zh-TW.md) · [改群名、指定負責人和邀請成員](https://krgbot.com/intl/zh-TW/yiitd/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_yiitd_steps#yiitd-members)

業務組模板、地址、圖片與人員分工授權。

### [報備機器人](https://krgbot.com/intl/zh-TW/bots/filing?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_filing_product)

按群管理報備額度、人員和訂單，透過預覽釋出、客戶確認及雙方完成或取消記錄業務進度；額度只記帳，不託管或轉移資金。

[操作指南](https://github.com/mbotj/telegram-filing-bot-guide/blob/main/languages/zh-TW.md) · [填寫、預覽和發佈一筆報備](https://krgbot.com/intl/zh-TW/bots/filing/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_filing_steps#filing-order)

群資料與額度：設定群編號、幣種、結算方式、額度和啟停，檢視已佔用與可用額度。

### [驗群機器人](https://krgbot.com/intl/zh-TW/bots/groupguard?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_groupguard_product)

在 Telegram 與獨立 Web 工作臺管理群權限、關鍵詞、歡迎訊息、共享預設及上下課，按所有者和授權管理員範圍操作。

[操作指南](https://github.com/mbotj/telegram-group-verification-bot-guide/blob/main/languages/zh-TW.md) · [登記群資料和驗群認證卡片](https://krgbot.com/intl/zh-TW/bots/groupguard/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_groupguard_steps#certificate)

關鍵詞回覆：精確或模糊匹配、多條回覆、觸發身份和啟停設定。

### [發卡機器人](https://krgbot.com/intl/zh-TW/bots/card_shop?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_card_shop_product)

買家在 Telegram 私訊商店機器人，儲值後使用商店餘額下單。

[操作指南](https://github.com/mbotj/telegram-card-shop-bot-guide/blob/main/languages/zh-TW.md) · [商品與庫存](https://krgbot.com/intl/zh-TW/bots/card_shop/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_card_shop_steps#shop-setup)

每家商店使用獨立機器人。

### [通知機器人](https://krgbot.com/intl/zh-TW/bots/notify?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_notify)

只有點選「我很安全」才會重設所有已啟用的倒數計時。逾時後，每則訊息只傳給選定的收件人一次。 — 確認後開始計時。傳送中的訊息無法撤回。

[操作指南](https://krgbot.com/intl/zh-TW/bots/notify/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_notify_steps)

## 開始使用

1. 按業務場景查看產品功能、指南與方案。
2. 前往母體機器人建立、購買或續約。
3. 從對應產品的後台入口登入，設定及管理日常業務。

請私下保管 Token 及金鑰。Token 只在母體私訊提交；網頁登入使用本實例管理金鑰。

[查看產品](https://krgbot.com/intl/zh-TW?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-TW_home_end)
