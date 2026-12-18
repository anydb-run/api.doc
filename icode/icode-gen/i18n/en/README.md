# icode-gen

A static code generation CLI tool for `anydb/icode`, built on the official `moonbitlang/parser` grammar to parse `#icode.*` external attributes and generate zero-reflection codec code.

## Installation

```bash
moon install anydb/icode/icode-gen
```

Installs to `~/.moon/bin/icode-gen` by default.

## Command-line Usage

Run in the project root or a specified directory:

```bash
# Scan the current directory and generate or update *.icode.mbt
icode-gen

# Scan only a specific package or file
icode-gen src/model.mbt lib/

# Check whether generated files are up to date (suitable for CI; returns a non-zero exit code if stale)
icode-gen --check
```

## Configuration & Annotations

Configure `moon.pkg` in the directory of any package that uses `#icode.*` (two-segment external-tool attributes are inherently warning-free, so no compiler warnings need to be suppressed):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` automatically reads the `@alias` in the package directory's `moon.pkg` (defaults to `@icode`; if `"anydb/icode/lib"` is imported directly without an alias, `@lib` is used).

Supported type and field annotations:

- `#icode._`: generates both the encoder and the decoder
- `#icode.encode` / `#icode.decode`: generates only encoding or only decoding logic (can be applied individually or in combination)
- `#icode.default` (on a struct or a trailing field): allows missing trailing fields to be filled with `Default::default()` when decoding legacy data
- `#icode.default(expr)` (on a field): missing fields are initialized with a custom default expression
- `#icode.skip`: skips serialization and deserialization for this field

## Directory Scanning Rules

`icode-gen` only processes regular `.mbt` source files, skipping `*.icode.mbt`, `*_test.mbt`, and `*_wbtest.mbt`. It automatically skips the following build, dependency, and hidden directories during scanning, and does not follow symlinks to avoid dangling link errors:

- All directories starting with `.` (e.g. `.git`, `.mooncakes`, `.repos`, `.agents`)
- `_build`, `target`, `node_modules`, `doc`, `_tmpl`, and `*.dSYM` debug symbol directories
