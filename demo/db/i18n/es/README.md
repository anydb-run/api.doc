# demo/db

Biblioteca de adaptación para la detección de bases de datos y cachés en los objetivos `native`, `wasm` y `wasm-gc`, destinada a eliminar el código de conexión duplicado entre los servicios locales de línea de comandos y los puntos de entrada de funciones en el borde.

Registra las implementaciones de establecimiento de conexión y detección de pares de PostgreSQL y Valkey en [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe), manteniendo el paquete de negocio principal con cero dependencias de clientes de bases de datos.

## Uso e interfaz

Tras importarla en el `moon.pkg` del paquete de entrada del host, basta con registrarla una vez durante la fase de inicio del servicio:

```moonbit
// Registra los ganchos de detección de bases de datos y cachés al inicializar el servicio
@demo_db.register()

// También se puede pasar directamente una cadena de conexión (admite múltiples direcciones de nodos pares separadas por comas) para ejecutar la detección
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

La convención del valor de retorno de la interfaz es la siguiente:

- Si la entrada está vacía o todos sus elementos están en blanco, devuelve `"skipped"`

- Analiza secuencialmente todos los nodos pares y llama a `@pg.PeerClient::connect` (ejecuta `SELECT version()`) o a `@vk.PeerClient::connect` (ejecuta `@vk.ping`); si el primer nodo no es accesible, pasa automáticamente al siguiente nodo

- Si la detección tiene éxito, devuelve `"ok: <texto devuelto por el servidor>"`; si falla, devuelve `"err: <mensaje de error>"`

El resto de parámetros de conexión (como TLS, tiempo de espera y autenticación) se reutilizan de los analizadores de URI de [pg](https://atomgit.com/anydb/api/tree/main/pg) y [vk](https://atomgit.com/anydb/api/tree/main/vk).
