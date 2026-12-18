# scram

A pure MoonBit implementation of the RFC 5802 / RFC 7677 SCRAM-SHA-256 authentication state machine, depending on [crypto](https://github.com/anydb-run/api/tree/main/crypto) and [lru](https://github.com/anydb-run/api/tree/main/lru), with support for Native, Wasm-GC, Wasm, and JS targets.

Enforces handshake call order at compile time via a type-level state machine, and optionally caches salted keys to avoid redundant PBKDF2 iteration during frequent short-connection reconnects.

## Usage Example

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/scram",
}
```

Completes SCRAM-SHA-256 mutual authentication using a type-level state machine:

```moonbit
// Optional: reuse PBKDF2-derived results across connections to reduce CPU overhead on reconnect
let cache = @scram.SaltedCache(capacity=32)

// Initialize the handshake, generate the client's first message, and enter the WaitServerFirst state
let (st1, client_first) = @scram.start("pencil", username="user")

// Validate the server's first message, derive the key, and generate the client's final message
let (st2, client_final) = st1.step(server_first, cache=cache)

// Verify the server's signature in constant time
let verified = st2.verify(server_final)
let _ = (client_first, client_final, verified)
```

## Security & Optimization

- The type-level state machine `WaitServerFirst -> WaitServerFinal` constrains the call order of `step` and `verify` at compile time
- `sasl_escape` escapes equals signs and commas in usernames per the standard; no extra allocation is made when no special characters are present
- Validates the server's nonce prefix extension length and enforces a maximum iteration count cap, preventing the server from inducing excessive computation or downgrades
- The message to be signed is UTF-8 encoded only once, and the server signature is verified using constant-time byte comparison

## API Reference

### State Machine & Cache

- `start(password, username?, nonce?)`: initializes the handshake and returns `(WaitServerFirst, client_first_message)`
- `WaitServerFirst::step(server_first, max_iterations?, cache?)`: parses the server's salt and iteration count and returns `(WaitServerFinal, client_final_message)`
- `WaitServerFinal::verify(server_final)`: verifies the server's `v=` signature and detects `e=` error fields
- `SaltedCache(capacity?)` / `length()` / `clear()`: build and manage a capacity-limited PBKDF2 salted-key cache
- `sasl_escape(username)`: escapes special characters in the username per SASLprep rules

### Error Types

- `ScramError`: includes `InvalidMessage`, `InvalidNonce`, `InvalidIterations`, `InvalidBase64`, and `ServerError`, with a `message()` method

See [scram](https://github.com/anydb-run/api/tree/main/scram) for source code and tests.
