# crc

Biblioteca de verificação de redundância cíclica implementada puramente em MoonBit, com suporte para os alvos Native, Wasm-GC, Wasm e JS.

Inclui CRC16-XMODEM, CRC16-CCITT-FALSE, além de CRC32 e CRC32C otimizados com tabelas de consulta paralelas, e oferece calculadores de fluxo incrementais e uma interface para combinar matrizes GF(2).

## Exemplos de uso

Importe em `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Calcule de uma só vez ou de forma incremental por blocos e combine os checksums:

```moonbit
// Calcule de uma só vez CRC16-XMODEM, CRC32 e CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Redefina e reutilize após cálculos incrementais por blocos
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Combine os checksums de dois trechos de dados sem precisar do texto original
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritmos e recursos

- Todas as interfaces aceitam `BytesView`, permitindo a leitura por fragmentos sem cópias
- CRC32 e CRC32C utilizam um loop principal com tabelas de consulta por fatiamento, processando vários bytes por iteração para aumentar o rendimento em grandes volumes de dados
- `crc32_combine` e `crc32c_combine` baseiam-se em exponenciação rápida de matrizes GF(2) para combinar checksums de segmentos em tempo logarítmico

## Documentação das interfaces

### Verificação de 16 bits

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: calcula de uma só vez o CRC16-XMODEM de um fatiamento de bytes ou de uma string ASCII pura (valor inicial todo em zero, adequado para hashing de slots de cluster)
- `crc16_ccitt(data)`: calcula de uma só vez o CRC16-CCITT-FALSE
- `Crc16::xmodem()` / `Crc16::ccitt()`: constroem um calculador incremental, a ser usado com `update(chunk)`, `finalize()` e `reset()`

### Verificação de 32 bits

- `crc32(data)` / `crc32c(data)`: calculam de uma só vez os checksums IEEE 802.3 e Castagnoli
- `Crc32::ieee()` / `Crc32::castagnoli()`: constroem um calculador incremental, a ser usado com `update(chunk)`, `finalize()` e `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: combinam os checksums de dois trechos adjacentes no checksum dos dados concatenados

O código-fonte e os testes estão em [crc](https://github.com/anydb-run/api/tree/main/crc).
