# hix/gen

`hix` Xerador de código RPC que xera automaticamente, a partir do código fonte da API do lado do servidor, o código de distribución de rutas de MoonBit e as estruturas de chamada JS/TS para o frontend.

Analiza as interfaces `pub async fn` de MoonBit e os tipos de datos `#icode._` do directorio especificado, asigna e garda de forma persistente IDs numéricos estables para as funcións (conservando os espazos reservados para funcións eliminadas) e, ao mesmo tempo, xera codificadores/descodificadores `icode`, un adaptador `RpcHandler` para o servidor e declaracións de tipos para o frontend.

Para o tempo de execución do servidor, véxase [hix/core](https://github.com/anydb-run/api/tree/main/hix/core); para a definición do protocolo, véxase [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire).

## Modo de execución

Esta ferramenta só se compila e executa para o obxectivo Native. Mediante parámetros da liña de comandos, especifícanse o directorio a analizar e o directorio de saída:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

Descrición dos parámetros máis habituais da liña de comandos:

- `--api <dir>`: directorio raíz do grupo de APIs a analizar; por defecto, `api`
- `--gen <dir>`: directorio de saída para o código de distribución de MoonBit xerado; por defecto, `gen`
- `--js <dir>`: directorio para o código cliente xerado en JS e `.d.ts`; por defecto, `web/ui`
- `--pkg-prefix <mod/path>`: prefixo completo do módulo do paquete do grupo de APIs (obrigatorio; por exemplo, `anydb/api/demo/app/api`)
- `--write-pkg`: sobrescribe forzosamente `<gen>/moon.pkg` (por defecto, só se crea se o ficheiro non existe)
- `-h` / `--help`: mostra as instrucións de uso da liña de comandos

## Convencións de análise e produtos xerados

### Papel dos parámetros recoñecidos

O xerador inxecta automaticamente o contexto de tempo de execución ou descodifica os parámetros da liña segundo o tipo dos parámetros de `pub async fn`:

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`: inxecta o contexto da solicitude e os manipuladores para escribir cabeceiras/Cookies na resposta (ao declarar `SetCookie` ou `SetHeader`, márcase automaticamente `writes_head: true`)
- `@core.StreamTx[T]`: marca a función como un punto final de fluxo (`is_stream: true`) e envuelve o emisor de fluxo
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`: inxecta, segundo sexa necesario, extractores asíncronos e xera no frontend as correspondentes ligazóns de autenticación ou códigos de verificación
- Resto de parámetros habituais: trátanse como parámetros de entrada da liña e xérase o correspondente descodificador `icode`

### Descrición dos ficheiros xerados

- `<api>/<group>/*.icode.mbt`: xera codificadores/descodificadores para os tipos marcados con `#icode._` no código fonte da API
- `<gen>/func.mbt`: garda de forma persistente o mapeo de constantes `FUNC_<GROUP>_<FUNC>` e os comentarios históricos de espazo reservado `// removed: ...`
- `<gen>/<group>.mbt` e `<gen>/<group>.icode.mbt`: implementacións de `RpcHandler`, construtores de servizos e descodificadores de múltiples parámetros para cada grupo
- `<gen>/mount.mbt` e `<gen>/moon.pkg`: función `mount` que monta dunha soa vez todas as rutas `PUT /<group>`, así como a lista de dependencias do paquete
- `<js>/<Group>.hix/api.js` e `api.d.ts`: saída por grupos dos codificadores/descodificadores `icode` e das interfaces de chamada para o frontend
