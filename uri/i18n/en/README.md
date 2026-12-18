# uri

A general-purpose RFC 3986 connection string parser and percent-encoding/decoding library implemented entirely in MoonBit, depending on [buf](https://atomgit.com/anydb/api/tree/main/buf), with support for Native, Wasm-GC, Wasm, and JS targets.

Supports host-port parsing, IPv6 bracketed addresses, comma-separated multi-host lists, authentication segments with only a password, multi-byte UTF-8-safe percent decoding, and quick access to query parameters.

## Usage Example

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/uri",
}
```

Parse a connection string and extract the host and query parameters:

```moonbit
// Parse a connection string containing user, password, multiple hosts, and query parameters
let u = @uri.Uri::parse(
  "postgres://alice:p%2Bw@db1.internal:5433,db2.internal/app?sslmode=require&connect_timeout=5",
)
let primary_host = u.host()
let primary_port = u.port(default=5432)
let sslmode = u.query_get("sslmode")
let timeout = u.query_int("connect_timeout")

// Parse host and port only (supports IPv6 brackets and default ports)
let hp = @uri.HostPort::parse("[::1]:6380", default_port=6379)
```

## Design and Optimization

- `percent_decode` returns a direct slice when no escape characters are present, with zero extra byte allocation
- When `%XX` escapes are present, data is first written byte-by-byte into a `ByteBuf`, then uniformly decoded as UTF-8 to prevent garbling of Chinese and multi-byte characters, while also validating against truncation and invalid UTF-8 sequences
- In query strings, `query_get` decodes plus signs as spaces; plus signs in paths and authentication passwords are preserved as-is (common in Base64 keys)

## API Reference

### Host and Connection String Types

- `HostPort::parse(raw, default_port?)`: Parses a host and port string, validates the port range, and supports IPv6
- `Uri::parse(raw)` parses a complete URI and returns the lowercase `scheme`, optional `username`/`password`, a list of `hosts`, `path`, a list of `query` key-value pairs, and `fragment`.
- `Uri::host()` / `Uri::port(default~)`: Gets the first host and the port with a default fallback
- `Uri::query_get(key)` / `Uri::query_all(key)` / `Uri::query_int(key)` / `Uri::query_bool(key)`: Reads single-value, multi-value, integer, and boolean query parameters

### Percent Encoding/Decoding and Errors

- `percent_decode(s, plus_as_space?)` / `percent_encode(s)`: UTF-8-safe RFC 3986 encoding and decoding
- `UriError`: Includes `InvalidUri`, `InvalidHostPort`, and `InvalidPercentEncoding`, and provides a `message()` method

See [uri](https://atomgit.com/anydb/api/tree/main/uri) for the source code and tests.
