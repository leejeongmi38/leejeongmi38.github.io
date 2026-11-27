# 비서실 (GitHub Pages)

호텔 운영 비서실 화면을 웹에서 쓰는 **데모/연습용** 정적 페이지입니다. 빌드 과정 없이 HTML 파일 그대로 GitHub Pages로 배포됩니다.

| 파일 | 설명 |
| --- | --- |
| `index.html` | 비서실 — 회의실 · 작업실 · 비서현황 · 메모 4개 탭 |
| `quota.html` | AI 사용량 한도 대시보드 (파일을 직접 불러와 잔여 한도를 봄) |

- 주소: <https://leejeongmi38.github.io/> · <https://leejeongmi38.github.io/quota.html>
- 두 화면은 상단 아이콘(📊)과 설정 시트의 링크, 대시보드 상단의 `← 비서실`로 서로 오갑니다.

## 저장 방식

- 기본은 **이 브라우저에만 저장**(localStorage)입니다. 새로고침해도 내용이 남습니다.
- `⚙️ 설정`에 **Firebase Realtime Database 주소**를 넣으면 PC·폰 등 여러 기기가 같은 내용을 3.5초 간격으로 맞춥니다.
  - 예: `https://my-hotel-default-rtdb.firebaseio.com`
  - 데이터는 `<주소>/secretary.json` 한 곳에만 저장됩니다.
  - Firebase 콘솔 → 빌드 → Realtime Database → 데이터베이스 만들기(테스트 모드) 후, 규칙에서 읽기·쓰기를 열어야 동작합니다.
    ```json
    { "rules": { "secretary": { ".read": true, ".write": true } } }
    ```
  - 주소를 아는 사람은 누구나 읽고 쓸 수 있습니다. 민감한 내용은 넣지 마세요.

## 개인정보

이 저장소는 **공개** 페이지입니다. 실제 전화번호, 이메일, 호텔 주소, 직원·손님 이름, 실제 분실물·파손 기록은 넣지 않았습니다. 회의실·작업실에 보이는 내용은 모두 예시 데이터입니다. 검색엔진에 노출되지 않도록 두 페이지에 `noindex`를 걸어 두었습니다.

## 참고

`quota.html`은 [ARSEN AI Quota for Mac](https://github.com/tti9494/arsen-ai-quota)(MIT License)의 데이터 형식과 표시 규칙을 참고한 비공식 도구이며, 원본 저작권 고지는 파일 하단에 그대로 두었습니다.
