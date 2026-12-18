# pg

MoonBit-এ সম্পূর্ণভাবে বাস্তবিত অ্যাসিঙ্ক্রোনাস PostgreSQL ক্লায়েন্ট, শেয়ারড পাইপলাইন ও ট্রান্সপোর্ট লেয়ারের ভিত্তিতে Native এবং Cloudflare Workers `cloudflare:sockets` Wasm-GC টার্গেট সমর্থন করে।

SCRAM-SHA-256 / MD5 / প্লেনটেক্সট পরিচয় প্রমাণন, Direct TLS এবং StartTLS আপগ্রেড, সমান্তরাল পাইপলাইন অনুরোধ, `with_tx` একক স্বয়ংক্রিয় রোলব্যাক লেনদেন, `@lru.Lru`-ভিত্তিক নির্ধারিত ধারণক্ষমতার প্রিসম্পিলড স্টেটমেন্ট ক্যাশ, সিঙ্গেল-রাউন্ডট্রিপ ক্যাশ-মিস প্রিসম্পাইল মার্জ, `LISTEN` / `NOTIFY` অ্যাসিঙ্ক্রোনাস নোটিফিকেশন চ্যানেল, সীমাবদ্ধ কানেকশন পুল (`Pool`) এবং মাল্টি-পয়ার ফেইলওভার ও হেজড কানেকশন (`PeerClient` এবং `ReadOnly`) সমর্থন করে।

## ব্যবহারের উদাহরণ

`moon.pkg`-এ ইমপোর্ট করুন:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

কানেকশন স্ট্রিংের মাধ্যমে স্ট্যান্ডঅ্যালোন PostgreSQL-এ সংযোগ স্থাপন করে সমান্তরাল ক্যারি এবং লেনদেন সম্পাদন:

```moonbit
// URI দিয়ে কনফিগ তৈরি করুন এবং with_client ব্যবহার করে স্বয়ংক্রিয়ভাবে ক্লোজ নিয়ন্ত্রিত রাখুন
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // একই কানেকশনের মধ্যে সমান্তরাল পাইপলাইন পুনর্ব্যবহার ও প্রিসম্পিলড ক্যাশ-হিট
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // একক লেনদেন: ফাংশন ত্রুটি ফেলে অথবা অ্যাসিঙ্ক্রোনাস ক্যানসেলেশন সংঘটিত হলে protect_from_cancel-এর মাধ্যমে ROLLBACK পাঠানো হয়
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

মাল্টি-পয়ার PostgreSQL নোডের জন্য উচ্চ-উপলব্ধি রাউটিং ও রিড-অনলি রিট্রাই সক্রিয় করুন:

```moonbit
// কমায়-বিভক্ত মাল্টি-নোড কানেকশন স্ট্রিং পার্সিং ও হেজড কানেকশন সমর্থিত
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() Executor ইন্টারফেসকে ভ্রাণ্ড করেছে, ট্রান্সপোর্ট বিচ্ছিন্ন হলে ফেইলওভার করে নিরাপদে রিট্রাই করে
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // রাইট ক্যারি বিচ্ছিন্নের পর নীরবে রিপ্লে হবে না
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## পারফরম্যান্স অপটিমাইজেশন ডিজাইন

- শেয়ারড [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` ফুল-ডুপ্লেক্স মাইক্রো-ব্যাচ মার্জিং (`auto_pipeline` ডিফল্ট সক্রিয়, `auto_pipeline` এবং `auto_pipeline_limit`-এর মাধ্যমে নিয়ন্ত্রণ বা বন্ধ করা যায়): একই কানেকশনের সমান্তরাল অনুরোধ স্কিউডিং-ভিত্তিক মাইক্রো-ব্যাচ রাইট মার্জ করে পাঠানো হয়, রেসপন্স Leader-Follower রিডিং কোরাউটিনে লাইন-ক্রমানুসারে স্থাপন করা হয়
- আউট-অফ-ব্যান্ড ক্যারি ক্যানসেলেশন ও অবজার্ভেবিলিটি: `Client` হ্যান্ডশেক ধাপে `BackendKeyData` রেকর্ড করে, `cancel_query()`-এর মাধ্যমে `CancelRequest` পাঠিয়ে সার্ভার-সাইড ধীর ক্যারি বন্ধ করা যায়; `cancel_on_timeout` টাইমড ক্যানসেলেশন ও `on_query` হুক SQL-এর সময়মাপ রেকর্ড করে
- `COPY` স্ট্রিমিং ইমপোর্ট/এক্সপোর্ট: একক চ্যানেল সিঙ্কোনাইজেশনের মাধ্যমে `copy_in` ব্যাচ রাইট ও `copy_out` ফ্রেম-বাই-ফ্রেম কলব্যাক আউটপুট সমর্থিত, সীমাবদ্ধ কানেকশন পুল `Pool`-এর সহায়তায় সমান্তরাল লেনদেন আলাদা করা হয়
- `@lru.Lru` প্রিসম্পিলড স্টেটমেন্ট ক্যাশ, বাইনারি রিজল্ট কলাম ডিকোডিং ও সিঙ্গেল-ফ্লাইট ডিডিউপ্লিকেশন: একই-আকৃতির SQL-কে প্যারামিটার OID-দ্বারা শার্ড করে প্রিসম্পিলড হ্যান্ডেল ক্যাশ করা হয়; প্রথমবার টেবিল তৈরি করে ক্যাশে প্রবেশের সময় `@pg_proto.supports_binary_result`-এর ভিত্তিতে `result_formats` পূর্ব-গণনা করা হয়, ক্যাশ-হিটে কার্যকর করার সময় ন্যাটিভ বাইনারি ডিকোডিং সক্ষম কলামের জন্য বাইনারি রিজল্ট ফরম্যাট চাওয়া হয় কিন্তু কাস্টম `type_map` বা ডেটটাইম কলামের জন্য টেক্সট ফরম্যাট বজায় থাকে; সমান্তরাল কোল্ড স্টার্টে একই SQL-এর প্রিসম্পাইল অনুরোধ `@rt.Waiter`-এর মাধ্যমে মার্জ করা হয়; ক্যাশ ইভিকশনে `Close(S)` মেসেজ নতুন স্টেটমেন্টের সিঙ্গেল রাউন্ডট্রিপে মার্জ করা হয়
- লেনদেন অবস্থা সুরক্ষা: `with_tx`-এর বাইরে নগ্ন `BEGIN`, `COMMIT`, `ROLLBACK` পাঠানোরোধ; `with_tx`-এর ভেতরে ব্যতিক্রম বা বাহ্যিক `@rt.race` ক্যানসেলেশন সংঘটিত হলে, অ-ক্যান্সেলযোগ্য এলাকায় `ROLLBACK` পাঠানো হয়

## ইন্টারফেস বর্ণনা

### কনফিগারেশন ও স্ট্যান্ডঅ্যালোন ক্লায়েন্ট

- `Config::from_url(url)`: `postgres://` / `postgresql://` কানেকশন স্ট্রিং পার্সিং, `sslmode` সমর্থিত (`prefer` / `allow` সেট করে `tls_optional`, সার্ভার TLS প্রত্যাখ্যান করলে প্লেনটেক্সটে ফলব্যাক; `require` / `verify-*`-এ TLS আবশ্যক), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` এবং `auto_pipeline`; `Config` অতিরিক্তভাবে `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` এবং `dialer` কনফিগ সমর্থন করে
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: অ্যাসিঙ্ক্রোনাস নোটিফিকেশন স্ট্রাক্ট, যার মধ্যে রয়েছে `pid`, `channel`, `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: সিগন্যাল-ভিত্তিক সীমাবদ্ধ অ্যাসিঙ্ক্রোনাস কানেকশন পুল, `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` সমর্থিত এবং `Executor` বাস্তবায়িত
- `Executor`、`Tx`、`QueryResult`、`Row`：`Executor`-এর বাস্তবায়নকারীদের কেবল `query` ও `simple_query` প্রদান করতে হবে; `query_one` ও `exec`-এর ডিফল্ট বাস্তবায়ন `query`-এর ওপর ভিত্তি করে প্রদান করা হয়

### উচ্চ-উপলব্ধতাসম্পন্ন পিয়ার ক্লায়েন্ট ও ত্রুটির ধরন

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`：`node : Config`-এর মাধ্যমে একক নোডের কনফিগারেশন টেমপ্লেট পুনঃব্যবহার করা হয় এবং পিয়ার নোডের সমষ্টি, ব্যাকঅফ ও হেজিং প্যারামিটারের সঙ্গে সমন্বয় করে [peer](https://github.com/anydb-run/api/tree/main/peer) দ্বারা শিডিউল করা হয়
- `PeerClient`：`connect(conf)`、`with_peer(conf, f)`、`read_only()`、`exec`、`query`、`query_one`、`query_scalar`、`simple_query`、`with_tx`、`ping()`、`active_peer()`、`is_closed()`、`reconnect()`、`close()`
- `ReadOnly`：কেবল-পড়া রাউটিংয়ের জন্য `Executor` বাস্তবায়ন করে এবং `query_scalar` প্রদান করে, যা রিপোজিটরি লজিককে পিয়ার স্লেভ নোড বা একই মাস্টার ইনস্ট্যান্সে সুইচ করতে সুবিধা দেয়
- `PgError`：`Transport(String)`、`Protocol(String)`、`Auth(String)`、`Server(@pg_proto.ServerError)`、`Decode(String)`、`Timeout`、`Closed`; `is_transport()` ও `message()` মেথড প্রদান করে

নিম্নস্তরের প্রোটোকলের এনকোডিং ও ডিকোডিং দেখুন [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto)।

## স্থানীয় কনটেইনার পরীক্ষা

ডিরেক্টরিটিতে ডুয়াল-নোড PostgreSQL SCRAM-SHA-256 পরীক্ষামূলক পরিবেশ রয়েছে; দেখুন [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml)। `ANYDB_LIVE_DOCKER=1` সেট করে `moon test --target native pg` চালালেই বাস্তব ডেটাবেসের এন্ড-টু-এন্ড ইন্টিগ্রেশন পরীক্ষা সম্পন্ন করা যাবে।
