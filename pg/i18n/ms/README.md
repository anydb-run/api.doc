# pg

Klien PostgreSQL asinkron yang dilaksanakan sepenuhnya dalam MoonBit, berasaskan saluran paip dan lapisan penghantaran kongsi, menyokong sasaran Wasm-GC Native serta `cloudflare:sockets` Workers Cloudflare.

Menyokong pengesahan SCRAM-SHA-256 / MD5 / teks biasa, naik taraf TLS Langsung dan StartTLS, permintaan paip serentak, transaksi `with_tx` eksklusif dengan pengunduran balik automatik, cache pernyataan praprahibaharu berkapasiti tetap berasaskan `@lru.Lru`, penggabungan praprahibaharu untuk kecacatan cache sehala, saluran pemberitahuan asinkron `LISTEN` / `NOTIFY`, kolam sambungan terhad (`Pool`), serta pemindahan kegagalan dan pembinaan sambungan lindung nilai antara berbilang rakan setara (`PeerClient` dan `ReadOnly`).

## Contoh penggunaan

Perkenalkan dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Sambung ke PostgreSQL tunggal melalui rentetan sambungan dan laksanakan pertanyaan serta transaksi serentak:

```moonbit
// Bina konfigurasi melalui URI dan gunakan with_client untuk mengurus penutupan secara automatik
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Guna semula paip serentak dan capaian cache praprahibaharu dalam sambungan yang sama
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Transaksi eksklusif: apabila fungsi mencetuskan ralat atau pembatalan asinkron berlaku, hantar ROLLBACK melalui protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Aktifkan penghalaan ketersediaan tinggi dan cubaan semula baca-sahaja untuk nod PostgreSQL berbilang rakan setara:

```moonbit
// Sokong penghuraian rentetan sambungan berbilang nod yang dipisahkan koma dan pembinaan sambungan lindung nilai
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() membungkus antara muka Executor, melakukan pemindahan kegagalan dan cubaan semula dengan selamat apabila penghantaran terputus
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Pertanyaan tulis tidak akan dimainkan semula secara senyap selepas sambungan terputus
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Reka bentuk pengoptimuman prestasi

- Saluran [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` kongsi dengan penggabungan mikro kelompok dwiarah (`auto_pipeline` diaktifkan secara lalai, boleh dilaraskan atau dinyahaktifkan melalui `auto_pipeline` dan `auto_pipeline_limit`): permintaan serentak pada sambungan yang sama digabungkan dan dihantar sebagai kelompok mikro selepas penjadualan, manakala respons disusun mengikut urutan dalam goroutine pembacaan Leader-Follower
- Pembatalan pertanyaan luar jalur dan kebolehcerapan: `Client` merekodkan `BackendKeyData` semasa peringkat jabat tangan, boleh menghantar `CancelRequest` melalui `cancel_query()` untuk menghentikan pertanyaan perlahan di pelayan, menyokong pembatalan berjadual melalui `cancel_on_timeout` serta penanda aras `on_query` untuk merekod tempoh masa SQL
- Penstriman `COPY` import dan eksport: menyokong penulisan kelompok `copy_in` dan output balik bingkai demi bingkai `copy_out` secara segerak melalui saluran eksklusif, diasingkan daripada transaksi serentak oleh kolam sambungan terhad `Pool`
- `@lru.Lru` cache peryataan terkompil pranya, penguraian lajur keputusan binari dan pembetulan duplikat penerbangan tunggal: SQL yang mempunyai bentuk sama dikagih-cache handle terkompil pranya mengikut OID parameter; apabila kali pertama dipautkan ke cache, `result_formats` diperkira pranya berdasarkan `@pg_proto.supports_binary_result`; semasa pelaksanaan cache padan, lajur yang mempunyai keupayaan penguraian binari asli diminta menggunakan format keputusan binari manakala lajur `type_map` tersuai atau lajur tarikh-masa kekal dalam format teks; semasa pemulaan sejuk serentak untuk SQL yang sama, permintaan terkompil pranya digabungkan melalui `@rt.Waiter`; apabila cache dibuang, mesej `Close(S)` digabungkan ke dalam pusingan satu-ke-lain bagi peryataan baharu
- Perlindungan keadaan transaksi: menghalang penghantaran `BEGIN`, `COMMIT`, `ROLLBACK` telanjang di luar `with_tx`; apabila berlaku pengecualian di dalam `with_tx` atau pembatalan luaran `@rt.race`, hantar balik `ROLLBACK` di zon yang tidak boleh dibatalkan

## Penerangan Antara Muka

### Konfigurasi dan Klien Tunggal

- `Config::from_url(url)`: penguraian strung sambungan `postgres://` / `postgresql://`, menyokong `sslmode` (`prefer` / `allow` menetapkan `tls_optional`, jatuh balik kepada teks jelas apabila pelayan menolak TLS; `require` / `verify-*` memerlukan TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` dan `auto_pipeline`; `Config` turut menyokong konfigurasi `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` dan `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: struktur pemberitahuan asynchronous, merangkumi `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: kolam sambungan asynchronous berhad berdasarkan semaphore, menyokong `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` dan melaksanakan `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: Pelaksana `Executor` hanya perlu menyediakan `query` dan `simple_query`; `query_one` dan `exec` memberikan pelaksanaan lalai berdasarkan `query`

### Klien setara sedia tinggi dan jenis ralat

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Menggunakan semula templat konfigurasi nod tunggal melalui `node : Config`, digabungkan dengan koleksi nod setara serta parameter penarikan balik dan lindung nilai, dijadualkan oleh [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Melaksanakan `Executor` untuk penghalaan baca sahaja dan menyediakan `query_scalar`, bagi membolehkan logik gudang data bertukar kepada nod slaver setara atau instans induk yang sama
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; menyediakan kaedah `is_transport()` dan `message()`

Untuk pengekodan dan penyahkodan protokol peringkat rendah, rujuk [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Ujian bekas tempatan

Direktori ini mengandungi persekitaran ujian PostgreSQL SCRAM-SHA-256 dwi-nod; rujuk [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Tetapkan `ANYDB_LIVE_DOCKER=1` dan jalankan `moon test --target native pg` untuk melaksanakan ujian integrasi hujung ke hujung dengan pangkalan data sebenar.
