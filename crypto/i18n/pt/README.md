# crypto

Biblioteca de primitivas criptográficas e expansão de bytes aleatórios implementada puramente em MoonBit, com suporte a alvos Native e Wasm-GC, sem depender de bindings criptográficos integrados ao tempo de execução.

Abrange SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 e comparação em tempo constante, atendendo às necessidades de autenticação PostgreSQL SCRAM-SHA-256 / MD5 e codificação de resumos; em ambientes Native, os bytes aleatórios são obtidos a partir da fonte de entropia do sistema por meio de interfaces criptográficas da plataforma, enquanto em hospedeiros Wasm-GC como o Cloudflare Workers, uma fonte aleatória do hospedeiro pode ser injetada por meio de hooks.

## Exemplos de uso

Importe em `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Calcule o resumo da mensagem, derive a chave e realize a verificação em tempo constante:

```moonbit
// Calcule os resumos SHA-256 e HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Execute a derivação de chave PBKDF2 conforme as regras do SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Use a comparação em tempo constante para evitar canais laterais baseados em tempo
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Em ambientes sem dispositivos aleatórios do sistema operacional (como o Cloudflare Workers), registre a fonte aleatória do hospedeiro durante a inicialização:

```moonbit
// Injete um gerador de bytes aleatórios de nível criptográfico fornecido pelo hospedeiro
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Documentação da interface

### Algoritmos de resumo e autenticação

- `sha256(data)` / `sha256_hex(data)`: calcula o SHA-256 em bytes brutos ou a partir de uma string hexadecimal
- `sha1(data)` / `sha1_hex(data)`: calcula o SHA-1 em bytes brutos ou a partir de uma string hexadecimal (por exemplo, para verificação de resumos de scripts e cálculos de handshake)
- `hmac_sha256(key, msg)`: calcula o código de autenticação de mensagem HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: calcula a chave derivada PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: calcula o resumo MD5 para uso na autenticação MD5 tradicional do PostgreSQL
- `constant_time_eq(a, b)`: compara fatias de bytes de comprimento fixo em tempo constante

### Codificação e aleatoriedade segura

- `hex_encode(data)` / `hex_decode(str)`: codifica em hexadecimal minúsculo e decodifica strings hexadecimais ASCII de comprimento estritamente par; lança `CryptoError` em caso de formato inválido
- `base64_encode(data)` / `base64_decode(str)`: codifica e decodifica em Base64 padrão; lança `CryptoError` em caso de formato inválido
- `base64url_encode(data)` / `base64url_decode(str)`: codifica e decodifica em Base64 URL-safe sem preenchimento (RFC 4648); valida os bits finais e lança `CryptoError` em caso de entrada inválida
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: obtém bytes aleatórios seguros, registra um hook para uma fonte aleatória personalizada e verifica se o ambiente atual possui um CSPRNG disponível

A fonte e os testes unitários estão disponíveis em [crypto](https://github.com/anydb-run/api/tree/main/crypto).
