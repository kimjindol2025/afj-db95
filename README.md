# afj-db95

FreeLang Script의 공식 관계형 데이터베이스를 목표로 하는 프로젝트입니다.

공식 계획과 1.0 완료 기준은 [`docs/official-db-plan.md`](docs/official-db-plan.md)에
고정합니다.
상용서비스 승격의 단일 판정표는
[`docs/commercial-readiness-matrix.md`](docs/commercial-readiness-matrix.md)에서
관리합니다.
상용화 전체 순서는 [`docs/commercial-9-stage-plan.md`](docs/commercial-9-stage-plan.md)에
기록합니다.

## 현재 단계

현재는 실행 가능한 관계형 코어, JSON Lines WAL, fd_fsync 기반 durable
transaction 복구 기준선을 제공합니다. 아직 공식 1.0 DB는 아닙니다.
현재 Native 상용 준비는 HOLD입니다. 전체 원본 시험의 실패와 실행 프로필은
[`Native 전체 진단`](docs/NATIVE-RELEASE-20261120.md)에 보존합니다.
TCP SQL 커밋 결과가 불확실하면 `COMMIT_OUTCOME_UNKNOWN`을 반환하고 이후
접근을 차단하며, 새 프로세스 복구와 결과 확인이 필요합니다.
[`커밋 안전성 근거`](docs/NATIVE-COMMIT-HEALTH.md)의 scoped 통과를 실제
프로토콜·TLS·장기 부하·운영 검증 완료로 합치지 않습니다.
별도 [Native 서비스 시험](docs/NATIVE-SERVICE-LOAD.md)은 8개 연결·5분 부하를
통과했지만, 그 실제 14,664행 WAL의 새 프로세스 복구는 메모리 할당 오류로
실패했습니다. 이 대량 복구 결함은 현재 배포 차단 사유입니다.
새 [Native MariaDB 표준 클라이언트 시험](docs/NATIVE-MARIADB-CLIENT.md)은
FreeLang 판정과 고정 Bash 호스트로 원본 CREATE·INSERT·SELECT 및 정확한 출력
검사를 통과했습니다. 이 실행 경로의 Node/Python은 0회이며, 원본 JS 게이트의
실패와 전체 상용 판정은 별도로 유지합니다.

- 테이블 생성
- 행 삽입
- 전체 조회
- 기본 조건 조회
- 행 수정·삭제
- 최소 DDL: `ALTER TABLE ... ADD COLUMN`, `DROP TABLE`
- 스키마 메타데이터 보관
- 변경 이벤트 WAL 기록
- WAL 이벤트 재생을 통한 메모리 복구
- prepare/commit marker와 torn transaction 복구
- fd_fsync durable append
- 엔진 catalog 통합 트랜잭션: COMMIT/ROLLBACK/SAVEPOINT

외부 MariaDB 호환 corpus와 대규모 장애 주입은 공식 1.0 전 검증 과제로 남아 있습니다.

## 알려진 제한

- 한 번에 트랜잭션 하나만 열 수 있습니다. 열린 동안 다른 연결의 `BEGIN`과 쓰기는 `TRANSACTION_BUSY`로 거부됩니다.
- `utf8mb3`(`utf8`) 연결에서는 이모지 같은 4바이트 문자가 대체 문자로 보입니다. 원문 보존에는 `utf8mb4` 연결이 필요합니다.

## 실행

```text
export AFJ_BOOTSTRAP=/path/to/freelang-afj/bootstrap.js
node "$AFJ_BOOTSTRAP" run src/afj-db95.fls
```

TCP 운영 인스턴스는 환경변수로 인스턴스별 WAL 위치와 root 비밀번호를 지정할 수
있습니다. 미설정 시 기존 개발 기본값을 사용합니다.

```text
AFJ_DB_MODE=production
AFJ_DB_WAL=/var/lib/afj-db95/catalog.wal
AFJ_DB_ROOT_PASSWORD=<운영용-비밀번호>
AFJ_DB_READ_USER=<read-only-사용자>
AFJ_DB_READ_PASSWORD=<read-only-비밀번호>
AFJ_DB_AUDIT_LOG=/var/log/afj-db95/audit.jsonl
AFJ_DB_AUTH_STATE=/var/lib/afj-db95/auth-state.jsonl
AFJ_DB_PORT=43995
AFJ_DB_BIND_HOST=127.0.0.1
AFJ_DB_MAX_SESSIONS=64
AFJ_DB_SESSION_TTL_MS=3600000
AFJ_DB_MAX_AUTH_FAILURES=5
AFJ_DB_AUTH_LOCKOUT_MS=60000
AFJ_DB_PASSWORD_MIN_LENGTH=8
AFJ_DB_RATE_MAX_REQUESTS=60
AFJ_DB_RATE_WINDOW_MS=60000
AFJ_DB_LOCK_WAIT_TIMEOUT_MS=5000
AFJ_DB_REQUEST_TIMEOUT_MS=10000
AFJ_DB_PAGE_CACHE_PAGES=64
AFJ_DB_TLS_CERT=/etc/afj-db95/server.crt
AFJ_DB_TLS_KEY=/etc/afj-db95/server.key
AFJ_DB_TLS_BIND_HOST=127.0.0.1
AFJ_DB_TLS_PORT=43996
AFJ_DB_TLS_IDLE_TIMEOUT_MS=60000
AFJ_DB_TLS_CA=/etc/afj-db95/clients-ca.crt
AFJ_DB_TLS_REQUIRE_CLIENT_CERT=0
```

`AFJ_DB_MODE=production`에서는 WAL 경로, root 비밀번호, audit log, 인증 상태
경로를 반드시 지정해야 합니다. audit log 경로는 인증 성공·실패와 권한 변경을
JSON Lines로 기록하고, 인증 상태 파일은 역할·권한·비밀번호 해시를 JSON Lines로
복구합니다. 인증 상태 파일에는 평문 비밀번호를 저장하지 않으며 WAL·audit log와
같이 접근권한을 제한해야 합니다. `/tmp` 기본 WAL 경로와 `development-only` 기본 비밀번호는 개발
모드에서만 허용됩니다. 외부 bind 주소가 필요하면 운영 네트워크 주소를
명시적으로 지정하고 방화벽·TLS·접근제어를 함께 구성해야 합니다.
`AFJ_DB_READ_USER`와 `AFJ_DB_READ_PASSWORD`를 함께 지정하면 시작 시
`read-only` role과 `db.read` 전용 사용자를 auth state에 부트스트랩합니다.
해당 사용자는 SELECT만 허용되며 INSERT/UPDATE/DDL은 `PERMISSION_DENIED`로
거부됩니다. 기존 auth state에 사용자가 있으면 비밀번호를 자동 교체하지 않으므로
rotation은 별도 운영 절차로 수행해야 합니다.
동시 세션 수는 `AFJ_DB_MAX_SESSIONS`로 제한하며 허용 범위는 1~4096입니다.
사용자별 반복 인증 실패는 `AFJ_DB_MAX_AUTH_FAILURES` 횟수 후
`AUTH_LOCKED`로 차단하며 허용 범위는 1~100입니다. 시간 기반 해제와 IP별
해제 시간은 `AFJ_DB_AUTH_LOCKOUT_MS`로 지정하며 1초~1시간 범위입니다.
비밀번호 교체는 `rotate-password` 경로에서 수행하며 새 비밀번호는 기본 8자
이상이어야 합니다. IP별 rate limit은 현재 FreeLang TCP 런타임이 원격 IP를
노출하지 않아 연결별 rate limit을 먼저 적용하고, IP 단위는 후속 런타임 게이트입니다.
연결별 rate limit은 `AFJ_DB_RATE_MAX_REQUESTS`와 `AFJ_DB_RATE_WINDOW_MS`로
설정하며 기본값은 60회/60초입니다.
table lock 충돌은 `AFJ_DB_LOCK_WAIT_TIMEOUT_MS` 후 `LOCK_TIMEOUT`으로 종료하며,
timeout transaction은 staged 변경과 lock을 함께 rollback합니다. 허용 범위는
1ms~1시간입니다.
줄바꿈 없는 TCP 요청은 `AFJ_DB_REQUEST_TIMEOUT_MS` 후 `REQUEST_TIMEOUT`으로
연결을 종료하고 누적 buffer를 삭제합니다. 허용 범위는 100ms~1시간입니다.
page-set 읽기는 `AFJ_DB_PAGE_CACHE_PAGES`로 bounded LRU cache 크기를 제한하며,
허용 범위는 1~4096 page입니다. page 원문 fingerprint가 바뀌면 cache hit를
사용하지 않아 외부 파일 손상을 숨기지 않습니다.
세션은 `AFJ_DB_SESSION_TTL_MS` 후 자동 만료되며, 만료 시 prepared statement,
transaction, lock을 함께 정리합니다. 허용 범위는 1초~24시간입니다.

모니터링은 TCP JSON 요청 `{"type":"health"}`를 인증 없이 사용할 수 있습니다.
응답의 `ok`, `service`, `status`, `wal` 필드를 readiness/liveness 점검에 사용합니다.
운영 카운터는 TCP JSON 요청 `{"type":"metrics"}`로 인증 없이 조회할 수 있으며,
`queries`, `commits`, `rollbacks`, `errors`를 반환합니다. 이 endpoint는 원격
알림 시스템을 대체하지 않으므로 canary/alert 연결은 상용 승격 조건에 남습니다.
인증된 세션은 `{"type":"shutdown","token":"..."}` 요청으로 graceful shutdown을
수행할 수 있습니다. 포트는 `AFJ_DB_PORT`로 지정하며 1~65535 범위만 허용합니다.
bind 주소는 `AFJ_DB_BIND_HOST`로 지정합니다. 개발 모드의 기존 기본값은
`0.0.0.0`이고, production 모드의 안전한 기본값은 `127.0.0.1`입니다.
상용 연결 정본은 FreeLang runtime의 native TLS listener입니다. production에서
localhost 밖 bind는 인증서·키 없이는 거부되고, 인증서·CA·선택적 client cert를
지정하면 native TLS로만 열립니다.

```bash
node tools/afj-tls-proxy.js
```

adapter는 기존 호환성 경로로 유지하며 상용 정본이 아닙니다. native 경로에서
CA/mTLS, client hostname verification, 평문 우회 차단과 인증서 교체 장애
테스트를 release gate로 검증합니다.
기존 HTTP adapter는 개발·계약 테스트 전용이며 `AFJ_DB_MODE=production`에서
시작되지 않습니다.

운영 후보 gate는 `AFJ_BOOTSTRAP=/path/to/freelang-afj/bootstrap.js bash tests/release-gate.sh`로 실행합니다. 결과는
`docs/release-gate-report.md`에 기록되며, 자동 회귀가 모두 통과해도 TLS,
MariaDB wire protocol, 완전한 MVCC와 대규모 soak 같은 미완료 게이트가 있으면
`BLOCKED`로 종료합니다.

## 목표

MariaDB 내부 구현을 복제하는 것이 아니라, 주요 SQL·트랜잭션·운영 기능을 FreeLang Script로 단계적으로 호환합니다.
현재 실행 가능한 compatibility scorecard는 88%이며, 미검증 기능을 완료로
계산하지 않습니다. 이 수치는 공식 1.0 릴리스 판정이 아니라 현재 회귀 세트의
검증 상태를 나타냅니다.
