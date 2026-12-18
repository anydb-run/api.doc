# buf

제로 카피 확장 가능 바이트 버퍼, 슬라이딩 스트림 읽기 버퍼 및 대/소엔디언 정수 읽기/쓰기 라이브러리로, Native, Wasm-GC, Wasm 및 JS 타겟을 모두 지원합니다.

`FixedArray[Byte]`를 하위 연속 저장소로 사용하며, 쓰기 측 `ByteBuf`는 인라인 정수 쓰기와 제자리 패칭을 제공하고, 읽기 측 `ReadBuf`는 상각 선형 시간의 슬라이딩 윈도우와 제로 카피 정수, ASCII, UTF-8 및 줄 구분자 검색을 지원하며, 유휴 상태로 복귀 시 용량을 축소하여 메모리를 반환합니다.

## 사용 예시

`moon.pkg`에 도입:

```moonbit
import {
  "anydb/api/buf",
}
```

`ByteBuf`로 바이너리 메시지를 조립하고 길이를 패칭하며, `ReadBuf`로 데이터 패킷을 스트림 파싱합니다:

```moonbit
// 용량 힌트에 따라 쓰기 버퍼를 생성하고, 식별자, 자리 표시 길이 및 페이로드를 순차적으로 기록
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// 슬라이딩 읽기 버퍼를 사용하여 필드와 줄 구분자를 증분으로 읽기
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## 인터페이스 설명

### 쓰기 버퍼

- `ByteBuf(capacity?)`: 선택적 초기 용량으로 쓰기 버퍼 생성
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: 기록된 바이트 수, 하위 용량 및 `FixedArray[Byte]` 조회
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: 버퍼 재사용, 길이 조정 또는 유휴 시 용량 축소
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: 단일 바이트, 고정 길이 배열 조각, `BytesView`, UTF-8 텍스트 및 할당 없는 10진수 정수 추가
- `utf8_byte_length(text)`: `write_string_utf8`과 일치하는 바이트 길이를 할당 없이 계산
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: 리틀엔디언 정수 추가 및 제자리 패칭
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: 빅엔디언 정수 추가 및 제자리 패칭
- `view()` / `to_bytes()`: 기록된 구간의 제로 카피 `BytesView` 반환 또는 불변 `Bytes` 내보내기

### 슬라이딩 읽기 버퍼

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: 상주 용량과 유휴 회수 상한이 있는 스트림 읽기 버퍼 생성
- `push(chunk)` / `consume(n)` / `clear()`: 청크 추가, 소비 윈도우 전진 이동, 한도 초과 후 소모가 0이 되면 상주 용량으로 축소
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: 미읽음 윈도우 조회, 인덱스 읽기, 제로 카피 뷰 슬라이싱 및 바이트 추출 지원
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: 카피 없는 빅엔디언 및 리틀엔디언 정수 읽기
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: SWAR 기반 할당 없는 부호 있는 10진수 ASCII 정수 파싱 및 오버플로우 검증
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: 제로 카피 ASCII 검사, 대소문자 무시 비교 및 문자열 디코딩
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: 단일 바이트, CRLF 및 빈 줄 구분 위치 찾기

### 고정 버퍼 및 텍스트 바이트 변환 도구

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: `BytesView`의 지정 오프셋에서 정수 읽기
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: `FixedArray[Byte]` 대상 리틀엔디언 직접 읽기/쓰기
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Latin-1 바이트와 단일 바이트 JS 문자열 양방향 변환

## 성능 벤치마크

${ ./bench.md }

평가 소스 코드 및 차트 스크립트는 [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench)를 참조하세요.
