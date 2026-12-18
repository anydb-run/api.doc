# demo/app/gen

Paket glue untuk distribusi rute RPC dan enkode/dekode parameter yang dibuat otomatis oleh [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) untuk aplikasi contoh. Jangan diedit secara manual.

Merangkum semua fungsi asinkron publik dari [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) dan [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), menyediakan konstanta ID fungsi numerik yang stabil, adaptor titik akhir server, serta fungsi pemasangan sekali klik.

## Bangun ulang

Setelah mengubah definisi antarmuka di bawah `demo/app/api`, jalankan generator kode untuk memperbarui paket ini dan deklarasi frontend:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Antarmuka yang diekspor

- `mount(router, cfg?)`: Memasang rute `PUT /todo` dan `PUT /probe` ke `@srv.Router` dan mengembalikan router
- `todo_service(cfg?)` / `probe_service(cfg?)`: Masing-masing membuat instans `@core.RpcService` untuk grup yang bersangkutan
- `TodoHandler` / `ProbeHandler`: Tipe pengatur lalu lintas statis yang mengimplementasikan `@core.RpcHandler`
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: Konstanta ID fungsi `UInt32` untuk masing-masing prosedur jarak jauh
