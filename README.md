# 레인보우몰 (Rainbow Mall) — (주)세운 RAINBOWGREENZONE 샘플

기존 쇼핑몰 v19 웹 구조(히어로 · 3대 사업분야 · 2단 카테고리 · 검색 · 가격 필터 · 상품 카드 · 장바구니 · 주문서 · 견적서 · 확인서 복사 · 전체 비우기)를 그대로 가져와 **(주)세운** 브랜드로 다시 만든 **SAMPLE · 시연용** 자사몰입니다.

## 구성

- `index.html` — 전체 카탈로그 9,568종 (products.json + assets)
- `products.json` — 상품 데이터 9,568종
- `assets/` — 상품 이미지, 추출 로고(`sewoon-rainbow-logo.png/.svg`, `rainbow-icon.png/.svg`), 파비콘, OG 이미지(`og-rainbow-mall.png`)
- `rainbow-mall-preview.html` — 대표 17개 품목·이미지를 내장한 **단독 실행용 미리보기** (더블클릭으로 열기)
- `verify/` — 검증 스크린샷과 QA 리포트
- `_work/` — 로고 추출·빌드·검증 스크립트

## 배포 (라이브)

- **https://jung-deb.github.io/rainbow-mall-sample/** (GitHub Pages · `JUNG-deb/rainbow-mall-sample` · main 브랜치 루트)
- 배포 파일: `index.html`, `products.json`, `assets/` (검증용 `verify/`, 미리보기 HTML, ZIP은 제외)
- 카톡 미리보기: `og:url` · `og:image` · `twitter:image`는 절대 HTTPS URL(`…/assets/og-rainbow-mall.png`, 1200×630 PNG)이며 HTML 안에 정적으로 들어 있습니다.
- 다시 배포할 때: 이 폴더에서 `index.html`·`products.json`·`assets/`를 수정해 커밋·푸시하면 1~2분 뒤 반영됩니다. (한 번에 13MB 안팎씩 나눠 푸시해야 413 오류를 피합니다.)

## 연락처 (샘플에 반영)

- **(주)세운 · RAINBOWGREENZONE**
- 대표: 오일성
- 주소: 경기도 안산시 단원구 신원로 281 (목내동, 반월국가산업단지)
- 대표전화: 031-494-4266 / 팩스: 031-494-4794 / 휴대폰: 010-6210-8184
- 이메일: rainbow1540@naver.com
- 사업자등록번호: 309-81-06083

> SAMPLE · 시연용 페이지입니다. 화면의 상품·가격·재고는 시연을 위한 예시이며 실제 결제·출고·세금계산서 발행은 이루어지지 않습니다.
