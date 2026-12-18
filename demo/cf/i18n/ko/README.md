# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core)를 기반으로 Cloudflare Workers Wasm-GC에서 바이너리 RPC 및 CAPTCHA 인터페이스를 실행하는 백엔드 예제로, `cloudflare:sockets`를 통해 PostgreSQL 및 Valkey 노드를 탐지합니다(정적 파일 호스팅은 하지 않음).

동적 요청은 비-JSPI 콜백 브리지를 통해 MoonBit 코루틴으로 진입하여, 네이티브 진입점과 동일한 비즈니스 라우팅 및 다중 노드 장애 전환을 구현합니다.

프런트엔드 연동 디버깅(예: `Captcha.hix`)은 `~/rs/any/webc`에서 `bun dev`를 실행하고, 기본적으로 `18762` 포트를 리스닝하는 `bun demo/cf/dev.js`와 함께 사용하십시오.

## 아키텍처 및 재사용

- 타겟 간 프로브 어댑터 라이브러리 [demo/db](https://github.com/anydb-run/api/tree/main/demo/db)：`PG_URL` 및 `VK_URL` 파싱과 다중 노드 탐지 로직을 캡슐화하여 본 예시와 [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)에서 공통으로 호출
- 진입점 접착 코드 [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt)：모듈 초기화 시 `@cf_sock.init_cf_sockets()`, `@demo_db.register()` 및 라우팅 팩토리를 등록하고, 호스트에 `cf_on`과 `http_start`를 내보냄
- 소켓 브리지 진입점 [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): 순수 HTTP 브리지 기반으로 `cloudflare:sockets`를 마운트하며, [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js)가 요청을 브리지 계층으로 직접 전달
- 공통 스크립트 및 테스트 지원：[demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js)는 바이너리 프레임 인코딩/디코딩 및 함수 식별자 파싱을 담당하고, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js)는 `workerd` 실행 디렉터리를 구성하며, [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js)는 로컬 시뮬레이션 서비스를 제공

## 성능 및 크기 최적화

- 인라인 SIMD128 명령어：[buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg)는 `wasm` 및 `wasm-gc` 타겟에서 [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm)을 활성화하여 `@simd` 벡터 명령어로 버퍼 바이트 검색을 가속
- 통합 최적화 프리셋：[tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js)와 [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js)는 Cloudflare Workers가 지원하는 기능 세트를 유지 관리하며, [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js)와 [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js)에서 기본적으로 활성화
- 릴리스 축소와 디버깅 균형：Release 빌드는 `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` 및 `--strip-*`를 활성화하여 디버깅 섹션을 제거하며, Debug 빌드는 `-O1 -g`를 사용하여 디버깅 심볼을 유지하고, 스크립트는 `--opt`를 통해 최적화 수준을 덮어씀
- 링크 시 문자열 최적화：[demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg)는 `use-js-builtin-string`과 `imported-string-constants`를 활성화하고 `wasm_esm_integration_builtins`와 결합하여 문자열 브리지 크기를 축소

## 설정 설명

- 타겟 Worker 이름：로컬 `demo/cf/conf/cf/CF.js`에서 `CF_NAME`을 내보내거나 환경 변수 `CF_WORKER_NAME`으로 덮어쓸 수 있으며, 설정되지 않은 경우 [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)로 대체
- 인터페이스 자격 증명：`~/.config/token/cf.js`에서 `CF_TOKEN`과 `CF_ID`를 내보냄
- 데이터베이스 및 캐시 탐지: `demo/cf/conf/cf/env.js` 또는 환경 변수에 `PG_URL`, `VK_URL`을 설정하고, 여러 동등 노드는 영문 쉼표로 구분하며, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js)에서 이를 `secret_text`로 인식하여 업로드 및 바인딩

```sh
# 여러 노드 연결 문자열 예시
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## 실행 및 배포

```sh
# demo/native 및 demo/cf를 커버하는 엔드투엔드 테스트 실행(SIMD128, RPC, CAPTCHA 및 장애 전환 검증)
bun test ./demo/test.js

# 로컬 workerd 개발 서비스 시작(기본적으로 http://127.0.0.1:18762에서 리스닝)
bun demo/cf/dev.js

# Debug 및 Release 최적화 수준으로 빌드 결과물 각각 컴파일
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# 패키징 및 최적화 후 Cloudflare Workers에 업로드하여 배포하고 온라인 검증 실행
bun demo/cf/dist.js
```
