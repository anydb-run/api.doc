# demo/native

Punt d'entrada natiu del backend HTTP de l'aplicació d'exemple, que proporciona encaminament d'interfícies RPC binàries, un endpoint de codis de verificació i compatibilitat amb paràmetres d'operació i manteniment del procés natiu (sense allotjar fitxers estàtics).

En iniciar-se, el servei crida [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) per registrar hooks de sondeig, de manera que en l'entorn natiu s'executa la mateixa lògica de sondeig de commutació en cas de fallada de PostgreSQL i Valkey que a [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Per fer proves conjuntes amb el frontend (com ara `Captcha.hix`), executeu `bun dev` a `~/rs/any/webc` i utilitzeu-lo juntament amb aquest servei backend local, que escolta per defecte al port `18762`.

## Opcions de configuració

Controleu l'adreça d'escolta i el destí de la connexió del backend mitjançant variables d'entorn:

- `HOST` i `PORT`: host i port d'escolta; per defecte, `127.0.0.1` i `18762`

- `PG_URL` i `VK_URL`: cadenes de connexió opcionals de PostgreSQL / Valkey, admet adreces de múltiples nòdus iguals separades per comes

- `REUSE_PORT` i `PIN_CPU`: interruptor de reutilització de port i número de nucli de CPU assignat

- `CTRL_UDS` i `READY_FILE`: ruta del socket de control i fitxer de notificació del port llest, perquè els guions de prova puguin esperar de forma sincronitzada la iniciació del servei

## Compilació i proves

```sh
# Compileu i inicieu el backend natiu (escolta per defecte a http://127.0.0.1:18762)
moon run --target native demo/native

# Executa les proves d'extrem a extrem que cobreixen demo/native i demo/cf
bun test ./demo/test.js
```
