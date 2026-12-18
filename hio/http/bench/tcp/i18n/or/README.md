# http/bench/tcp

HTTP/1.1 ଲୁପ୍‌ବ୍ୟାକ୍ TCP ସର୍ଭର ଥ୍ରୁପୁଟ୍ ତୁଳନାତ୍ମକ ବେଞ୍ଚମାର୍କ—ସମାନ ସ୍ଥାନୀୟ ଲୁପ୍‌ବ୍ୟାକ୍ ସମାନ୍ତାଳ ଚାପ ପରୀକ୍ଷଣରେ ସ୍ୱ-ବିକଶିତ [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) ଏବଂ ଅଫିସିଆଲ୍ `moonbitlang/core/async/http` ସର୍ଭରର କାର୍ଯ୍ୟଦକ୍ଷତା ତୁଳନା କରାଯାଏ।

ମେମୋରି-ସ୍ତରୀୟ ମାଇକ୍ରୋ-ବେଞ୍ଚମାର୍କ ପାଇଁ [http/bench](https://github.com/anydb-run/api/tree/main/http/bench) ଦେଖନ୍ତୁ।

## ଚାଲାଇବା ପଦ୍ଧତି

ଏହି ବେଞ୍ଚମାର୍କ କେବଳ Native ଲକ୍ଷ୍ୟକୁ ସମର୍ଥନ କରେ; ଏହାକୁ ସିଧାସଳଖ ଚଳାଇବା କିମ୍ବା ସଂକ୍ଷିପ୍ତ ସ୍କ୍ରିପ୍ଟ ମାଧ୍ୟମରେ ଥ୍ରୁପୁଟ୍ ତୁଳନା ଫଳାଫଳ ଆଉଟପୁଟ୍ କରାଯାଇପାରେ:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## ମୂଲ୍ୟାୟନ ପ୍ରକଳ୍ପ

- `tcp_get_c1_300`：ଏକକ ସ୍ଥାୟୀ ସଂଯୋଗରେ ଲଗାତାର `GET /health` ଅନୁରୋଧ
- `tcp_get_c16_1600`：ବହୁ-ଚ୍ୟାନେଲ୍ ସମାନ୍ତାଳ ସ୍ଥାୟୀ ସଂଯୋଗରେ `GET /health` ଅନୁରୋଧ
- `tcp_put128_c16_1600`：ବହୁ-ଚ୍ୟାନେଲ୍ ସମାନ୍ତାଳ ସ୍ଥାୟୀ ସଂଯୋଗରେ 128 ବାଇଟ୍ ପେଲୋଡ୍‌ଯୁକ୍ତ `PUT /echo` ଇକୋ ଅନୁରୋଧ ପଠାଇବା
