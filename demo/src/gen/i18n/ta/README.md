# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) மூலம் மாதிரி பயன்பாட்டிற்காகத் தானாக உருவாக்கப்பட்ட RPC வழிசெலுத்தல் விநியோகம் மற்றும் அளவுரு குறியாக்க/விலக்கல் கிளூக்ஸ் பேக்கேஜ், கையால் திருத்த வேண்டாம்.

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) மற்றும் [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) ஆகியவற்றில் உள்ள அனைத்து பொதுவான சமநேரமற்ற செயல்பாடுகளையும் ஒருங்கிணைத்து, நிலையான எண் செயல்பாடு ID மாறிலிகள், சர்வர் எண்ட்பாயிண்ட் அடாப்டர்கள் மற்றும் ஒரு-கிளிக் மவுண்ட் செயல்பாடுகளை வழங்குகிறது.

## மறு உருவாக்கம்

`demo/app/api` கீழ உள்ள இடைமுக வரையறைகளைத் திருத்திய பிறகு, இந்தப் பேக்கேஜை முன்புற அறிவிப்புகளுடன் புதுப்பிக்க வார்ப்பு உருவாக்கியை இயக்குங்கள்:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## ஏற்றுமதி செய்யப்பட்ட இடைமுகங்கள்

- `mount(router, cfg?)`: `PUT /todo` மற்றும் `PUT /probe` வழிசெலுத்தல்களை `@srv.Router`-இல் மவுண்ட் செய்து, ரூட்டரைத் திருப்பி அளிக்கிறது
- `todo_service(cfg?)` / `probe_service(cfg?)`: ஒவ்வொரு தொடர்புடைய குழுக்கும் `@core.RpcService` உதாரணங்களைத் தனித்தனியாக உருவாக்குகிறது
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler`-ஐச் செயல்படுத்தும் நிலையான விநியோகி வகைகள்
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: ஒவ்வொரு தொலைதூரச் செயல்முறைக்கும் தொடர்புடைய `UInt32` செயல்பாடு ID மாறிலிகள்
