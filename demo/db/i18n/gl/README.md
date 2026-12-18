# demo/db

Biblioteca de adaptación para a detección de bases de datos e cachés nos obxectivos `native`, `wasm` e `wasm-gc`, destinada a eliminar o código de conexión duplicado entre os servizos locais da liña de comandos e os puntos de entrada das funcións periféricas.

Rexistra a creación de conexións entre pares e a detección de PostgreSQL e Valkey en [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), de modo que o paquete principal de negocio manteña cero dependencias de clientes de bases de datos.

## Uso e interfaces

Despois de importalo no paquete de entrada do anfitrión mediante `moon.pkg`, abonda con rexistralo unha vez durante a fase de arranque do servizo:

```moonbit
// Rexistrar os ganchos de detección de bases de datos e cachés durante a inicialización do servizo
@demo_db.register()

// Tamén se pode pasar directamente unha cadea de conexión (admite múltiples enderezos de nós pares separados por comas) para executar a detección
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

A convención dos valores de retorno da interface é a seguinte:

- Se a entrada está baleira ou contén unicamente elementos en branco, devólvese `"skipped"`

- Analízanse sucesivamente todos os nós pares e chámase a `@pg.PeerClient::connect` (executando `SELECT version()`) ou a `@vk.PeerClient::connect` (executando `@vk.ping`); se o primeiro nodo non é accesible, pásase automaticamente ao seguinte

- Se a detección ten éxito, devólvese `"ok: <texto devolto polo servidor>"`; se falla, devólvese `"err: <mensaxe de erro>"`

Os parámetros de conexión adicionais (como TLS, límites de tempo e autenticación) reutilizan os analizadores de URI de [pg](https://atomgit.com/anydb/api/tree/main/pg) e [vk](https://atomgit.com/anydb/api/tree/main/vk).
