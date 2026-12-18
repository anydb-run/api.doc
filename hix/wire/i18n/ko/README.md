# hix/wire

`hix` RPC 바이너리 라인 프로토콜 정의 및 제로 카피 프레임 인코딩/디코딩 라이브러리.

클라이언트의 배치 요청 `CallLi`(`icode` 인코딩)와 서버 측 스트리밍 응답 프레임 `Frame`의 라인 포맷을 정의하며, 부호 없는 가변 길이 정수 LEB128 인코딩/디코딩, 상태 열거 매핑 및 배치 경계 검증을 내장합니다.

런타임 스케줄링 구현은 [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)를 참조하세요.

## 사용 예시

`moon.pkg`에 도입:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

배치 요청을 구성·검증하고 응답 프레임을 인코딩/디코딩:

```moonbit
// 확장 데이터를 포함하는 배치 호출을 구성하고 경계를 검증
let batch = @wire.CallLi(
  [1U],
  [7U],
  [b"\xaa\xbb"],
  extra_li=[@wire.CallExtra(CaptchaAnswer, b"ans")],
)
if batch.check() is None {
  let req_bytes = batch.icode_encode()
  let decoded_req = @wire.CallLi::icode_decode(req_bytes)
  ignore(decoded_req)
}

// 인코딩하고 응답 프레임을 스트리밍으로 순회
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## 인터페이스 설명

### 배치 요청 및 확장

- `CallLi(id_li, func_li, arg_li, extra_li?)`: 단일 HTTP 요청에 포함되는 배치 호출 설명으로, `icode_encode()`, `icode_decode(bytes, limit?)` 및 `check(batch_limit?, max_arg_len?, max_body_len?)`를 통한 파라미터 유효성 검증을 지원합니다
- `CallExtra(ExtraKind, Bytes)`: 전체 배치 요청에 부가되는 확장 페이로드로, 필드는 `kind`와 `data`입니다
- `ExtraKind`: 확장 유형 열거로, 현재 `CaptchaAnswer` 및 `to_byte()` 변환 메서드를 제공합니다
- `EXTRA_CAPTCHA_ANSWER`: 캡차 답변 확장 유형의 바이트 상수
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: 단일 배치 호출 상한, 단일 파라미터 길이 상한 및 전체 요청 본문 상한의 기본값

### 응답 프레임 및 상태 머신

- `Frame(call_id, state, payload)`: 단일 RPC 응답 프레임 구조로, 포맷은 `varint(call_id) | state(1B) | varint(len) | payload`입니다
- `Frame::encode()` / `Frame::encode_into(buf)`: `Bytes`로 인코딩하거나 `@buf.ByteBuf`에 직접 추가 기록
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: 지정된 오프셋에서 단일 프레임 또는 제로 카피 페이로드 슬라이스를 디코딩하고, 다음 프레임의 오프셋 위치를 반환
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: 모든 응답 프레임을 디코딩하거나 프레임 단위로 콜백 순회(콜백이 `false`를 반환하면 조기 종료)
- `State`: 프레임 상태 열거로, `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`를 포함하며 `to_byte()`, `from_byte(b)` 및 `is_terminal()`을 제공합니다
- `FrameError`: 프레임 디코딩 오류 유형으로, `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)`를 포함하며 `message()`를 제공합니다
