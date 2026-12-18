# hix/core

`hix` ជាខ្លួនដំណើរការស្នូល RPC របស់ភាគសេវា ដែលទទួលខុសត្រូវក្នុងការបកស្រាយសំណើប្រមូលផ្តុំ ការកំណត់កាលវិភាគការហៅរងដោយស្របគ្នា និងការសរសេរត្រឡប់ក្រឡាចត្រង្គឆ្លើយតបតាមលំហូរដោយផ្អែកលើលំដាប់ដែលបានបញ្ចប់។

តាមរយៈរបាំងសរសេរក្បាលឆ្លើយតប វាសម្របសម្រួលការសរសេរ `Set-Cookie` និងក្បាលឆ្លើយតប ហើយប្រើកាស្សេបរិបទប្រមូលផ្តុំដើម្បីយកលទ្ធផលដែលបានស្រង់ដោយអស៊ីងគ្រូនដូចជាអត្តសញ្ញាណ និងកូដបញ្ជាក់មកប្រើឡើងវិញក្នុងប្រមូលផ្តុំដដែល ហើយនៅពេលអតិថិជនផ្តាច់ចេញ ឬហួសពេលវេលា វានឹងលុបចោលដោយស្វ័យប្រវត្តិនូវកិច្ចការដែលមិនទាន់បញ្ចប់។

និយមន័យពិធីកម្មទំនាក់ទំនងតាមអនឡាញមាននៅក្នុង [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) និងមូលដ្ឋានសេវា HTTP មាននៅក្នុង [http/srv](https://github.com/anydb-run/api/tree/main/http/srv)។

## ឧទាហរណ៍ប្រើប្រាស់

នាំមកក្នុង `moon.pkg`៖

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

អនុវត្ត `RpcHandler` ហើយភ្ជាប់ជាសេវា HTTP៖

```moonbit
priv struct MyApi {
  ext_user : @core.ExtKey[String]
}

impl @core.RpcHandler for MyApi with fn func_meta(_self, func_id) {
  match func_id {
    1U => { is_stream: false, writes_head: false, name: "echo", }
    2U => { is_stream: false, writes_head: true, name: "signin", }
    3U => { is_stream: true, writes_head: false, name: "ticks", }
    _ => @core.FuncMeta::default()
  }
}

impl @core.RpcHandler for MyApi with fn call(self, ctx, func_id, _call_id, arg, tx) {
  match func_id {
    1U => {
      // ការហៅជាច្រើនដងក្នុងប្រមូលផ្តុំដដែលចែករំលែកលទ្ធផលពីឧបករណ៍ស្រង់តែមួយ
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // បន្ទាប់ពីប្រកាស writes_head អ្នកអាចសរសេរក្បាលឆ្លើយតប និង Cookie ដោយសុវត្ថិភាព
      @core.SetCookie(ctx).set_max("sid", "tok")
      @core.SetHeader(ctx).set("X-Role", "member")
      tx.send_ok("ok")
    }
    3U => {
      let stx : @core.StreamTx[UInt32] = @core.StreamTx(tx)
      for i in 0U..<5U {
        if !stx.send(i) {
          break
        }
      }
      tx.send_status(StreamEnd)
    }
    _ => tx.send_status(MissFunc)
  }
}

// ភ្ជាប់ទៅកាន់រ៉ោតទ័រ និងកំណត់ប៉ារ៉ាម៉ែត្រប្រមូលផ្តុំ
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## ការពិពណ៌នាអំពីចំណុចប្រទាក់

### ការកំណត់កាលវិភាគ និងការកំណត់រចនាសម្ព័ន្ធសេវា

- `RpcHandler`៖ លក្ខណៈសម្គាល់នៃការចែកចាយចំណុចចូលសេវា ដែលរួមមាន `func_meta(func_id)` និង `call(ctx, func_id, call_id, arg, tx)` ប្រភេទអស៊ីងគ្រូន
- `FuncMeta`៖ ទិន្នន័យមេតាសម្រាប់ការកំណត់កាលវិភាគថេររបស់អនុគមន៍ ដែលមានវាល `is_stream`、`writes_head` និង `name` អាចប្រើ `FuncMeta::default()` ដើម្បីបង្កើតតម្លៃស្តង់ដារ
- `RpcConfig`៖ ការកំណត់រចនាសម្ព័ន្ធសម្រាប់ដែនកំណត់ប្រមូលផ្តុំ និងពេលវេលាផុតកំណត់ ដែលរួមមាន `batch_limit`、`max_arg_len`、`max_body_len`、`call_timeout_ms`、`stream_timeout_ms` និង `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`៖ គណនាដែនកំណត់អតិបរមានៃអូក្តេតខ្លួនសំណើ ដោយរួមបញ្ចូលចំណាយមេតាទិន្នន័យ
- `RpcService(handler, cfg?)`៖ វេចខ្ចប់ `RpcHandler` ទៅជា `@srv.Service` ដែលទទួលសំណើប្រមូលផ្តុំប្រភេទ `PUT` និងបញ្ជូនក្រឡាចត្រង្គឆ្លើយតបត្រឡប់តាមលំហូរ
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`៖ ពេលវេលាផុតកំណត់រង់ចាំស្តង់ដារសម្រាប់របាំងសរសេរក្បាលឆ្លើយតប ជាមីលីវិនាទី

### បរិបទប្រមូលផ្តុំ និងឧបករណ៍ស្រង់

- `Ctx(req, extra_li?, resp_headers?)`៖ បរិបទប្រតិបត្តិដែលចែករំលែកសម្រាប់សំណើប្រមូលផ្តុំ HTTP មួយលើក
- `Ctx::extract(key, loader)`៖ តាមរយៈគន្លឹះប្រភេទ `ExtKey[T]` វាអនុវត្ត `loader` តែមួយដងក្នុងប្រមូលផ្តុំដដែល ហើយរក្សាលទ្ធផល ឬកំហុសទុកក្នុងកាស្សេ
- `ExtKey()`៖ បង្កើតគន្លឹះប្រភេទឧបករណ៍ស្រង់ប្រមូលផ្តុំដែលមានតែមួយគត់ក្នុងប្រព័ន្ធ
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`៖ អានក្បាលសំណើមូលដ្ឋាន ឈ្មោះដែន IP អតិថិជនដែលបានវិភាគ លក្ខណៈសម្បត្តិសំណើ និងអថេរបរិយាកាស
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`៖ អានបន្ទុកពង្រីកប្រមូលផ្តុំ ឬចម្លើយកូដបញ្ជាក់តាមប្រភេទអូក្តេត
- `Ctx::resp_headers()`៖ ទទួលបានសំណុំក្បាលឆ្លើយតបដែលនឹងត្រូវបញ្ជូនបន្ទាប់ពីរបាំងសរសេរត្រូវបានដោះលែង
- `ClientIp` / `extract_client_ip(ctx)`៖ ស្រង់ IP អតិថិជនដែលបានកំណត់ដោយ `@mw.RealIp` ឬដោយការវិភាគអាសយដ្ឋានភាគីបញ្ជូន `to_string()` បម្លែងវាទៅជាខ្សែអក្សរ
- `SetHeader(ctx)`៖ ផ្តល់ `set(name, value)` និង `append(name, value)` សម្រាប់សរសេរក្បាលឆ្លើយតប
- `SetCookie(ctx)`៖ ផ្តល់ `set(attr)`、`set_max(name, value, domain?)` និង `del(name, domain?)` សម្រាប់សរសេរ `Set-Cookie`

### ក្រឡាចត្រង្គឆ្លើយតប និងការបញ្ជូនតាមលំហូរ

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`៖ បញ្ជូនក្រឡាចត្រង្គស្ថានភាពជោគជ័យ និងតម្លៃត្រឡប់ដែលបានកូដកម្មជា `icode`
- `FrameTx::send_err(err)`៖ បញ្ជូនក្រឡាចត្រង្គកំហុសពាណិជ្ជកម្ម និងតម្លៃកំហុសដែលបានកូដកម្មជា `icode`
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`៖ បញ្ជូនក្រឡាចត្រង្គស្ថានភាពតាមពិធីកម្មដែលកំណត់ ហើយដោះលែងរបាំងសរសេរដោយស្វ័យប្រវត្តិ
- `FrameTx::release_head()` / `FrameTx::is_closed()`៖ ដោះលែងរបាំងសរសេរដោយដៃ ឬពិនិត្យមើលថាអតិថិជនបានផ្តាច់ចេញហើយឬនៅ
- `StreamTx(tx)`៖ វេចខ្ចប់ `FrameTx` ជាឧបករណ៍បញ្ជូនតាមលំហូរនៅភាគសេវា ដោយផ្តល់ `send(item)`、`send_raw(payload)` និង `is_closed()`
- `StatusError`៖ កំហុសស្ថានភាពដែលត្រូវបានបញ្ចេញដោយឧបករណ៍ស្រង់ ឬឧបករណ៍ជំនួយ ដែលរួមមាន `Status(@wire.State, Bytes)`、`from_state(state)`、`with_payload(state, val)` និង `message()`
