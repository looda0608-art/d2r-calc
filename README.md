# 디아2 레저렉션 통합 계산기

디아블로2 레저렉션(D2R) 프레임·룬·거래 수수료 계산기 (정적 웹툴, 빌드 도구 없음).

- `https://loodatools.com/d2r-calc/`

## 기능
1. 직업·형태별 시전속도(FCR)·타격회복(FHR)·막기속도(FBR) 브레이크포인트, 다음 구간까지 필요한 %, 전체 표 하이라이트
2. 빌드 프리셋별 공격속도(IAS) 프레임 — 무기 고유 공속(WSM)·장비 공속·파나티시즘·버스트오브스피드·늑대인간·프렌지 반영
3. 엘(1)~조드(33) 룬 업그레이드 조합 경로·필요 보석 계산, 보유 룬으로 제작 가능한 룬워드 판정
4. 룬 큐빙 손익 계산 — 보유 룬으로 가능한 상위 룬 조합의 이득/손해(이스트 환산, 원 환산, 베르·자 환산), 목표 룬 원가 비교, 주요 룬 거래 환산표. 시세 프리셋(래더 16기 한국 2026-12-16 · Traderie 2026-12) + 33종 직접 수정
5. 카오스큐브 CP ↔ 현금 환산, 카큐·중개 수수료 차감 실수령액

## 데이터
- FCR/FHR/FBR: D2R 게임 데이터 기반 공개 브레이크포인트 표
- IAS: D2R 3.3 시퀀스 애니메이션 데이터(warren1001/IAS_Calculator 모델)로 빌드별 표를 사전 계산 (참조 계산기 Zeal·Fury 값과 일치 검증)
- 룬: 호라드림의 함 조합표(cubemain)
- 룬 시세 프리셋: 게임닥 래더 룬 시세표(2026-12-16, 이스트 326원), Traderie Values(2026-12, 이스트=1 환산). 예시값이며 직접 수정 가능

## 배포
`main` 브랜치 루트를 GitHub Pages로 서빙합니다.

---

## 라이브 링크 · 허브

**https://loodatools.com/d2r-calc/** — 무가입·무료. 보유 룬·장비·시세 입력값은 브라우저 안에서만 계산하고 서버로 보내지 않습니다.

[LoodaTools](https://loodatools.com/)의 일부입니다. [한국어 허브](https://loodatools.com/) · [English hub](https://loodatools.com/en/) · [소개](https://loodatools.com/about.html) · [개인정보처리방침](https://loodatools.com/privacy.html)

## 함께 쓰는 계산기

| 계산기 | 라이브 | 함께 보면 좋은 이유 |
|---|---|---|
| 와우 골팟·스펙 캡 계산기 | https://loodatools.com/wow-calc/ | 같은 방식의 게임 골드 정산·환산 |
| 와우 본섭 계산기 | https://loodatools.com/wow-retail-calc/ | 경매장 수수료·제작 원가 |
| 쌀먹 순수익 계산기 | https://loodatools.com/ssalmuk-calc/ | 게임 수익에서 수수료·전기세를 뺀 실수령 |
| 실버 팰리스 가챠 계산기 | https://loodatools.com/silver-palace-calc/ | 가챠 확률·천장 비용 |

## 검색 키워드

**한국어:** 디아2 레저렉션 계산기, 디아2 패캐 계산, FCR 브레이크포인트, 패힛 FHR, 막기속도 FBR, 공속 프레임 IAS, 룬 업그레이드 조합, 룬 큐빙 손익, 룬워드 제작 가능 판정, 이스트 시세, 카오스큐브 CP 환산, 디아2 거래 수수료, 무가입 계산기

**English:** Diablo 2 Resurrected calculator, D2R FCR breakpoints, FHR FBR breakpoints, IAS frame calculator, rune upgrade profit calculator, runeword calculator, D2R rune price, Chaos Cube CP to cash, free no sign-up D2R tools
