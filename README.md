# bson

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/bson/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/bson/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/bson@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/bson/](https://blood-libs.github.io/bson/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Data, Formats & Docs

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.130 ms | 0.204 ms | **Blood 1.57× faster** |
| WASM32 `Oz` gz | 25.1 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 212.7 KiB / 1676 KiB | 366.8 KiB / 2168 KiB | -42% ELF |
| LLVM Tests | 27/27 passed (1.15s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood `v0.0.26` implementation of the **BSON 1.1 Binary Specification**, zero-copy **`RawDocument` / `RawArray`** readers, **IEEE 754-2008 BID128 `Decimal128`**, and **MongoDB Extended JSON v2** (Canonical and Relaxed).

- **`caps: []`, `0 unsafe`, `0` external dependencies** — depends only on Blood `std`; runs identically on native LLVM, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Single-buffer binary encoder** — writes directly into one pre-allocated `Vec<u8>` and backpatches document, array, and code-with-scope 4-byte little-endian length prefixes in place with zero temporary buffers and stack-formatted array index keys.
- **Verified zero-allocation `RawDocument` / `RawArray`** — O(1) envelope wrap (`from_bytes`), upfront recursive tree validation (`from_bytes_validated`), `RawIter` traversal, and O(n) typed lookups (`get_raw`, `get_i32`, `get_i64`, `get_f64`, `get_bool`, `get_object_id`, `get_datetime`, `get_timestamp`, `get_decimal128`, `get_str_bytes`, `get_binary`, `get_document`, `get_array`) verified with `@budget(max_heap_allocs: 0)`.
- **Full IEEE 754-2008 BID128 `Decimal128`** — exact 16-byte little-endian wire representation, 34-digit decimal significands, exponents `-6176..=6111`, subnormals, clamping, exact trailing-zero rounding, `Infinity`, and `NaN` using pure `std.u64` wide arithmetic.
- **MongoDB Extended JSON v2** — direct streaming Canonical & Relaxed serializer plus strict parser covering all 17 Extended JSON wrapper types (`$oid`, `$numberInt`, `$numberLong`, `$numberDouble`, `$numberDecimal`, `$binary`, `$uuid`, `$date`, `$timestamp`, `$regularExpression`, `$code`/`$scope`, `$symbol`, `$undefined`, `$minKey`, `$maxKey`, `$dbPointer`).

## Installation

```sh
blood pkg add github:Blood-Libs/bson@v0.1.0
```

## Quick Start

### Building, Encoding, and Decoding `Document`

```blood
let doc: bson.Document = bson.Document.new()
doc.insert("_id", .ObjectId(bson.ObjectId.parse_str("507f1f77bcf86cd799439011")?))
doc.insert("name", .String("Alice"))
doc.insert("score", .Int32(42i32))
doc.insert("balance", .Decimal128(bson.Decimal128.parse_str("1234.50")?))
doc.insert("created_at", .DateTime(bson.parse_datetime_rfc3339("2026-12-30T12:00:00Z")?))

// Single-buffer BSON 1.1 encode -> strict decode round-trip
let bytes: Vec<u8> = bson.encode(doc)?
let decoded: bson.Document = bson.decode(bytes.view_of())?
assert decoded == doc
assert decoded.get_str("name") == .Some("Alice")
assert decoded.get_i32("score") == .Some(42i32)
```

### Zero-Copy `RawDocument` & `RawArray`

```blood
// Validate entire nested BSON tree with 0 heap allocations
let raw: bson.RawDocument = bson.RawDocument.from_bytes_validated(
    bytes.view_of(),
    bson.DecodeOptions.default(),
)?

// Zero-allocation field lookups directly over the borrowed [u8] buffer
assert raw.get_i32("score")? == .Some(42i32)
let name_utf8: Option<[u8]> = raw.get_str_bytes("name")?
assert name_utf8 is .Some(b) && std.bytes.eq(b, b"Alice")

// Iterate raw elements as offset descriptors without cloning keys or values
let it: bson.RawIter = raw.iter()
while true {
    match it.next()? {
        .None => break,
        .Some(elem) => {
            let _tag: bson.ElementType = elem.elem_type
            let _key: [u8] = elem.key_bytes(raw.as_bytes())
        },
    }
}
```

### MongoDB Extended JSON v2 (Canonical & Relaxed)

```blood
let canonical: str = doc.to_canonical_extjson()
let relaxed: str = doc.to_relaxed_extjson()

// Parse either Canonical or Relaxed Extended JSON v2 back to Document / Bson
let restored: bson.Document = bson.document_from_extjson(canonical)?
assert restored == doc

// Standalone Extended JSON values (scalars, arrays, wrapper types)
let oid_val: bson.Bson = bson.from_extjson("{\"$$oid\":\"507f1f77bcf86cd799439011\"}")?
assert oid_val.as_object_id() is .Some(id) && id.to_hex() == "507f1f77bcf86cd799439011"
```

### IEEE 754-2008 BID128 `Decimal128`

```blood
let price: bson.Decimal128 = bson.Decimal128.parse_str("0.1234567890123456789012345678901234")?
assert price.to_string() == "0.1234567890123456789012345678901234"

let max_neg: bson.Decimal128 = bson.Decimal128.parse_str("-9.999999999999999999999999999999999E+6144")?
assert max_neg.is_finite() && max_neg.is_negative()

let clamped: bson.Decimal128 = bson.Decimal128.parse_str("1E+6144")?
assert clamped.to_string() == "1.000000000000000000000000000000000E+6144"
```

## API Overview

| Module | Public Surface |
|---|---|
| `spec.blood` | `ElementType` (`0x01`–`0x13`, `0xFF`, `0x7F`), `BinarySubtype` (`Generic`..`Vector`, `Reserved`, `UserDefined`), spec constants |
| `error.blood` | `BsonError`, `DecimalErrorKind`, `DecodeOptions` (`max_doc_size`, `max_depth`, `strict_array_keys`), `EncodeOptions` |
| `oid.blood` | `ObjectId` (`from_bytes`, `from_slice`, `from_parts`, `parse_str`, `to_hex`, `timestamp_seconds`, `timestamp_millis`, `process_id`, `counter`, `zero`, `max`) |
| `datetime.blood` | `DateTime`, `Timestamp` (`from_le_bytes`, `to_le_bytes`), `parse_datetime_rfc3339`, `format_datetime_rfc3339`, `push_datetime_rfc3339`, `datetime_is_relaxed_iso` |
| `decimal128.blood` | `Decimal128` (`from_bytes`, `from_slice`, `bytes`, `parse_str`, `to_string`, `is_nan`, `is_infinite`, `is_finite`, `is_negative`, `nan`, `infinity`, `neg_infinity`, `zero`) |
| `bson.blood` | `Bson` (all 21 variants + `as_*`/`is_*`), `Document` (insertion-ordered `std.OrderedMap` + `get_*`/`insert`/`replace`/`remove`/`for_each`), `Binary`, `Regex`, `DbPointer` |
| `codec.blood` | `encode`, `encode_with`, `encode_into`, `encode_into_with`, `decode`, `decode_with`, `decode_prefix`, `write_le_i32`, `write_le_i64`, `write_le_f64` |
| `raw.blood` | `RawDocument`, `RawArray`, `RawIter`, `RawElement`, `RawBinary`, `RawRegex`, `RawCodeWithScope`, `RawDbPointer` |
| `extjson.blood` | `to_canonical_extjson`, `to_relaxed_extjson`, `doc_to_canonical_extjson`, `doc_to_relaxed_extjson`, `from_extjson`, `from_extjson_with_depth`, `document_from_extjson` |

## Parity & Coverage vs `mongodb/bson-rust`

| Area | Status | Notes |
|---|---|---|
| All 21 BSON 1.1 element types (`0x01`–`0x13`, `0xFF`, `0x7F`) | Complete | Bit-exact round-trip verified against BSON Corpus |
| Binary subtypes `0x00`–`0x09`, `Reserved`, `UserDefined`, `BinaryOld` inner length | Complete | Including subtype `0x09` Vector payload bytes |
| Strict binary validation (`max_doc_size`, `max_depth`, EOO, NUL, UTF-8, lengths) | Complete | Plus opt-in `strict_array_keys` and streaming `decode_prefix` |
| `RawDocument` / `RawArray` zero-copy reading & validation | Complete | Verified `@budget(max_heap_allocs: 0)` on VM |
| IEEE 754-2008 BID128 `Decimal128` parse & canonical format | Complete | Tested against `decimal128-1..7` corpus cases (clamping, subnormals, 34 digits, specials, errors) |
| MongoDB Extended JSON v2 (Canonical & Relaxed) | Complete | All 17 wrapper types, strict `top.json` & `binary.json` parse error enforcement, full 0000–9999 RFC 3339 & Y10K |
| `ObjectId` parsing, formatting, parts, timestamp, ordering | Complete | Pure `caps: []` constructors (`from_parts`, `from_bytes`, `parse_str`) |
| `ObjectId::new()` / `DateTime::now()` OS clock & RNG | Out of scope (pure core) | Intentionally omitted to keep `caps: []` and freestanding `wasm32-unknown-unknown` compatibility; pass explicit timestamps/entropy to `ObjectId.from_parts` / `DateTime.from_millis` |
| `serde` / `facet` derive integration & `RawDocumentBuf` incremental builder | Planned / Phase 2 | Direct `Document` / `Bson` / `RawDocument` / ExtJSON APIs are provided today |
| `Utf8Lossy` BSON decoding mode & typed `binary::Vector` bit-packing helpers | Planned / Phase 2 | Strict UTF-8 validation is enforced; subtype `0x09` binary payloads round-trip intact |

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against upstream Rust crate using identical fixtures, identical FNV-1a 64-bit output checksums (`11983836741562056117`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 34-bson Benchmark Workload (BSON 1.1 Zero-Copy RawDocument Lookup + Full Decode/Re-encode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.130 ms/call | 0.204 ms/call | **Blood 1.57× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1676 KiB | 2168 KiB | -23% |
| **Native ELF binary** (stripped release) | 212.7 KiB | 366.8 KiB | -42% |
| **Release build time** (cold) | 2.0s | 6.2s | 3.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.262 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 86.1 KiB / **29.6 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 60.2 KiB / **25.1 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=27 executed=27 passed=27 failed=0 skipped=0 refused=0` (1.15s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.57× faster natively** (`0.130 ms` vs `0.204 ms`) and Blood runs **100% freestanding in WASM32** (`0.262 ms`, `25.1 KiB` `Oz` gz, `0` host imports), whereas upstream Rust crate fails freestanding `wasm32-unknown-unknown`, with `0 unsafe`, `caps: []`, -42% native ELF, and -23% Peak RSS.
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

## License & Attribution

Licensed under the [MIT License](LICENSE). See [NOTICE.md](NOTICE.md) for upstream credits to `mongodb/bson-rust` (`bfd09bcf3b9c5bfcaeaea509323e6263f508a167`).
