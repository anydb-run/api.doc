# pg

সম্পূৰ্ণ MoonBit-ত বাস্তৱায়িত অসমকালীন PostgreSQL ক্লায়েণ্ট, যিয়ে শ্বেয়াৰ্ড পাইপলাইন আৰু ট্ৰান্সপ'ৰ্ট লেয়াৰৰ ভিত্তিত Native আৰু Cloudflare Workers-ৰ `cloudflare:sockets` Wasm-GC লক্ষ্য দুয়োটাকে সমৰ্থন কৰে।

SCRAM-SHA-256 / MD5 / প্লেইনটেক্সট প্ৰমাণীকৰণ, Direct TLS আৰু StartTLS আপগ্ৰেড, সমকালীন পাইপলাইন অনুৰোধ, `with_tx`-ৰ বিশেষাধিকাৰযুক্ত স্বয়ংক্ৰিয় ৰোলবেক ট্ৰেঞ্জেকচন, `@lru.Lru`-ভিত্তিক নিৰ্দিষ্ট-ক্ষমতাৰ প্ৰি-কম্পাইল কোৱেৰী কেছ, এটা-ফেৰি কেছ-মিছৰ প্ৰি-কম্পাইল অনুৰোধ একত্ৰীকৰণ, `LISTEN` / `NOTIFY` অসমকালীন নটিফিকেচন চেনেল, সীমাবদ্ধ কানেকচন পুল (`Pool`), আৰু একাধিক পিয়াৰ-এণ্ডপইণ্টৰ ফেইলওভাৰ তথা কানেকচন-বিল্ডিং হেজিং (`PeerClient` আৰু `ReadOnly`) সমৰ্থন কৰে।

## ব্যৱহাৰৰ উদাহৰণ

`moon.pkg`-ত অন্তৰ্ভুক্ত কৰক:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

কানেকচন ষ্ট্ৰিংৰ জৰিয়তে এটা একক PostgreSQL ইনষ্টেন্সৰ সৈতে সংযোগ স্থাপন কৰি সমকালীন কোৱেৰী আৰু ট্ৰেঞ্জেকচন চলাওক:

```moonbit
// URI-ৰ জৰিয়তে কনফিগাৰেচন নিৰ্মাণ কৰি with_client-ৰ সহায়ত স্বয়ংক্ৰিয়ভাৱে বন্ধকৰণ কৰক
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // একেটা কানেকচনৰ ভিতৰত সমকালীন পাইপলাইন পুনৰ্ব্যৱহাৰ আৰু প্ৰি-কম্পাইল কেছ হিট
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // বিশেষাধিকাৰযুক্ত ট্ৰেঞ্জেকচন: ফাংচনে ত্ৰুটি দিলে বা অসমকালীন বাতিলৰ সন্মুখীন হ'লে protect_from_cancel-ৰ জৰিয়তে ROLLBACK পঠিয়ায়
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

একাধিক PostgreSQL পিয়াৰ-এণ্ডপইণ্টৰ বাবে উচ্চ-উপলব্ধতা ৰুটিং আৰু কেৱল-পঢ়া পুনৰ্প্ৰয়াস সক্ৰিয় কৰক:

```moonbit
// অলপীয়াৰে বিভাজিত একাধিক ন'ডৰ কানেকচন ষ্ট্ৰিং পাৰ্স আৰু কানেকচন-বিল্ডিং হেজিং সমৰ্থন কৰে
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only()-এ Executor ইণ্টাৰফেচক আৱেষ্টন কৰে; ট্ৰান্সপ'ৰ্ট বিচ্ছিন্ন হ'লে ফেইলওভাৰ কৰি নিৰাপদে পুনৰ প্ৰয়াস কৰে
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // লিখন-কোৱেৰীৰ কানেকচন বিচ্ছিন্ন হোৱাৰ পিছত নীৰৱে পুনৰ প্ৰয়োগ নকৰে
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## কাৰ্যক্ষমতা অনুকূলনৰ নক্সা

- শ্বেয়াৰ্ড [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline`-ৰ ফুল-ডুপ্লেক্স মাইক্ৰো-বেচ একত্ৰীকৰণ (`auto_pipeline` ডিফল্টত সক্ৰিয়; `auto_pipeline` আৰু `auto_pipeline_limit`-ৰ জৰিয়তে সমন্বয় বা নিষ্ক্ৰিয় কৰিব পাৰি): একেটা কানেকচনৰ সমকালীন অনুৰোধসমূহ স্কেডিউলিং শ্বাৰ্ডৰ মাজেৰে মাইক্ৰো-বেচত লিখি একত্ৰিত কৰি পঠিয়ায়, আৰু প্ৰতিক্ৰিয়াসমূহ Leader-Follower পঢ়া ক'ৰুটিনত লাইন-ক্ৰম অনুসৰি পুনৰ স্থাপন কৰে
- অফ-আউট-অৱ-বেণ্ড কোৱেৰী বাতিল আৰু অ'ব্জাৰ্ভেবিলিটি: `Client`-এ হেণ্ডশেকৰ সময়ত `BackendKeyData` ৰেকৰ্ড কৰে; `cancel_query()`-ৰ জৰিয়তে `CancelRequest` পঠিয়াই ছাৰ্ভাৰৰ ধীৰ কোৱেৰী বাতিল কৰিব পাৰি। `cancel_on_timeout`-ৰ জৰিয়তে সময়সীমা অনুসৰি বাতিল আৰু `on_query` হুকৰ জৰিয়তে SQL-ৰ সময়-ব্যয় ৰেকৰ্ড কৰাৰ সুবিধাও আছে
- `COPY` ষ্ট্ৰীমিং ইনপুট-আউটপুট: বিশেষাধিকাৰযুক্ত চেনেলৰ জৰিয়তে `copy_in`-ৰ বেচ লিখন আৰু `copy_out`-ৰ ফ্ৰেম-দৰে কলবেক আউটপুট সমন্বয় কৰা হয়; সীমাবদ্ধ কানেকচন পুল `Pool`-ৰ সৈতে সমকালীন ট্ৰেঞ্জেকচনসমূহ পৃথক কৰা হয়
- `@lru.Lru` প্ৰি-কম্পাইল কোৱেৰী কেছ, বাইনাৰী ফলাফলৰ কলাম ডিক'ডিং আৰু একক-ফেৰি ডিডিউপ্লিকেচন: একে গঠনৰ SQL-ক পাৰামিটাৰ OID অনুসৰি শ্বাৰ্ড কৰি প্ৰি-কম্পাইল হেণ্ডল কেছত সংৰক্ষণ কৰা হয়; প্ৰথমবাৰ টেবুল সৃষ্টি কৰি কেছত সংৰক্ষণৰ সময়ত `@pg_proto.supports_binary_result` অনুসৰি `result_formats` পূৰ্বগণনা কৰা হয়। কেছ হিট হ'লে নিৰ্বাহৰ সময়ত নেটিভ বাইনাৰী ডিক'ডিং সক্ষম কলামসমূহৰ বাবে বাইনাৰী ফলাফল ফৰ্মেট অনুৰোধ কৰা হয়, আৰু কাষ্টম `type_map` বা তাৰিখ-সময়ৰ কলামৰ বাবে টেক্সট ফৰ্মেট ৰখা হয়। সমকালীন কোল্ড-ষ্টাৰ্টত একে SQL-ৰ প্ৰি-কম্পাইল অনুৰোধসমূহ `@rt.Waiter`-ৰ জৰিয়তে একত্ৰিত কৰা হয়; কেছ এভায়েন হ'লে `Close(S)` মেছেজসমূহ নতুন কোৱেৰীৰ এটা-ফেৰি অনুৰোধত একত্ৰিত কৰা হয়
- ট্ৰেঞ্জেকচন অৱস্থা সুৰক্ষা: `with_tx`-ৰ বাহিৰত সৰল `BEGIN`, `COMMIT` বা `ROLLBACK` পঠিয়ানোৱা ৰোধ কৰে; `with_tx`-ৰ ভিতৰত ব্যতিক্ৰম ঘটিলে বা বাহ্যিক `@rt.race` বাতিল ঘটিলে, অনবাতিলযোগ্য অঞ্চলত `ROLLBACK` পঠিয়ায়

## ইণ্টাৰফেচৰ বিৱৰণ

### কনফিগাৰেচন আৰু একক-মেচিন ক্লায়েণ্ট

- `Config::from_url(url)`: `postgres://` / `postgresql://` কানেকচন ষ্ট্ৰিং পাৰ্স কৰে; `sslmode` (`prefer` / `allow`-এ `tls_optional` সেট কৰে, আৰু ছাৰ্ভাৰে TLS প্ৰত্যাখ্যান কৰিলে প্লেইনটেক্সটলৈ ৰিটাৰ; `require` / `verify-*`-এ TLS বাধ্যতামূলক কৰে), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` আৰু `auto_pipeline` সমৰ্থন কৰে। `Config`-এ অতিৰিক্তভাৱে `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` আৰু `dialer` কনফিগাৰেচনো সমৰ্থন কৰে
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: অসমকালীন নটিফিকেচন গঠন; ইয়াত `pid`, `channel` আৰু `payload` অন্তৰ্ভুক্ত
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: ছেমাফ'ৰ-ভিত্তিক সীমাবদ্ধ অসমকালীন কানেকচন পুল; `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` সমৰ্থন কৰে আৰু `Executor` বাস্তৱায়ন কৰে
- `Executor`、`Tx`、`QueryResult`、`Row`:`Executor`-ৰ কাৰ্যান্বয়নকাৰীয়ে কেৱল `query` আৰু `simple_query` প্ৰদান কৰিলেই হ'ব; `query_one` আৰু `exec`-এ `query`-ৰ ভিত্তিত ডিফল্ট কাৰ্যান্বয়ন প্ৰদান কৰে

### উচ্চ-উপলব্ধতাসম্পন্ন সমমান ক্লায়েণ্ট আৰু ত্ৰুটিৰ প্ৰকাৰ

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: `node : Config`-ৰ জৰিয়তে একক-ন'ড কনফিগাৰেচনৰ টেমপ্লেট পুনৰ ব্যৱহাৰ কৰি, সমমান ন'ডৰ সমষ্টি আৰু প্ৰতিহতকৰণ, প্ৰতি-হেজ পেৰামিটাৰৰ সৈতে একত্ৰিত কৰি [peer](https://github.com/anydb-run/api/tree/main/peer)-এ সূচীকৰণ কৰে
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: কেৱল-পঢ়া ৰুটিংৰ বাবে `Executor` কাৰ্যান্বয়ন কৰি `query_scalar` প্ৰদান কৰে, যাৰ সহায়ত ৰেপ'জিটৰি লজিকে সমমান অনুগত ন'ড বা একে মুখ্য ইনষ্টেন্সলৈ সলনি কৰিব পাৰে
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; `is_transport()` আৰু `message()` পদ্ধতি প্ৰদান কৰে

আধাৰভূত প্ৰট'কলৰ এনক'ডিং-ডিক'ডিংৰ বাবে [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) চাওক।

## স্থানীয় কণ্টেইনাৰ পৰীক্ষা

ডাইৰেক্টৰীটোত দুই-ন'ডযুক্ত PostgreSQL SCRAM-SHA-256 পৰীক্ষামূলক পৰিৱেশ অন্তৰ্ভুক্ত আছে; [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml) চাওক। `ANYDB_LIVE_DOCKER=1` সেট কৰি `moon test --target native pg` চলালেই বাস্তৱ ডাটাবেছৰ এণ্ড-টু-এণ্ড একীকৰণ পৰীক্ষা সম্পন্ন কৰিব পাৰি।
