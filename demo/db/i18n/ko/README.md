# demo/db

`native`、`wasm`、`wasm-gc` 타겟 전반에 걸친 데이터베이스 및 캐시 탐지 어댑터 라이브러리로, 명령줄 로컬 서비스와 엣지 함수 진입점 사이의 중복 연결 코드를 제거하는 데 사용됩니다.

PostgreSQL과 Valkey의 피어 연결 및 탐지 구현을 [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe)에 등록하여, 핵심 비즈니스 패키지가 데이터베이스 클라이언트 의존성을 완전히 배제하도록 합니다.

## 사용 및 인터페이스

호스트 진입점 패키지의 `moon.pkg`에 도입한 후, 서비스 시작 단계에서 한 번만 등록하면 됩니다.

```moonbit
// 서비스 초기화 시 데이터베이스 및 캐시 탐지 훅을 등록합니다
@demo_db.register()

// 연결 문자열(쉼표로 구분된 다중 피어 노드 주소 지원)을 직접 전달하여 탐지를 실행할 수도 있습니다
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

인터페이스 반환값 규약은 다음과 같습니다.

- 입력이 비어 있거나 모든 항목이 공백일 경우 `"skipped"`를 반환합니다

- 모든 피어 노드를 순차적으로 파싱하여 `@pg.PeerClient::connect`(`SELECT version()` 실행) 또는 `@vk.PeerClient::connect`(`@vk.ping` 실행)를 호출하며, 첫 노드에 도달할 수 없으면 자동으로 다음 노드로 전환합니다

- 탐지에 성공하면 `"ok: <서버가 반환한 텍스트>"`를, 실패하면 `"err: <오류 메시지>"`를 반환합니다

TLS, 타임아웃, 인증 등 추가 연결 매개변수는 [pg](https://atomgit.com/anydb/api/tree/main/pg) 및 [vk](https://atomgit.com/anydb/api/tree/main/vk)의 URI 파서를 재사용합니다.
