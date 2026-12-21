---
publish: false
---
# Backend - 개발 환경 표준화와 CI 게이트, AI 협업 가드레일 레퍼런스

기준 PR: `Tracktory/Backend` PR [#16](https://github.com/Tracktory/Backend/pull/16), 확인일 `2026-05-31`

## 개요

이 PR은 기능 추가보다 팀 개발 환경을 표준화하는 데 초점이 있다.

- 포매팅과 정적 분석을 `build` 바깥의 선택 항목이 아니라 `CI gate`로 끌어올렸다.
- 의존성 잠금과 lockfile 운영 규칙을 추가해 "내 로컬에서는 되는데 CI에서는 안 됨" 문제를 줄이려 했다.
- 로컬 개발용 MySQL과 CI 테스트용 MySQL을 최대한 비슷한 스펙으로 맞췄다.
- AI 도구를 쓰더라도 PR 생성, 코멘트 발행, 브랜치 rename 같은 외부 영향 액션은 가드레일로 제한했다.
- `CONTRIBUTING`, `README`, `ADR`, PR 템플릿을 함께 손봐서 코드 규칙과 협업 규칙을 문서로 고정했다.

## 왜 배울 만한가

실무에서는 코드 품질보다 "품질을 강제하는 운영 방식"이 더 오래 간다.

- formatter, linter, test가 있어도 사람마다 실행 습관이 다르면 규칙이 무너진다.
- DB가 필요한 테스트는 로컬과 CI 환경이 다르면 원인 파악 비용이 커진다.
- AI 사용이 늘수록 "무엇을 할 수 있는가"보다 "무엇을 하면 안 되는가"를 자동화하는 편이 안전하다.
- 문서, 훅, 템플릿, CI가 서로 따로 놀면 팀 규칙은 결국 구두 합의로만 남는다.

이 PR의 좋은 점은 이걸 개별 팁이 아니라 하나의 팀 운영 세트로 묶었다는 점이다.

## 핵심 포인트

### 1. 포매팅과 정적 분석은 선택이 아니라 게이트로 둔다

PR 본문 기준으로 `Spotless`, `Checkstyle`, `test`, `build JAR`를 CI 단계에 넣었다.

- formatter는 로컬 습관에 맡기지 않고 `spotlessCheck`로 서버에서 다시 검증한다.
- checkstyle은 코드 스타일을 "리뷰어 취향"이 아니라 빌드 규칙으로 이동시킨다.
- test와 build를 함께 넣으면 "테스트는 되지만 패키징은 안 되는" 상태를 미리 막을 수 있다.

실무 포인트:

- formatter와 linter는 리뷰 전에 떨어져야 리뷰어 시간을 아낀다.
- 품질 게이트는 PR마다 동일하게 돌고, 예외는 최소화해야 한다.
- PR 체크리스트도 실제 Gradle 명령과 맞춰야 문서와 운영이 어긋나지 않는다.

### 2. dependency locking은 재현 가능한 빌드의 출발점이다

이 PR은 `dependencyLocking { lockAllConfigurations() }`와 `gradle.lockfile`, 그리고 `.gitattributes`의 `merge=binary` 규칙을 함께 넣었다.

- lockfile만 추가하면 merge conflict 때 사람이 수동으로 고치려다 파일을 망치기 쉽다.
- `merge=binary`로 충돌 자체를 단순화하고, 충돌 후 재생성 절차를 팀 규칙으로 가져가는 쪽이 안전하다.
- base 브랜치 의존성이 바뀐 뒤 lockfile을 다시 생성해 정합을 맞춘 점도 운영적으로 중요하다.

실무 포인트:

- lockfile은 코드가 아니라 산출물에 가깝다. 수동 편집보다 재생성이 기본이다.
- 의존성 추가 PR과 lockfile 갱신 PR이 따로 놀면 리뷰가 어려워진다.
- 보안 라이브러리나 인증 라이브러리 변경이 들어오면 lockfile diff도 함께 봐야 한다.

### 3. 로컬 compose와 CI sidecar DB를 맞추면 테스트 신뢰도가 올라간다

PR 본문 기준으로 `compose.yaml`의 로컬 MySQL과 GitHub Actions `services:`의 MySQL을 비슷한 스펙으로 맞췄다.

- 앱이 DB 의존 테스트를 가진다면 H2 대체만으로는 운영 문제를 충분히 잡지 못할 수 있다.
- 로컬과 CI의 DB 종류, 버전, 초기 환경이 비슷할수록 재현이 쉬워진다.
- test step에 DB 자격과 dummy JWT secret을 명시해 테스트가 필요한 입력을 문서화했다.

실무 포인트:

- "테스트용 시크릿"도 왜 안전한지 주석이나 규칙으로 남겨야 한다.
- sidecar DB는 느릴 수 있지만, 인증/트랜잭션/JPA 동작이 중요한 서비스라면 가치가 크다.
- compose와 CI 설정이 서로 다른 방향으로 진화하지 않게 한 번에 관리하는 편이 낫다.

### 4. 시크릿 분리는 코드보다 설정 계층에서 먼저 고정한다

리뷰 포인트에 `application.yaml`의 `spring.config.import: optional:application-secret.yaml` 패턴이 포함되어 있었다.

- 기본 설정과 비공개 설정을 분리하면 저장소에 올려도 되는 정보 경계가 명확해진다.
- `optional` 패턴을 쓰면 팀원이 시크릿 파일 없이도 기본 부팅은 가능하게 설계할 수 있다.
- `.gitignore`에 비공개 자산 그룹을 함께 추가한 점도 설정 분리와 짝이 맞는다.

실무 포인트:

- 시크릿 분리는 "파일 이름 규칙", "ignore 규칙", "부팅 전략"이 함께 있어야 완성된다.
- README나 CONTRIBUTING에 예시 파일 생성 방법이 없으면 신규 인원이 바로 막힌다.

### 5. AI 협업도 권한 모델과 훅이 필요하다

이 PR에서 가장 흥미로운 부분은 `.claude/agents`, `.claude/hooks`, `.claude/commands`, `.claude/settings.json`이다.

- 리뷰 전용 서브에이전트와 PR 리뷰 초안 에이전트를 분리해 컨텍스트 오염을 줄이려 했다.
- `gh pr create`, standalone PR comment, branch rename API 같은 외부 가시 액션을 hook으로 차단했다.
- 단순 금지가 아니라 우회용 환경변수, 대안 절차, 사고 배경까지 함께 적어 팀 학습 비용을 줄였다.
- 세션 시작 컨텍스트 훅으로 브랜치, 최근 커밋, 이슈, PR 상태를 자동 주입해 작업 맥락을 복원했다.

실무 포인트:

- AI 도구 운영의 핵심은 성능보다 guardrail이다.
- 사람 리뷰를 대체하기보다 "초안 생성", "실수 방지", "컨텍스트 주입"에 먼저 쓰는 편이 안전하다.
- 사고가 났다면 금지 규칙만 추가하지 말고 왜 막는지 문서화해야 팀이 우회하지 않는다.

### 6. 팀 문서는 코드와 같이 바뀌어야 한다

이 PR은 `CONTRIBUTING.md`, `README.md`, `AGENTS.md`, `docs/adr/`, PR 템플릿을 같이 수정했다.

- 도구만 도입하고 사용법 문서가 없으면 결국 몇 명만 아는 시스템이 된다.
- PR 템플릿과 커밋 규칙이 실제 빌드 체인과 맞아야 협업 문서가 살아 있다.
- ADR이 같이 들어가면 "왜 이 규칙을 도입했는가"를 나중에도 복구할 수 있다.

실무 포인트:

- 팀 규칙은 README보다 CONTRIBUTING과 템플릿에 더 가까이 두는 편이 강제력이 높다.
- 문서 변경 없는 프로세스 변경은 오래 유지되기 어렵다.

## 이 PR에서 특히 참고할 만한 판단

### 1. 도구 추가보다 운영 시나리오를 함께 설계했다

formatter, linter, lockfile, compose, CI, hook, template, docs를 따로 도입하지 않고 한 번에 엮었다. 이 접근은 초기 비용은 크지만, 실제 팀 습관을 바꾸는 데는 더 효과적이다.

### 2. "사고 후 가드레일"이 문서와 코드에 함께 남아 있다

branch rename 가드처럼 실제 사고 사례를 규칙으로 승격한 점이 좋다. 실무에서는 이런 운영 메모가 쌓일수록 팀 생산성이 올라간다.

### 3. PR 본문이 리뷰 포인트를 미리 열어 줬다

어디를 중점으로 봐야 하는지 `build.gradle`, `ci.yml`, `application.yaml`, `SecurityConfig`, `AuthController`, 신규 인프라 파일로 명시했다. 큰 PR일수록 리뷰어의 시야를 안내하는 본문이 중요하다.

## 적용할 때 주의할 점

### 1. 인프라 표준화 PR에 기능 변경이 섞이면 리뷰 난이도가 급격히 올라간다

PR 유형은 chore인데 리뷰 포인트에는 `SecurityConfig`, `AuthController`도 들어 있다. 실제 동작 변경이 조금이라도 섞였다면, 가능하면 후속 PR로 분리하는 편이 더 낫다.

### 2. checkstyle을 비차단으로 둘지 차단으로 둘지 팀 합의가 필요하다

너무 빨리 강제하면 레거시 코드가 많은 팀은 반발이 크다. `ratchet` 전략이나 변경분만 검증하는 전략을 병행해야 도입 마찰이 줄어든다.

### 3. sidecar DB는 안정성을 주지만 CI 시간을 늘릴 수 있다

속도보다 신뢰가 중요한 테스트만 선별해서 DB 의존 테스트를 유지하는 기준이 필요하다.

### 4. AI guardrail은 문서 없이 두면 금방 우회된다

왜 금지하는지, 허용하려면 어떤 승인 절차가 필요한지 같이 적어야 팀 규칙으로 남는다.

## 내 작업에 바로 가져갈 체크리스트

- formatter, linter, test, build를 PR 게이트로 묶었는가
- lockfile 충돌 해결 전략을 문서와 `.gitattributes`까지 포함해 정했는가
- 로컬 DB와 CI DB가 너무 다르지 않은가
- 시크릿 분리 규칙이 `config import + gitignore + 문서` 세트로 존재하는가
- AI 도구 사용 시 금지해야 할 외부 가시 액션을 hook이나 wrapper로 막았는가
- PR 템플릿, CONTRIBUTING, README, ADR이 실제 운영 규칙과 맞물리는가

## 참고 링크

- [PR #16](https://github.com/Tracktory/Backend/pull/16)
- [Files changed](https://github.com/Tracktory/Backend/pull/16/files)
