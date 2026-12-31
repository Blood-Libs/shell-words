# Changelog

All notable changes to `shell_words` (`Blood-Libs/shell-words`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & Configuration (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `ParseError` (`UnclosedSingleQuote`,
    `UnclosedDoubleQuote`, `TrailingBackslash`, `BufferTooSmall`, `InvalidUtf8` with exact byte
    `offset` / `needed` / `capacity`) and `QuoteError` (`NulByte`, `BufferTooSmall`).
  - `SplitOptions` presets: `shell_words()` (exact `shell-words 1.1.1` parity), `shlex()` (exact
    `shlex 2.0.1` parity), `posix_crlf()`, and `bash()` (enabling ANSI-C `$'...'`), plus builder
    methods.
  - `QuoteStyle` (`ShellWords`, `Shlex`, `PosixSafe`) and `Quoter` builder (`new`, `shell_words`,
    `posix_safe`, `with_allow_nul`, `with_style`).
  - Zero-allocation byte/hex/UTF-8 helpers (`slice_eq`, `find_nul`, `hex_digit_lower`,
    `parse_hex_digit`, `encode_utf8_scalar_into`, `decode_utf8_scalar_at`).
- **POSIX Shell Splitter (`split.blood`):**
  - Zero-allocation `@derive(Copy)` streaming cursor `WordIter` (`new`, `shlex`, `with_options`,
    `next_into`, `position`, `line_no`, `remaining`, `is_empty`, `next_bytes`, `next_str`) with
    retry-safe cursor restoration on `BufferTooSmall`.
  - Zero-allocation `count_words(input, options)`.
  - High-level `split`, `split_with`, `split_shlex`, `split_bytes`, `split_bytes_with`, and
    `split_bytes_shlex` supporting both UTF-8 `str` and arbitrary non-UTF-8 `[u8]` bytes.
- **POSIX Shell Quoter & Joiner (`quote.blood`):**
  - Zero-allocation safe-character predicates: `is_safe_unquoted` (`[A-Za-z0-9_@%+=:,./-]`),
    `is_shell_words_safe`, `is_shlex_safe`.
  - Zero-allocation buffer writers & length estimators: `quote_into`, `try_quote_into`,
    `quote_into_with`, `quoted_len`.
  - Full `quote`, `quote_bytes`, `join`, `join_bytes` (`shell-words 1.1.1` exact parity) and
    `try_quote`, `try_quote_bytes`, `try_join`, `try_join_bytes` (`shlex 2.0.1` exact parity
    with embedded NUL `\0` rejection).
- **Windows `CommandLineToArgvW` & ANSI-C `$'...'` Codec (`extras.blood`):**
  - Zero-allocation `@derive(Copy)` `WindowsWordIter` (`new`, `with_argv0_rules`, `next_into`),
    `split_windows`, `split_windows_argv0`, `split_windows_bytes`, `is_windows_safe`,
    `quote_windows_into`, `quoted_windows_len`, `quote_windows`, and `join_windows` implementing
    exact MSVC UCRT `2N` / `2N+1` backslash-quote rules.
  - Zero-allocation `quote_ansi_c_into`, `quoted_ansi_c_len`, `quote_ansi_c`,
    `quote_ansi_c_bytes`, and `quote_ansi_c_minimal` emitting `$'...'` with `\n`, `\r`, `\t`,
    `\a`, `\b`, `\v`, `\f`, `\e`, `\'`, `\\`, `\xHH`, `\uHHHH`, and `\UHHHHHHHH`.
- **Verification Suite (`split_tests.blood`, `quote_tests.blood`, `property_tests.blood`):**
  - 30 tests covering the complete upstream test suites of `tmiasko/shell-words 1.1.1` and
    `comex/rust-shlex 2.0.1` (including all 25 `shlex` quoting vectors and non-UTF-8 byte inputs),
    Windows `CommandLineToArgvW`, ANSI-C `$'...'`, `@budget(max_heap_allocs: 0)` proofs,
    `std.Tape` round-trip property suites, and arbitrary-byte zero-trap fuzzing.
