# peer

বহু-পীয়াৰৰ বাবে সাধাৰণ উচ্চ উপলব্ধতা সংযোগ ব্যৱস্থাপনা লাইব্ৰেৰী, যি লোড বেলান্সিং নীতি বাছনি, এক্সপ'নেন্সিয়েল বেকঅফ কুলডাউন চাৰ্কিট ব্ৰেইকাৰ, ছিংগলফ্লাইট পুনঃসংযোগ একত্ৰীকৰণ, ইণ্টাৰলিভড হেজিং সংযোগ স্থাপন আৰু আইডেম্প'টেন্ট সুৰক্ষিত ফেইলঅ'ভাৰ প্ৰদান কৰে।

বহু পীয়াৰ PostgreSQL, Valkey বা যিকোনো ষ্টেটলেছ ছাৰ্ভাৰ ন'ড থকা পৰিস্থিতিত উপযোগী, সংযোগ ব্যৱস্থাপনাক পঢ়া/লিখা সুৰক্ষা নীতিৰ পৰা বিচ্ছিন্ন কৰে: কেৱল যেতিয়া কলাৰে স্পষ্টভাৱে কাৰ্যক আইডেম্প'টেন্ট (`retry=true`) বুলি চিহ্নিত কৰে আৰু বিফলতাৰ কাৰণ পৰিবহণ স্তৰ বিচ্ছিন্নতা হয়, তেতিয়াহে পুনঃসংযোগ আৰু পুনঃচেষ্টা কৰে, যাতে লিখা নিৰ্দেশনা নীৰৱে পুনঃপ্লে নহয়।

## ব্যৱহাৰ উদাহৰণ

`moon.pkg` ত অন্তৰ্ভুক্ত কৰক:

```moonbit
import {
  "anydb/api/peer",
}
```

বহু-পীয়াৰ তালিকা, স্মুথ ডব্লিউটেড ৰাউণ্ড ৰবিন নীতি আৰু ইণ্টাৰলিভড হেজিং বিলম্ব কনফিগাৰ কৰক:

```moonbit
// পীয়াৰ ষ্ট্ৰিং পাৰ্ছ কৰক (প'ৰ্ট স্পষ্টভাৱে নিৰ্দিষ্ট নকৰিলে default_port ব্যৱহাৰ কৰে)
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

// কেৱল ৰিড-অনলী বা আইডেম্প'টেন্ট কাৰ্যৰ বাবে retry=true সক্ৰিয় কৰক, সংযোগ ছিন্ন হোৱাৰ পিছত পৰৱৰ্তী পীয়াৰলৈ সলনি কৰি পুনঃচেষ্টা কৰিবলৈ অনুমতি দিয়ে
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## এলগৰিদম আৰু কৰ্মক্ষমতা

- লোড বেলান্সিং: `Order` সমান ওজন আৰু কুলডাউন নথকা ন'ডৰ ক্ষেত্ৰত সৰ্টিং এৰাই যোৱা ফাষ্ট পাথ সমৰ্থন কৰে; `RoundRobin` স্মুথ ডব্লিউটেড ৰাউণ্ড ৰবিন আৰু একক-ন'ড ধ্ৰুৱক ফাষ্ট পাথ প্ৰয়োগ কৰে, অগ্ৰাধিকাৰ স্তৰ অনুসৰি উচ্চ-ওজন ট্ৰেফিক সমানভাৱে বিয়পায়; `Random` অ-শূন্য ওজনৰ সঞ্চিত ভিত্তিত নমুনা লয়
- এক্সপ'নেন্সিয়েল বেকঅফ কুলডাউন: ধাৰাবাহিকভাৱে বিফল হোৱা পীয়াৰক দুগুণ হাৰত বৃদ্ধি পোৱা কুলডাউন সময় অনুসৰি এৰাই যায়, উচ্চতম সীমা `max_cooldown_ms` দ্বাৰা সীমিত, পুনঃসংযোগ সফল হ'লে কুলডাউন গণনা ৰিছেট কৰে
- ইণ্টাৰলিভড হেজিং সংযোগ স্থাপন: যেতিয়া `hedge_ms` ধনাত্মক হয়, প্ৰধান ডায়েল হেজিং সীমা অতিক্ৰম কৰিও সংযোগ স্থাপন নহ'লে আগতীয়াকৈ বেকআপ ন'ড আৰম্ভ কৰি সংযোগ স্থাপনৰ প্ৰতিযোগিতা কৰোৱা হয়, প্ৰথমে সফল হোৱা ন'ডে সংযোগ গ্ৰহণ কৰে আৰু লেহেমীয়া শাখা বাতিল কৰে
- সমবৰ্তী ছিংগলফ্লাইট পুনঃসংযোগ: [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) পুনঃব্যৱহাৰ কৰে, একাধিক গ'ৰুটিনে একে সময়তে সংযোগ বিচ্ছিন্নতাৰ পুনঃসংযোগ ট্ৰিগাৰ কৰিলে স্বয়ংক্ৰিয়ভাৱে একেই সংযোগ স্থাপনত একত্ৰিত হয়

## ইণ্টাৰফেচৰ বিৱৰণ

### ন'ড পাৰ্ছিং আৰু নিৰ্বাচন কৌশল

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: পিয়াৰ ন'ড সংজ্ঞায়িত কৰা আৰু সমূহীয়ভাৱে পাৰ্ছ কৰা, IPv4, ড'মেইন নাম আৰু `[IPv6]:port` ফৰ্মেট সমৰ্থন কৰে
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### হেজিং সংযোগ স্থাপন আৰু সংযোগ পৰিচালক

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: পিয়াৰ সংগ্ৰহ আৰু বেকঅফ, হেজিং কনফিগাৰেচন
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: `PeerSet` ৰ নিৰ্বাচন ক্ৰম অনুসৰি ক্ৰমান্বয়ে বা হেজিং সমান্তৰালভাৱে ডায়েল কৰে
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, ই `message()` মেথড প্ৰদান কৰে

## স্থানীয় কণ্টেইনাৰ পৰীক্ষা

ডাইৰেক্টৰীৰ ভিতৰৰ কণ্টেইনাৰ কনফিগাৰেচন ব্যৱহাৰ কৰি ন'ড ডাউন হোৱা আৰু ৰিয়েল-টাইম সলনি অনুকৰণ কৰিব পাৰি, চাওক [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml)।
