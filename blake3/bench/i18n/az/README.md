# blake3/bench

BLAKE3 kriptoqrafik həşləməsi və bloklar üzrə alt ağac birləşdirməsinin performans benchmark dəsti; hədəflər arası ötürmə qabiliyyətinin ölçülməsi və rəsmi Rust `blake3` və `b3_tree` ilə müqayisəli qiymətləndirilməsi.

Əsas kitabxana [blake3](https://github.com/anydb-run/api/tree/main/blake3) ünvanında, universal benchmark aləti isə [bench](https://github.com/anydb-run/api/tree/main/bench) ünvanında yerləşir.

## İşə salma qaydası

Native və ya Wasm-GC altında release benchmarkını işə salın (JSON formatında göstəricilər çıxarılır):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust müqayisə qrupunu və MoonBit-in hədəflərarası əhatəli qiymətləndirməsini işə salın:

```bash
bun ./blake3/bench/script/run.js
```

Müqayisə SVG diaqramını yerli olaraq nəzərdən keçirin və ya yaradın, həmçinin hotspot nümunələməsini və WAT təhlilini işə salın:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Qiymətləndirmə göstəriciləri

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: müxtəlif giriş ölçülərində `@blake3.hash` funksiyasının vahid xülasə ötürmə qabiliyyəti
- `hash_blocks_4m`: `@blake3.hash_blocks` funksiyasının böyük yük bloklarında bütün alt blokların həşlərini çıxarmaq üçün sərf olunan vaxt
- `merge_root`: `@blake3.merge_root` funksiyasının alt blokların xülasələri massivini Merkle ağacında birləşdirmək üçün sərf olunan vaxt
