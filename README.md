# 최다훈 · Dahoon Choi

**Enterprise Application / Backend Engineer**
의료정보시스템(EMR · HIS) 8년 · Java/Spring Boot 3년 · MCP 기반 AI 에이전트 실전

병원의 원무·청구·수납이 실제로 돌아가게 만드는 일을 8년 했습니다.
지금은 같은 문제를 Java 21 · Spring Boot · MySQL로 다시 풀고 있고, AI 에이전트가 업무 데이터를 안전하게 다룰 수 있게 MCP 서버를 붙이는 쪽을 파고듭니다.

---

## What I Do

**업무 시스템**
원무 · 건강보험 청구·심사 · DRG · 수납·결제·정산 · 카드 승인/취소 연동 · 키오스크·무인수납 · 외부 기관 인터페이스.
종합병원 20여 곳의 시스템 구축·오픈을 경험했습니다.

**백엔드**
Java 21 · Spring Boot 3.3 · MyBatis(XML) · MySQL · Redis · JWT.
트랜잭션 경계, 권한 모델, 데이터 정합성을 코드 구조로 강제하는 쪽에 관심이 있습니다.

**운영**
Linux · Docker · Nginx · TLS · 도메인·방화벽 설정, 헬스체크와 롤백 기준 수립, 요청 ID 기반 장애 추적.

**AX / AI 에이전트**
FastMCP 서버 설계·운영, LLM 도구 호출, 앱에 내장되는 로컬 MCP 서버, 에이전트에게 일을 시키는 스킬 문서 설계.

---

## Tech

| 구분 | 사용 |
| --- | --- |
| **Backend** | Java 21, Spring Boot 3.3, Spring Security, MyBatis, REST API, JUnit5 · Mockito · AssertJ |
| **Legacy/Enterprise** | C# / .NET Framework, Oracle, PL/SQL, Pro*C |
| **Data** | MySQL, Oracle, Redis, SQL 설계·튜닝 |
| **Frontend** | Flutter(Dart), React 19, TypeScript |
| **Infra** | Linux, Docker, Nginx, Oracle Cloud(OCI), Let's Encrypt, systemd |
| **AI/Agent** | Python, FastMCP, Playwright, ChromaDB, Claude Code · OpenAI · Gemini · Grok 연동 |

---

## Featured Work

| 프로젝트 | 한 줄 | 스택 | 상태 |
| --- | --- | --- | --- |
| **듀밋 (DueMeet)** | 개인/공동 스코프 권한을 가진 공유 가계부. 백엔드·클라이언트·인프라를 혼자 설계해 배포 | Java 21 · Spring Boot 3.3 · MyBatis · MySQL · Redis · Flutter | [**duemeet.cyou**](https://duemeet.cyou) 운영 중 · 코드 비공개 |
| **CobbleNote** | 데스크톱·안드로이드 메모 앱. 행 단위 오프라인 동기화 + 앱 내장 MCP 서버 + Rust/WASM 한글 뷰어 | Electron · React 19 · TypeScript · Rust→WASM · Capacitor · Python | 개발 진행 중 · 비공개 |
| **brain-mcp** | 부동산·채용·가계부 도구를 한 서버로 묶은 FastMCP 통합 서버 (공개 도구 21개) | Python · FastMCP · Playwright · MySQL | 비공개 |
| **[personal-finance](https://github.com/dahoon-dev/personal-finance)** | Supabase 기반 개인 가계부 웹앱 | React 19 · MUI · Supabase · recharts | [budget-sand.vercel.app](https://budget-sand.vercel.app) 운영 중 |
| **[real-estate-collector](https://github.com/dahoon-dev/real-estate-collector)** | 네이버 부동산 수집·조회 + 매물 이력(SCD-2) 모델 | Python · Playwright · MySQL | 공개 |
| **[brain-memory](https://github.com/dahoon-dev/brain-memory)** | 대화 기억을 임베딩으로 저장·검색하는 하이브리드 메모리 서버 | FastAPI · ChromaDB · Ollama | 공개 |

---

## 대표 프로젝트

### 듀밋 (DueMeet) — 실서비스 중인 공유 가계부

개인(PERSONAL)과 공동(SHARED) 두 스코프를 오가며 쓰는 가계부입니다. 권한이 섞이면 바로 사고가 나는 구조라, 권한 검사를 컨트롤러가 아니라 **서비스 계층의 단일 가드(`ScopeGuardService`)** 에 모았습니다.

- **백엔드**: Java 21 · Spring Boot 3.3.12 · MyBatis XML 8종(1,840줄) · MySQL · Redis
- **규모**: API 44개 엔드포인트, 에러코드 54종, DB 18테이블, main 9,836줄
- **테스트**: 12개 클래스 · 103개 테스트 · 3,467줄 (main 대비 약 35%). 권한 실패·에러코드까지 검증
- **인증**: JWT 액세스/리프레시 이중 토큰, Redis 리프레시 세션 + 로그아웃 블랙리스트, 메일 인증코드, FCM 푸시(전송 전략 분리 + 로깅 폴백)
- **배치**: 고정비 자동 반영 `@Scheduled(cron = "0 0 8 * * *", zone = "Asia/Seoul")`, 중복 생성 방지
- **인프라**: Oracle Cloud(한국 중부) · Docker 3컨테이너 · Nginx · Let's Encrypt, HTTP→HTTPS, API 보안 헤더, `x-request-id` 추적
- **문서**: 설계 문서 114개(약 1만 줄) — 경쟁사 분석 → 메뉴 정책 → DDL → API 명세 10종 → 출시 체크리스트

가계부를 React(2025)로 한 번, 다시 Flutter + Spring Boot(2026)로 한 번 만들었습니다. 두 번째는 문서를 먼저 쓰고 그 문서대로 구현했습니다.

### CobbleNote — 데스크톱·안드로이드 메모 앱

각 기기는 자기 SQLite를 그대로 쓰고, 서버와는 **바뀐 행만** 주고받습니다. 오프라인에서도 앱은 똑같이 돌고, 연결되면 밀린 것을 올리고 받습니다.

- **규모**: PC 36,668줄(TS/TSX 187파일) · 모바일 1,831줄 · VPS 서버 789줄 · Rust 자체 코드 668줄
- **동기화**: 트리거로 `changedAt/dirty/baseAt` 기록 → push/pull 커서 → 서버는 `version·seq·generation`과 요청 digest로 멱등 처리, 삭제는 툼스톤, 대량 복구는 스냅샷
- **앱 내장 MCP**: `127.0.0.1:39272`에 로컬 MCP 서버를 열어, Claude가 앱의 노트를 직접 만들고 덧붙이게 했습니다
- **AI 공급자 추상화**: Claude Code · OpenAI · xAI · Gemini를 같은 인터페이스로, API 도구를 AI 도구로 등록
- **한글 뷰어**: HWP 5.0 / HWPX를 Rust에서 IR로 바꿔 WASM으로 빌드하고 HTML로 렌더 (Node 워커 스레드)
- **검증**: 동기화·계정 전환·저장소 교체 시나리오 스크립트 35개

### brain-mcp — 에이전트가 쓰는 도구 서버

부동산·채용·가계부를 하나의 FastMCP 서버로 통합했습니다. 중요한 건 도구를 많이 붙인 게 아니라, **에이전트에게 무엇을 열어줄지 경계를 그은 것**입니다.

- **규모**: 8,304줄, 공개 도구 21개 (부동산 7 · 채용 5 · 가계부 9)
- **경계**: 크롤링·마스터 갱신은 공개 tool이 아니라 내부 job/cron 경로로만. 에이전트가 DB를 오염시키지 못하게 분리
- **관측성**: 배치 이력 스키마(`BM_BATCH_JOB` / `BM_BATCH_RUN`), 관심단지 스냅샷 스키마 DDL 초안
- **에이전트 지시문**: "의료 관련" 같은 모호한 요청을 도메인·직무로 분해하는 규칙 7개를 스킬 문서로 정의

---

## 일하는 방식

- **문서를 먼저 쓰고, 그 문서로 구현한다.** 개인 프로젝트에도 예외를 두지 않았습니다.
- **실무 규칙을 그대로 가져온다.** 8자 대문자 테이블명(`USERMAST`·`TRANHIST`·`MONTFACT`), MyBatis XML 명시 SQL, 에러코드 체계, 공통 응답 포맷, 요청 ID.
- **끝까지 배포하고 운영한다.** 도메인·TLS·방화벽·헬스체크·롤백 기준까지 직접 처리했습니다.

---

비공개로 관리 중인 저장소(듀밋 · CobbleNote · brain-mcp)는 설계 문서와 함께 필요 시 공유드립니다.

**GitHub** · [@dahoon-dev](https://github.com/dahoon-dev)
