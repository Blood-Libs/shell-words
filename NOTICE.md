# NOTICE

`shell_words` (`Blood-Libs/shell-words`) is an independent, clean-room pure Blood implementation
of POSIX Shell (IEEE Std 1003.1 §2.2), Bourne/Bash ANSI-C (`$'...'`), `shlex`, and Windows
`CommandLineToArgvW` command-line word splitting, quoting, and joining codecs, featuring
zero-allocation streaming cursors (`WordIter`, `WindowsWordIter`) and zero-allocation buffer
quoters (`quote_into`, `try_quote_into`, `quote_windows_into`, `quote_ansi_c_into`).

## Upstream References Studied

- **Project:** `comex/rust-shlex` (crate `shlex` `2.0.1`)
  - **Repository:** <https://github.com/comex/rust-shlex>
  - **Commit SHA studied:** `653936e120cdd0a8d1b4f0837e2cce0f347da4c0` (`v2.0.1`)
  - **Original Authors:** Nicholas Allegra (`comex`) and contributors
  - **Original License:** `MIT OR Apache-2.0`
- **Project:** `tmiasko/shell-words` (crate `shell-words` `1.1.1`)
  - **Repository:** <https://github.com/tmiasko/shell-words>
  - **Commit SHA studied:** `8d2868b0edadbd5572acd7ed25b6be890c2781b7` (`v1.1.1`)
  - **Original Author:** Tomasz Miąsko
  - **Original License:** `MIT/Apache-2.0`

## Specifications Implemented

- **IEEE Std 1003.1 (POSIX.1-2008 / POSIX.1-2024) Shell Command Language §2.2 (Quoting):**
  Escape character (`\` and `\<LF>` line continuation), single-quotes (`'...'`), double-quotes
  (`"..."` with `\$`, `` \` ``, `\"`, `\\`, and `\<LF>` escapes), word-boundary `#` comments,
  and POSIX.1-2024 Issue 8 / Bash ANSI-C `$'...'` quoting (`\a`, `\b`, `\e`, `\f`, `\n`, `\r`,
  `\t`, `\v`, `\'`, `\\`, `\xHH`, `\uHHHH`, `\UHHHHHHHH`, octal `\nnn`, `\cX`).
- **Microsoft C Runtime (UCRT) / Windows `CommandLineToArgvW`:**
  Space/tab delimiting, `2N` backslashes before `"` emitting `N` literal backslashes and toggling
  quote state, `2N+1` backslashes before `"` emitting `N` literal backslashes plus literal `"`,
  doubled `""` inside quotes emitting literal `"`, and optional `argv[0]` executable-path rules.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see `LICENSE`).
