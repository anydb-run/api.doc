# demo/db

跨 `native`、`wasm`、`wasm-gc` 目標的資料庫與快取偵測適配庫，用於消除命令列本機服務與邊緣函式入口之間重複的連線程式碼。

它將 PostgreSQL 與 Valkey 的對等端連線及偵測實作註冊到 [demo/app/api/probe](https://atomgit.com/anydb/api/tree/main/demo/app/api/probe)，讓核心業務套件維持零資料庫客戶端依賴。

## 使用與介面

在主機入口套件的 `moon.pkg` 引入後，於服務啟動階段註冊一次即可：

```moonbit
// 在服務初始化時註冊資料庫與快取偵測掛鉤
@demo_db.register()

// 也可直接傳入連線字串（支援以逗號分隔的多個對等節點位址）執行偵測
let pg_status = @demo_db.probe_pg("postgres://demo:pass@10.0.0.1:5432/demo,postgres://demo:pass@10.0.0.2:5432/demo")
let vk_status = @demo_db.probe_vk("valkey://10.0.0.1:6379/0,valkey://10.0.0.2:6379/0")
```

介面的回傳值約定如下：

- 輸入為空或全部為空白項目時回傳 `"skipped"`

- 依序解析所有對等節點，並呼叫 `@pg.PeerClient::connect`（執行 `SELECT version()`）或 `@vk.PeerClient::connect`（執行 `@vk.ping`）；首個節點無法連線時，自動切換至後續節點

- 偵測成功時回傳 `"ok: <伺服器端回傳文字>"`，失敗則回傳 `"err: <錯誤訊息>"`

更多連線參數（如 TLS、超時與鑑權）沿用自 [pg](https://atomgit.com/anydb/api/tree/main/pg) 與 [vk](https://atomgit.com/anydb/api/tree/main/vk) 的 URI 解析器。
