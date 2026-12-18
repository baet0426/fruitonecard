# 🍐 과일원카드

배쌤의 과일 원카드 게임입니다. 2~5명이 방 코드로 모여 함께 할 수 있습니다.

- 사과 · 귤 · 블루베리 · 수박, 과일마다 14장 + 농부 조커 2장 (총 58장)
- 게임 데이터는 Firebase Realtime Database(`fruitonecard` 프로젝트)로 주고받습니다.
- 게임 주소: https://baet0426.github.io/fruitonecard/

## 처음 설정할 때

1. **Firebase 보안 규칙**: `database.rules.json` 내용을 Firebase 콘솔 → Realtime Database → 규칙에 붙여 넣고 [게시]를 누르세요.
2. **GitHub Pages 켜기**: 저장소 → Settings → Pages → Branch를 `main` / `/ (root)`로 고르고 Save. 1~2분 뒤 위 주소로 접속됩니다.
