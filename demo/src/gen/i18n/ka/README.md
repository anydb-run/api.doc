# demo/app/gen

[hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen)-ის მიერ საჩვენებელი აპლიკაციისთვის ავტომატურად გენერირებული RPC მარშრუტების განაწილებისა და პარამეტრების კოდირების/დეკოდირების წებოვანი პაკეტია, ხელით არ რედაქტირდეს.

აჯამებს [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) და [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe)-ში არსებულ ყველა საჯარო ასინქრონულ ფუნქციას და უზრუნველყოფს მდგრად ციფრული ფუნქციის ID-ის მუდმივებს, სერვისის წერტილის ადაპტერებსა და ერთი ღილაკით მიბმის ფუნქციას.

## ხელახლა გენერირება

`demo/app/api`-ქვეშ არსებული ინტერფეისის განსაზღვრებების შეცვლის შემდეგ, გაუშვით კოდის გენერატორი ამ პაკეტისა და ფრონტენდის დეკლარაციების გასაახლებლად:

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## ექსპორტირებული ინტერფეისი

- `mount(router, cfg?)`: `PUT /todo` და `PUT /probe` მარშრუტებს უმაგრებს `@srv.Router`-ს და აბრუნებს როუტერს
- `todo_service(cfg?)` / `probe_service(cfg?)`: შესაბამისად ქმნის შესაბამისი ჯგუფის `@core.RpcService` ინსტანსებს
- `TodoHandler` / `ProbeHandler`: ახორციელებს `@core.RpcHandler`-ის სტატიკური განაწილების ტიპებს
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`: თითოეული შორეული პროცედურის შესაბამისი `UInt32` ფუნქციის ID-ის მუდმივები
