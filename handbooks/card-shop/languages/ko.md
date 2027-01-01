# Telegram 카드 판매 봇 · 사용 가이드

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · **한국어** · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Telegram 개인 채팅에서 상점 잔액을 충전하고 주문할 수 있습니다.

[제품 페이지](https://krgbot.com/intl/ko/bots/card_shop?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=card_shop_ko) · [사용 가이드](https://krgbot.com/intl/ko/bots/card_shop/guide?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=ko_checkout#shop-checkout) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [전체 봇](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/ko.md)

## 주요 기능

- 매장마다 전용 봇을 사용합니다.
- TXT 또는 CSV로 코드를 가져와 수량 확인 후 게시합니다.
- 결제, 주문, 전달 내역을 대조합니다.

## 사용 가이드

### 1. 일상 업무

상위 봇에서 카드 판매 봇과 요금제를 선택합니다. 새로 만들거나 지정된 개인 채팅에서만 BotFather 토큰을 입력합니다.

### 2. 메시지와 설정

관리 키를 보관하고 판매자 화면에 로그인합니다. 분류를 만들고 상품을 추가합니다.

### 3. 확인과 권한

주문 번호, 영수증, 전달 수량을 대조합니다. 미입금 시 주문 번호만 제공하고 키나 코드는 공유하지 마세요.

## 자주 묻는 질문

### 다른 봇의 키를 사용할 수 있나요?

이 인스턴스의 키를 사용하세요. 봇마다 데이터와 권한이 독립적이며 소유자가 구성원별로 필요한 권한을 부여합니다.

### 저장하면 바로 메시지가 전송되나요?

저장은 설정을 갱신합니다. 활성 상태, 대상, 미리보기와 필요한 전송 확인을 검토한 후 실제 전송 기록을 확인하세요.
