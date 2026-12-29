![ABJUNG · Full-stack Developer · Spring Boot & React · Open to work](./banner.svg)

## 신입 풀스택 개발자 송동욱입니다

**Spring Boot와 React를 사용하는 신입 개발자 포지션을 찾고 있습니다.**  
PC 부품의 가격과 사양, e스포츠 경기 기록처럼 한눈에 파악하기 어려운 데이터를 수집하고, 사용자가 직접 비교하고 선택할 수 있는 화면을 만듭니다.

## 대표 프로젝트

### [다 나올지도? ↗](https://github.com/ABJUNG/danawa-py-crawler) · PC 부품 비교와 AI 견적 추천

`Spring Boot` `React` `Python` `MySQL` `Gemini API`

개인 프로젝트로 시작한 상품 조회 화면을 **5인 팀의 팀장**으로서 부품 비교와 견적 추천 서비스로 확장했습니다.

- Python으로 부품 가격과 사양을 수집·정제하고 MySQL에 저장했습니다. [수집 코드 보기](https://github.com/ABJUNG/danawa-py-crawler/blob/main/crawler.py)
- Spring Boot로 상품 조회·비교 API를 만들고 React로 검색·필터·비교 화면을 구현했습니다.
- 팀원이 만든 견적 화면에 예산과 용도에 맞는 추천 부품과 총액이 표시되도록 서버에서 Gemini API를 연동했습니다.

### [엘식혜 ↗](https://github.com/ABJUNG/LCK2026) · LCK 경기와 선수 빌드 분석

`React` `Python` `Firestore`

경기 결과에서 선수를 선택하면 아이템 구매·판매 기록과 스킬 습득 순서를 볼 수 있습니다. 경기 당시 패치에 맞춰 아이템과 룬 설명을 한글로 제공합니다.

- Python으로 경기 데이터를 수집·검증해 Firestore에 저장하고 React에서 세트별로 비교할 수 있게 했습니다.
- **15경기 60세트**를 대상으로 API에서 가져온 데이터가 화면에 표시되는 과정까지 확인했습니다.

### [매칭의 정상화 ↗](https://github.com/ABJUNG/lol-duo-matchmaking) · 리그 오브 레전드 듀오 매칭

`Java` `Spring` `Riot API`

캡스톤 팀에서 **매칭 서버**를 담당했습니다. 현재 티어와 목표 티어 조건이 맞는 후보 중 최근 경기 점수가 높은 사람을 우선 추천하도록 구현했습니다.

- Riot API에서 승률, KDA, CS, 획득 골드, 시야 점수를 가져와 사용자별 점수를 계산했습니다.
- 두 사용자의 응답 조합을 테스트해 한 명만 수락하면 대기하고, 둘 다 수락하면 매칭이 확정되며, 한 명이 거절하면 매칭이 종료되는지 확인했습니다.
