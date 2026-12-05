# TRIP ROUTE — 상하이 여행 일정 & 고덕지도 동선

상하이 여행(2026.12.09~12.12) 일정표 · 킵한 장소 · 여행 노트를 한 화면에서 보고 고치는 웹앱입니다.
`index.html` 파일 하나로 동작하며, GitHub Pages로 배포됩니다.

- 라이브 주소: **https://imnotissuekim-lab.github.io/trip-route/**
- 원본: Gemini 캔버스 `TRIP ROUTE - 상하이 여행 일정 & 고덕지도 동선` 최신본

## 실시간 공용 편집

- Firebase 프로젝트 `trip-money-shanghai`(Spark 무료)의 Firestore를 사용합니다.
- 저장 위치: `artifacts/trip-route-shanghai-v1/public/data/trip_route/main`
  - `appId`가 `trip-route-shanghai-v1`이라 가계부 앱(`trip-money-*`) 데이터와 섞이지 않습니다.
- 로그인하지 않아도 익명 로그인으로 같은 문서를 구독하므로, **링크를 아는 두 사람이 같은 일정을 실시간으로 함께 보고 편집**합니다. 한쪽에서 바꾸면 다른 쪽 화면에 바로 반영되고 자동 저장됩니다.
- Google 계정 로그인은 선택 사항(설정 → 실시간 공유 · Google 계정 연동)입니다. 로그인하지 않아도 공유 편집은 그대로 동작합니다.

## 지도

- 고덕지도(AMap) Web JS API 키를 넣으면 공식 벡터 지도가 뜹니다. 키는 설정 → 지도 설정에서 입력하며 브라우저(localStorage)에만 저장됩니다.
- 키가 없으면 OpenStreetMap 기반 Leaflet 지도로 자동 대체되고, "고덕지도에서 길찾기" 링크로 고덕 앱 길안내를 열 수 있습니다.

## 데이터 · 개인정보 주의

- Firestore 보안 규칙이 `allow read, write: if true`로 열려 있어, **URL과 프로젝트 정보를 아는 사람은 누구나 이 일정을 읽고 고칠 수 있습니다.**
- 저장되는 내용: 여행 일정, 장소·메모, 여행 노트, 체크리스트 등 (개인 연락처·결제 정보는 없음).
- 여행이 끝난 뒤(2026-12-12 이후)에는 Firebase 콘솔에서 규칙을 닫거나 문서를 지우는 편이 안전합니다.

## 수정 방법

1. `index.html`을 고친다.
2. `main` 브랜치에 커밋·푸시하면 1분 안에 Pages에 반영된다.
3. 이전 버전으로 되돌리려면 `git log`에서 커밋을 찾아 `git checkout <커밋> -- index.html` 후 다시 커밋한다.
4. 이미 열어 둔 탭은 새로고침해야 새 버전이 보인다.
