# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) నుండి ఉదాహరణ అనువర్తనం కోసం స్వయంచాలకంగా రూపొందించబడిన RPC రూటింగ్ పంపిణీ మరియు పారామీటర్ ఎన్‌కోడింగ్/డీకోడింగ్ గ్లూ ప్యాకేజీ; దయచేసి చేతితో సవరించవద్దు.

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) మరియు [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) లోని అన్ని బహిరంగ అసింక్ ఫంక్షన్‌లను సమీకరించి, స్థిరమైన డిజిటల్ ఫంక్షన్ ID కాన్‌స్టెంట్‌లు, సర్వర్ ఎండ్‌పాయింట్ అడాప్టర్‌లు మరియు ఒక్క క్లిక్‌తో మౌంట్ చేయడానికి ఫంక్షన్‌ను అందిస్తుంది.

## మళ్లీ రూపొందించు

`demo/app/api` కింద ఉన్న ఇంటర్‌ఫేస్ నిర్వచనాలను సవరించిన తర్వాత, ఈ ప్యాకేజీ మరియు ఫ్రంటెండ్ డికలరేషన్‌లను అప్‌డేట్‌ చేయడానికి కోడ్ జనరేటర్‌ను నడపండి:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## ఇంటర్‌ఫేస్‌లను ఎగుమతి చేయు

- `mount(router, cfg?)`: `PUT /todo` మరియు `PUT /probe` రూట్‌లను `@srv.Router` కు మౌంట్ చేసి, రౌటర్‌ను తిరిగి అందిస్తుంది
- `todo_service(cfg?)` / `probe_service(cfg?)`: వరుసగా సంబంధిత గ్రూప్‌లకు చెందిన `@core.RpcService` ఇన్‌స్టాన్స్‌లను నిర్మిస్తుంది
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler` ను అమలు చేసే స్థిర పంపిణీదారు టైప్‌లు
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: ప్రతి రిమోట్ ప్రాసెస్‌కు సంబంధించిన `UInt32` ఫంక్షన్ ID కాన్‌స్టెంట్‌లు
