# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) द्वारे उदाहरण ऍप्लिकेशनसाठी स्वयंचलितपणे तयार केलेले RPC राउट वितरण आणि पैरामीटर एन्कोडिंग/डिकोडिंग ग्लू पॅकेज, कृपया हाताने संपादित करू नका.

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) आणि [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) मधील सर्व सार्वजनिक असिंक फलनेंचा समावेश करून, स्थिर संख्यात्मक फलन ID स्थिरांक, सर्वर एंडपॉइंट अॅडॅप्टर आणि एक-क्लिक माउंट फलन प्रदान करते.

## पुन्हा जनरेट करा

`demo/app/api` खालील इंटरफेस व्याख्यांमध्ये बदल केल्यानंतर, कोड जनरेटर चालवून या पॅकेज आणि फ्रंटएंड घोषणा अद्यता करा:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## इंटरफेस निर्यात

- `mount(router, cfg?)`: `PUT /todo` आणि `PUT /probe` राउट्स `@srv.Router` वर माउंट करून राउटर परत करते
- `todo_service(cfg?)` / `probe_service(cfg?)`: अनुक्रमे संबंधित गटांचे `@core.RpcService` उदाहरण तयार करतात
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler` लागू करणारा स्टॅटिक डिस्पॅचर प्रकार
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: प्रत्येक रिमोट प्रोसेसशी संबंधित `UInt32` फलन ID स्थिरांक
