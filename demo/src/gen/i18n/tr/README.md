# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) tarafından örnek uygulama için otomatik olarak üretilen RPC yönlendirme dağıtımı ve parametre kodlama/çözme yapıştırıcı paketi; lütfen manuel olarak düzenlemeyin.

[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ve [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) altındaki tüm herkese açık asenkron fonksiyonları bir araya getirerek kararlı sayısal fonksiyon kimliği sabitleri, sunucu uç noktası adaptörleri ve tek tuşla bağlama işlevi sunar.

## Yeniden oluştur

`demo/app/api` altındaki arayüz tanımlarını değiştirdikten sonra, bu paketi ve ön uç bildirimlerini yenilemek için kod üreticiyi çalıştırın:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## Arayüzü dışa aktar

- `mount(router, cfg?)`: `PUT /todo` ve `PUT /probe` yönlendirmelerini `@srv.Router` üzerine bağlar ve yönlendiriciyi döndürür
- `todo_service(cfg?)` / `probe_service(cfg?)`: sırasıyla ilgili grupların `@core.RpcService` örneklerini oluşturur
- `TodoHandler` / `ProbeHandler`: `@core.RpcHandler` arayüzünü uygulayan statik dağıtıcı türleri
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: her uzak işlem için karşılık gelen `UInt32` fonksiyon kimliği sabitleri
