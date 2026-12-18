# psl

Pure MoonBit implementation of an ICANN Public Suffix List lookup library, supporting Native, Wasm-GC, Wasm, and JS targets.

Zero-initialization-overhead queries are achieved through compile-time-generated flattened inverted-label prefix tree byte tables, used for extracting registrable domains, determining public suffixes, and validating cookie scopes, with support for wildcards, exception rules, internationalized domain names, and zero-copy byte slices.

## Usage Examples

```moonbit
// Extract registrable domain and public suffix
let root = @psl.domain_str("sub.api.example.co.uk") // Some("example.co.uk")
let suf = @psl.suffix_str("sub.api.example.co.uk") // Some("co.uk")
let is_pub = @psl.is_public_suffix("co.uk") // true

// Extract the main domain from a host:port or full URL
let host_dom = @psl.host_port_tld("api.example.com.cn:8443") // "example.com.cn"
let url_dom = @psl.url_tld("https://sub.example.co.uk:443/a/b?x=1") // "example.co.uk"

// Strict-mode extraction, suitable for Set-Cookie Domain validation (rejects IP and localhost)
let cookie_dom = @psl.registrable("api.example.com.cn") // Some("example.com.cn")

// Zero-copy byte slice query
if @psl.domain_bytes(b"a.b.example.co.uk") is Some(db) {
  let dom_slice = db.view()
  let suf_slice = db.suffix().view()
  ignore((dom_slice, suf_slice))
}
```

## API Reference

### String and Slice Queries

- `domain(host)` / `domain_str(host)` / `domain_view(host)`: Parse the input host's registrable domain, returning `Domain?`, `String?`, and `StringView?` respectively.
- `suffix(host)` / `suffix_str(host)`: Match the public suffix portion of the input host, returning `Suffix?` and `String?`.
- `is_public_suffix(host)`: Determine whether the given hostname itself is a public suffix.
- `registrable(host)`: Strictly extract a registrable domain suitable for the `Set-Cookie` `Domain` attribute, rejecting IP literals, `localhost` and its subdomains, and bare public suffixes.
- `tld(domain)` / `host_port_tld(host)` / `url_host_port(url)` / `url_tld(url)`: Extract the main domain from a domain, host with port, or full URL; IP or invalid domain inputs are preserved as-is.

### Zero-Copy Byte Queries and Table Object

- `domain_bytes(host)` / `suffix_bytes(host)`: Query directly against a `BytesView`, returning `DomainBytes?` and `SuffixBytes?`.
- `icann_table()`: Return the built-in static ICANN public suffix lookup table `PslTable`, providing `domain`, `domain_bytes`, `suffix`, and `suffix_bytes` methods.
- `Domain` / `Suffix`: Provide `to_string()`, `suffix()` and `is_icann()`, `is_fqdn()` methods respectively.
- `DomainBytes` / `SuffixBytes`: Provide `view()`, `suffix()` and `is_icann()`, `is_fqdn()` methods respectively.

See [psl](https://github.com/anydb-run/api/tree/main/psl) for source code and tests.
