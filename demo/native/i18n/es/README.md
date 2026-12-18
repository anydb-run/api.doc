# demo/native

Punto de entrada del backend HTTP nativo de la aplicación de ejemplo, que proporciona enrutamiento de interfaces RPC binarias, endpoints de captcha y soporte para parámetros de operación y mantenimiento del proceso nativo (no aloja archivos estáticos)

Al iniciarse, el servicio llama a [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) para registrar un gancho de sondeo, de modo que en el entorno nativo se ejecute la misma lógica de detección de conmutación por error de PostgreSQL y Valkey que en [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf).

Para la integración y depuración con el frontend (por ejemplo, `Captcha.hix`), ejecuta `bun dev` en `~/rs/any/webc` y utilízalo junto con este servicio de backend, que escucha por defecto en el puerto `18762`.

## Opciones de configuración

Controla la dirección de escucha y el destino de conexión del backend mediante variables de entorno:

- `HOST` y `PORT`: host y puerto de escucha, por defecto `127.0.0.1` y `18762`

- `PG_URL` y `VK_URL`: cadenas de conexión opcionales para PostgreSQL / Valkey; admiten varias direcciones de nodos equivalentes separadas por comas

- `REUSE_PORT` y `PIN_CPU`: interruptor para reutilizar puertos y número de núcleo de CPU al que vincularse

- `CTRL_UDS` y `READY_FILE`: ruta del socket de control y archivo de notificación del puerto listo, para que los scripts de prueba esperen de forma sincronizada a que el servicio se inicie

## Compilación y pruebas

```sh
# Compila e inicia el backend nativo (escucha por defecto en http://127.0.0.1:18762)
moon run --target native demo/native

# Ejecutar las pruebas de extremo a extremo que cubren demo/native y demo/cf
bun test ./demo/test.js
```
