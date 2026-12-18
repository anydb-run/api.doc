# captcha/bench

Fényrészecskés kattintásos hitelesítő kód generálására, részecske-renderelésre, WebP-animáció-kódolásra és kattintás-ellenőrzésre szolgáló, végponttól végpontig terjedő teljesítmény-összehasonlító csomag.

A magkönyvtár elérhetősége: [captcha](https://github.com/anydb-run/api/tree/main/captcha). Az összehasonlítási mutatókról a magkönyvtár dokumentációjának teljesítményértékelési fejezetében tájózódhat.

## Működtetési módok

A Native és a Wasm-GC végponttól végpontig terjedő összehasonlító tesztjeinek futtatása:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

A MoonBit és a Rust végponttól végpontig terjedő összehasonlító tesztjeinek futtatása és az eredmények generálása:

```bash
bun ./captcha/bench/script/run.js
```

A forró pontnak számító függvények elemzése mintavételi és visszafejtő eszközökkel:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Értékelési területek

- Teljes generálás: az elrendezés tervezését, a környezeti fény interpolációját, a részecske-renderelést és a WebP-animáció kódolását magában foglaló teljes időigény
- Kizárólag részecske-renderelés: a `targets` elrendezés, valamint az egyes képkockákban a részecskék és a háttér összetételének elkülönített időigénye
- Kizárólag célkoordináták előállítása: a tisztán BLAKE3-alapú és WyRand-alapú koordinátaképzés időigényének értékelése
- Kattintás-ellenőrzés: a tárolási igény és a körterületi eltalálat ellenőrzésének időigénye
