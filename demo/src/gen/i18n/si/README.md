# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) විසින් උදාහරණ යෙදුම සඳහා ස්වයංක්‍රීයව ජනනය කරන ලද RPC මාර්ග ව්‍යාප්තය සහ පරාමිති කේතනය/විකේතනය සඳහා ග්ලූ පැකේජයකි; අත්කර සංස්කරණය නොකරන්න.

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) සහ [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) යන දෙකෙහි ඇති සියලුම ප්‍රසිද්ධ අසමකාලික ශ්‍රිත සාරාංශ කර, ස්ථාවර සංඛ්‍යාත්මක ශ්‍රිත ID නියත, සේවා-පැත්තේ අනුවාදක සහ එක්-ක්ලික් ශ්‍රිත සවි කිරීම සපයයි.

## නැවත ජනනය කරන්න

`demo/app/api` යටතේ ඇති අතුරුමුහුණත් අර්ථ දැක්වීම් වෙනස් කළ පසු, මෙම පැකේජය සහ පෙරපැත්තේ නිවේදන යාවත්කාලීන කිරීමට කේඩ් ජනකය ධාවනය කරන්න:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## අතුරුමුහුණත් අපනයනය කරන්න

- `mount(router, cfg?)`: `PUT /todo` සහ `PUT /probe` මාර්ග `@srv.Router` වෙත සවි කර, රවුටරය ආපසු ලබා දෙයි
- `todo_service(cfg?)` / `probe_service(cfg?)`: පිළිවෙළින් අදාළ කාණ්ඩයන් සඳහා `@core.RpcService` උදාහරණ ගොඩනඟයි
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler` ක්‍රියාත්මක කරන ස්ථිතික ව්‍යාප්තිකරණ වර්ග වේ
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: එක් එක් දුරස්ථ ක්‍රියාවට අදාළ `UInt32` ශ්‍රිත ID නියත වේ
