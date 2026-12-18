# pg_proto

A pure MoonBit implementation of a PostgreSQL Wire v3 protocol codec and state machine, I/O-free, independent of the transport layer and async runtimes, supporting both Native and Wasm-GC targets.

Covers Startup, SSLRequest, SCRAM-SHA-256 / MD5 / cleartext authentication, single-buffer message construction for Simple and Extended Query, streaming frame decoding based on `@buf.ReadBuf`, type encoding/decoding, and transaction control statement guards.

## Usage example

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/pg_proto",
}
```

Construct prepared-execution composite messages and decode streaming response frames:

```moonbit
// On cache miss, merge Parse, Bind, Describe, Execute, and Sync in a single round trip
let wire = @pg_proto.encode_prepare_and_execute(
  "stmt_1",
  "SELECT id, name FROM users WHERE id = $1",
  [@pg_proto.ToParam::to_param(42L)],
)

// Feed read bytes into the incremental decoder and process frame by frame
let dec = @pg_proto.Decoder()
let frames = dec.feed(server_bytes)
let _ = (wire, frames)
```

## Design and performance

- Shared sliding read buffer: reuses `@buf.ReadBuf` to break down `tag + length + payload` message frames spanning network packets in linear time, avoiding redundant byte copies when result sets arrive in a stream
- Single-buffer in-place construction: the client-side encoder shares an `@buf.ByteBuf` and patches the message length in place via `@buf.ByteBuf::patch_uint32_be` after encoding, eliminating the need for chunk splicing
- Single-round-trip prepared merge: `encode_prepare_and_execute` and `write_prepare_and_execute_into` write `Parse`, `Bind`, `Describe`, `Execute`, and `Sync` into one buffer, with an optional `write_close_stmt_into` prefix to evict stale statements
- Control-statement guard: `is_tx_control_sql` skips keywords inside string literals and comments, recognizes `BEGIN ATOMIC ... END` function bodies, and intercepts bare `BEGIN`, `COMMIT`, or `ROLLBACK` sent directly over shared pipelines or connection pools

## Interface

### Message encoding/decoding and streaming frame parsing

- `Frame` and `Decoder`: `Decoder()`, `push(chunk)`, `next_frame()`, `next_frame_with(f)`, `peek_tag()`, `pending_length()`, `feed(chunk)`
- `encode_frame(tag, payload)`, `startup(database, user, extra?)`, `SSL_REQUEST_BYTES`, `cancel_request(pid, secret)`, `terminate_frame`
- `write_simple_query_into(buf, sql)`, `write_extended_unnamed_into(buf, sql, params)`, `write_prepare_and_execute_into(buf, name, sql, params)`, `write_execute_prepared_into(buf, name, params, result_formats?)`, `write_close_stmt_into(buf, name)`, `write_sync_into(buf)`, `encode_prepare_and_execute(name, sql, params)`
- `MAX_PARAMS` and `check_param_count(params)`: the parameter count is encoded as an unsigned `UInt16`; exceeding the limit raises `ProtoError("too many parameters")`
- `copy_data(chunk)`, `write_copy_data_into(buf, chunk)`, `copy_done()`, `copy_fail(msg)`, `parse_copy_response(payload)`
- Backend frame parsing: `parse_auth`, `parse_row_description`, `Column::with_format`, `parse_data_row(payload, columns, type_map?)`, `parse_command_complete`, `affected_rows_from_tag`, `parse_error`, `parse_notification`, `parse_parameter_status`, `parse_backend_key`, `parse_ready_for_query`

### Authentication, Data Types, and Errors

- `parse_auth(payload)`, `password_message(password)`, `md5_password_message(password, user, salt)`, `ScramClient` (`start(password, nonce?)`, `reply(server_first, cache?)`, `verify(server_final)`)
- `Value`, `Param`, `ToParam`, `FromSql`, `supports_binary_result(type_oid)`, `decode_value(bytes, oid, format?, type_map?)`: Supports integers, floating-point (including binary `OID_FLOAT4` / `OID_FLOAT8`), booleans, text, byte strings, binary decoding of `OID_UUID`, JSONB, one-dimensional arrays, and binary result formats negotiated per column OID; scalar `Text` parameters are sent with OID 0, and the server infers the type from context
- `is_tx_control_sql(sql)`: detect bare SQL transaction control statements to protect transaction-state consistency
- `ProtoError`, `DecodeError`, `ServerError`: protocol error, type decode error, and server error structs; `ProtoError` and `DecodeError` provide a `message()` method

Depends on [buf](https://github.com/anydb-run/api/tree/main/buf) and [scram](https://github.com/anydb-run/api/tree/main/scram); source code and unit tests are available at [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).
