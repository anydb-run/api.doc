# singleflight

A concurrent deduplication execution primitive library built on [rt](https://github.com/anydb-run/api/tree/main/rt), supporting both Native and Wasm-GC targets.

When multiple async coroutines concurrently request the same operation (e.g., connection establishment, topology refresh, statement precompilation, or cache origin fetch), only the first requester executes it once and broadcasts the result or error to the remaining waiters.

## Usage Example

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/rt",
  "anydb/api/singleflight",
}
```

Concurrent calls for the same key are automatically merged into a single execution:

```moonbit
// Key-based deduplication executor; automatically cleans up its internal key table after completion
let group : @singleflight.Group[String, String] = @singleflight.Group()
let results = @rt.all([
  () => group.run("user:1", () => "loaded"),
  () => group.run("user:1", () => "duplicate"),
])

// The single-slot deduplicator requires no key-value mapping; suitable for reconnection or global refresh
let flight : @singleflight.Flight[Int] = @singleflight.Flight()
let value = flight.run(() => 42)
```

## Cancellation Semantics and Features

- When a single follower waiter is cancelled, only its own wait is released, leaving the running primary coroutine and other waiters unaffected
- When the primary coroutine is cancelled, a `FlightCancelled` error is thrown to all waiters and pending state is cleaned up
- Provides `forget()` to detach the current in-flight call, so subsequent requests start a new execution without affecting existing waiters
- `Group[K, V]` cleans up key entries by instance identifier upon completion or abnormal exit, preventing accidental deletion of entries created after `forget`

## Interface Description

### Single-Slot Deduplication

- `Flight()`: Creates a single-slot deduplicator
- `run(f)`: Concurrently merges and executes the asynchronous closure `f`
- `is_active()` / `forget()`: Queries whether a main coroutine is currently executing, or detaches the current in-flight state

### Key-Grouped Deduplication

- `Group()`: Creates a key-grouped deduplication group
- `run(key, f)`: Merges concurrent asynchronous calls by `key`
- `is_active(key)` / `forget(key)` / `length()` / `clear()`: query key status, detach a single key, or reset the group

### Error Type

- `FlightError::FlightCancelled`: the error thrown to follower waiters when the primary execution coroutine is cancelled, with a `message()` method

See [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) for source code and tests.
