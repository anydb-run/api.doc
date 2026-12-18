# vk_proto

A Valkey / Redis protocol codec compatible with both RESP3 and RESP2, implemented entirely in MoonBit, featuring an I/O-free streaming parser, zero-copy fast paths, a read-only decision matrix, control command guards, and Cluster CRC16 hash slot computation.

Independent of sockets and async frameworks, and supports Native, Wasm-GC, and Cloudflare Workers targets.

## Usage Example

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/vk_proto",
}
```

Encode single or pipelined commands, compute cluster hash slots, and check read-only safety:

```moonbit
// Batch-encode multiple requests into a single ByteBuf
let buf = @buf.ByteBuf()
@vk_proto.encode_pipeline_into(buf, [
  [Text("HELLO"), Text("3")],
  [Text("GET"), Text("user:{42}:name")],
])

// Compute hash slots (0..SLOT_COUNT) per the Cluster {hash_tag} rule
let slot = @vk_proto.key_slot("user:{42}:name")

// Validate read-only safety and non-transactional control (command names only need to be uppercased once)
let args : Array[@vk_proto.Arg] = [Text("GET"), Text("k")]
let name = @vk_proto.cmd_name(args)
let can_retry = @vk_proto.is_readonly_named(name, args)
let is_ctrl = @vk_proto.is_control_cmd([Text("MULTI")])
let _ = (slot, can_retry, is_ctrl)
```

## Design and Performance

- Zero-copy dual-path codec: the encoder writes to `@buf.ByteBuf` and leverages `@buf.utf8_byte_length` and `@buf.ByteBuf::write_ascii_int64` to eliminate temporary string and UTF-8 buffer allocations; the `Decoder` on the decoding side is built on `@buf.ReadBuf`, parsing the first packet directly and reusing `@buf.ReadBuf::find_crlf_in` and `@buf.parse_ascii_int64` for split packets, with support for RESP3 `Push`, `Map`, `Set`, `Big`, `Verbatim` and RESP2 types
- Lookup-table CRC16-XMODEM: a built-in fixed-length lookup table implements cluster hash-slot computation, following the first non-empty `{tag}` sharding convention
- Command attribute matrix: built on a built-in read-only set and sub-command dispatch (including `ACL`, `CLIENT`, `CLUSTER`, `COMMAND`, `CONFIG`, `FUNCTION`, `OBJECT`, `PUBSUB`, `SCRIPT`, `SENTINEL`, etc.), avoiding false retries on write and uncertain commands
- Session and transaction state guards: `is_control_cmd` / `is_pipeline_control_cmd` intercepts bare state-changing commands such as `MULTI`, `EXEC`, `ASKING`, `READONLY`, `SELECT`, `SUBSCRIBE` being sent directly over pooled connection channels; `is_pubsub_or_tx_cmd` identifies subscription and transaction commands that would break request–response ordering even on dedicated connections
- Float parameter encoding: positive and negative infinity are written as `inf` / `-inf`, and `NaN` as `nan`

## API Reference

### Encoding, Decoding, and Type Conversion

- `Arg` (`Text`, `Bytes`, `Int`, `Double`, `Bool`), `ToArg`, `Resp`, `FromResp`: supports bidirectional codec for strings (`String`, `StringView`), binary bytes (`Bytes`, `BytesView`), integers, floats, booleans, and `Map[K, V]`
- `Resp` helper methods: `is_null()`, `is_error()`, `error_message()`, `as_text()`, `as_bytes()`, `as_int()`, `as_double()`, `as_bool()`
- `encode_command_into(@buf.ByteBuf, args)` / `encode_pipeline_into(@buf.ByteBuf, cmds)`
- `Decoder`: `Decoder()`, `feed(chunk)`, `clear()`
- `RespError`: decode and conversion errors, providing a `message()` method

### Routing Slots and Safety Attribute Checks

- `SLOT_COUNT`, `key_slot(str)`, `key_slot_bytes(bytes)`, `key_slot_arg(arg)` (non-string keys are computed in their wire-text form)
- `arg_text_upper(arg)` / `cmd_name(args)`: extract and uppercase a single argument or command name, for reuse by `*_named` variants
- `is_readonly(args)`, `is_readonly_named(name, args)`, `is_pipeline_readonly(cmds)`
- `is_control_cmd(args)`, `is_control_named(name, args)`, `is_pipeline_control_cmd(cmds)`, `is_pubsub_or_tx_cmd(args)`
- `hello_args(username?, password?, client_name?)`, `auth_args(username?, password~)`, `select_args(database)`

Depends on [buf](https://github.com/anydb-run/api/tree/main/buf); see [vk_proto](https://github.com/anydb-run/api/tree/main/vk_proto) for source code and unit tests.
