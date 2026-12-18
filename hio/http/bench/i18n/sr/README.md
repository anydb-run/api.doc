# http/bench

Основни HTTP компоненти, ланац посредничких софтверских модула и микро-бенчмарк пакет за HTTP/1.1 пипелајн услуге; мерење времена парсирања заглавља захтева, расподеле рутирањем и обраде веза меморијских цевовода.

Обухвата [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) и [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); упоређивање са стварном TCP повратном петљом погледајте у [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Начин покретања

Покретање HTTP микро-бенчмарка на нивоу меморије под Native или Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Покретање Native и Wasm-GC микро-бенчмарка и упоређујућег тестова TCP повратне петље једном командом:

```bash
bun ./http/bench/script/run.js
```

## Предмети процене

- `headers_get_set_64`: операције неосетљиве на велико- и мало слово за упит, постављање и брисање `Headers`
- `cookie_get_multi_64`: `@base.cookie_get` издвајање задатих поља из заглавља захтева `Cookie` са више парова кључ-вредност
- `router_mw_put_16`: расподела `PUT` захтева кроз стек модула `Cors`, `RealIp` и `TraceLog` путем `Router`
- `h1_pipe_get_20` / `h1_pipe_put_10`: обрада пипелајн `GET` и `PUT` захтева HTTP/1.1 преко `@h1.serve_conn` на меморијском цевоводу
