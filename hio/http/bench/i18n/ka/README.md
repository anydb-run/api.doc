# http/bench

HTTP პროტოკოლის ფუძე კომპონენტების, შუალედური პროგრამული მილსადენისა და HTTP/1.1 პაიპლაინ სერვისის მიკრობენჩმარკის ნაკრები, რომელიც ზომავს მოთხოვნის თავსართების გაანალიზების, მარშრუტის განაწილებისა და მეხსიერებების მილსადენის კავშირების დამუშავების დროს.

მოიცავს [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) და [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); რეალური ლუპბეკი TCP-ის შედარება იხილეთ [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## გაშვების წესი

მეხსიერების დონის HTTP მიკრობენჩმარკების გაშვება Native ან Wasm-GC რეჟიმში:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

ერთი კლიკით გაშვდეს Native-ის, Wasm-GC-ის მიკრობენჩმარკები და ლუპბეკი TCP-ის შედარებითი ტესტი:

```bash
bun ./http/bench/script/run.js
```

## ტესტირების პროექტები

- `headers_get_set_64`: `Headers`-ის დიდი/პატარა ასოების მიუხედავად მოძიების, დაყენებისა და წაშლის ოპერაციები
- `cookie_get_multi_64`: `@base.cookie_get`-ით მრავალსაღებრიანი `Cookie` მოთხოვნის თავსართიდან მითითებული ველის ამოღება
- `router_mw_put_16`: `Router`-ის მიერ `Cors`, `RealIp` და `TraceLog` შუალედური სტეკს გადიან `PUT` მარშრუტის განაწილება
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn`-ის მიერ მეხსიერებების მილსადენზე HTTP/1.1 პაიპლაინის `GET` და `PUT` მოთხოვნების დამუშავება
