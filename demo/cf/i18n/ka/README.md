# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core)-ზე დაფუძნებული ბექენდის მაგალითი, რომელიც Cloudflare Workers Wasm-GC-ში ასრულებს ბინარულ RPC-სა და კაპჩას ინტერფეისებს და `cloudflare:sockets`-ის მეშვეობით ამოწმებს PostgreSQL-ისა და Valkey-ის კვანძებს (სტატიკურ ფაილებს არ ჰოსტავს).

დინამიკური მოთხოვნები არა-JSPI კოლბექ-ბრიჯის მეშვეობით გადადის MoonBit-ის კოროტინებში, რაც უზრუნველყოფს ნეტივ შესასვლელებთან თანხვედრილ ბიზნეს-როუტინგსა და მრავალკვანძიან ჩავარდნის გადასვლას.

ფრონტენდის ერთობლივი დებაგირებისთვის (მაგალითად, `Captcha.hix`) გაუშვით `bun dev` ადგილზე `~/rs/any/webc` და გამოიყენეთ `bun demo/cf/dev.js`, რომელიც დეფოლტურად უსმენს პორტს `18762`.

## არქიტექტურა და ხელახლა გამოყენება

- სხვადასხვა მიზნისთვის მორგებული შემოწმების ბიბლიოთეკა [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): `PG_URL`-ისა და `VK_URL`-ის პარსვასა და მრავალკვანძიანი შემოწმების ლოგიკას აფარებს, რათა ამ მაგალითი და [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) ერთად გამოიყენონ
- შესასვლელის გამაერთიანებელი კოდი [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): მოდულის ინიციალიზაციისას რეგისტრირებს `@cf_sock.init_cf_sockets()`-ს, `@demo_db.register()`-სა და როუტინგის ფაბრიკას, ჰოსტისთვის ამოიტანს `cf_on`-სა და `http_start`-ს
- სოკეტ-ბრიჯის შესასვლელი [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): სუფთა HTTP ბრიჯზე დამაგრებულია `cloudflare:sockets`, ხოლო [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) პირდაპირ აგზავნის მოთხოვნებს ბრიჯის ფენაზე
- საერთო სკრიპტები და სატესტო დახმარება: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) პასუხისმგებელია ბინარული ჩარჩოების კოდირება-დეკოდირებასა და ფუნქციის იდენტიფიკატორების პარსვაზე, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) აწყობს `workerd`-ის სარუნებელ კატალოგს, [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) უზრუნველყოფს ლოკალურ სიმულაციურ სერვისს

## წარმადობისა და ზომის ოპტიმიზაცია

- ინლაინ SIMD128 ინსტრუქციები: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) `wasm`-ისა და `wasm-gc`-ის მიზნებზე აქტიურებს [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm)-ს და `@simd` ვექტორული ინსტრუქციებით აჩქარებს ბუფერის ბაიტების მოძიებას
- ერთიანი ოპტიმიზაციის წინასწარი პარამეტრები: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) და [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) ავლენენ Cloudflare Workers-ისთვის მხარდაჭერილ მახასიათებელთა ნაკრებს, ხოლო [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) და [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) მათ დეფოლტურად აქტიურებენ
- რელიზის შეკვეცისა და დებაგირების ბალანსი: Release-შენაგება აქტიურებს `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` და `--strip-*`-ს დებაგირების სეგმენტების მოსაშორებლად; Debug-შენაგება იყენებს `-O1 -g`-ს დებაგირების სიმბოლოების შესანარჩუნებლად, სკრიპტი მხარს უჭერს `--opt`-ით ოპტიმიზაციის დონის გადაწერას
- ბმის ეტაპის სტრიქონების ოპტიმიზაცია: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) აქტიურებს `use-js-builtin-string`-სა და `imported-string-constants`-ს, რაც `wasm_esm_integration_builtins`-თან ერთად ამცირებს სტრიქონების ბრიჯის ზომას

## კონფიგურაციის განმარტება

- მიზნობრივი Worker-ის სახელი: ლოკალურად `demo/cf/conf/cf/CF.js`-ში ამოიტანეთ `CF_NAME` ან გადაწერეთ მას გარემოს ცვლადით `CF_WORKER_NAME`; თუ არ არის დაკონფიგურირებული, მოხდება [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)-ზე დაბრუნება
- ინტერფეისის ავტორიზაციის მონაცემები: `~/.config/token/cf.js`-ში ამოიტანეთ `CF_TOKEN` და `CF_ID`
- მონაცემთა ბაზისა და ქეშის გამოძიება: `demo/cf/conf/cf/env.js`-ში ან გარემოს ცვლადებში დააყენეთ `PG_URL`, `VK_URL`; მრავალი თანაბარი კვანძისთვის გამოიყენეთ ინგლისური მძიმე მათ დასაშორებლად, [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) მათ `secret_text`-ად ამოცნხავს და ატვირთავს ბინდინგისთვის

```sh
# მრავალკვანძიანი კავშირის სტრიქონის მაგალითი
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## გაშვება და დეპლოირება

```sh
# გაუშვით ენდ-ტუ-ენდ ტესტები, რომლებიც ავსებს demo/native-სა და demo/cf-ს (შეამოწმებს SIMD128-ს, RPC-ს, კაპჩასა და ჩავარდნის გადასვლას)
bun test ./demo/test.js

# გაუშვით ადგილობრივი workerd-ის დეველოპერული სერვისი (დეფოლტურად უსმენს http://127.0.0.1:18762)
bun demo/cf/dev.js

# შეკომპილეთ პროდუქტი Debug-ისა და Release-ის ოპტიმიზაციის დონეებით ცალ-ცალკე
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# შეკუმშეთ და ოპტიმიზირეთ, ატვირთეთ და დეპლოირეთ Cloudflare Workers-ზე, შემდეგ გაუშვით ონლაინ შემოწმება
bun demo/cf/dist.js
```
