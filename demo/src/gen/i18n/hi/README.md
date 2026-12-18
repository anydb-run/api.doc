# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) द्वारा उदाहरण एप्लिकेशन के लिए स्वचालित रूप से उत्पन्न RPC रूट डिस्पैच और पैरामीटर एन्कोडिंग/डिकोडिंग ग्लू पैकेज, कृपया इसे मैन्युअल रूप से संपादित न करें।

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) और [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) में सभी सार्वजनिक असिंक्रोनस फ़ंक्शनों का सारांश; स्थिर अंक फ़ंक्शन ID कॉन्स्टेंट, सर्वर-एंडपॉइंट एडेप्टर और वन-क्लिक माउंट फ़ंक्शन प्रदान करता है।

## पुनः उत्पन्न करें

`demo/app/api` के तहत इंटरफ़ेस परिभाषाओं में परिवर्तन करने के बाद, इस पैकेज और फ्रंट-एंड घोषणाओं को रिफ़्रेश करने के लिए कोड जनरेटर चलाएँ:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## निर्यातित इंटरफ़ेस

- `mount(router, cfg?)`: `PUT /todo` और `PUT /probe` रूट्स को `@srv.Router` पर माउंट करता है और राउटर लौटाता है
- `todo_service(cfg?)` / `probe_service(cfg?)`: क्रमशः संबंधित समूहों के लिए `@core.RpcService` इंस्टेंस बनाते हैं
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler` के स्टैटिक डिस्पैचर टाइप जो लागू करते हैं
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: प्रत्येक रिमोट प्रोसीजर के लिए संबंधित `UInt32` फ़ंक्शन ID कॉन्स्टेंट
