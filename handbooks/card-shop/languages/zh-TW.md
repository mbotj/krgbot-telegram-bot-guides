# Telegram 發卡機器人 · 操作指南

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · **繁體中文（台灣）**

買家在 Telegram 私訊商店機器人，儲值後使用商店餘額下單。

[產品網頁](https://krgbot.com/intl/zh-TW/bots/card_shop?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=card_shop_zh-TW) · [操作指南](https://krgbot.com/intl/zh-TW/bots/card_shop/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=zh-TW_checkout#shop-checkout) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [機器人總覽](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/zh-TW.md)

## 功能介紹

- 每家商店使用獨立機器人。
- 從 TXT 或 CSV 匯入卡密，確認數量後上架。
- 核對付款、訂單及交付紀錄。

## 操作指南

### 1. 日常業務操作

在母體選擇發卡機器人和可用方案。 建立機器人，或只在指定私訊提示中提交 BotFather Token。

### 2. 訊息與設定

保存管理金鑰並登入商家後台。 先建立分類再新增商品。

### 3. 核對與權限

核對訂單編號、收據及交付數量。 款項未入帳時只提供訂單編號，請勿分享金鑰或卡密。

## 常見問題

### 可用其他機器人的金鑰登入嗎？

請使用本實例金鑰。每台機器人的資料與權限獨立，擁有者按團隊分工授權。

### 儲存設定會立即傳送訊息嗎？

儲存會更新設定；核對啟用狀態、目標、預覽及所需的傳送確認後，再查看實際投遞紀錄。
