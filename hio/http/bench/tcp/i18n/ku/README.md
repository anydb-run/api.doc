# http/bench/tcp

Benchmarka berawirdkirina kapasîteya servera TCP ya loopbackê ya HTTP/1.1; di bin testên stresê yên hevdem ên heman loopbacka herêmî de, performansa servera xwe-pêşxistî ya [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) bi ya fermî ya `moonbitlang/core/async/http` re tê berawirdkirin.

Ji bo benchmarka mîkro ya asta bîranînê, binêre [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Awayê xebitandinê

Ev benchmark tenê armancên Native piştgirî dike; dikare rasterast were xebitandin an jî bi skîpta berhevkirinê encamên berawirdkirina kapasîteyê derxin:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Projeyên nirxandinê

- `tcp_get_c1_300`: bi yek girêdana domdar daxwazên li pey hev ên `GET /health`
- `tcp_get_c16_1600`: bi gelek girêdanên domdar ên hevdem daxwazên `GET /health`
- `tcp_put128_c16_1600`: bi gelek girêdanên domdar ên hevdem daxwazên `PUT /echo` yên vegerandinê bi barê faydî yê 128 baytî
