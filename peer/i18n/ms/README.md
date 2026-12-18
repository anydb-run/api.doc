# peer

Pustaka pengurusan sambungan sedia tinggi yang umum untuk berbilang rakan setara, menyediakan pilihan strategi pengimbangan beban, tempoh bertenang dengan pengurangan eksponen dan pemutus litar, penyatuan sambungan semula mod solo, pembinaan sambungan lindung nilai berselang-seli serta penukaran kegagalan yang selamat dan idempoten.

Sesuai untuk senario yang mempunyai berbilang nod rakan setara PostgreSQL, Valkey atau mana-mana nod pelayan tanpa keadaan, dengan mengasingkan pengurusan sambungan daripada strategi keselamatan baca-tulis: sambungan semula dan percubaan semula hanya dilaksanakan apabila pemanggil secara eksplisit menandakan operasi sebagai idempoten (`retry=true`) dan punca kegagalan ialah gangguan lapisan penghantaran, bagi mengelakkan arahan penulisan dimainkan semula secara senyap.

## Contoh penggunaan

Masukkan dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Konfigurasikan senarai rakan setara, strategi pungutan berpusing berpemberat licin dan lengah lindung nilai berselang-seli:

```moonbit
// Huraikan rentetan rakan setara (gunakan default_port jika port tidak dinyatakan secara eksplisit)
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

// Hanya aktifkan retry=true untuk operasi baca sahaja atau idempoten, bagi membenarkan peralihan ke rakan setara seterusnya untuk percubaan semula selepas gangguan
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritma dan prestasi

- Pengimbangan beban: `Order` menyokong laluan pantas yang melangkau penyusunan apabila pemberat sama dan tiada nod dalam tempoh bertenang; `RoundRobin` melaksanakan pungutan berpusing berpemberat licin dan laluan pantas malar untuk nod tunggal, dengan menyebarkan trafik berpemberat tinggi secara seragam mengikut hierarki keutamaan; `Random` melakukan pensampelan berdasarkan kumulatif pemberat bukan sifar
- Tempoh bertenang dengan pengurangan eksponen: mengelak rakan setara yang gagal secara berterusan dengan tempoh bertenang yang berganda, hadnya ditentukan oleh `max_cooldown_ms`, dan mengira semula bilangan tempoh bertenang selepas sambungan semula berjaya
- Pembinaan sambungan lindung nilai berselang-seli: apabila `hedge_ms` bernilai positif, jika panggilan utama melebihi ambang lindung nilai tetapi masih gagal membina sambungan, nod sandaran akan dimulakan lebih awal untuk bersaing membina sambungan; nod yang berjaya terlebih dahulu akan mengambil alih sambungan dan membatalkan cabang yang lebih perlahan
- Sambungan semula mod solo serentak: menggunakan semula [singleflight](https://github.com/anydb-run/api/tree/main/singleflight), apabila beberapa gorutin mencetuskan sambungan semula akibat gangguan secara serentak, ia akan digabungkan secara automatik menjadi satu pembinaan sambungan yang sama

## Penerangan antara muka

### Strategi penghuraian dan pemilihan nod

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: mentakrifkan dan menghurai nod rakan setara secara pukal, menyokong format IPv4, nama domain dan `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Pembinaan sambungan lindung nilai dan pengurus sambungan

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: set rakan setara serta konfigurasi pengurangan eksponen dan lindung nilai
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: memulakan panggilan mengikut urutan pemilihan `PeerSet` atau secara serentak dengan lindung nilai
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, menyediakan kaedah `message()`

## Ujian bekas tempatan

Boleh menggunakan konfigurasi kontena dalam direktori untuk mensimulasikan kegagalan nod dan penukaran masa nyata, rujuk [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
