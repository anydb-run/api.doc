# demo/app/gen

በ [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) ለምሳሌ አፕሊኬሽን በራስ-ጥገን የተፈጠረ የRPC ሮውት ስርጭትና የመለኪያ ኢንኮድ/ዲኮድ ግሉ ፓኬጅ ነው፤ በእጅ አትጻፉ።

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) እና [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) ውስጥ ያሉትን ሁሉንም የተጋለጡ አሲንክሮኒስ ፋንክሽኖች በማጠቃለል፣ የተረጋጋ የቁጥር ፋንክሽን ID ቋሚዎችን፣ የሰርቨር ኤንድፖይንት አዳፕተሮችን እና በአንድ ጊዜ ለማስተገጃጀት የሚያስችሉ ፋንክሽኖችን ይሰጣል።

## እንደገና አፈጭት

`demo/app/api` ሥር ያሉትን የኢንተርፌስ ትርጓሜዎች ከቀየርክ በኋላ፣ ይህን ፓኬጅ እና የፊት-ገጽ መግለጫዎችን ለማዘመን የኮድ ጀነሬተሩን አሠራጅ፦

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## የተጋለጠ ኢንተርፌስ

- `mount(router, cfg?)`፦ `PUT /todo` እና `PUT /probe` ሮውቶችን ወደ `@srv.Router` ያስተገጃጅላል እና ሮውተሩን ይመልሳል
- `todo_service(cfg?)` / `probe_service(cfg?)`፦ ለእያንዳንዱ ግሩፕ የ`@core.RpcService` ኢንስታንሶችን ይፈጥራሉ
- `TodoHandler` / `ProbeHandler`፦ የ`@core.RpcHandler`ን የስታቲክ ስርጭት ዓይነት ያፈጽማሉ
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`፦ ለእያንዳንዱ ሩቅ ሂደት የሚዛመዱ የ`UInt32` ፋንክሽን ID ቋሚዎች
