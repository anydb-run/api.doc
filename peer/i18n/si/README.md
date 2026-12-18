# peer

බහු-පාර්ශ්වික පරිසර සඳහා සාමාන්‍ය ඉහළ-උපලබ්ධතා සම්බන්ධතා කළමනාකරණ පුස්තකාලයක්; බර සමතුලිතකරණ උපාය තේරීම, ඝාතීය ප්‍රතිවාප-සන්සුන්කරණ සර්කියුට්-බ්‍රේකර්, තනි-උඩුකුරු ප්‍රතිසම්බන්ධකරණ ඒකාබද්ධකරණය, ඉන්ටර්ලීව්ඩ් හෙජිං සම්බන්ධතා ස්ථාපනය සහ පවර්-සමාන ආරක්ෂිත දෝෂ-ස්ථානගතකරණය සපයයි.

පාර්ශ්වික PostgreSQL, Valkey හෝ ඕනෑම තත්ත්ව-රහිත් සේවාදායක නෝඩ් කිහිපයක් ඇති අවස්ථා සඳහා සුදුසු වන අතර, සම්බන්ධතා කළමනාකරණය සහ කියවීම/ලිවීමේ ආරක්ෂිත උපාය වෙන් කරයි: කැඳවුම්කරු ක්‍රියාව පවර්-සමාන බව පැහැදිලිව සඳහන් කළ විට (`retry=true`) සහ අසාර්ථකත්වයට හේතුව ප්‍රවාහන-ස්තරයේ විසන්ධනය වීමක් වන විට පමණක් ප්‍රතිසම්බන්ධකරණය හා ප්‍රතික්ෂේපණය සිදු කරයි; ලිවීමේ නියෝග නිහඬව නැවත-නිෂ්පාදනය වීම වළක්වයි.

## භාවිත උදාහරණය

`moon.pkg` තුළ ඇතුළත් කරන්න:

```moonbit
import {
  "anydb/api/peer",
}
```

බහු-පාර්ශ්වික ලැයිස්තුව, සුමට බර-ගණනය කළ රවුන්ඩ්-රොබින් උපාය සහ ඉන්ටර්ලීව්ඩ් හෙජිං ප්‍රමාදය සකසන්න:

```moonbit
// පාර්ශ්වික පෙළ විශ්ලේෂණය (පෝට් එකක් පැහැදිලිව නොවූ විට default_port භාවිතා කරයි)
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

// කේවල කියවීම-මාත්‍ර හෝ පවර්-සමාන ක්‍රියා සඳහා පමණක් retry=true සක්‍රිය කරයි; විසන්ධනයෙන් පසු ඊළඟ පාර්ශ්විකයට මාරු වී නැවත උත්සාහ කිරීමට ඉඩ දෙයි
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## ඇල්ගොරිතම සහ කාර්යසාධනය

- බර සමතුලිතකරණය: `Order` සමාන බර සහ සන්සුන්කරණ නෝඩ් නොමැති විට වේග-මාර්ගයෙන් සංයුක්තකරණය අහැර යාමට ඉඩ දෙයි; `RoundRobin` සුම
- ඝාතනීය පසුබැස්වීම සිසිල්වීම: අඛණ්ද අසාර්ථක සමානකරුවන් වෙනුවෙන් දෙගුණයෙන් වර්ධනය වන සිසිල්වීම් කාලයක් භාවිතා කරන අතර, ඉහළ සීමාව `max_cooldown_ms` මගින් සීමා වන අතර, නැවත සම්බන්ධතාවය සාර්ථක වූ පසු සිසිල්වීම් සංඛ්‍යාව නැවත ආරම්භ කරනු ලැබේ
- විසිරා හේජ සම්බන්ධතාවය: `hedge_ms` ධන අගයක් වූ විට, ප්‍රධාන දූරකථනය හේජ සීමාව ඉක්මවා තවම සම්බන්ධතාවය නිර්මාණය නොවන අවස්ථාවේ, පූර්ව සූදානම් නෝඩ් ඉදිරිපතර රැඟා ගනිමින් සම්බන්ධතාවය තරග කරනු ලැබේ; පළමුව සාර්ථක වන අංශය සම්බන්ධතාවය පාලනය කර සෙමින් යන අංශය අවලංගු කරයි
- පාරallel singleflight නැවත සම්බන්ධතාවය: [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) නැවත භාවිතා කරනු ලැබේ. කිනිම් කෝරෝටින එකවර බිඳවැටුණු නැවත සම්බන්ධතාවයක් ආරම්භ කළ විට, ඒවා ස්වයංක්‍රීයව එකම සම්බන්ධතාවයක් ලෙස ඒකාබද්ධ කරනු ලැබේ

## අතුරුමුහුණ විස්තරය

### නෝඩ් විශ්ලේෂණය සහ තෝරාගැනීම උපාය

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: සමානකරු නිර්වචනය සහ සමූහ විශ්ලේෂණය, IPv4, භාණ්ඩනාම සහ `[IPv6]:port` ආකෘති සහාය දේ
- `Balance` ක්‍රමවේග: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### හේජ සම්බන්ධතාවය සහ සම්බන්ධතා සංවහalty

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: සමානකරු කුලකය සහ පසුබැස්වීම, හේජ සැකසුම්
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: `PeerSet` තෝරාගැනීම අනුපිළිවෙල අනුව අනුක්‍රමික හෝ හේජ පාරallel දූරකථනය ආරම්භ කරයි
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, `message()` ක්‍රියාපදේශය ලබා දේ

## ජාලීය ධාරා පරීක්ෂණය

දිශාඵ්ගය තුළ ඇති ධාරා සැකසුම් මගින් නෝඩ් අකර්මාණ්‍ය වීම සහ සජීවී මාරුව පරිහාසනය කළ හැක, [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml) බලන්න.
