# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) દ્વારા ઉદાહરણ એપ્લિકેશન માટે સ્વચાલિત રીતે જનરેટ કરાયેલ RPC રૂટ ડિસ્પેચિંગ અને પેરામીટર એન્કોડિંગ/ડિકોડિંગ ગ્લૂ પેકેજ, કૃપા કરીને હાથે સંપાદિત ન કરો.

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) અને [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) માંના તમામ જાહેર એસિંક ફંક્શનનો સંકલન કરી, સ્થિર સંખ્યાત્મક ફંક્શન ID કોન્સ્ટન્ટ્સ, સર્વર એન્ડપોઇન્ટ એડેપ્ટર અને વન-ક્રિક માઉન્ટ ફંક્શન પૂરો પાડે છે.

## ફરીથી જનરેટ કરો

`demo/app/api` હેઠળના ઇન્ટરફેસ વ્યાખ્યામાં ફેરફાર કર્યા પછી, કોડ જનરેટર ચલાવી આ પેકેજ અને ફ્રન્ટએન્ડ ડિક્લેરેશનની ફરESH કરો:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## ઇન્ટરફેસ એક્સપોર્ટ કરો

- `mount(router, cfg?)`: `PUT /todo` અને `PUT /probe` રૂટ્સને `@srv.Router` પર માઉન્ટ કરે છે અને રાઉટર પાછો આપે છે
- `todo_service(cfg?)` / `probe_service(cfg?)`: અનુક્રમે સંબંધિત ગ્રુપ માટેના `@core.RpcService` ઇન્સ્ટન્સ રચે છે
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler` નું સ્ટેટિક ડિસ્પેચર ટાઇપ અમલ કરે છે
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: દરેક રિમોટ પ્રોસિજર માટેના `UInt32` ફંક્શન ID કોન્સ્ટન્ટ્સ
