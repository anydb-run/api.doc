# peer

বহু-পিয়ার পরিবেশের জন্য সাধারণ উচ্চ-উপলব্ধতাসম্পন্ন সংযোগ ব্যবস্থাপনা লাইব্রেরি; এটি লোড-ব্যালেন্সিং কৌশল নির্বাচন, এক্সপোনেনশিয়াল ব্যাকঅফ-ভিত্তিক কুলডাউন ও সার্কিট ব্রেকার, সিঙ্গেল-ফ্লাইট রিকনেকশন ও মার্জিং, ইন্টারলিভড হেজিং-ভিত্তিক সংযোগ প্রতিষ্ঠা এবং আইডেম্পোটেন্ট-নিরাপদ ফেইলওভার প্রদান করে।

একাধিক পিয়ার PostgreSQL, Valkey বা যেকোনো স্টেটলেস সার্ভার নোডযুক্ত পরিবেশের জন্য উপযুক্ত; সংযোগ ব্যবস্থাপনাকে রিড-রাইট নিরাপত্তা কৌশল থেকে আলাদা করে: কেবল কলার স্পষ্টভাবে অপারেশনটি আইডেম্পোটেন্ট নির্দেশ করলে (`retry=true`) এবং ব্যর্থতার কারণ ট্রান্সপোর্ট-লেয়ারের সংযোগ বিচ্ছেদ হলেই রিকনেকশন ও পুনরায় চেষ্টা করা হয়, ফলে রাইট নির্দেশ নীরবে পুনঃপ্রেরণ হওয়া এড়ানো যায়।

## ব্যবহারের উদাহরণ

`moon.pkg`-এ ইমপোর্ট করুন:

```moonbit
import {
  "anydb/api/peer",
}
```

বহু-পিয়ার তালিকা, স্মুথ-ওয়েটেড রাউন্ড-রবিন কৌশল এবং ইন্টারলিভড হেজিং ডিলে কনফিগার করুন:

```moonbit
// পিয়ার স্ট্রিং পার্স করুন (স্পষ্টভাবে পোর্ট নির্দিষ্ট না থাকলে `default_port` ব্যবহার করুন)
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

// কেবল রিড-ওনলি বা আইডেম্পোটেন্ট অপারেশনে `retry=true` সক্রিয় করুন, যাতে সংযোগ বিচ্ছেদের পর পরবর্তী পিয়ারে স্যুইচ করে পুনরায় চেষ্টা করা যায়
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## অ্যালগরিদম ও কর্মদক্ষতা

- লোড-ব্যালেন্সিং: `Order` সমান ওজন এবং কুলডাউনে থাকা কোনো নোড না থাকলে দ্রুত-পাথে সর্টিং এড়িয়ে যায়; `RoundRobin` স্মুথ-ওয়েটেড রাউন্ড-রবিন এবং একক-নোডের ধ্রুব-সময় দ্রুত-পাথ বাস্তবায়ন করে, অগ্রাধিকার স্তর অনুযায়ী উচ্চ-ওজনের ট্রাফিক সমানভাবে বণ্টন করে; `Random` শূন্য-ব্যতীত ওজনের সঞ্চিত মান
- সূচকীয় ব্যাকঅফ কুলডাউন: টানা ব্যর্থ পিয়ারগুলোর জন্য দ্বিগুণ হারে বৃদ্ধিপ্রাপ্ত কুলডাউন সময় দিয়ে এড়িয়ে চলা; সীমা `max_cooldown_ms` দ্বারা নির্ধারিত, সফল পুনঃসংযোগের পর কুলডাউন গণনা রিসেট হয়
- আন্তঃক্রমিক হেজ সংযোগ: `hedge_ms` ধনাত্মক হলে, মূল ডায়ালিং হেজ থ্রেশহোল্ড অতিক্রম করলেও সংযোগ স্থাপন না হলে বিকল্প নোডকে আগে থেকেই সক্রিয় করে সংযোগ প্রতিযোগিতা চালানো হয়; যেটি প্রথম সফল হয় সেটি সংযোগ গ্রহণ করে এবং ধীর শাখাটি বাতিল করে
- সমকালীন সিঙ্গেলফ্লাইট পুনঃসংযোগ: [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) পুনঃব্যবহার করে, একাধিক কোরুটিন একই সাথে সংযোগ-বিচ্ছেদের পুনঃসংযোগ ট্রিগার করলে স্বয়ংক্রিয়ভাবে একই সংযোগ স্থাপন প্রক্রিয়ায় একীভূত হয়

## ইন্টারফেস বিবরণ

### নোড বিশ্লেষণ ও নির্বাচন কৌশল

- `Peer(host, port, weight?, priority?)`、`Peer::parse(raw, default_port~, weight?, priority?)`、`Peer::parse_many(raws, default_port~, weight?, priority?)`: পিয়ার নোড সংজ্ঞায়ন ও গুচ্ছ বিশ্লেষণ; IPv4, ডোমেইন ও `[IPv6]:port` ফরম্যাট সমর্থন করে
- `Balance`: `Order`、`Random`、`RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`、`at(idx)` / `get(idx)`、`length()`、`mark_fail(idx)`、`mark_ok(idx)`

### হেজ সংযোগ ও সংযোগ ম্যানেজার

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: পিয়ার সংগ্রহ ও ব্যাকঅফ, হেজ কনফিগারেশন
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: `PeerSet` নির্বাচন ক্রম অনুযায়ী ক্রমিক বা হেজ সমকালীন ডায়ালিং সংযোজন
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`、`acquire()`、`run_with_retry(retry~, is_transport_err, f)`、`reconnect()`、`active_peer()`、`is_closed()`、`close()`
- `PeerError`: `InvalidPeerConfig(String)`、`NoAvailablePeer(String)`、`PeerClosed`; `message()` পদ্ধতি প্রদান করে

## স্থানীয় কনটেইনার পরীক্ষা

ডিরেক্টরির কনটেইনার কনফিগারেশন ব্যবহার করে নোড ডাউন ও রিয়েলটাইম সুইচিং অনুকরণ করা যায়; দেখুন [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml)।
