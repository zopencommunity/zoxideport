# zoxideport patches

## zos.patch
Applied to the zoxide 0.11.0 source for z/OS cross-compilation:

1. `Cargo.toml` — adds `[patch.crates-io]` overlay entries (libc, getrandom,
   askama, askama_derive, askama_parser); sets `lto = false`.
2. `src/main.rs` — `#![feature(let_chains, inherent_str_constructors, if_let_guard)]`.
3. `src/import/atuin.rs` — stubbed the atuin Importer (the `time` crate's
   `format_description!` macro is unavailable on rustc 1.86; atuin import is
   an optional convenience).

## Overlay dependencies (on LoP, ~/rust_overlays/)

- **askama-zos, askama-derive-zos, askama-parser-zos** — template engine with
  `let_chains` feature gates; `proc_macro::Span::local_file()` stubbed to
  `None`.

## Build notes

- zoxide is a standalone Rust **binary**: cross-compile on LoP, collect GOFF
  objects (rlibs + binary codegen objects + std), link as a z/OS executable.
- The `templates/` directory must be in the source tarball (askama embeds
  shell integration scripts from templates at compile time).
- The link requires **user_shims.c** (compiled with clang): bridges
  `_posix_getpwuid_r`/`_posix_getgrgid_r` to LE `getpwuid_r`/`getgrgid_r`.
