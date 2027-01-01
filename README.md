# `shell_words` — Pure Blood Zero-Alloc POSIX Shell, `shlex`, ANSI-C & Windows Word Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/shell-words/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/shell-words/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/shell-words@v0.1.0 --name shell_words`
> **Docs & Benchmarks:** [blood-libs.github.io/shell-words/](https://blood-libs.github.io/shell-words/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.648 ms | 1.148 ms | **Blood 1.77× faster** |
| WASM32 `Oz` gz | 5.9 KiB | 10.5 KiB | -44% |
| Native ELF / RSS | 152.5 KiB / 1864 KiB | 309.7 KiB / 2276 KiB | -51% ELF |
| LLVM Tests | 30/30 passed (0.67s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation command-line word splitting, quoting, and joining codec in pure
**Blood `v0.0.26`**, with 1:1 behavioral parity against both
[`tmiasko/shell-words`](https://github.com/tmiasko/shell-words) (`1.1.1`) and
[`comex/rust-shlex`](https://github.com/comex/rust-shlex) (`2.0.1`), plus Bash/POSIX.1-2024
ANSI-C `$'...'` quoting and Microsoft Windows `CommandLineToArgvW` / UCRT support.

## Capabilities & Scope

- **POSIX Shell Splitting (`split.blood`):**
  - Full IEEE Std 1003.1 §2.2 quoting semantics: ASCII delimiters (`' '`, `'\t'`, `'\n'`, optional `'\r'`), single quotes `'...'` (strictly literal), double quotes `"..."` (`\$`, `` \` ``, `\"`, `\\`, `\<LF>` escapes; other `\x` preserve `\`), unquoted backslash escaping & `\<LF>` line continuations, word-boundary `#` comments, and optional Bash ANSI-C `$'...'` decoding (`SplitOptions.bash()`).
  - Arbitrary non-UTF-8 byte support (`split_bytes`, `split_bytes_shlex`, `WordIter`) mirroring `shlex::bytes`.
  - Exact byte-offset error reporting (`ParseError.UnclosedSingleQuote`, `UnclosedDoubleQuote`, `TrailingBackslash`, `BufferTooSmall`, `InvalidUtf8`).
  - Zero-allocation `@derive(Copy)` streaming cursor `WordIter` (`next_into(mut out)`), with automatic cursor rollback on `BufferTooSmall` for clean caller retry.
- **POSIX Shell Quoting & Joining (`quote.blood`):**
  - `quote` / `quote_into` / `join` — exact 1:1 parity with `shell-words 1.1.1` (minimal pass-through or `'...'` with `'\''`).
  - `try_quote` / `try_quote_into` / `try_join` / `Quoter` — exact 1:1 parity with `shlex 2.0.1` (embedded `\0` NUL rejection with exact byte offset, chunked unquoted / single-quoted / double-quoted minimal quoting compatible with `bash`, `zsh`, `dash`, `ash`, `mksh`, `fish`, and Python `shlex`).
  - `is_safe_unquoted` (`[A-Za-z0-9_@%+=:,./-]`), `is_shell_words_safe`, `is_shlex_safe`, and `QuoteStyle.PosixSafe`.
- **Windows `CommandLineToArgvW` & ANSI-C `$'...'` (`extras.blood`):**
  - Zero-allocation `@derive(Copy)` `WindowsWordIter` (`new` & `with_argv0_rules`), `split_windows`, `split_windows_argv0`, `quote_windows_into`, `quote_windows`, and `join_windows` implementing exact MSVC UCRT `2N` / `2N+1` backslash-quote rules and `""` inside quotes.
  - Zero-allocation `quote_ansi_c_into`, `quote_ansi_c`, `quote_ansi_c_bytes`, and `quote_ansi_c_minimal` emitting `$'...'` with `\n`, `\r`, `\t`, `\a`, `\b`, `\v`, `\f`, `\e`, `\'`, `\\`, `\xHH`, `\uHHHH`, and `\UHHHHHHHH`.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (`std` only), zero I/O — compiles identically on native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths:** `WordIter.next_into`, `count_words`, `quote_into`, `try_quote_into`, `quote_into_with`, `quoted_len`, `is_safe_unquoted`, `WindowsWordIter.next_into`, `quote_windows_into`, and `quote_ansi_c_into` all execute with **0 heap allocations** — verified via `@budget(max_heap_allocs: 0)` in the Blood BIR VM.
- **Property-tested & fuzz-hardened:** `std.Tape` round-trip proofs (`split(join(args)) == args`, `split_shlex(try_join(args)) == args`, `split_bytes_shlex(try_join_bytes(args)) == args`, `split_windows(join_windows(args)) == args`, `split_with(quote_ansi_c(s), SplitOptions.bash()) == [s]`) plus zero-trap arbitrary-byte fuzzing.

## Installation

Add `shell_words` to your `package.blood`:

```blood
Package {
    name: "my_cli_runner"
    src: "."
    deps: [
        Dep { name: "shell_words", git: "https://github.com/Blood-Libs/shell-words", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### POSIX Split, Quote & Join

```blood
// Exact shell-words 1.1.1 parity
let args: Vec<str> = shell_words.split("gcc -O3 -DMSG=\"hi \\\"world\\\"\" 'a b' # note")?
let line: str = shell_words.join(args.view_of())

// Exact shlex 2.0.1 parity (rejects trailing '\' and embedded '\0' NUL bytes)
let sh_args: Vec<str> = shell_words.split_shlex("git commit -m \"fix: 'quote'\"")?
let sh_line: str = shell_words.try_join(sh_args.view_of())?
```

### Zero-Allocation Streaming Split & Quote (`@budget(max_heap_allocs: 0)`)

```blood
let it: shell_words.WordIter = shell_words.WordIter.new(cmd_bytes)
let wbuf: [u8; 512] = [0u8; 512]
let qbuf: [u8; 1024] = [0u8; 1024]
loop {
    let .Some(wlen) = it.next_into(mut wbuf)? else { break }
    let qlen: u64 = shell_words.quote_into(wbuf[0u64..wlen], mut qbuf)?
    let _ = qbuf[0u64..qlen]
}
```

### Windows `CommandLineToArgvW` & ANSI-C `$'...'`

```blood
let win_line: str = shell_words.join_windows(["cmd.exe", "C:\\Program Files\\", "say \"hi\""])
let win_args: Vec<str> = shell_words.split_windows(win_line)?

let ansi: str = shell_words.quote_ansi_c("line1\nline2\tcafé")
// "$'line1\\nline2\\tcaf\\u00e9'"
let decoded: Vec<str> = shell_words.split_with(ansi, shell_words.SplitOptions.bash())?
```

## Upstream Parity Matrix

| Behavior | `SplitOptions.shell_words()` (`shell-words 1.1.1`) | `SplitOptions.shlex()` (`shlex 2.0.1`) | `SplitOptions.posix_crlf()` | `SplitOptions.bash()` |
|---|---|---|---|---|
| Delimiters | `' '`, `'\t'`, `'\n'` | `' '`, `'\t'`, `'\n'` | `' '`, `'\t'`, `'\n'`, `'\r'` | `' '`, `'\t'`, `'\n'` |
| `#` comments at word start | Yes | Yes | Yes | Yes |
| Trailing `\` at EOF | Literal `\` | `Err(TrailingBackslash)` | `Err(TrailingBackslash)` | `Err(TrailingBackslash)` |
| Delimiter `\<LF>` | Discarded (POSIX §2.2.1) | Empty word `""` (`shlex` compat) | Discarded | Discarded |
| ANSI-C `$'...'` | Literal `$` + `'...'` | Literal `$` + `'...'` | Literal `$` + `'...'` | Decoded |
| Non-UTF-8 `[u8]` (`split_bytes*`) | Supported | Supported | Supported | Supported |

## Verification

```bash
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `shell-words` 1.1.1 + `shlex` 2.0.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`5644651766266319402`), ABBA interleaving, and `5×` liveness gates. Full harness and all 189 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 189-shell-words Benchmark Workload (POSIX Shell Word Splitting & Quoting)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.648 ms/call | 1.148 ms/call | **Blood 1.77× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1864 KiB | 2276 KiB | -18% |
| **Native ELF binary** (stripped release) | 152.5 KiB | 309.7 KiB | -51% |
| **Release build time** (cold) | 1.1s | 2.6s | 2.4× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.888 ms/call | 1.583 ms/call | **Blood 1.78× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 14.6 KiB / **6.1 KiB** | 31.3 KiB / 11.6 KiB | -48% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 12.9 KiB / **5.9 KiB** | 23.2 KiB / 10.5 KiB | -44% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=30 executed=30 passed=30 failed=0 skipped=0 refused=0` (0.67s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.77× faster natively** (`0.648 ms` vs `1.148 ms`) and **Blood is 1.78× faster in WASM32** (-44% `Oz` gz), with `0 unsafe`, `caps: []`, -51% native ELF, and -18% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

MIT — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
