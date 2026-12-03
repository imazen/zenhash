# <img src="https://raw.githubusercontent.com/imazen/zenhash/main/assets/icon.svg" width="32" height="32" align="absmiddle" alt=""> zenhash

<!-- crates.io:skip-start -->
[![CI](https://img.shields.io/github/actions/workflow/status/imazen/zenhash/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/imazen/zenhash/actions/workflows/ci.yml)
[![MSRV](https://img.shields.io/badge/MSRV-1.89-52525b?style=flat-square)](https://github.com/imazen/zenhash/blob/main/Cargo.toml)
<!-- crates.io:skip-end -->

<a href="#license--support">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://www.imazen.io/badges/zenhash-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://www.imazen.io/badges/zenhash-light.svg">
    <img alt="Imazen-Supported zenhash spec plate" src="https://www.imazen.io/badges/zenhash.svg">
  </picture>
</a>

zenhash provides hash algorithms in safe Rust. It currently implements the xxHash
family, standard rapidhash v3 and FNV-1a compatibility formulas, with runtime
SIMD dispatch for XXH3.
Every algorithm is opt-in: enable `xxh3`, `rapidhash`, `murmur3`, `fnv`, `xxh32` or `xxh64`.
For trusted in-memory hash tables, `fxhash` adds `nonportable::FxHasher` backed
by an exactly pinned rustc-hash version.
The default `std` and `avx512` flags select integration and SIMD options only;
they do not enable an algorithm or pull in its optional dependencies.

Our goal is `#![forbid(unsafe_code)]` with competitive performance across x86,
ARM and WebAssembly, including WASM SIMD128. Cross-ISA performance parity is a
goal. Measured performance varies with input size, target and runtime features;
[ARM/WASM results](https://github.com/imazen/zenhash/blob/main/benchmarks/arm_wasm_2026-10-26.md)
include the remaining gaps. Portable byte hashes must match the reference bit
for bit on every ISA; the explicitly nonportable adapter instead matches its
pinned upstream on the same target.

`no_std` + `alloc` · `#![forbid(unsafe_code)]` · MSRV 1.89 · x86-64 (AVX-512, AVX2, SSE2) / aarch64 (NEON) / wasm32 (SIMD128) · MIT OR Apache-2.0

## Quick start

```toml
[dependencies]
zenhash = { version = "0.1.0", features = ["xxh3"] }
```

```rust
# #[cfg(feature = "xxh3")]
# {
let h64: u64 = zenhash::xxh3_64(b"hello world");
let h128: u128 = zenhash::xxh3_128(b"hello world");
assert_eq!(h64, 0xD447_B1EA_40E6_988B);
assert_eq!(h128, 0xDF8D_09E9_3F87_4900_A99B_8775_CC15_B6C7);

// Streaming gives the same values for any split of the input.
let mut h = zenhash::Xxh3::new();
h.update(b"hello ");
h.update(b"world");
assert_eq!(h.digest(), h64);
assert_eq!(h.digest128(), h128);
# }
```

## Quick reference

| Algorithm | One-shot | Streaming |
|---|---|---|
| XXH3, 64-bit | [`xxh3_64`](https://docs.rs/zenhash/latest/zenhash/fn.xxh3_64.html), [`xxh3_64_with_seed`](https://docs.rs/zenhash/latest/zenhash/fn.xxh3_64_with_seed.html), [`xxh3_64_with_secret`](https://docs.rs/zenhash/latest/zenhash/fn.xxh3_64_with_secret.html) | [`Xxh3::digest`](https://docs.rs/zenhash/latest/zenhash/struct.Xxh3.html#method.digest) |
| XXH3, 128-bit | [`xxh3_128`](https://docs.rs/zenhash/latest/zenhash/fn.xxh3_128.html), [`xxh3_128_with_seed`](https://docs.rs/zenhash/latest/zenhash/fn.xxh3_128_with_seed.html), [`xxh3_128_with_secret`](https://docs.rs/zenhash/latest/zenhash/fn.xxh3_128_with_secret.html) | [`Xxh3::digest128`](https://docs.rs/zenhash/latest/zenhash/struct.Xxh3.html#method.digest128) |
| XXH64 ([`xxh64`](https://docs.rs/zenhash/latest/zenhash/fn.xxh64.html) feature) | `xxh64(data, seed)` | [`Xxh64::digest`](https://docs.rs/zenhash/latest/zenhash/struct.Xxh64.html#method.digest) |
| XXH32 ([`xxh32`](https://docs.rs/zenhash/latest/zenhash/fn.xxh32.html) feature) | `xxh32(data, seed)` | [`Xxh32::digest`](https://docs.rs/zenhash/latest/zenhash/struct.Xxh32.html#method.digest) |
| MurmurHash3_x64_128 (`murmur3` feature) | `murmur3_x64_128(data, seed)` | `Murmur3X64_128::with_seed(seed)`, `update`, `digest` |
| MurmurHash3_x86_32 (`murmur3` feature) | `murmur3_32(data, seed)` | `Murmur3_32::with_seed(seed)`, `update`, `digest` |
| FNV-1a (`fnv` feature) | [`fnv1a32`](https://docs.rs/zenhash/latest/zenhash/fn.fnv1a32.html), [`fnv1a64`](https://docs.rs/zenhash/latest/zenhash/fn.fnv1a64.html), [`fnv1a128`](https://docs.rs/zenhash/latest/zenhash/fn.fnv1a128.html), [`fnv1a64_fold32`](https://docs.rs/zenhash/latest/zenhash/fn.fnv1a64_fold32.html), [`fnv1a64_fmix`](https://docs.rs/zenhash/latest/zenhash/fn.fnv1a64_fmix.html) | `Fnv1a32` / `Fnv1a64` / `Fnv1a128` digests |
| rapidhash v3 (`rapidhash` feature) | [`rapidhash_v3`](https://docs.rs/zenhash/latest/zenhash/fn.rapidhash_v3.html), [`rapidhash_v3_with_seed`](https://docs.rs/zenhash/latest/zenhash/fn.rapidhash_v3_with_seed.html), [`rapidhash_v3_with_seed_and_secret`](https://docs.rs/zenhash/latest/zenhash/fn.rapidhash_v3_with_seed_and_secret.html) | [`RapidhashV3::digest`](https://docs.rs/zenhash/latest/zenhash/struct.RapidhashV3.html#method.digest) |

`Xxh3::new`, `Xxh3::with_seed` and `Xxh3::with_secret` pick the variant;
one streaming state produces both widths. `Xxh64` and `Xxh32` have `new` and
`with_seed`. The xxHash, rapidhash and FNV streaming types implement
`core::hash::Hasher` without `std`.
`std::hash::Hasher` is a re-export of that same trait, so it works too; the
trait adapter does not need a separate feature. They also implement
`std::io::Write` with the opt-in `io` feature, so `std::io::copy(&mut reader, &mut hasher)` works.
The xxHash and rapidhash `Debug` output shows only the byte count, never seeds, secrets or
buffered input. Murmur states instead expose byte `update` and full-width
`digest`; they do not implement the 64-bit `Hasher`/I/O adapters.

A custom secret must be at least `XXH3_SECRET_SIZE_MIN` (136) bytes; shorter
ones return `Err(At<Error::SecretTooShort>)` (errors carry a
[whereat](https://crates.io/crates/whereat) location trace).

For the portable algorithms, `Hasher::write_u32` and the other integer methods
feed native-endian bytes,
and `Hash` impls for slices add a platform-width length prefix. For hashes
that must match across platforms, feed bytes with `update` or `write`.

The full public API, one item per line, is in
[docs/public-api/zenhash.txt](https://github.com/imazen/zenhash/blob/main/docs/public-api/zenhash.txt),
regenerated by `just api-doc` and checked in CI.

### Common tasks

| Task | Call or setting |
|---|---|
| Feed bytes without I/O | `hasher.update(bytes)`; available without `std` or `io`. |
| Snapshot a digest, then keep updating | `hasher.digest()`; XXH3 also has `digest128()`. |
| Reuse the same seed or secret for a new message | `hasher.reset()`. |
| Seed a hash | `Xxh3::with_seed(seed)`, `RapidhashV3::with_seed(seed)`; matching one-shot functions are listed above. |
| Continue an existing FNV fingerprint | `Fnv1a64::with_basis(previous_digest)`. |
| Hash a reader | Enable `io`, then `std::io::copy(&mut reader, &mut hasher)`. |
| Save a portable hash | Feed explicitly encoded bytes and save the digest with `to_le_bytes()` or `to_be_bytes()`. |

For a reader adapter, select an algorithm and add `io`:

```toml
zenhash = { version = "0.1.0", features = ["xxh3", "io"] }
```

```rust
# #[cfg(all(feature = "xxh3", feature = "io"))]
# {
let mut reader = &b"hello world"[..];
let mut hasher = zenhash::Xxh3::new();
std::io::copy(&mut reader, &mut hasher)?;
assert_eq!(hasher.digest(), zenhash::xxh3_64(b"hello world"));
# }
# Ok::<(), std::io::Error>(())
```

For allocation-free `no_std` hashing without XXH3 dependencies:

```toml
zenhash = { version = "0.1.0", default-features = false, features = ["rapidhash"] }
```

## MurmurHash3

The opt-in `murmur3` feature implements fixed **MurmurHash3_x86_32** and
**MurmurHash3_x64_128** algorithms with explicit little-endian loads on every
ISA. The architecture names identify algorithms, not a CPU dispatch policy:
`murmur3_x64_128` remains x64_128 on 32-bit x86, ARM, WASM and big-endian CPUs.
It does **not** become the incompatible x86_128 algorithm on an x86 CPU.
The x86_128 algorithm itself is not implemented. A host-dependent selection
between algorithms would belong under `nonportable`; these fixed APIs do not.

Use `murmur3_32(bytes, seed)` / `Murmur3_32` or
`murmur3_x64_128(bytes, seed)` / `Murmur3X64_128`. Both support const one-shot
hashing and allocation-free streaming (`with_seed`, `update`, `digest`).
The 128-bit integer stores reference word h1 in its low bits, h2 in its high
bits; `to_le_bytes()` produces `h1_le || h2_le` on all platforms.
Seeds are explicit u32; Quickwit's 32-bit default is `3_242_157_231`, while
zero is common elsewhere. There is no implicit seed or truncated 128-bit result.

[Portability, provenance and independent golden pairs](docs/murmur3.md) specify
byte order, length handling and the test matrix. The zenpixels ICC fingerprint
is the current consumer. A 32-bit digest is not a replacement for a wider
identity or a cryptographic digest.

## Rapidhash v3

```toml
zenhash = { version = "0.1.0", default-features = false, features = ["std", "rapidhash"] }
```

```rust
# #[cfg(feature = "rapidhash")]
# {
let bytes = b"hello world";
let hash = zenhash::rapidhash_v3(bytes);
let mut h = zenhash::RapidhashV3::new();
h.update(b"hello ");
h.update(b"world");
assert_eq!(h.digest(), hash);
# }
```

This ports standard v3 with the C reference's output, seed convention and eight
secret words. `rapidhash_v3_with_seed` selects a seed;
`rapidhash_v3_with_seed_and_secret` and `RapidhashV3::with_seed_and_secret`
accept custom secrets. Streaming uses bounded state without allocating.
Micro, Nano, protected mode, randomized secret generation and `const fn` hashing
are not implemented.

The [published SMHasher3 v3 run](https://gitlab.com/fwojcik/smhasher3/-/raw/main/results/raw/rapidhash.txt)
passes 250/250 tests. That is statistical evidence for that algorithm/run, not a
cryptographic guarantee or a measurement of this port. Fixed default secrets
remain unsuitable for attacker-controlled hash-table keys, even with a randomized
seed. See [algorithm selection and limitations](https://github.com/imazen/zenhash/blob/main/docs/xxh3-quality.md).

## When to use XXH3

XXH3 is a fast, non-cryptographic hash with stable, portable output and streaming
support. It is useful for trusted-data hash tables, cache lookups and deduplication
candidate selection when collisions are resolved by comparing the original data.
It can also detect accidental changes where a non-cryptographic checksum is sufficient.

It is unsuitable for authentication, passwords, attacker-controlled hash-table
keys, or content identifiers whose correctness or security assumes collisions
cannot be constructed. A seed or custom secret does not make it cryptographic.
The 128-bit output is not a guarantee of ideal 128-bit collision resistance.

SMHasher3 reports **223/250 tests passing for XXH3-64** and **214/250 for
XXH3-128**, with bit-independence, structured-input and seed-related failures.
These are published algorithm results, not a SMHasher3 run against zenhash.
See [XXH3 quality and usage](https://github.com/imazen/zenhash/blob/main/docs/xxh3-quality.md)
for primary sources, what the failures mean, and choosing a hash for your workload.

## Status

Preview (pre-release). Output matches the xxHash specification; the API may
still change before 0.1.0 ships.

Not supported:

- XXH3 with both a seed and a custom secret (`XXH3_*_withSecretandSeed` in C).
- Generating a secret from a seed or entropy (`XXH3_generateSecret` in C).
- Canonical (big-endian byte) representations of hashes.
- `BuildHasher` types for `HashMap`: use
  `BuildHasherDefault<zenhash::Xxh3>` (seed 0).
- `const fn` hashing.
- SIMD for XXH64 and XXH32 (the C reference has none either), and SVE.

## SIMD

With `xxh3` enabled, only inputs over 240 bytes use SIMD. The accumulator dispatches once per
call (per `update` call when streaming) to the best tier the CPU has:

| Tier | Target | Enabled by |
|---|---|---|
| v4x, then v4 (AVX-512) | x86-64 | default (`avx512` cargo feature); archmage selects the supported token |
| AVX2 | x86-64 | default |
| SSE2 | x86-64 | default (baseline) |
| NEON | aarch64 | default |
| SIMD128 | wasm32 | building with `-Ctarget-feature=+simd128` |
| scalar | everything else, big-endian targets | always |

Runtime CPU detection needs the `std` feature (on by default). Without it,
dispatch sees only the features enabled at compile time. Dispatch uses
[archmage](https://crates.io/crates/archmage), so the crate contains no
`unsafe`.

## Features

| Feature | Default | Effect |
|---|---|---|
| `xxh3` | no | XXH3 64/128 functions, `Xxh3`, custom-secret `Error` and `XXH3_SECRET_SIZE_MIN`; enables the optional archmage and whereat dependencies. |
| `rapidhash` | no | Standard rapidhash v3, seeded/custom-secret functions and `RapidhashV3`; no runtime dependencies or allocation. |
| `xxh32` | no | Classic XXH32 compatibility functions and `Xxh32`. |
| `xxh64` | no | Classic XXH64 compatibility functions and `Xxh64`. |
| `fxhash` | no | `nonportable::FxHasher`, wrapping exactly `rustc-hash = "=2.1.3"` with its default features disabled; no allocation or `std` required. |
| `murmur3` | no | Fixed portable x86_32 and x64_128 variants, const one-shot and allocation-free streaming; no dependencies. |
| `fnv` | no | FNV-1a32/64/128, continuation with an offset basis, XOR-folded 64→32 and FNV64 + fmix64. |
| `std` | yes | Runtime CPU detection for XXH3 and standard-library error integration. |
| `io` | no | `std::io::Write` for every enabled portable streaming hasher; enables `std`. |
| `avx512` | yes | Compiles the AVX-512 tier when `xxh3` is enabled; does not enable XXH3 by itself. On the benchmark CPU, XXH3-64 at 64 KiB ran at 42.3 GiB/s with it and 32.3 GiB/s without (separate runs). Measure on your hardware: AVX-512 behaves differently across CPU generations. |

To enable classic algorithms without XXH3 or its dependencies:

```toml
zenhash = { version = "0.1.0", default-features = false, features = ["xxh32", "xxh64"] }
```

For XXH3 with `std` and runtime dispatch but without AVX-512:

```toml
zenhash = { version = "0.1.0", default-features = false, features = ["std", "xxh3"] }
```

For `no_std` XXH3, enable only `xxh3` (and optionally `avx512`); dispatch then
uses compile-time target features. The internal `_dev` feature controls tier tests.

## Nonportable hash tables

```toml
zenhash = { version = "0.1.0", features = ["fxhash"] }
```

```rust
# #[cfg(feature = "fxhash")]
# {
use core::hash::BuildHasherDefault;
use zenhash::nonportable::FxHasher;

let mut map = std::collections::HashMap::<u64, &str, BuildHasherDefault<FxHasher>>::default();
map.insert(42, "answer");
assert_eq!(map[&42], "answer");
# }
```

`FxHasher::new()` and `with_seed(usize)` wrap exactly rustc-hash 2.1.3 behind
zenhash's own type. All stable typed integer writes delegate to upstream's
corresponding methods. The feature works with `no_std` and does not enable
upstream's `std`, `rand` or `nightly` features. Seeds and state are omitted from
`Debug`.

Use it for trusted in-memory keys. Output depends on the target and sequence of
writes, including empty writes; it is unsuitable for persisted portable hashes
or arbitrary byte-stream chunking. The `io` feature does not add `io::Write` to
this type. The [pinned snapshot findings](https://github.com/imazen/zenhash/blob/main/tools/rustc-hash-snapshot/README.md)
record these differences and the separate reference used during evaluation.

## Sans-I/O and FNV compatibility

Every portable algorithm accepts byte slices and supports `update`/`digest` without I/O.
`std` controls runtime CPU detection; it does not enable I/O adapters. Enable
`io` explicitly for `std::io::Write`. The default features do not include `io`.

The opt-in `fnv` feature preserves FNV-1a32/64/128 output and existing zen
formulas. `Fnv1a64::with_basis(previous_digest)` continues a fingerprint;
`digest_fold32` and `digest_fmix` apply the two existing finalizers without
changing streaming state. See [formula provenance and migration guidance](https://github.com/imazen/zenhash/blob/main/docs/fnv.md).
For new non-adversarial byte fingerprints, start with XXH3. Rapidhash v3 is
also useful for short native keys; baseline WASM and optional wide arithmetic
change that tradeoff. See the measured selection guidance in the linked docs.
Both algorithms produce different IDs from FNV. Keep existing stored identifiers
on their original formula. For hostile keys, authentication
or tamper detection, use an appropriate keyed or cryptographic hash.

## Testing

Pinned C-reference fixtures cover the original matrix and an expanded,
bounded subset of SMHasher3-style input families: short lengths and algorithm
boundaries, independent data/secret patterns, repeated cycles, text prefixes,
word permutations, single-bit edits and correlated seeds. Each case checks
one-shot output, streaming prefixes, clone, empty updates, reset and `Hasher`;
`io` builds also check `Write`. FNV has an independent arithmetic C oracle.
These are output-stability tests, not SMHasher3 statistical quality tests.

The isolated runtime feature runner prevents dev-dependencies from silently
enabling `std` in the library. CI executes its feature powerset in parallel
Linux shards and runs the full corpus on every portability target. See
[coverage and commands](https://github.com/imazen/zenhash/blob/main/docs/stability.md) for the exact matrix and limits.

Additional tests compare xxHash against [xxhash-rust](https://crates.io/crates/xxhash-rust)
and [twox-hash](https://crates.io/crates/twox-hash), and rapidhash v3 against the
[rapidhash Rust port](https://crates.io/crates/rapidhash) and C golden vectors,
including unaligned inputs and streaming splits. CI runs all algorithms on x86-64
and aarch64 Linux/Windows, macOS ARM64, i686, s390x big-endian and WASM with and
without SIMD128. Feature isolation and powerset checks run once on Linux.

`just conformance` runs the bounded matrix; `just algorithm-tests` tests feature
isolation. Reference sources, provenance and regeneration commands are documented
in [tests/reference/README.md](https://github.com/imazen/zenhash/blob/main/tests/reference/README.md).
A differential fuzz target lives in `fuzz/`.

## Benchmarks

[ARM and Wasmtime measurements](https://github.com/imazen/zenhash/blob/main/benchmarks/arm_wasm_2026-10-26.md)
cover native NEON, WASM scalar/SIMD128 and explicit wide arithmetic. The latter
is an experimental compiler/runtime configuration, enabled only in those builds.


Neoverse-N1, Rust 1.99.1, Wasmtime 49.0.4, no `target-cpu=native`:

| XXH3-64, 64 KiB | Native NEON | WASM scalar | WASM SIMD128 |
|---|---:|---:|---:|
| One-shot | 10.782 GiB/s | 4.686 GiB/s | 6.931 GiB/s |
| Streaming, 4 KiB updates | 9.539 GiB/s | 4.575 GiB/s | 6.604 GiB/s |

One exploratory process with interleaved rounds; results are specific to this
CPU/runtime. The full report includes comparator results: xxhash-rust's one-shot
native/SIMD paths were faster here; zenhash's WASM SIMD streaming path was faster.
The recorded resource wrapper reported `292s | peak-RSS 0.04GiB`.

<!-- crates.io:skip-start -->
Single thread, one Intel Xeon (Emerald Rapids, family 6 model 207) 4-vCPU
VM, rustc 1.97.0, no `target-cpu=native`, against twox-hash 2.1.5 and
xxhash-rust 0.8.19. Full tables, method and repro commands:
[benchmarks/xxhash_2026-10-07.md](https://github.com/imazen/zenhash/blob/main/benchmarks/xxhash_2026-10-07.md).

Default build (AVX-512 tier on this CPU):

| XXH3-64 input | zenhash | twox-hash | xxhash-rust |
|---|---|---|---|
| 240 B | 17.8 GiB/s | 29-32% slower | 97-101% slower |
| 1 KiB | 28.9 GiB/s | 1-3% slower | 47-49% slower |
| 64 KiB | 42.3 GiB/s | 24-27% slower | 97-100% slower |
| 1 MiB | 33.0 GiB/s | 29-31% slower | 75-79% slower |
| 1 MiB in 4 KiB `update` calls | 25.9 GiB/s | 13-16% slower | 43-45% slower |
| 1 MiB in 64 B `update` calls | 8.6 GiB/s | 14-16% slower | 11-12% slower |

On a CPU without AVX-512 (AVX2 tier, measured with the feature off): 64 KiB
at 32.3 GiB/s, within 3.5% of twox-hash and 53-54% faster than xxhash-rust.

An adversarial run, where every competitor (including the C reference,
xxHash 0.8.3) is compiled for this exact CPU with fat LTO, is in
[benchmarks/adversarial_2026-10-07.md](https://github.com/imazen/zenhash/blob/main/benchmarks/adversarial_2026-10-07.md).
There the C library built with `-march=native` is 8-44% faster than zenhash
from 241 B up, and xxhash-rust's compile-time AVX-512 path 5-15% faster.

Percentages are zenbench's 95% confidence intervals of each competitor's
time relative to zenhash's. Where zenhash loses or ties: XXH32 and XXH64 at
16 bytes (2-15% slower), XXH3 below 64 bytes (within about 10% of
xxhash-rust, either direction from run to run), and 64 KiB and up on CPUs without AVX-512
(within 3.5% of twox-hash). The VM's run-to-run drift is large;
treat these as one machine's results.
<!-- crates.io:skip-end -->

## License & Support
**Imazen-Supported:** Tier 1 — Core Production · **API (Semver):** Settled

Sustainably maintained by [Imazen](https://www.imazen.io). Our business, for the last 15 years, has been entirely focused on providing reliable OSS libraries, tools, and imaging servers to developers. Need our dual-licensed `zen*` codecs or imaging servers in closed-source or SaaS projects? One [All Products Pack](https://www.imazen.io/pricing) commercial-permissive license covers all of them (starting at $1 for qualifying startups/OSS).

MIT OR Apache-2.0, at your option: [MIT](https://github.com/imazen/zenhash/blob/main/LICENSE-MIT)
or [Apache-2.0](https://github.com/imazen/zenhash/blob/main/LICENSE-APACHE).
The xxHash implementation preserves the upstream [BSD-2-Clause notice](https://github.com/imazen/zenhash/blob/main/LICENSE-XXHASH).
The rapidhash port preserves its upstream [MIT copyright and permission notice](https://github.com/imazen/zenhash/blob/main/LICENSE-RAPIDHASH).
The 32-bit MurmurHash3 port preserves Quickwit Inc.’s MIT notice; the 128-bit
port preserves Austin Appleby’s public-domain declaration.

## AI-Generated Code Notice

Developed with Codex (OpenAI) and Claude (Anthropic). Not all code manually reviewed. Review
critical paths before production use.

## Part of the Imazen Ecosystem

| | |
|:--|:--|
| **Codecs** ¹ | [zenjpeg] · [zenpng] · [zenwebp] · [zengif] · [zenavif] · [zenjxl] · [zenjxl-decoder] · [jxl-encoder] · [zenbitmaps] · [zentiff] · [ultrahdr] |
| Internals & compression | [rav1d-safe] · [zenavif-parse] · [zenavif-serialize] · [zenav1-svt] · [zenflate] · [zenzstd] · **zenhash** |
| Processing & color | [zenresize] · [zenquant] · [zenblend] · [zenfilters] · [zensally] · [zentone] · [zenpixels] · [zenpixels-convert] · [linear-srgb] · [garb] · [zenyuv] · [lcms] |
| Pipeline, metrics & ML | [zenpipe] · [zencodec] · [zencodecs] · [zenlayout] · [zennode] · [zenwasm] · [zensim] · [zensim-regress] · [fast-ssim2] · [butteraugli] · [zenanalyze] · [zenpredict] · [zenpicker] · [zenanalyze-api] · [imazen-26] |
| Rust foundations | [archmage] · [magetypes] · [magemath] · [enough] · [how-far] · [how-far-really] · [whereat] · [zenbench] · [winarm-cpufeatures] · [cargo-copter] · [cargo-read] |
| Products & catalog | [Imageflow] ([.NET][imageflow-dotnet] · [Node][imageflow-node] · [Go][imageflow-go]) · [Imageflow Server] · [ImageResizer] (C#) · [All 80+ crates & support tiers](https://www.imazen.io/open-source) · [All Products Pack](https://www.imazen.io/pricing) |

<sub>¹ 100% safe, pure-Rust codecs</sub>

[Imazen Open Source](https://www.imazen.io/open-source) · [All Products Pack ($1+)](https://www.imazen.io/pricing) · [@imazen](https://github.com/imazen) · [@lilith](https://github.com/lilith) · [lib.rs/~lilith](https://lib.rs/~lilith)

[zenjpeg]: https://github.com/imazen/zenjpeg
[zenpng]: https://github.com/imazen/zenpng
[zenwebp]: https://github.com/imazen/zenwebp
[zengif]: https://github.com/imazen/zengif
[zenavif]: https://github.com/imazen/zenavif
[zenjxl]: https://github.com/imazen/zenjxl
[zenjxl-decoder]: https://github.com/imazen/zenjxl-decoder
[jxl-encoder]: https://github.com/imazen/jxl-encoder
[zenbitmaps]: https://github.com/imazen/zenbitmaps
[zentiff]: https://github.com/imazen/zenextras
[ultrahdr]: https://github.com/imazen/ultrahdr
[rav1d-safe]: https://github.com/imazen/rav1d-safe
[zenavif-parse]: https://github.com/imazen/zenavif
[zenavif-serialize]: https://github.com/imazen/zenavif
[zenav1-svt]: https://github.com/imazen/zenav1-svt
[zenflate]: https://github.com/imazen/zenflate
[zenzstd]: https://github.com/imazen/zenzstd
[zenresize]: https://github.com/imazen/zenresize
[zenquant]: https://github.com/imazen/zenquant
[zenblend]: https://github.com/imazen/zenblend
[zenfilters]: https://github.com/imazen/zenpipe
[zensally]: https://github.com/imazen/zensally
[zentone]: https://github.com/imazen/zentone
[zenpixels]: https://github.com/imazen/zenpixels
[zenpixels-convert]: https://github.com/imazen/zenpixels
[linear-srgb]: https://github.com/imazen/linear-srgb
[garb]: https://github.com/imazen/garb
[zenyuv]: https://github.com/imazen/zenjpeg
[lcms]: https://github.com/imazen/lcms
[zenpipe]: https://github.com/imazen/zenpipe
[zencodec]: https://github.com/imazen/zencodec
[zencodecs]: https://github.com/imazen/zenpipe
[zenlayout]: https://github.com/imazen/zenpipe
[zennode]: https://github.com/imazen/zennode
[zenwasm]: https://github.com/imazen/zenwasm
[zensim]: https://github.com/imazen/zensim
[zensim-regress]: https://github.com/imazen/zensim
[fast-ssim2]: https://github.com/imazen/fast-ssim2
[butteraugli]: https://github.com/imazen/butteraugli
[zenanalyze]: https://github.com/imazen/zenanalyze
[zenpredict]: https://github.com/imazen/zenanalyze
[zenpicker]: https://github.com/imazen/zenanalyze
[zenanalyze-api]: https://github.com/imazen/zenanalyze
[imazen-26]: https://github.com/imazen/imazen-26
[archmage]: https://github.com/imazen/archmage
[magetypes]: https://github.com/imazen/archmage
[magemath]: https://github.com/imazen/archmage
[enough]: https://github.com/imazen/enough
[how-far]: https://github.com/imazen/how-far
[how-far-really]: https://github.com/imazen/how-far
[whereat]: https://github.com/lilith/whereat
[zenbench]: https://github.com/imazen/zenbench
[winarm-cpufeatures]: https://github.com/imazen/winarm-cpufeatures
[cargo-copter]: https://github.com/imazen/cargo-copter
[cargo-read]: https://github.com/imazen/cargo-read
[Imageflow]: https://github.com/imazen/imageflow
[Imageflow Server]: https://github.com/imazen/imageflow-dotnet-server
[ImageResizer]: https://github.com/imazen/resizer
[imageflow-dotnet]: https://github.com/imazen/imageflow-dotnet
[imageflow-node]: https://github.com/imazen/imageflow-node
[imageflow-go]: https://github.com/imazen/imageflow-go
