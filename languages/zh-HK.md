# KRG BOT · 建立你的專屬 Telegram 機械人

[简体中文](../README.md) · **繁體中文（香港）** · [繁體中文（台灣）](../languages/zh-TW.md) · [English](../README.en.md) · [Русский](../languages/ru.md) · [Tiếng Việt](../languages/vi.md) · [ไทย](../languages/th.md) · [Bahasa Indonesia](../languages/id.md) · [日本語](../languages/ja.md) · [한국어](../languages/ko.md) · [Español](../languages/es.md) · [Français](../languages/fr.md) · [Português](../languages/pt.md) · [Türkçe](../languages/tr.md) · [العربية](../languages/ar.md) · [हिन्दी](../languages/hi.md)

[KRG BOT](https://krgbot.com/intl/zh-HK?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_home_product) · [建立機械人](https://t.me/KRGBOT?start=ref_github)

集中處理客戶私訊，自動驗證新成員，記錄收支，收款後自動發送卡密。

## Telegram 群管機械人和全能機械人有甚麼分別？

[群管機械人](https://krgbot.com/intl/zh-HK/bots/community?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_community_compare) — 要處理群組廣告，可先用群管機械人。請一般成員完成入群驗證，再分別傳送正常訊息和測試關鍵字，核對過濾結果。

[全能機械人](https://krgbot.com/intl/zh-HK/bots/support?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_support_compare) — 如需分派客服對話、核對團隊帳目或管理頻道，可選全能機械人。先用兩個帳戶測試收發訊息，再按職責授權。

## [客戶收不到回覆？](https://krgbot.com/intl/zh-HK/bots/twoway/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_help&utm_content=zh-HK_twoway#reply-diagnosis)

用另一個帳戶在 `/start` 後另發一條查詢。在客服群組引用該訊息回覆，並確認只有發出查詢的帳戶收到一次回覆。

## [新成員通過驗證後仍無法發言？](https://krgbot.com/intl/zh-HK/bots/community/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_help&utm_content=zh-HK_community#join-verification)

在測試群組用普通成員帳戶完成驗證，先傳送一般訊息，再測試關鍵字。若第一條也發不出，請先檢查發言權限。

## 機械人產品

### [雙向機械人](https://krgbot.com/intl/zh-HK/bots/twoway?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_twoway_product)

通過私聊、客服群和網頁工作台接待客戶，集中管理雙向消息、團隊權限、歡迎消息與自訂鍵盤。每台機械人獨立管理客戶和業務數據。

[操作指南](https://github.com/mbotj/telegram-two-way-bot-guide/blob/main/languages/zh-HK.md) · [接收並回覆第一條客户消息](https://krgbot.com/intl/zh-HK/bots/twoway/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_twoway_steps#replies)

客戶消息與回覆：未綁定客服群時，所有者可在私聊中引用對應客戶通知回覆。綁定後可在普通群引用回覆，或在對應客戶話題回覆；網頁收件箱也可處理諮詢。

### [群管機械人](https://krgbot.com/intl/zh-HK/bots/community?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_community_product)

為 Telegram 群組設置入群驗證、歡迎語、關鍵字過濾和禁言。將機械人添加為群管理員後，可以在 Telegram 私聊或網頁後台設定各群規則，並查看群公告投遞結果。

[操作指南](https://github.com/mbotj/telegram-group-moderation-bot-guide/blob/main/languages/zh-HK.md) · [驗證群規則並排查誤攔截](https://krgbot.com/intl/zh-HK/bots/community/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_community_steps#group-rule-check)

群組接入與權限檢查。

### [全能機械人](https://krgbot.com/intl/zh-HK/bots/support?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_support_product)

將客戶服務、團隊記賬、免費抽獎、頻道與運營工具集中在一個機械人中，通過 Telegram 和專屬 Web 工作台管理日常業務；各模塊按實際啓用狀態與成員權限使用。

[操作指南](https://github.com/mbotj/telegram-all-in-one-bot-guide/blob/main/languages/zh-HK.md) · [綁定客服群和分配接待權限](https://krgbot.com/intl/zh-HK/bots/support/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_support_steps#team-support)

客戶私聊接待：接收客戶發來的諮詢，在關聯客服群或網頁收件箱跟進與回覆。

### [記帳機械人](https://krgbot.com/intl/zh-HK/bots/bookkeeping?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_bookkeeping_product)

在群內記錄收入、支出和姓名賬單，通過獨立網頁後台查詢賬本、管理權限與機械人設置。

[操作指南](https://github.com/mbotj/telegram-bookkeeping-bot-guide/blob/main/languages/zh-HK.md) · [按時間、姓名查詢賬單並導出](https://krgbot.com/intl/zh-HK/bots/bookkeeping/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_bookkeeping_steps#query-ledger)

收入、支出、姓名和備註記賬，支持計算後記賬。

### [供需機械人](https://krgbot.com/intl/zh-HK/bots/supply?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_supply_product)

通過 Telegram 自助發佈供需廣告，在專屬 Web 後台管理模板、規則、審核、投遞及運營消息；每個克隆實例獨立管理用戶和收款。

[操作指南](https://github.com/mbotj/telegram-supply-bot-guide/blob/main/languages/zh-HK.md) · [配置投稿模板、審核、價格和展示時間](https://krgbot.com/intl/zh-HK/bots/supply/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_supply_steps#supply-rules)

自助投稿：按發佈模板填寫正文，根據開關添加媒體與鏈接按鈕，預覽後提交。

### [專群機械人](https://krgbot.com/intl/zh-HK/yiitd?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_yiitd_product)

通過獨立 Telegram 機械人及專屬網頁工作台，管理業務組、供需人員、交易確認和群消息。

[操作指南](https://github.com/mbotj/telegram-dedicated-group-bot-guide/blob/main/languages/zh-HK.md) · [改群名、指定負責人和邀請成員](https://krgbot.com/intl/zh-HK/yiitd/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_yiitd_steps#yiitd-members)

業務組模板、地址、圖片與人員分工授權。

### [報備機械人](https://krgbot.com/intl/zh-HK/bots/filing?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_filing_product)

按群管理報備額度、人員和訂單，通過預覽發佈、客戶確認及雙方完成或取消記錄業務進度；額度只記賬，不託管或轉移資金。

[操作指南](https://github.com/mbotj/telegram-filing-bot-guide/blob/main/languages/zh-HK.md) · [填寫、預覽和發佈一筆報備](https://krgbot.com/intl/zh-HK/bots/filing/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_filing_steps#filing-order)

群資料與額度：設置群編號、幣種、結算方式、額度和啓停，查看已佔用與可用額度。

### [驗群機械人](https://krgbot.com/intl/zh-HK/bots/groupguard?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_groupguard_product)

在 Telegram 與獨立 Web 工作台管理群權限、關鍵字、歡迎消息、共享預設及上下課，按所有者和授權管理員範圍操作。

[操作指南](https://github.com/mbotj/telegram-group-verification-bot-guide/blob/main/languages/zh-HK.md) · [登記群資料和驗群認證卡片](https://krgbot.com/intl/zh-HK/bots/groupguard/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_groupguard_steps#certificate)

關鍵字回覆：精確或模糊匹配、多條回覆、觸發身份和啓停設置。

### [發卡機械人](https://krgbot.com/intl/zh-HK/bots/card_shop?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_card_shop_product)

買家在 Telegram 私訊店舖機械人，增值後用店舖餘額下單。

[操作指南](https://github.com/mbotj/telegram-card-shop-bot-guide/blob/main/languages/zh-HK.md) · [商品與庫存](https://krgbot.com/intl/zh-HK/bots/card_shop/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_card_shop_steps#shop-setup)

每家商店使用獨立機械人。

### [通知機械人](https://krgbot.com/intl/zh-HK/bots/notify?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_notify)

只有點選「我很安全」才會重設所有已啟用的倒數計時。逾時後，每則訊息只傳給選定的收件人一次。 — 確認後開始計時。傳送中的訊息無法撤回。

[操作指南](https://krgbot.com/intl/zh-HK/bots/notify/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_notify_steps)

## 開始使用

1. 按業務場景查看產品功能、指南與套餐。
2. 前往母體機械人建立、購買或續期。
3. 從對應產品的後台入口登入，設定及管理日常業務。

請私下保管 Token 及密鑰。Token 只在母體私訊提交；網頁登入使用本實例管理密鑰。

[查看產品](https://krgbot.com/intl/zh-HK?utm_source=github&utm_medium=referral&utm_campaign=krg_guides&utm_content=zh-HK_home_end)
