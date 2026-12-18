# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen)에서 샘플 애플리케이션을 위해 자동 생성된 RPC 라우팅 분배 및 파라미터 인코딩/디코딩 연결 패키지입니다. 수동으로 편집하지 마세요.

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo)와 [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe)의 모든 공개 비동기 함수를 집계하여 안정적인 숫자 함수 ID 상수, 서비스 엔드포인트 어댑터 및 원클릭 마운트 함수를 제공합니다.

## 다시 생성

`demo/app/api` 아래의 인터페이스 정의를 수정한 후 코드 생성기를 실행하여 이 패키지 및 프론트엔드 선언을 갱신하세요.

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## 내보내는 인터페이스

- `mount(router, cfg?)`: `PUT /todo` 및 `PUT /probe` 라우트를 `@srv.Router`에 마운트하고 라우터를 반환합니다
- `todo_service(cfg?)` / `probe_service(cfg?)`: 각각 해당 그룹의 `@core.RpcService` 인스턴스를 생성합니다
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler`를 구현하는 정적 분배기 타입입니다
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: 각 원격 프로시저에 해당하는 `UInt32` 함수 ID 상수입니다
