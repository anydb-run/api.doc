# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) ನಿಂದ ಉದಾಹರಣೆ ಅಪ್ಲಿಕೇಶನ್‌ಗಾಗಿ ಸ್ವಯಂಚಾಲಿತವಾಗಿ ರಚಿಸಲಾದ RPC ರೂಟಿಂಗ್ ವಿತರಣೆ ಮತ್ತು ಪ್ಯಾರಾಮೀಟರ್ ಎನ್‌ಕೋಡಿಂಗ್/ಡಿಕೋಡಿಂಗ್ ಗ್ಲೂ ಪ್ಯಾಕೇಜ್; ದಯವಿಟ್ಟು ಕೈಯಿಂದ ಸಂಪಾದಿಸಬೇಡಿ.

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ಮತ್ತು [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) ನಲ್ಲಿರುವ ಎಲ್ಲ ಸಾರ್ವಜನಿಕ ಅಸಿಂಕ್ರೋನಸ್ ಫಂಕ್ಷನ್‌ಗಳನ್ನು ಸಂಕಲಿಸಿ, ಸ್ಥಿರ ಸಂಖ್ಯಾತ್ಮಕ ಫಂಕ್ಷನ್ ID ಸ್ಥಿರಾಂಕಗಳು, ಸರ್ವರ್ ಎಂಡ್‌ಪಾಯಿಂಟ್ ಅಡಾಪ್ಟರ್‌ಗಳು ಮತ್ತು ಒಂದು-ಕ್ಲಿಕ್ ಫಂಕ್ಷನ್ ಮೌಂಟಿಂಗ್ ಅನ್ನು ಒದಗಿಸುತ್ತದೆ.

## ಮರು-ರಚಿಸಿ

`demo/app/api` ಅಡಿಯಲ್ಲಿರುವ ಇಂಟರ್‌ಫೇಸ್ ವ್ಯಾಖ್ಯಾನಗಳನ್ನು ತಿದ್ದುಪಡಿ ಮಾಡಿದ ನಂತರ, ಈ ಪ್ಯಾಕೇಜ್ ಮತ್ತು ಫ್ರಂಟೆಂಡ್ ಘೋಷಣೆಗಳನ್ನು ನವೀಕರಿಸಲು ಕೋಡ್ ಜನರೇಟರ್ ಅನ್ನು ನಿರ್ವಹಿಸಿ:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## ಇಂಟರ್‌ಫೇಸ್ ರಫ್ತು ಮಾಡಿ

- `mount(router, cfg?)`: `PUT /todo` ಮತ್ತು `PUT /probe` ರೂಟ್‌ಗಳನ್ನು `@srv.Router` ಗೆ ಮೌಂಟ್ ಮಾಡಿ ರೂಟರ್ ಅನ್ನು ಹಿಂತಿರುಗಿಸುತ್ತದೆ
- `todo_service(cfg?)` / `probe_service(cfg?)`: ಕ್ರಮವಾಗಿ ಸಂಬಂಧಿತ ಗುಂಪುಗಳ `@core.RpcService` ಇನ್‌ಸ್ಟಾನ್ಸ್‌ಗಳನ್ನು ನಿರ್ಮಿಸುತ್ತದೆ
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler` ಅನ್ನು ಅನುಷ್ಠಾನಗೊಳಿಸುವ ಸ್ಥಿರ ವಿತರಕ ಪ್ರಕಾರಗಳು
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: ಪ್ರತಿಯೊಂದು ದೂರಸ್ಥ ಪ್ರಕ್ರಿಯೆಗೆ ಸಂಬಂಧಿಸಿದ `UInt32` ಫಂಕ್ಷನ್ ID ಸ್ಥಿರಾಂಕಗಳು
