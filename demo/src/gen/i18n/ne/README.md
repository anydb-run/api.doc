# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) ले उदाहरण एपका लागि स्वचालित रूपमा जनरेट गरेको RPC राउट डिस्प्याच र प्यारामिटर कोडिङ/डिकोडिङ ग्लु प्याकेज हो, कृपया हातले सम्पादन नगर्नुहोस्।

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) र [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) मा सबै सार्वजनिक असिङ्क्रोनस फलनहरू सङ्कलन गरी स्थिर सङ्ख्यात्मक फलन ID स्थिरांक, सर्भर एन्डपాయిन्ट एडाप्टर तथा एक-क्लिक माउन्ट फलन प्रदान गर्छ।

## पुनः जनरेट गर्नुहोस्

`demo/app/api` अन्तर्गतका इन्टरफेस परिभाषाहरू परिमार्जन गरेपछि, कोड जनरेटर चलाएर यो प्याकेज र फ्रन्ट-एन्ड घोषणाहरू ताजा गर्नुहोस्:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## इन्टरफेस निर्यात

- `mount(router, cfg?)`: `PUT /todo` र `PUT /probe` राउटहरू `@srv.Router` मा माउन्ट गरी राउटर फिर्ता गर्छ
- `todo_service(cfg?)` / `probe_service(cfg?)`: क्रमशः सम्बन्धित समूहका `@core.RpcService` उदाहरणहरू निर्माण गर्छ
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler` को स्ट्याटिक डिस्प्याचर प्रकार कार्यान्वयन
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: प्रत्येक रिमोट प्रोसिजरसँग सम्बन्धित `UInt32` फलन ID स्थिरांकहरू
