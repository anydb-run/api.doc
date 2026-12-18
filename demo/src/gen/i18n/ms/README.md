# demo/app/gen

Pakej gam pengagihan laluan RPC dan pengekodan/penyahkodan parameter yang dijana secara automatik oleh [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) untuk aplikasi contoh, jangan sunting secara manual.

Merumuskan semua fungsi asinkron awam dalam [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) dan [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), menyediakan pemalar ID fungsi berangka yang stabil, penyesuai titik hujung pelayan, serta fungsi pemasangan sekali klik.

## Jana semula

Selepas mengubah suai definisi antara muka di bawah `demo/app/api`, jalankan penjana kod untuk menyegarkan pakej ini dan pengisytiharan hadapan:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Eksport antara muka

- `mount(router, cfg?)`：Memasang laluan `PUT /todo` dan `PUT /probe` ke `@srv.Router` dan mengembalikan penghala
- `todo_service(cfg?)` / `probe_service(cfg?)`：Membina instans `@core.RpcService` bagi kumpulan masing-masing
- `TodoHandler` / `ProbeHandler`：Jenis pengagih statik yang melaksanakan `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`：Pemalar ID fungsi `UInt32` bagi setiap proses jarak jauh
