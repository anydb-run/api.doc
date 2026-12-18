# conn

Enjin sambungan peringkat asas yang dikongsi antara PostgreSQL dan Valkey, menyediakan saluran paip Leader-Follower dwiarah dengan penggabungan mikro kelompok, kumpulan cache sambungan terbang tunggal mengikut kunci, serta kumpulan sambungan semaphore terhad.

Membundel pembacaan-penulisan soket dwiarah, penggabungan penulisan asinkron, penulisan kelompok `@rt.pause()`, penyahkodan dan pengedaran respons Leader-Follower, pembatalan selari yang dilangkau, serta pintu gerbang transaksi eksklusif ke dalam pakej yang sama, supaya klien protokol peringkat atasan boleh menumpukan perhatian pada penghuraian bingkai dan lapisan semantik. Penimbal bacaan penstriman gelongsor peringkat bawah `ReadBuf` terletak di [buf](https://github.com/anydb-run/api/tree/main/buf).

## Contoh penggunaan

Import dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Membina saluran paip dwiarah am berdasarkan lapisan penghantaran dan penyesuai pengekodan/penyahkodan protokol, serta menggunakan semula sambungan mengikut alamat nod dalam kumpulan sambungan:

```moonbit
// Menyesuaikan protokol aliran bingkai permintaan dan respons melalui Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Pelaksanaan selari dwiarah; penulisan permintaan bersebelahan digabungkan secara automatik ke dalam mikro kelompok di peringkat dalaman
let reply = pipe.execute(wire_bytes, req)

// Cache sambungan mengikut alamat; sambungan pertama secara selari digabungkan secara automatik ke dalam penerbangan tunggal
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Reka bentuk dan prestasi

- Penggabungan penulisan mikro kelompok: Di bawah pintu kekecualian bersama penulisan, bingkai yang akan dihantar disimpan dalam cache terlebih dahulu dan `@rt.pause()` digunakan untuk melepaskan kepingan penjadualan mikro tugasan semasa. Mesej yang diserahkan oleh gorutin selari dalam pusingan yang sama digabungkan menjadi satu penulisan tunggal, dengan had yang ditentukan oleh `WRITE_COALESCE_LIMIT`, sekali gus mengurangkan panggilan sistem dan interaksi ulang-alik pada masa larian pinggir
- Penghampiran bacaan Leader-Follower: Pada satu-satu masa, hanya satu gorutin peneraju yang membaca aliran penghantaran, lalu menyerahkannya secara berurutan kepada permintaan di hadapan barisan atau melangkau permintaan yang telah dibatalkan. Sebelum selesai atau keluar, ia membangunkan penunggu seterusnya bagi mengelakkan persaingan selari antara pembaca dan ketidakselarasan saluran paip
- Pintu gerbang eksklusif transaksi: `with_exclusive` menyekat permintaan selari biasa yang berikutnya sehingga transaksi atau operasi kelompok selesai, bagi mengelakkan penulisan gorutin lain bercampur ke dalam aliran transaksi

## Penerangan antara muka

### Penyesuai protokol dan saluran paip dwiarah

- `Codec[Req, Resp]` dan `StepResult[Resp]`: Mengasingkan input binari berkeping-keping daripada penentuan penyelesaian permintaan melalui `feed`, `step`, dan `on_fatal`; `StepResult` mengandungi `NeedMore`, `Done(Resp)`, dan `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: Mencipta saluran paip sambungan dwiarah
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: Menyerahkan hirisan bait atau menulis terus ke dalam `@buf.ByteBuf` yang dikongsi dan menunggu respons
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: Pintu gerbang transaksi eksklusif, pengekstrakan dan penolakan bingkai satu langkah, serta menunggu sehingga barisan penulisan kosong
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: Pemeriksaan status saluran paip dan pemulihan kegagalan

### Kumpulan sambungan dan pengelasan ralat

- `Pool(is_closed~, close_conn~, closed_error~)`: Kumpulan sambungan yang menggunakan semula mengikut kunci dengan mekanisme terbang tunggal, menyediakan `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()`, dan `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: Kumpulan sambungan terhad berdasarkan semaphore untuk peminjaman dan pemulangan, menyokong pemeriksaan kesihatan semasa pemulangan serta `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, dan `close()`
- `classify_error(err)` dan `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): Mengelaskan ralat peringkat bawah kepada kategori ralat yang seragam

Kod sumber dan ujian boleh didapati di [conn](https://github.com/anydb-run/api/tree/main/conn).
