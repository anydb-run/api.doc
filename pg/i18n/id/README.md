# pg

Klien PostgreSQL asinkron yang diimplementasikan sepenuhnya dengan MoonBit, berbasis pipa bersama dan lapisan transmisi yang mendukung target Wasm-GC Native serta `cloudflare:sockets` milik Cloudflare Workers.

Mendukung autentikasi SCRAM-SHA-256 / MD5 / teks biasa, peningkatan Direct TLS dan StartTLS, permintaan pipa konkuren, transaksi eksklusif dengan rollback otomatis via `with_tx`, cache pernyataan pra-kompilasi berkapasitas tetap berbasis `@lru.Lru`, penggabungan pra-kompilasi untuk cache miss satu kali bolak-balik, saluran notifikasi asinkron `LISTEN` / `NOTIFY`, kolam koneksi terbatas (`Pool`), serta failover dan penyambungan hedging antar banyak peer (`PeerClient` dan `ReadOnly`).

## Contoh penggunaan

Impor ke dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Sambungkan ke PostgreSQL tunggal melalui string koneksi, lalu jalankan kueri dan transaksi secara konkuren:

```moonbit
// Bangun konfigurasi melalui URI dan manfaatkan with_client untuk penutupan otomatis
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Penggunaan ulang pipa konkuren dan kecocokan cache pra-kompilasi dalam koneksi yang sama
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Transaksi eksklusif: saat fungsi melempar kesalahan atau mengalami pembatalan asinkron, kirim ROLLBACK melalui protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Aktifkan perutean ketersediaan tinggi dan percobaan ulang baca-saja untuk node PostgreSQL multipeer:

```moonbit
// Mendukung parsing string koneksi multipeer yang dipisahkan koma serta penyambungan hedging
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() membungkus antarmuka Executor, melakukan failover dan percobaan ulang dengan aman saat transmisi terputus
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Kueri tulis tidak akan diputar ulang secara diam-diam setelah koneksi terputus
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Desain optimisasi performa

- Penggabungan mikro-batch duplex penuh pada [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` bersama (`auto_pipeline` aktif secara default, dapat disesuaikan atau dinonaktifkan melalui `auto_pipeline` dan `auto_pipeline_limit`): permintaan konkuren pada koneksi yang sama digabungkan dan dikirim melalui penjadwalan mikro-batch, sementara respons disusun kembali sesuai urutan dalam goroutine pembacaan Leader-Follower
- Pembatalan kueri out-of-band dan observabilitas: `Client` mencatat `BackendKeyData` selama tahap jabat tangan, dan dapat mengirim `CancelRequest` melalui `cancel_query()` untuk menghentikan kueri lambat di sisi server; mendukung pembatalan terjadwal via `cancel_on_timeout` serta hook `on_query` untuk mencatat durasi eksekusi SQL
- Impor dan ekspor streaming melalui `COPY`: mendukung penulisan massal `copy_in` dan output callback per-frame `copy_out` secara sinkron melalui saluran eksklusif, diisolasi dari transaksi konkuren dengan kolam koneksi terbatas `Pool`
- Cache pernyataan pra-kompilasi `@lru.Lru`, dekode kolom hasil biner, dan deduplikasi satu kali bolak-balik: pernyataan SQL dengan bentuk yang sama disimpan dalam cache handle pra-kompilasi berdasarkan fragmentasi OID parameter; saat tabel pertama kali dibuat dan dimasukkan ke cache, `result_formats` dihitung sebelumnya berdasarkan `@pg_proto.supports_binary_result`; saat cache cocok, kolom yang mampu mendekode biner asli diminta dalam format hasil biner, sedangkan `type_map` kustom atau kolom tanggal/waktu tetap menggunakan format teks; saat beberapa goroutine memulai SQL yang sama secara konkuren, permintaan pra-kompilasi digabungkan melalui `@rt.Waiter`; saat cache dievakuasi, pesan `Close(S)` digabungkan ke dalam satu kali bolak-balik untuk pernyataan baru
- Perlindungan status transaksi: mencegah pengiriman `BEGIN`, `COMMIT`, atau `ROLLBACK` secara langsung di luar `with_tx`; jika terjadi pengecualian di dalam `with_tx` atau pembatalan eksternal melalui `@rt.race`, kirim `ROLLBACK` di dalam blok yang tidak dapat dibatalkan

## Deskripsi antarmuka

### Konfigurasi dan klien tunggal

- `Config::from_url(url)`: mengurai string koneksi `postgres://` / `postgresql://`, mendukung `sslmode` (`prefer` / `allow` mengatur `tls_optional` dan kembali ke teks biasa jika server menolak TLS; `require` / `verify-*` mewajibkan TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout`, dan `auto_pipeline`; `Config` juga mendukung `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity`, dan konfigurasi `dialer`
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: struktur notifikasi asinkron yang berisi `pid`, `channel`, dan `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: kolam koneksi asinkron terbatas berbasis semaphore, mendukung `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()`, dan mengimplementasikan `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: Implementasi `Executor` hanya perlu menyediakan `query` dan `simple_query`; `query_one` dan `exec` menyediakan implementasi default berdasarkan `query`

### Klien Peer Berkeandalan Tinggi dan Jenis Kesalahan

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Memanfaatkan templat konfigurasi single-node melalui `node : Config`, lalu menggabungkannya dengan kumpulan node peer serta parameter backoff dan hedging untuk dijadwalkan oleh [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Mengimplementasikan `Executor` untuk perutean hanya-baca dan menyediakan `query_scalar`, sehingga logika repositori dapat beralih ke node slave peer atau instans master yang sama
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; menyediakan metode `is_transport()` dan `message()`

Untuk pengodean dan penguraian protokol tingkat rendah, lihat [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Pengujian Kontainer Lokal

Direktori ini berisi lingkungan pengujian PostgreSQL SCRAM-SHA-256 dengan dua node; lihat [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Atur `ANYDB_LIVE_DOCKER=1` lalu jalankan `moon test --target native pg` untuk menjalankan pengujian integrasi ujung-ke-ujung dengan database nyata.
