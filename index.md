# 🧠 BrainClone — 지식 지도

guppy의 뇌를 복제하는 개인 지식베이스. 규칙 & OKF 명세: [CLAUDE.md](CLAUDE.md) (= [AGENTS.md](AGENTS.md)).
**AI는 어떤 작업이든 이 파일과 [now.md](now.md)를 먼저 읽는다.**

> 마지막 갱신: 2026-12-02 · 2026-12-02 월간 리뷰에서 추가한 문서 6건이 `draft`
> 경계: **개발 관련은 전부 `developer/`**, `profile/`·`interest/`는 비개발 영역, `idea/`는 미착수 구상
> 언어: 모든 문서 한국어 (CLAUDE.md §0 참조)

## 📍 현재

- [now.md](now.md) — 진행 중인 것, 현재 집중 대상 (갱신 빈도 최상)

## 👤 Profile — 인간으로서의 나 (비개발)

- [personality.md](profile/personality.md) — 성격, MBTI, 커뮤니케이션 스타일
- [values.md](profile/values.md) — 삶의 철학, 우선순위, 의사결정 원칙
- [journal/](profile/journal/) — 깊은 성찰, 간헐적 회고 (append-only)
  - [2026-08-03-brainclone-start.md](profile/journal/2026-08-03-brainclone-start.md) — BrainClone 시작
  - [2026-09-10-inos-ai-quality-focus.md](profile/journal/2026-09-10-inos-ai-quality-focus.md) — INOS 성장 목표를 운영 경험에서 AI 발제문 평가·검색 최적화로 변경
  - [2026-09-10-ai-era-career.md](profile/journal/2026-09-10-ai-era-career.md) — AI 시대 주니어 축소 속에서 이른 입사가 이점인가, 연차 대신 무엇으로 굳힐 것인가

## 🧭 Decisions — 기술·설계 판단 (append-only)

- `decisions/` — 무엇을 택했고 무엇을 기각했고 왜. 판단이 뒤집히면 새 문서 + 역링크
  - [2026-09-02-lesson-period-policy.md](decisions/2026-09-02-lesson-period-policy.md) — edu-core 강의 공개 기간 검증 정책 (비공개 시 검증 스킵, `time_set` 정규화)
  - [2026-09-09-edu-vibe-architecture.md](decisions/2026-09-09-edu-vibe-architecture.md) — Edu Vibe MVP 아키텍처 확정 (NestJS(Express)·Mongoose 채택, Fastify·Prisma·4앱 분리 기각)
  - [2026-09-09-edu-vibe-student-id-pii.md](decisions/2026-09-09-edu-vibe-student-id-pii.md) — 학생 식별자를 합성 값에서 무작위 값으로 (위 문서 D6을 **대체**)
  - [2026-09-09-edu-vibe-front-no-tests.md](decisions/2026-09-09-edu-vibe-front-no-tests.md) — 프론트는 테스트를 쓰지 않기로 하고 하네스 제거 (서버는 반대)
  - [2026-09-09-inos-eval-before-slot-schema.md](decisions/2026-09-09-inos-eval-before-slot-schema.md) — INOS 발제문: 슬롯 스키마·모델 비교보다 eval이 먼저
  - [2026-09-11-edu-vibe-llm-evaluation.md](decisions/2026-09-11-edu-vibe-llm-evaluation.md) — LLM 품질을 명세량 S에 따른 Q·정정률 두 곡선으로 측정하는 이론 설계
  - [2026-09-14-edu-vibe-llm-eval-observation-model.md](decisions/2026-09-14-edu-vibe-llm-eval-observation-model.md) — 종합점수 없이 Q1~Q4·L·S와 발화/맥락 모호함을 독립 턴 단위로 관측
  - [2026-09-15-edu-vibe-llm-eval-pipeline.md](decisions/2026-09-15-edu-vibe-llm-eval-pipeline.md) — Gate, R·D·B/M 단계 분리, 생성·평가 AX 축 소유권과 평가 전용 호출 태그 확정
  - [2026-09-16-edu-vibe-eval-gate-reporting.md](decisions/2026-09-16-edu-vibe-eval-gate-reporting.md) — 검증 가능한 R이 없는 턴과 실행 불가 0점을 품질 그래프에서 분리
  - [2026-09-16-edu-vibe-eval-extractor-only.md](decisions/2026-09-16-edu-vibe-eval-extractor-only.md) — M/Judge 단계 제거, LLM은 닫힌 R 추출만. S는 코드가 계산 (09-15 문서 Step2를 **대체**)
  - [2026-09-16-edu-vibe-eval-instrument-contract.md](decisions/2026-09-16-edu-vibe-eval-instrument-contract.md) — eval 산출물을 품질 판단이 아닌 계측값으로 좁히고 Extractor 계약을 코드로 강제. 변경 범위는 `changeScope`로 명시 선언
  - [2026-10-08-smartfarm-control-split.md](decisions/2026-10-08-smartfarm-control-split.md) — 스마트팜(테라리움 상추): LLM은 목표값·진단, 코드는 제어·안전. 로그는 원본 + 식물 1인칭 일기 2층 (LLM 직접 조작 기각)
  - [2026-12-02-inos-pgvector-removal.md](decisions/2026-12-02-inos-pgvector-removal.md) — INOS에서 pgvector 제거: 채울 데이터가 없는 인프라 (백로그 승격)
  - [2026-12-02-dlai-notice-notification-design.md](decisions/2026-12-02-dlai-notice-notification-design.md) — DLAI 공지·알림 판단 8건 소급 (조회 시 생성 알림, 공용 컬렉션, TTL 컬렉션, presigned 업로드)
  - [2026-12-02-sherlock-game-structure.md](decisions/2026-12-02-sherlock-game-structure.md) — Sherlock 추리게임: 규칙은 데이터, 엔진은 순수 함수, 대본은 정적 (LLM 실시간 심문·화면 테스트 기각)

## 💡 Idea — 아직 만들지 않은 것 (공모전·해커톤 구상)

- [service/index.md](idea/service/index.md) — 서비스 아이디어 목록 (구현·출품하면 `career/portfolio/`로 이관)
  - [color-walking.md](idea/service/color-walking.md) — 컬러워킹: 오늘의 색을 따라 걷고 사진·지도로 기록하는 동대문 연계 산책 서비스
  - [zip-up.md](idea/service/zip-up.md) — ZIP-UP: AI 맞춤 매칭과 공동 리모델링으로 빈집을 재생하는 플랫폼 (의성 파일럿)
  - [uiseong-workation-healing-map.md](idea/service/uiseong-workation-healing-map.md) — 의성 워케이션 힐링맵: 디지털 노마드용 작업 장소 추천 (Google Cloud·Gemini)

## ✨ Interest — 에너지와 영감 (비개발: 책, 음악, 영화, 취미 등)

- [topics/](interest/topics/) — 비개발 학습 & 관심 주제
  - [investing.md](interest/topics/investing.md) — 투자 & 거시경제
  - [opic.md](interest/topics/opic.md) — OPIc 영어 말하기 (현재 IM3, 난이도 5-5 연습)
- [hobbies/](interest/hobbies/) — 취미
  - [humanities.md](interest/hobbies/humanities.md) — 인문학 독서/영화 모임 (영화 큐레이터 역할)
  - [pop-culture.md](interest/hobbies/pop-culture.md) — 애니메이션, 영화, 게임
  - [music.md](interest/hobbies/music.md) — 기타, 밴드, 작곡
  - [writing.md](interest/hobbies/writing.md) — velog 블로그(@yunchan312): 기술 시리즈 & 여행 에세이
  - [divine-embrace.md](interest/hobbies/divine-embrace.md) — Divine Embrace: 100년 전쟁 이후를 다루는 중세 정치 판타지 세계관 프로젝트
  - [red-envelope/](interest/hobbies/red-envelope/) — 붉은 봉투: 영혼 결혼식 소재 미연시 게임 제작 프로젝트
    - [personas.md](interest/hobbies/red-envelope/personas.md) — 등장인물 설정 (주인공·후배·무당·샤오야·흑막)
    - [story-outline.md](interest/hobbies/red-envelope/story-outline.md) — 0막 프롤로그 ~ 5막 해소 아웃라인
    - [endings.md](interest/hobbies/red-envelope/endings.md) — 엔딩 6종 분기 설계
    - [crack-storychat.md](interest/hobbies/red-envelope/crack-storychat.md) — 크랙 스토리챗 버전 (동일 페르소나·엔딩, 포맷만 변환)
  - [ghost-pokemon/](interest/hobbies/ghost-pokemon/) — 귀신 포켓몬: 원한 상성으로 귀신과 계약해 싸우는 다크 사상극 세계관 (소설/게임)
    - [setting.md](interest/hobbies/ghost-pokemon/setting.md) — 세계관 설정집 (컨셉·주인공·가문 배경·계약 시스템·하지메·메인 플롯)
  - [sherlock.md](interest/hobbies/sherlock.md) — Sherlock: 세림테크 사건을 조사하는 한국어 텍스트 추리게임 제작 (증거 40건·7장·엔딩 6종)
  - [fitness.md](interest/hobbies/fitness.md) — 운동 루틴
  - [food.md](interest/hobbies/food.md) — 음식과 미식 취향 (노포 판별 기준)
- [persona/](interest/persona/) — 캐릭터·페르소나 설정
  - [kychann.md](interest/persona/kychann.md) — Kychann: 검은 실루엣 + 아이보리 눈의 개발자 마스코트 캐릭터 (외형·식별 기준)
  - [hina.md](interest/persona/hina.md) — 하시모토 히나: 대화용 캐릭터 페르소나 설정
- [wishlist.md](interest/wishlist.md) — 경험, 물건, 책, 영화

## 💻 Developer — 개발 관련 전부

- [stack.md](developer/stack.md) — 주력 기술 스택 & 숙련도 (실무 반복 사용)
- [interest.md](developer/interest.md) — 개발 관심사 & 학습 주제 (호기심 단계, 숙련되면 stack으로 승격)
- [tendency.md](developer/tendency.md) — 개발자로서의 성향 & 업무 스타일 (관찰된 것)
- [philosophy.md](developer/philosophy.md) — 개발/아키텍처 철학 (원칙)
- [coding-style.md](developer/coding-style.md) — 코드 스타일 & 컨벤션 (구체적 규칙)
- [snippets/](developer/snippets/) — 패턴 & 디버깅 노트
  - [edu-lesson-period-contract.md](developer/snippets/edu-lesson-period-contract.md) — edu-core 강의 기간 데이터 계약 (V1·V2 공유 날짜 포맷, `time_set`, `isOpenTime`)
  - [edu-recore-architecture.md](developer/snippets/edu-recore-architecture.md) — RECORE: edu-core/edu-server/edu-front 분리 구조, HTTPRoute 라우팅 함정, integration API 3계층, 배포·모니터링
  - [edu-lecture-v2-editor-schema.md](developer/snippets/edu-lecture-v2-editor-schema.md) — tiptap content expression, 왕복 변환 손실, 저장 버튼 오작동
  - [edu-ai-course-architecture.md](developer/snippets/edu-ai-course-architecture.md) — 계약 공유형 모노레포 구조 (oRPC, Inversify, MSW)
  - [spreadsheet-import-stable-ids.md](developer/snippets/spreadsheet-import-stable-ids.md) — 반복 Import에서 DB ID를 보존하는 upsert/멱등성 패턴
  - [llm-rate-limit-defense.md](developer/snippets/llm-rate-limit-defense.md) — 중첩 병렬 LLM 파이프라인의 429 방어 (백오프, BullMQ)
  - [monaco-model-lifecycle.md](developer/snippets/monaco-model-lifecycle.md) — React 화면 전환에서 Monaco 모델 수명·경쟁 상태 관리
  - [mongodb-cascade-strategies.md](developer/snippets/mongodb-cascade-strategies.md) — MongoDB cascade delete 선택지 (트랜잭션 / Change Stream / Kafka+Outbox)
  - [nestjs-mongoose-pitfalls.md](developer/snippets/nestjs-mongoose-pitfalls.md) — 조용히 실패하는 NestJS/Mongoose 함정
  - [nestjs-e2e-test-harness.md](developer/snippets/nestjs-e2e-test-harness.md) — 아무것도 증명하지 못한 채 통과하는 e2e 스위트
  - [y-prosemirror-nodeselection-crash.md](developer/snippets/y-prosemirror-nodeselection-crash.md) — 협업 에디터 크래시 디버깅 노트
  - [electron-patterns.md](developer/snippets/electron-patterns.md) — 실제 프로젝트에서 나온 Electron 패턴
  - [cross-repo-api-contract-drift.md](developer/snippets/cross-repo-api-contract-drift.md) — 레포가 갈린 프론트·서버에서 계약이 조용히 어긋나는 지점
  - [mongo-migration-safety.md](developer/snippets/mongo-migration-safety.md) — migrate-mongo로 안전하게 데이터를 옮기는 규칙 (부분 인덱스, 이관 순서, 재실행 안전)
  - [figma-design-implementation.md](developer/snippets/figma-design-implementation.md) — 시안을 코드로 옮길 때 어긋나는 지점과 CDP 브라우저 실측
  - [notion-jira-reference-links.md](developer/snippets/notion-jira-reference-links.md) — 노션·피그마·Jira를 코드에서 참조할 때 깨진 것들
  - [dlai-spring-multitenant-pitfalls.md](developer/snippets/dlai-spring-multitenant-pitfalls.md) — Spring Boot 멀티테넌트 함정: Docker 29 Testcontainers, 빈 이름 충돌, 슬라이스 테스트가 못 잡는 500, NCP 체크섬, 공용 서킷
  - [dlai-front-e2e-pitfalls.md](developer/snippets/dlai-front-e2e-pitfalls.md) — KRDS Calendar·header, 조회 시 생성 알림의 캐시, 빌드본 e2e, QA 시트를 e2e로 옮기는 규칙
  - [korean-text-wrapping.md](developer/snippets/korean-text-wrapping.md) — `break-keep`이 공백 없는 한글을 넘치게 만드는 이유와 세 속성 해법
  - [google-fonts-korean-subset.md](developer/snippets/google-fonts-korean-subset.md) — 한글 웹폰트 30벌을 `text=` 서브셋 + `unicode-range` 병합으로 증분 로딩

## 🚀 Career — 사회적 자아와 성과 (표현 계층, developer/를 링크로 참조)

- [resume.md](career/resume.md) — 이력 기본 정보, 커리어 요약
- [portfolio/](career/portfolio/) — 프로젝트별 성과
  - [digital-learning-ai.md](career/portfolio/digital-learning-ai.md) — DLAI: 공공 AI 학습 서비스(Spring Boot·eGovFrame + React FSD)의 공지·알림·관리자 영역 (2026-09 ~, 현재 주력)
  - [edu-vibe.md](career/portfolio/edu-vibe.md) — Edu Vibe: K-12 바이브코딩 실습·학습관리 플랫폼 (아키텍처 설계 + 양쪽 레포 구현)
  - [edu-ai-course.md](career/portfolio/edu-ai-course.md) — goorm AI 맞춤형 교육 플랫폼 (구 `new-edu`)
  - [inos.md](career/portfolio/inos.md) — INOS (인문학 모임 플랫폼)
  - [bulk-mail-electron.md](career/portfolio/bulk-mail-electron.md) — Bulk Mail (Electron 데스크톱 앱)
  - [hufs-sinmumgo.md](career/portfolio/hufs-sinmumgo.md) — 한국외대판 청원24 (2025-07~)
  - [wekick.md](career/portfolio/wekick.md) — WeKick 대학 풋살 매칭 플랫폼
  - [rebid.md](career/portfolio/rebid.md) — Re:Bid 입찰 기반 업사이클링 중고 거래 (2024-05)
  - [chepl.md](career/portfolio/chepl.md) — ChePL 체육대회 운영 통합 플랫폼 (2024-03~04)
  - [yellowbook.md](career/portfolio/yellowbook.md) — Yellowbook 소상공인 재고·일정 관리 B2B SaaS (2024-03~04)
  - [challkathon.md](career/portfolio/challkathon.md) — CHALLKATHON 대상 수상 (합의 형성·소통 역할)
- [goals.md](career/goals.md) — 단기/장기 커리어 목표
- [interview-qa.md](career/interview-qa.md) — 예상 면접 Q&A
