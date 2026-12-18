# hix/bench

`hix` RPC ჩარჩოს მიკრობენჩმარკისა და ბოლოდან-ბოლომდე დისპეტჩინგიის წარმადობის სატესტო ნაკრები, რომელიც მოიცავს ხაზოვანი პროტოკოლის კოდირება-დეკოდირებას, Cookie-ის კოდირებასა და სერვერული კონკურენტული მოთხოვნების განაწილებას და შედარებას Rust-ის ნატურალურ `hix` საცნობარო განხორციელებასთან.

მთავარი კომპონენტები ნახეთ [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) და [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## გაშვების წესი

Native ან Wasm-GC რეჟიმში გაუშვით release ბენჩმარკი:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

გაუშვით Native, Wasm-GC და Rust-ის საკონტროლო ჯგუფის სრული ბენჩმარკი და გამოაქვეყნეთ შეჯამება:

```bash
bun ./hix/bench/script/run.js
```

## შეფასების პარამეტრები

- `frame_encode_16` / `frame_encode_into_16`: პასუხის ჩარჩოების პაკეტური დამოუკიდებელი კოდირება და ბუფერის ხელახლა გამოყენებით კოდირება
- `frame_decode_16` / `frame_decode_view_16`: პასუხის ჩარჩოების პაკეტური სრული დეკოდირება და ნულოვანი გადამტვირთის ხედვის დასროლვა
- `call_li_roundtrip_8`: `CallLi` პაკეტური მოთხოვნების `icode` კოდირება-დეკოდირებისა და პარამეტრების შემოწმების წასვლა-დაბრუნება
- `b64url_roundtrip_64`: მოწყობილობის Cookie-ის base64url კოდირება-დეკოდირების გამტარუნარიანობა
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: ერთჯერადი უნარული გამოძახება, კონკურენტული პაკეტური გამოძახება და სერვერული ნაკადური მიწოდების ბოლოდან-ბოლომდე დისპეტჩინგი
- `cookie_i_existing`: `CookieI` შუამავალის მიბმისა და კანონიერი მოწყობილობის Cookie-ის მქონე სრული RPC ჯაჭვის შესრულების დრო
