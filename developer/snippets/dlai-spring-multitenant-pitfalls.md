---
title: Spring Boot 멀티테넌트 서버에서 밟은 함정 (DLAI)
area: developer
tags: [spring, java, mongodb, testcontainers, resilience4j, ncp, 멀티테넌트, 디버깅]
created: 2026-12-02
updated: 2026-12-02
status: draft
---

# Spring Boot 멀티테넌트 서버에서 밟은 함정

[[digital-learning-ai]] 서버(Spring Boot 3.5, Java 21, MongoDB)에서 2026-10 ~ 11에 겪은 것. 증상 → 진짜 원인 → 확인 방법 순.

## 1. Docker 29에서 Testcontainers가 Docker를 못 찾는다

- **증상**: `Could not find a valid Docker environment` (400).
- **원인**: Testcontainers에 내장된 docker-java의 기본 API 버전을 Docker 29가 거절한다. `DOCKER_API_VERSION` 환경변수는 먹지 않는다.
- **해결**: `JAVA_TOOL_OPTIONS=-Dapi.version=1.44 ./gradlew --no-daemon integrationTest`
- Gradle 데몬이 이미 떠 있으면 새 환경변수를 받지 않는다. `--no-daemon`이 빠지면 고친 것처럼 보이고 그대로 실패한다.

## 2. 모듈이 달라도 빈 이름은 하나의 공간이다

- **증상**: 기동 시 `ConflictingBeanDefinitionException`.
- **원인**: 단일 컴포넌트 스캔이라 서로 다른 모듈의 같은 단순 이름 `@Component`가 충돌한다.
- **왜 늦게 보이나**: 단위 테스트, lint, 구조 검사기가 전부 통과한다. **앱을 띄워야만** 드러난다.
- **확인**: 클래스 이름을 짓거나 옮기기 전에 저장소 전체에서 같은 단순 이름을 grep. 옮긴 뒤에는 기동까지 확인. 기존 클래스의 접두어는 충돌 회피용일 수 있으니 떼지 않는다.

## 3. 슬라이스 테스트는 테넌트 가드를 지나지 않는다

- **증상**: 테스트는 통과하는데 실서버에서 목록 조회가 500.
- **원인**: 테넌트 격리 프록시가 aggregation stage를 허용 목록으로 검사하는데, 목록 번호용 `$setWindowFields`가 목록에 없었다. `@DataMongoTest` 슬라이스는 이 프록시를 거치지 않는다.
- **교훈**: 새 aggregation stage를 쓰면 통합 테스트(실제 앱 컨텍스트)로 한 번은 지나가게 한다.

## 4. NCP Object Storage는 AWS SDK의 기본 체크섬을 거절한다

- **증상**: 업로드가 서버에서는 503, 스토리지 응답은 403 AccessDenied.
- **원인**: AWS SDK v2 2.30부터 PutObject에 CRC32 체크섬 헤더가 기본으로 붙는다. NCP가 이를 받지 않는다.
- **해결**: S3 클라이언트를 `requestChecksumCalculation(WHEN_REQUIRED)`로 만든다.
- **지키는 장치**: WireMock 통합 테스트가 업로드 PUT에 그 헤더가 **없음**을 단언한다. SDK를 올려도 조용히 되돌아가지 않는다.

## 5. 기관 수만큼의 동시 호출이 공용 서킷을 연다

- **증상**: 비용 리포트가 느려진 뒤 무관한 AI 응답 성능 화면까지 막힌다.
- **원인**: 테넌트마다 외부 API를 동시에 부르다 실패가 몰리면 같은 서킷을 쓰는 모든 호출이 차단된다.
- **해결**: 용도별 전용 서킷. HALF_OPEN의 시험 호출 수도 동시 호출 수에 맞춘다.

## 6. `thenApply`로 이은 future는 취소가 원천에 닿지 않는다

- 대기 초과 시 넘겨받은 future를 취소하는 유틸에 **변환을 붙인 future**를 넘기면, 취소되는 것은 파생 future뿐이고 실제 요청은 계속 돈다.
- 원천 future를 그대로 넘기고, 변환은 결과를 받은 뒤에 한다.

## 7. `StreamingResponseBody`와 인증 게이트

- ASYNC 디스패치에서는 관리자 게이트가 인증 주체를 찾지 못해 응답이 끊겼다.
- 대용량 CSV는 `HttpServletResponse`에 동기로 쓰되 저장소 커서를 흘려 읽어 메모리에 쌓지 않는다. 셀은 수식 주입을 막는다.

## 8. 작은 것들

- 공백만 있는 문자열에는 NBSP와 전각 공백이 포함된다. 요청 검증에서 막거나 `null`로 정규화해 "없음"을 하나로 둔다.
- 날짜 경계 판단은 KST로, 시각은 `Clock`을 주입해 테스트에서 고정한다.
- 조회 조건이 복합 인덱스의 **앞 필드**를 쓰지 않으면 인덱스를 타지 못한다. 실제 조회 조건에 맞춰 단일 인덱스로 바꿨다.
- 로컬에서 서버를 띄울 때: 포트가 비어 있을 때만, 내가 띄운 PID만 종료한다. 컴파일은 빌드 산출물을 덮어쓰므로 브랜치를 바꾸면 떠 있던 서버가 다른 코드로 돈다.

## 관련

- [[nestjs-mongoose-pitfalls]] — 같은 "조용히 실패" 계열의 NestJS판
- [[nestjs-e2e-test-harness]] · [[2026-12-02-dlai-notice-notification-design]]
