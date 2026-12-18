# demo/native

샘플 애플리케이션의 네이티브 HTTP 백엔드 엔트리포인트로, 바이너리 RPC 인터페이스 라우팅, 인증 코드 엔드포인트 및 네이티브 프로세스 운영 관리 파라미터를 제공합니다(정적 파일 호스팅은 제외).

서비스는 시작 시 [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db)을 호출하여 탐지 훅을 등록하고, 네이티브 환경에서 [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf)와 동일한 PostgreSQL 및 Valkey 장애 조치 탐지 로직을 실행합니다.

프론트엔드 연동 테스트(예: `Captcha.hix`) 시 `~/rs/any/webc`에서 `bun dev`를 실행하고, 기본적으로 `18762` 포트를 리스닝하는 본 백엔드 서비스와 함께 사용하세요.

## 설정 항목

환경 변수를 통해 리스닝 주소와 백엔드 연결 대상을 제어합니다：

- `HOST`와 `PORT`: 리스닝 호스트와 포트로, 기본값은 `127.0.0.1`과 `18762`

- `PG_URL` 및 `VK_URL`: 선택적 PostgreSQL / Valkey 연결 문자열로, 쉼표로 구분된 여러 동등 노드 주소를 지원합니다.

- `REUSE_PORT` 및 `PIN_CPU`: 포트 재사용 스위치 및 CPU 코어 고정 번호

- `CTRL_UDS` 및 `READY_FILE`: 제어 소켓 경로 및 준비 완료 포트 알림 파일. 테스트 스크립트가 서비스 시작을 동기화 대기하는 데 사용합니다.

## 빌드 및 테스트

```sh
# 네이티브 백엔드를 컴파일하고 시작합니다(기본적으로 http://127.0.0.1:18762에서 리스닝)
moon run --target native demo/native

# demo/native 및 demo/cf를 포괄하는 종단 간 테스트 실행
bun test ./demo/test.js
```
