# demo/native

Ponto de entrada nativo do backend HTTP da aplicación de exemplo, que ofrece enrutamento de interfaces RPC binarias, endpoints de códigos de verificación e soporte para parámetros de mantemento de procesos nativos (non aloxa ficheiros estáticos).

Ao iniciar, o servizo chama a [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) para rexistrar ganchos de sondeo, permitindo executar no entorno nativo a mesma lóxica de detección de conmutación por erro de PostgreSQL e Valkey que [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Para a depuración conxunta co frontend (por exemplo, `Captcha.hix`), execute `bun dev` en `~/rs/any/webc` e utilícene xunto co servizo backend local, que escoita por defecto no porto `18762`.

## Elementos de configuración

Controle mediante variables de contorna o enderezo de escucha e o destino da conexión do backend:

- `HOST` e `PORT`：host e porto de escucha, con valores predeterminados de `127.0.0.1` e `18762`

- `PG_URL` e `VK_URL`: cadeas de conexión opcionais para PostgreSQL / Valkey; permiten separar varios enderezos de nodos equivalentes mediante comas

- `REUSE_PORT` e `PIN_CPU`: interruptor para reutilizar o porto e número do núcleo de CPU ao que se vincula

- `CTRL_UDS` e `READY_FILE`: ruta do socket de control e ficheiro de notificación do porto listo, para que os scripts de proba agarden sincronizadamente a que o servizo se inicie

## Compilación e probas

```sh
# Compilar e iniciar o backend nativo (escoita por defecto en http://127.0.0.1:18762)
moon run --target native demo/native

# Executar as probas de extremo a extremo que abranguen demo/native e demo/cf
bun test ./demo/test.js
```
