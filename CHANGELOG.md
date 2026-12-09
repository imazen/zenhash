# Changelog

[![commits since latest release](https://img.shields.io/github/commits-since/imazen/zenhash/latest?style=flat-square)](https://github.com/imazen/zenhash/releases)

All notable changes to `zenhash` are documented in this file.

## [Unreleased]

### QUEUED BREAKING CHANGES

## [0.1.0] - 2026-12-09

Initial public release of `zenhash` — portable non-cryptographic hashing in safe
Rust (`#![forbid(unsafe_code)]`, `no_std + alloc`, MSRV 1.89, edition 2024).

### Added

- **XXH3 (`xxh3` feature):** `xxh3_64`, `xxh3_128`, `_with_seed` / `_with_secret`
  variants, and streaming `Xxh3` with 64- and 128-bit digests (`1c0b386`), with
  runtime SIMD dispatch via `archmage` `0.9.33` (`attune` preferring AVX-512 v4x
  with v4 fallback, AVX2, SSE2, NEON, WASM SIMD128, and scalar) and `whereat`
  custom-secret error traces.
- **rapidhash v3 (`rapidhash` feature):** one-shot, seeded/custom-secret APIs,
  bounded streaming `RapidhashV3`, `core::hash::Hasher`, and optional `io::Write`
  (`16ab3213`).
- **XXH64 & XXH32 (`xxh64`, `xxh32` features):** `xxh64`, `xxh32`, and streaming
  `Xxh64` / `Xxh32` (`1c0b386`).
- **MurmurHash3 (`murmur3` feature):** portable canonical `MurmurHash3_x64_128`
  and `MurmurHash3_x86_32` (`const fn` + bounded streaming for ICC fingerprints),
  fixed little-endian on every target with 316 independent C golden pairs and
  SMHasher verification codes.
- **FNV-1a (`fnv` feature):** `fnv1a32` / `fnv1a64` / `fnv1a128`, continuation
  offset bases, XOR-folding, and `fmix64` finalization (`ce5540f5`).
- **Pinned FxHasher (`fxhash` feature):** opt-in `nonportable::FxHasher` backed
  by `rustc-hash = "=2.1.3"` with typed integer forwarding and `no_std` support
  (`a202dc11`).
- **Feature & API design:**
  - Every hash algorithm is opt-in (`xxh3`, `rapidhash`, `murmur3`, `fnv`,
    `xxh32`, `xxh64`, `fxhash`); default `std` and `avx512` flags enable
    integration and SIMD options only without pulling algorithm dependencies
    (`3dea22a4`).
  - `std::io::Write` requires the separate opt-in `io` feature; `core::hash::Hasher`
    works without `std` or `io` (`bcbd64e5`).
  - `Debug` output on hashers prints only the byte count (never seeds, secrets,
    or buffered input); `#[must_use]` on hash functions and digests.
  - Preserves xxHash BSD-2-Clause, rapidhash MIT, and MurmurHash3 notices
    alongside the crate's `MIT OR Apache-2.0` license.
- **Conformance & documentation:** C-reference conformance matrix across
  algorithms, patterns, lengths, seeds, custom secrets, and all SIMD tiers;
  isolated runtime feature powerset tests; README API quick reference,
  SMHasher3 guidance, and committed `docs/public-api/zenhash.txt` snapshot.

### Performance

- Paired 32-bit factors in XXH3's WASM and NEON accumulators and added WASM
  entry-point inlining with C parity and ARM/Wasmtime measurements (`e9e91d60`,
  `18eedee8`, `574f1fb8`).
- XXH3 129..=240 B unrolled scalar mid-size paths (~2× faster at 240 B;
  `875fb62`, `18186a3`).
- XXH3 long-input whole-block fast path, `srli` instead of a second shuffle,
  unchecked secret windows (`be0ab62`), lean dispatch, and partial first-block
  fast path (`2da9a29`).
- Streaming XXH3 inlined buffer-only `update` fast path (`639d932`).
- Committed benchmarks in `benchmarks/xxhash_2026-10-07.md` and
  `benchmarks/arm_wasm_2026-10-26.md`.

### Fixed & Maintenance

- Explicitly selected `cargo-fuzz` in the fuzz workflow.
- Passed `CROSS_CONTAINER_OPTS: --security-opt seccomp=unconfined` in the `i686`
  CI job and bumped `archmage` to `0.9.33` / `zenbench` dev-dep to `0.1.11`.
- Enabled release-tag triggers (`tags: ['v*']`) and private-fork owner guards on
  CI workflows; trimmed the 32-shard runtime powerset to depth-2 compile checks
  plus targeted `no_std`/SIMD runs.
