# 리치맘 무료 도구 (RICH MOM Free Tools)

무료로 쓰는 두 가지 웹페이지입니다. 설치·회원가입·결제 없이 링크만 열면 바로 동작합니다.

| 페이지 | 주소 | 설명 |
|---|---|---|
| 허브 | https://kimnamversion.github.io/Richmom/ | 두 도구 소개·바로가기·리치맘 서비스 안내·채널 |
| 마진 계산기 | https://kimnamversion.github.io/Richmom/margin-calculator/ | 판매가·원가·배송비·수수료를 넣으면 순수익·마진율·ROI·손익분기 판매가 계산 |
| 숫자 머지 | https://kimnamversion.github.io/Richmom/number-merge/ | 4×4 숫자 합치기 퍼즐 게임 (스와이프·방향키) |

> 주소는 반드시 대문자 `/Richmom/` 입니다. 소문자 `/richmom/`은 404입니다.

## 구성

```
index.html                    허브 페이지
margin-calculator/index.html  마진 계산기 (단일 HTML, 외부 리소스 0)
number-merge/index.html       숫자 머지 (단일 HTML, 외부 리소스 0)
sitemap.xml                   검색엔진 사이트맵 (3개 URL)
robots.txt                    크롤링 허용 + sitemap 위치
.nojekyll                     GitHub Pages Jekyll 처리 생략
```

- 순수 정적 파일이며 빌드 단계가 없습니다. `main` 브랜치 루트를 그대로 GitHub Pages로 서빙합니다.
- 외부 라이브러리·폰트·이미지 요청이 없어 오프라인에서도 동작합니다.
- 계정 기능이 없고 입력값은 사용자 브라우저에만 남습니다. 방문·클릭 통계에만 익명 Google Analytics(GA4 · `G-7E1LETJXBH`) 쿠키를 사용하며, 입력값·생년월일·얼굴 사진은 전송하지 않습니다.

## 수정 방법

해당 폴더의 `index.html`을 고쳐 `main`에 푸시하면 1~2분 뒤 사이트에 반영됩니다.

## 분석(GA4) — 연결됨 (`G-7E1LETJXBH`)

각 페이지 `<head>`의 `[분석 설정 슬롯]`에 있습니다.

```js
window.RICHMOM_GA4_ID = "G-7E1LETJXBH"; /* 리치맘 GA4 측정 ID */
```

- 값이 비어 있으면 gtag 스크립트를 불러오지 않습니다.
- 방문·클릭 통계를 위해 익명 GA4 쿠키가 사용되며, 입력값·생년월일·사진은 전송하지 않습니다.
- 사주플러스는 익명 방문 통계(GA4) 외에 퍼널 이벤트(`saju_free_done`·`cross_free_done`·`face_free_done`·`pay_click`·`code_unlock`)만 보내고, 크몽 오프라인 소장본(`index-full.html`)에서는 GA4를 불러오지 않습니다.
- 유입 주소의 `utm_source`·`utm_medium`·`utm_campaign`·`utm_content`·`utm_term`은 그 탭의 `sessionStorage("richmom.utm.v1")`에만 기록합니다.

## 링크·UTM 규칙

- 채널 링크(유튜브 「이솝의 사무실」, 인스타그램 `@rich_mom272`)에는
  `utm_source=richmom_tools&utm_medium=referral&utm_campaign=<페이지>`가 붙습니다.
  - `tools_hub` · `margin_calculator` · `number_merge`
- 크몽 서비스 5건은 심사 대기 중이라 공개 URL이 아직 404입니다. 링크를 걸지 않고
  "크몽 심사 오픈 준비 중" 카드로만 표기합니다. 판매가 열려 URL이 200이 된 뒤에만 `<a href>`로 연결합니다.
- 내부 링크는 모두 절대 주소 `https://kimnamversion.github.io/Richmom/...`를 사용합니다.

## 참고

- 마진 계산기의 수수료율은 2026년 12월 공개 요율 기준입니다.
- 실제 정산 금액은 판매처 정책과 부가세 처리에 따라 달라질 수 있습니다.
