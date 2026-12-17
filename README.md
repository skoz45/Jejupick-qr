# 제주픽 (Jejupick) — AI 다국어 QR 메뉴판

매장에 붙인 QR 한 장으로 손님이 자기 폰에서 한국어 · 영어 · 일본어 · 중국어 메뉴판을 바로 보는 서비스의 테스트 배포본입니다.
GitHub Pages(무료 정적 호스팅)로 서비스되며, 서버나 빌드 과정이 필요 없습니다.

## 접속 주소

| 페이지 | 주소 |
| --- | --- |
| 서비스 소개 | https://skoz45.github.io/Jejupick-qr/ |
| 샘플 메뉴판 (한/영/일/중) | https://skoz45.github.io/Jejupick-qr/sample/ |
| 종달돌담피자 실제 메뉴판 (한/영/일/중/스) | https://skoz45.github.io/Jejupick-qr/jongdal-doldam-pizza/ |

## 구성

```
index.html            서비스 소개 페이지 (히어로 · 기능 · 사용 방법 · 샘플 QR)
sample/index.html     실제 QR 메뉴판 샘플 (언어 탭 4개, 카테고리 4개, 메뉴 18개)
jongdal-doldam-pizza/ 종달돌담피자 매장 메뉴판 (언어 5개: 한/영/일/중/스페인어, 카테고리 7개, 메뉴 58개, 피자 추가 옵션 4종, 식이·알레르기 필터, img/ 사진 4장)
assets/sample-qr.svg  샘플 메뉴판 주소를 담은 QR 코드 (SVG)
.nojekyll             GitHub Pages에서 Jekyll 처리 없이 파일 그대로 서비스
```

## 샘플 메뉴판의 동작

- 상단 언어 탭(한국어 / English / 日本語 / 中文 / Español)을 누르면 메뉴 이름, 설명, 알레르기 태그, 이용 안내가 즉시 바뀝니다. 페이지 이동 없음. (`sample/`은 한/영/일/중 4개, `jongdal-doldam-pizza/`는 스페인어까지 5개)
- 첫 방문 시 브라우저 언어를 보고 언어를 고르며, 손님이 고른 언어는 `localStorage`(`jejupick-lang`)에 기억됩니다.
- 카테고리 칩을 누르면 해당 섹션으로 스크롤되고, 스크롤에 따라 현재 섹션이 자동으로 강조됩니다.
- 외부 라이브러리·웹폰트·CDN을 쓰지 않습니다. 페이지마다 CSS/JS가 포함된 단일 HTML이라 오프라인에서도 열립니다.

## 메뉴·문구 수정

`sample/index.html` 하나만 고치면 됩니다.

- 메뉴 항목: 스크립트의 `ITEMS` 배열 (카테고리 `CATS`, 가격 `price`, 언어별 `name`/`desc`, 태그 `tags`, 뱃지 `badge`)
- 화면 문구(상호·영업시간·알레르기 안내 등): `UI` 객체의 언어별 값
- 태그·뱃지 번역: `TAGS`, `BADGE`

수정 후 `main`에 푸시하면 1분 안에 배포 주소에 반영됩니다.

## 배포 방법 (GitHub Pages)

저장소 → Settings → Pages → Source: **Deploy from a branch**, Branch: **main** / **/(root)**.
API로는 다음과 같습니다.

```bash
gh api -X POST repos/skoz45/Jejupick-qr/pages \
  -f build_type=legacy -f 'source[branch]=main' -f 'source[path]=/'
```

`sample/index.html`은 하위 폴더에 있으므로 빌드 없이 `/sample/` 경로로 그대로 서비스됩니다.
