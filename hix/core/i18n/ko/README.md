# hix/core

`hix` 서버 측 RPC 핵심 런타임으로, 일괄 요청 디코딩, 하위 호출의 동시 스케줄링, 완료 순서에 따른 응답 프레임 스트림 기록을 담당합니다.

응답 헤더 쓰기 배리어로 `Set-Cookie` 및 응답 헤더 작성을 조정하고, 일괄 컨텍스트 캐시를 통해 동일 일괄 내의 인증 정보·인증 코드 등 비동기 추출 결과를 재사용하며, 클라이언트 연결이 끊어지거나 타임아웃 시 미완료 작업을 자동으로 취소합니다.

프로덕션 통신 프로토콜 정의는 [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire)에서, HTTP 서비스 기반은 [http/srv](https://github.com/anydb-run/api/tree/main/http/srv)에서 확인하세요.

## 사용 예시

`moon.pkg`에 다음과 같이 도입합니다:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

`RpcHandler`를 구현하고 HTTP 서비스로 마운트합니다:

```moonbit
priv struct MyApi {
  ext_user : @core.ExtKey[String]
}

impl @core.RpcHandler for MyApi with fn func_meta(_self, func_id) {
  match func_id {
    1U => { is_stream: false, writes_head: false, name: "echo", }
    2U => { is_stream: false, writes_head: true, name: "signin", }
    3U => { is_stream: true, writes_head: false, name: "ticks", }
    _ => @core.FuncMeta::default()
  }
}

impl @core.RpcHandler for MyApi with fn call(self, ctx, func_id, _call_id, arg, tx) {
  match func_id {
    1U => {
      // 동일 일괄 내 다수 호출이 동일한 추출기 결과를 공유
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // writes_head를 선언한 후에는 응답 헤더와 Cookie를 안전하게 작성할 수 있습니다.
      @core.SetCookie(ctx).set_max("sid", "tok")
      @core.SetHeader(ctx).set("X-Role", "member")
      tx.send_ok("ok")
    }
    3U => {
      let stx : @core.StreamTx[UInt32] = @core.StreamTx(tx)
      for i in 0U..<5U {
        if !stx.send(i) {
          break
        }
      }
      tx.send_status(StreamEnd)
    }
    _ => tx.send_status(MissFunc)
  }
}

// 라우터에 마운트하고 일괄 처리 파라미터를 구성합니다.
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## 인터페이스 설명

### 서비스 스케줄링 및 구성

- `RpcHandler`: 서버 엔드포인트 분기 트레이트로, `func_meta(func_id)`와 비동기 `call(ctx, func_id, call_id, arg, tx)`를 포함합니다.
- `FuncMeta`: 함수 정적 스케줄링 메타데이터로, `is_stream`·`writes_head`·`name` 필드를 포함하며 `FuncMeta::default()`로 기본값을 생성할 수 있습니다.
- `RpcConfig`: 일괄 제한 및 타임아웃 구성으로, `batch_limit`·`max_arg_len`·`max_body_len`·`call_timeout_ms`·`stream_timeout_ms`·`head_barrier_timeout_ms`를 포함합니다.
- `RpcConfig::max_raw_len()`: 메타데이터 오버헤드를 포함한 요청 본문 바이트 상한을 계산합니다.
- `RpcService(handler, cfg?)`: `RpcHandler`를 `@srv.Service`로 감싸고, `PUT` 일괄 요청을 수신하여 프레임을 스트림으로 반환합니다.
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: 응답 헤더 쓰기 배리어의 기본 대기 타임아웃(밀리초)

### 일괄 컨텍스트 및 추출기

- `Ctx(req, extra_li?, resp_headers?)`: 단일 HTTP 일괄 요청에서 공유되는 실행 컨텍스트
- `Ctx::extract(key, loader)`: 타입화된 키 `ExtKey[T]`에 따라 동일 일괄 내에서 `loader`를 단 한 번만 실행하고 결과 또는 오류를 캐시합니다.
- `ExtKey()`: 전역적으로 고유한 일괄 추출기 타입 키를 할당합니다.
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: 하위 요청 헤더, 도메인, 분석된 클라이언트 IP, 요청 속성 및 환경 변수를 읽습니다.
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: 타입 바이트에 따라 일괄 확장 페이로드 또는 인증 코드 답안을 읽습니다.
- `Ctx::resp_headers()`: 쓰기 배리어 해제 후 전송될 응답 헤더 모음을 가져옵니다.
- `ClientIp` / `extract_client_ip(ctx)`: `@mw.RealIp` 또는 상대 주소 분석을 거쳐 추출된 클라이언트 IP로, `to_string()`으로 문자열 변환이 가능합니다.
- `SetHeader(ctx)`: `set(name, value)`와 `append(name, value)`를 제공하여 응답 헤더를 작성합니다.
- `SetCookie(ctx)`: `set(attr)`·`set_max(name, value, domain?)`·`del(name, domain?)`를 제공하여 `Set-Cookie`를 작성합니다.

### 응답 프레임 및 스트림 전송

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: 성공 상태 프레임 및 `icode` 인코딩 반환 값을 전송합니다.
- `FrameTx::send_err(err)`: 비즈니스 오류 프레임 및 `icode` 인코딩 오류 값을 전송합니다.
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: 지정된 프로토콜 상태 프레임을 전송하고 쓰기 배리어를 자동으로 해제합니다.
- `FrameTx::release_head()` / `FrameTx::is_closed()`: 쓰기 배리어를 수동으로 해제하거나 클라이언트 연결이 끊어졌는지 확인합니다.
- `StreamTx(tx)`: `FrameTx`를 감싼 서버 측 스트림 전송기로, `send(item)`·`send_raw(payload)`·`is_closed()`를 제공합니다.
- `StatusError`: 추출기 또는 보조 로직에서 발생하는 상태 예외로, `Status(@wire.State, Bytes)`·`from_state(state)`·`with_payload(state, val)`·`message()`를 포함합니다.
