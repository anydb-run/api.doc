# buf

Biblioteca de buffer de bytes escalável com zero-copy, buffer de leitura deslizante em fluxo e leitura/escrita de inteiros little-endian e big-endian, com suporte simultâneo para alvos Native, Wasm-GC, Wasm e JS.

Utiliza `FixedArray[Byte]` como armazenamento contíguo subjacente; o lado da escrita, `ByteBuf`, oferece escrita inline de inteiros e preenchimento no local; o lado da leitura, `ReadBuf`, fornece janelas deslizantes com tempo linear amortizado e recuperação de inteiros, ASCII, UTF-8 e delimitadores de linha com zero-copy, além de reduzir a capacidade e devolver a memória em ociosidade.

## Exemplos de uso

Importar em `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
}
```

Usar `ByteBuf` para montar mensagens binárias e preencher os campos de comprimento, e usar `ReadBuf` para analisar pacotes de dados em fluxo:

```moonbit
// Cria um buffer de escrita com base na capacidade sugerida e grava sequencialmente o identificador, o comprimento reservado e a carga útil
let out = @buf.ByteBuf(capacity=256)
out.write_uint32_le(0x4646_4952U)
out.write_uint32_le(0U)
out.write_string_utf8("payload")
out.patch_uint32_le(4, (out.length() - 8).reinterpret_as_uint())
let bytes = out.to_bytes()

// Usa o buffer de leitura deslizante para ler incrementalmente campos e delimitadores de linha
let rb = @buf.ReadBuf(warm_capacity=4096, max_idle_capacity=65536)
rb.push(bytes)
let tag = rb.read_uint32_le(0)
let eol = rb.find_crlf(0)
let _ = (tag, eol)
rb.consume(rb.length())
```

## Documentação da interface

### Buffer de escrita

- `ByteBuf(capacity?)`: Cria um buffer de escrita com capacidade inicial opcional
- `length()` / `capacity()` / `is_empty()` / `raw_data()`: Consulta o número de bytes escritos, a capacidade subjacente e o `FixedArray[Byte]`
- `clear()` / `truncate(n)` / `set_length(n)` / `reserve(add)` / `shrink_if_idle(warm_capacity, max_idle_capacity)`: Reutiliza o buffer, ajusta o comprimento ou reduz a capacidade em ociosidade
- `write_byte` / `write_fixedarray` / `write_bytesview(view)` / `write_string_utf8` / `write_ascii_int64`: Adiciona um byte, um fragmento de array de comprimento fixo, um `BytesView`, texto UTF-8 e um inteiro decimal sem alocação
- `utf8_byte_length(text)`: Calcula sem alocação o comprimento UTF-8 correspondente aos bytes de `write_string_utf8`
- `write_uint16_le` / `write_uint24_le` / `write_uint32_le` / `write_uint64_le` / `patch_uint32_le`: Adiciona inteiros little-endian e preenche no local
- `write_uint16_be` / `write_uint32_be` / `write_uint64_be` / `patch_uint32_be`: Adiciona inteiros big-endian e preenche no local
- `view()` / `to_bytes()`: Retorna um `BytesView` de zero-copy sobre a região já escrita ou exporta um `Bytes` imutável

### Buffer de leitura deslizante

- `ReadBuf(warm_capacity?, max_idle_capacity?)`: Cria um buffer de leitura em fluxo com capacidade permanente e limite de recuperação em ociosidade
- `push(chunk)` / `consume(n)` / `clear()`: Adiciona fragmentos, desloca a janela de consumo e, ao ultrapassar o limite com consumo zerado, reduz a capacidade para a permanente
- `length()` / `capacity()` / `is_empty()` / `at(index)` / `bytes_view(offset, length)` / `slice_bytes(offset, length)` / `to_bytes()`: Consulta a janela não lida, suporta leitura por índice, fatiamento de visualização com zero-copy e extração de bytes
- `read_uint16_be` / `read_uint32_be` / `read_int32_be` / `read_int64_be` / `read_uint16_le` / `read_uint32_le` / `read_int32_le` / `read_int64_le`: Lê inteiros big-endian e little-endian sem cópia
- `parse_ascii_int64(offset, length)` / `@buf.parse_ascii_int64(view)`: Analisa inteiros ASCII decimais com sinal sem alocação, com verificação de overflow, com base em SWAR
- `ascii_to_string(offset, length)` / `decode_utf8(offset, length)` / `is_all_ascii(offset, length)` / `equals_ascii_ignore_case(offset, length, target)`: Verifica ASCII com zero-copy, compara ignorando maiúsculas e minúsculas e decodifica strings
- `find_byte(start, target)` / `find_byte_in(start, end, target)` / `find_crlf(start)` / `find_crlf_in(start, end)` / `find_crlf2(start)`: Localiza um byte, CRLF e posições de separação por linha em branco

### Ferramentas de buffer fixo e conversão de bytes de texto

- `read_uint16_le` / `read_uint24_le` / `read_uint32_le` / `read_uint64_le` / `read_uint16_be` / `read_uint32_be` / `read_uint64_be`: Lê inteiros em um deslocamento especificado de um `BytesView`
- `fixedarray_read_uint32_le` / `fixedarray_read_uint64_le` / `fixedarray_write_uint32_le` / `fixedarray_write_uint64_le`: Leitura e escrita diretas little-endian sobre `FixedArray[Byte]`
- `bytes_latin1_to_string(view)` / `string_latin1_to_bytes(text)`: Conversão bidirecional entre bytes Latin-1 e strings JS de um byte

## Avaliação de desempenho

${ ./bench.md }

O código-fonte de avaliação e os scripts de plotagem estão em [buf/bench](https://github.com/anydb-run/api/tree/main/buf/bench).
