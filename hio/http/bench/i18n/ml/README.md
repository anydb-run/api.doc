# http/bench

HTTP പ്രോട്ടോക്കോളിന്റെ അടിസ്ഥാന ഘടകങ്ങൾ, മിഡിൽവെയർ പൈപ്പ്‌ലൈനുകൾ, HTTP/1.1 പൈപ്പ്‌ലൈൻ സേവനങ്ങൾ എന്നിവ ഉൾപ്പെടുന്ന മൈക്രോബെഞ്ച്‌മാർക്ക് സ്യൂട്ട്; അഭ്യർഥനാ ഹെഡർ പാർസിംഗ്, റൂട്ടിംഗ് വിതരണം, മെമ്മറി പൈപ്പ്‌ലൈൻ കണക്ഷൻ പ്രോസസ്സിംഗ് എന്നിവയ്ക്ക് വേണ്ട സമയം അളക്കുന്നു.

[http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw), [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) എന്നിവ ഉൾപ്പെടുന്നു; യഥാർഥ ലൂപ്പ്ബാക്ക് TCP താരതമ്യത്തിന് [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) കാണുക.

## പ്രവർത്തിപ്പിക്കുന്ന രീതി

Native അല്ലെങ്കിൽ Wasm-GC പരിസ്ഥിതിയിൽ മെമ്മറി-ലെവൽ HTTP മൈക്രോബെഞ്ച്‌മാർക്ക് പ്രവർത്തിപ്പിക്കുക:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Native, Wasm-GC മൈക്രോബെഞ്ച്‌മാർക്കുകൾ, ലൂപ്പ്ബാക്ക് TCP താരതമ്യ പരീക്ഷണം എന്നിവ ഒറ്റ കമാൻഡിൽ പ്രവർത്തിപ്പിക്കുക:

```bash
bun ./http/bench/script/run.js
```

## മൂല്യനിർണയ പദ്ധതികൾ

- `headers_get_set_64`: `Headers`-ലെ കേസ്-അസംവേദനാത്മക അന്വേഷണം, സജ്ജീകരണം, നീക്കം എന്നീ പ്രവർത്തനങ്ങൾ
- `cookie_get_multi_64`: `@base.cookie_get` ഉപയോഗിച്ച് ഒന്നിലധികം കീ-വാല്യൂ ജോഡികളുള്ള `Cookie` അഭ്യർഥനാ ഹെഡറിൽനിന്ന് നിർദിഷ്ട ഫീൽഡ് എടുത്തുകൊണ്ടുവരുന്നു
- `router_mw_put_16`: `Cors`, `RealIp`, `TraceLog` മിഡിൽവെയർ സ്റ്റാക്കുകൾ വഴി കടന്നുപോകുന്ന `Router`-ന്റെ `PUT` റൂട്ടിംഗ് വിതരണം
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` ഉപയോഗിച്ച് മെമ്മറി പൈപ്പ്‌ലൈനിൽ HTTP/1.1 പൈപ്പ്‌ലൈൻ ചെയ്ത `GET`, `PUT` അഭ്യർഥനകൾ പ്രോസസ്സ് ചെയ്യുന്നു
