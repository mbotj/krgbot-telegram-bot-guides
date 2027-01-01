# Telegram カード販売ボット · 操作ガイド

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · **日本語** · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Telegram の個別チャットでショップ残高をチャージし、注文できます。

[製品ページ](https://krgbot.com/intl/ja/bots/card_shop?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=card_shop_ja) · [操作ガイド](https://krgbot.com/intl/ja/bots/card_shop/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=ja_checkout#shop-checkout) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [ボット一覧](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/ja.md)

## 主な機能

- 店舗ごとに専用ボットを使います。
- TXT または CSV でコードを取り込み、数量を確認して公開します。
- 決済、注文、納品記録を照合します。

## 操作ガイド

### 1. 日々の操作

親ボットでカード販売ボットとプランを選びます。 新規作成するか、指定の個別チャットでのみ BotFather のトークンを入力します。

### 2. メッセージと設定

管理キーを保存し、店舗管理画面にログインします。 カテゴリを作成し、商品を追加します。

### 3. 確認と権限

注文番号、領収書、納品数を照合します。 未入金の場合は注文番号のみ伝え、キーやコードは共有しないでください。

## よくある質問

### 別のボットのキーでログインできますか？

このインスタンスのキーを使用してください。各ボットのデータと権限は独立し、所有者が担当に応じて権限を付与します。

### 保存するとすぐに送信されますか？

保存は設定を更新します。有効状態、送信先、プレビュー、必要な送信確認を確認し、実際の配信記録を参照してください。
