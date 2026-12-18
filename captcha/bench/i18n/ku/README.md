# captcha/bench

Kîtê benchmarka performansa dawî-dawî ji bo çêkirina koda piştrastkirinê ya hilbijartina parçikên ronahiyê yên herikîn, renderkirina parçikan, kodkirina anîmasyona WebP û piştrastkirina klîkan e.

Kîtêbexana bingehîn li [captcha](https://github.com/anydb-run/api/tree/main/captcha) ye; pîvanên berawirdkirinê di beşa nirxandina performansa belgeyên kîtêbexana bingehîn de tên dîtin.

## Awayê xebitandinê

Testên benchmarka dawî-dawî yên Native û Wasm-GC bixebitînin:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Testên benchmarka berawirdkirinê yên dawî-dawî yên MoonBit û Rust bixebitînin û encaman çêkin:

```bash
bun ./captcha/bench/script/run.js
```

Amûrên nimûnegirtinê û derxistina assemblyê bikar bînin da ku fonksiyonên germ analîz bikin:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Xetên nirxandinê

- Çêkirina tevahî ya pirsê: dema giştî ya planlana veavakirinê, navgînkirina ronahiya ezmanî, renderkirina parçikan û kodkirina anîmasyona WebP dihewîne
- Tenê renderkirina parçikan: dema veavakirina `targets` û dema sentezkirina parçik û paşxaneyê di her çarçoveyê de bi awayekî veqetandî tomar bike
- Tenê derxistina armancan: dema derxistina koordînatên bi BLAKE3 û WyRand tenê nirxîne
- Piştrastkirina klîkan: xerckirina depokirinê û dema piştrastkirina lêdana nav qada dorhêlî nirxîne
