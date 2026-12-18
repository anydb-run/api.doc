# hix/gen

`hix` RPC 코드 생성기는 서버 측 API 소스 코드에서 MoonBit 라우팅 분배 코드와 프론트엔드 JS/TS 호출 스텁을 자동으로 생성합니다.

지정된 디렉터리 내의 MoonBit `pub async fn` 인터페이스와 `#icode._` 데이터 타입을 스캔하여 안정적인 숫자 함수 ID를 자동으로 할당하고 영구 저장합니다(삭제된 함수의 자리 표시자도 유지). 동시에 `icode` 인코더/디코더, 서버 측 `RpcHandler` 어댑터 및 프론트엔드 타입 선언을 생성합니다.

서버 측 런타임은 [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)를, 프로토콜 정의는 [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire)를 참조하세요.

## 실행 방식

이 도구는 Native 타겟에서만 빌드 및 실행되며, 명령줄 인수를 통해 스캔 디렉터리와 출력 경로를 지정합니다:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

자주 사용하는 명령줄 인수 설명:

- `--api <dir>`: 스캔할 API 그룹 루트 디렉터리, 기본값은 `api`
- `--gen <dir>`: 생성된 MoonBit 분배 코드 출력 디렉터리, 기본값은 `gen`
- `--js <dir>`: 생성된 JS 및 `.d.ts` 클라이언트 코드 디렉터리, 기본값은 `web/ui`
- `--pkg-prefix <mod/path>`: API 그룹 패키지의 전체 모듈 접두사(필수, 예: `anydb/api/demo/app/api`)
- `--write-pkg`: `<gen>/moon.pkg`를 강제로 덮어쓰기(기본값은 해당 파일이 존재하지 않을 경우에만 생성)
- `-h` / `--help`: 명령줄 사용법 설명을 출력

## 스캔 규칙 및 생성 결과물

### 인식되는 파라미터 역할

생성기는 `pub async fn`의 파라미터 타입에 따라 런타임 컨텍스트를 자동 주입하거나 온라인 파라미터를 디코딩합니다:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: 요청 컨텍스트와 응답 헤더/Cookie 쓰기 핸들러를 주입(`SetCookie` 또는 `SetHeader`를 선언하면 자동으로 `writes_head: true`로 표시)
- `@core.StreamTx[T]`: 함수를 스트리밍 엔드포인트(`is_stream: true`)로 표시하고 스트리밍 송신기를 래핑
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: 필요에 따라 비동기 추출기를 주입하고 프론트엔드의 해당 인증 또는 캡차 바인딩을 생성
- 기타 일반 파라미터: 온라인 입력 파라미터에 따라 처리하고 해당 `icode` 디코더를 생성

### 생성 파일 설명

- `<api>/<group>/*.icode.mbt`: API 소스 코드에서 `#icode._`로 표시된 타입에 대한 인코더/디코더를 생성
- `<gen>/func.mbt`: `FUNC_<GROUP>_<FUNC>` 상수 매핑과 `// removed: ...` 형태의 과거 자리 표시자 주석을 영구 저장
- `<gen>/<group>.mbt` 및 `<gen>/<group>.icode.mbt`: 각 그룹의 `RpcHandler` 구현, 서비스 생성기 및 다중 파라미터 디코더
- `<gen>/mount.mbt` 및 `<gen>/moon.pkg`: 모든 `PUT /<group>` 라우팅을 한 번에 마운트하는 `mount` 함수와 패키지 의존성 목록
- `<js>/<Group>.hix/api.js` 및 `api.d.ts`: 그룹별로 출력되는 프론트엔드 `icode` 인코더/디코더 및 호출 인터페이스
