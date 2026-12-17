# 리치맘 무료 도구 (RICH MOM Free Tools)

무료로 쓰는 두 가지 웹페이지입니다. 설치·회원가입·결제 없이 링크만 열면 바로 동작합니다.

| 페이지 | 주소 | 설명 |
|---|---|---|
| 허브 | https://kimnamversion.github.io/Richmom/ | 두 도구 소개 및 바로가기 |
| 마진 계산기 | https://kimnamversion.github.io/Richmom/margin-calculator/ | 판매가·원가·배송비·수수료를 넣으면 순수익·마진율·ROI·손익분기 판매가 계산 |
| 숫자 머지 | https://kimnamversion.github.io/Richmom/number-merge/ | 4×4 숫자 합치기 퍼즐 게임 (스와이프·방향키) |

## 구성

```
index.html                    허브 페이지
margin-calculator/index.html  마진 계산기 (단일 HTML, 외부 리소스 0)
number-merge/index.html       숫자 머지 (단일 HTML, 외부 리소스 0)
```

- 순수 정적 파일이며 빌드 단계가 없습니다. `main` 브랜치 루트를 그대로 GitHub Pages로 서빙합니다.
- 외부 라이브러리·폰트·이미지 요청이 없어 오프라인에서도 동작합니다.
- 서버 전송, 쿠키, 계정 기능이 없습니다. 입력값은 사용자 브라우저에만 남습니다.

## 수정 방법

해당 폴더의 `index.html`을 고쳐 `main`에 푸시하면 1~2분 뒤 사이트에 반영됩니다.

## 참고

- 마진 계산기의 수수료율은 2026년 12월 공개 요율 기준입니다.
- 실제 정산 금액은 판매처 정책과 부가세 처리에 따라 달라질 수 있습니다.
