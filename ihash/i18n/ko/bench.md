Apple M2 Max(ARM64 / ARMv8 Crypto) 및 AMD Ryzen AI Max+ 395(x86_64 / AVX-512 VAES + AES-NI) 기반에서 `@ihash`와 Rust [ihash](https://github.com/u220/ihash), MoonBit 표준 라이브러리 `@builtin.Hasher`의 다양한 크기 메시지와 CTR 키 스트림 패딩 환경에서의 처리량 비교:

![MoonBit ihash, Rust ihash 및 표준 라이브러리 처리량 비교](https://x-0.kdns.fr/I4uIvO08D4440cXCjesy9TgTYmlk9KQHWB1oMiPtF6g)

- 짧은 메시지 구간(`hash_16b`~`hash_256b`): 호출 규약, 스택 프레임 준비 및 단일 AES 폴딩의 고정 오버헤드를 중점적으로 측정
- 중간~긴 메시지 구간(`hash_1k`~`hash_1m`): Native 타겟이 멀티채널 하드웨어 명령어 파이프라인으로 입력 블록을 병렬 폴딩하여 메모리 액세스 및 디코딩 대역폭 상한 활용
- `stream_1m`: `Stream::fill`이 하드웨어 명령어로 AES-CTR 키 스트림을 일괄 생성하는 출력 처리량 평가
- Wasm-GC 타겟에서 제로 힙 할당 T-Table AES 구현을 실행하여 Native 및 Rust 참조 구현과 비트 단위 일치 보장
