# peer

Pustaka manajemen koneksi serbaguna dengan ketersediaan tinggi untuk multipihak, menyediakan pemilihan strategi penyeimbangan beban, pemutus dengan penundaan eksponensial, penggabungan ulang koneksi tunggal, penyambungan silang untuk mitigasi, serta alih-gagal yang aman dan idempoten.

Cocok untuk skenario dengan beberapa node server PostgreSQL, Valkey, atau server stateless lainnya; memisahkan manajemen koneksi dari kebijakan keamanan baca-tulis: pengulangan koneksi dan percobaan ulang hanya dilakukan jika pemanggil secara eksplisit menandai operasi sebagai idempoten (`retry=true`) dan kegagalan disebabkan oleh pemutusan lapisan transport, sehingga mencegah perintah tulis diulang secara diam-diam.

## Contoh penggunaan

Impor di `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Konfigurasikan daftar multipihak, strategi rotasi berbobot mulus, dan penundaan mitigasi silang:

```moonbit
// Mengurai string pihak (gunakan default_port jika port tidak ditentukan secara eksplisit)
let p1 = @peer.Peer::parse("10.0.0.1:6379", default_port=6379, weight=2)
let p2 = @peer.Peer::parse("10.0.0.2", default_port=6379, weight=1)

let conf = @peer.PeerConfig(
  [p1, p2],
  balance=@peer.Balance::RoundRobin,
  hedge_ms=50,
)
let mgr = @peer.PeerManager::connect(
  conf,
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  peer => open_backend(peer),
)
defer mgr.close()

// Aktifkan retry=true hanya untuk operasi baca-saja atau idempoten, agar dapat beralih ke pihak berikutnya untuk mencoba ulang setelah koneksi terputus
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritma dan kinerja

- Penyeimbangan beban: `Order` mendukung jalur cepat yang melewati pengurutan saat bobot sama dan tidak ada node dalam masa pendinginan; `RoundRobin` mengimplementasikan rotasi berbobot mulus dan jalur cepat konstan untuk satu node, menyebarkan lalu lintas berbobot tinggi secara merata sesuai tingkatan prioritas; `Random` melakukan pengambilan sampel berdasarkan akumulasi bobot non-nol
- Penundaan eksponensial: untuk pihak yang gagal secara berurutan, koneksi dihindari dengan waktu pendinginan yang meningkat dua kali lipat, dibatasi oleh `max_cooldown_ms`; hitungan pendinginan diatur ulang setelah koneksi berhasil dipulihkan
- Penyambungan mitigasi silang: jika `hedge_ms` bernilai positif, panggilan utama akan segera memulai persaingan penyambungan dengan node cadangan jika belum berhasil terhubung setelah melewati ambang batas mitigasi; yang berhasil lebih dulu mengambil alih koneksi dan membatalkan cabang yang lambat
- Penggabungan ulang koneksi tunggal konkuren: menggunakan [singleflight](https://github.com/anydb-run/api/tree/main/singleflight), sehingga ketika beberapa goroutine memicu pengulangan koneksi akibat pemutusan secara bersamaan, semuanya otomatis digabungkan menjadi satu proses penyambungan

## Deskripsi antarmuka

### Strategi penguraian dan pemilihan node

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: mendefinisikan dan mengurai node secara massal, mendukung format IPv4, nama domain, dan `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Penyambungan mitigasi dan pengelola koneksi

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: kumpulan pihak serta konfigurasi penundaan dan mitigasi
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: melakukan panggilan secara berurutan atau konkuren sesuai urutan pemilihan `PeerSet` atau mekanisme mitigasi
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, menyediakan metode `message()`

## Pengujian kontainer lokal

Gunakan konfigurasi kontainer di dalam direktori untuk mensimulasikan node mati dan peralihan waktu nyata; lihat [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
