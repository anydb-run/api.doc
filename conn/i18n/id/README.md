# conn

Mesin koneksi dasar yang dibagikan antara PostgreSQL dan Valkey, menyediakan pipeline Leader-Follower mikro-batch coalescing duplex penuh, kolam cache koneksi per-kunci dengan mekanisme single-flight, serta kolam koneksi terbatas berbasis semaphore.

Membaca dan menulis soket duplex penuh, penggabungan penulisan asinkron, flush batch dengan `@rt.pause()`, penguraian dan distribusi respons Leader-Follower, pencegatan pembatalan konkuren, serta gerbang transaksi eksklusif dikonsentrasikan dalam satu paket yang sama, sehingga klien protokol lapisan atas dapat fokus pada parsing frame dan lapisan semantik. Buffer baca streaming sliding tingkat bawah `ReadBuf` berada di [buf](https://github.com/anydb-run/api/tree/main/buf).

## Contoh Penggunaan

Impor di dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Membangun pipeline duplex penuh universal berdasarkan lapisan transmisi dan adaptor pengkodean-penguraian protokol, serta menggunakan kembali koneksi dalam kolam koneksi berdasarkan alamat node:

```moonbit
// Mengadaptasi protokol aliran frame permintaan dan respons melalui Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Eksekusi konkuren duplex penuh, secara otomatis menggabungkan penulisan permintaan bersebelahan menjadi mikro-batch di internal
let reply = pipe.execute(wire_bytes, req)

// Meng-cache koneksi berdasarkan alamat, koneksi pertama secara konkuren otomatis digabungkan dengan mekanisme single-flight
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Desain dan Performa

- Penggabungan penulisan mikro-batch: Di bawah gerbang mutual exclusion penulisan, frame yang akan dikirim di-cache terlebih dahulu dan `@rt.pause()` digunakan untuk melepas slice penjadwalan mikro-tugas saat ini, lalu menggabungkan pesan yang dikirim oleh korutin konkuren dalam ronde yang sama menjadi satu penulisan tunggal. Batas atasnya dibatasi oleh `WRITE_COALESCE_LIMIT`, mengurangi panggilan sistem dan bolak-balik interaksi dengan runtime tepi
- Konvergensi pembacaan Leader-Follower: Pada satu waktu, hanya satu korutin pemimpin yang membaca aliran transmisi, secara berurutan menyerahkannya ke permintaan di depan antrean atau melewati permintaan yang telah dibatalkan. Sebelum selesai atau keluar, membangunkan penunggu berikutnya, menghindari perebutan konkuren antar pembaca dan pergeseran posisi pipeline
- Gerbang eksklusif transaksi: `with_exclusive` memblokir permintaan konkuren biasa berikutnya hingga transaksi atau operasi batch selesai, mencegah penulisan korutin lain bercampur ke dalam aliran transaksi

## Deskripsi Antarmuka

### Adaptor Protokol dan Pipeline Duplex Penuh

- `Codec[Req, Resp]` dan `StepResult[Resp]`: Melalui `feed`, `step`, dan `on_fatal`, memisahkan input biner terfragmentasi dari penentuan penyelesaian permintaan; `StepResult` berisi `NeedMore`, `Done(Resp)`, `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: Membuat pipeline koneksi duplex penuh
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: Mengirimkan irisan byte atau menulis langsung ke `@buf.ByteBuf` bersama dan menunggu respons
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: Gerbang eksklusif transaksi, pengambilan satu langkah frame dorong, serta penantian hingga antrean tulis kosong
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: Kueri status pipeline dan konvergensi kegagalan

### Kolom Koneksi dan Klasifikasi Kesalahan

- `Pool(is_closed~, close_conn~, closed_error~)`: Kolom koneksi dengan penggunaan kembali per-kunci menggunakan mekanisme single-flight, menyediakan `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()`, `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: Kolom koneksi peminjaman terbatas berbasis semaphore, mendukung pemeriksaan kesehatan saat pengembalian serta `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, `close()`
- `classify_error(err)` dan `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): Mengklasifikasikan kesalahan tingkat bawah ke dalam kategori kesalahan terpadu

Kode sumber dan pengujian dapat dilihat di [conn](https://github.com/anydb-run/api/tree/main/conn).
