# icode-gen

`anydb/icode`의 정적 코드 생성 명령줄 도구로, `moonbitlang/parser`의 공식 구문을 기반으로 `#icode.*` 외부 속성을 분석하여 리플렉션이 없는 인코딩/디코딩 코드를 생성합니다。

## 설치

```bash
moon install anydb/icode/icode-gen
```

기본적으로 `~/.moon/bin/icode-gen`에 설치됩니다.

## 명령줄 사용법

프로젝트 루트 디렉터리 또는 지정된 디렉터리에서 실행합니다:

```bash
# 현재 디렉터리를 스캔하여 *.icode.mbt를 생성하거나 업데이트
icode-gen

# 지정된 패키지 또는 파일만 스캔
icode-gen src/model.mbt lib/

# 생성된 파일이 최신인지 확인(CI에 적합, 만료 시 0이 아닌 종료 코드 반환)
icode-gen --check
```

## 구성 및 어노테이션

`#icode.*`를 사용하는 패키지 디렉터리에 `moon.pkg`를 구성하세요(2단계 외부 도구 속성은 기본적으로 경고가 전혀 발생하지 않아 컴파일러 경고를 차단할 필요가 없습니다)：

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen`은 패키지 디렉터리의 `moon.pkg`에서 `@별칭`(기본값 `@icode`. `"anydb/icode/lib"`을 직접 임포트하여 별칭이 없는 경우 `@lib` 사용)을 자동으로 읽습니다.

지원되는 유형 및 필드 어노테이션:

- `#icode._`: 인코더와 디코더를 모두 생성합니다
- `#icode.encode` / `#icode.decode`: 인코딩 또는 디코딩 로직만 생성합니다(별도로 또는 조합하여 지정할 수 있습니다)
- `#icode.default`(구조체 또는 마지막 필드에 지정): 구버전 데이터를 디코딩할 때 `Default::default()`에 따라 누락된 마지막 필드를 채울 수 있습니다
- `#icode.default(expr)`(필드에 지정): 누락된 필드를 사용자 정의 기본 표현식으로 초기화합니다
- `#icode.skip`: 해당 필드의 직렬화 및 역직렬화를 건너뜁니다

## 디렉터리 스캔 규칙

`icode-gen`은 일반 `.mbt` 소스만 처리하며 `*.icode.mbt`, `*_test.mbt`, `*_wbtest.mbt`는 건너뜁니다. 스캔 시 아래 빌드·종속성·숨김 디렉터리를 자동으로 건너뛰며, 끊어진 링크 오류를 방지하기 위해 심볼릭 링크를 추적하지 않습니다:

- `.`으로 시작하는 모든 디렉터리(`.git`, `.mooncakes`, `.repos`, `.agents` 등)
- `_build`, `target`, `node_modules`, `doc`, `_tmpl` 및 `*.dSYM` 디버깅 심볼 디렉터리
