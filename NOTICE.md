# Third-Party Notices and Attribution

This package (`bson`) is an independent, clean-room implementation of the **BSON 1.1 Binary
Specification**, zero-copy **`RawDocument` / `RawArray`** accessors, **IEEE 754-2008 BID128
`Decimal128`**, and **MongoDB Extended JSON v2** (Canonical and Relaxed) written in pure Blood
`v0.0.26` (`caps: []`, zero `unsafe`, zero I/O, zero external dependencies, compatible with native
LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Upstream Reference Studied

### `mongodb/bson-rust`
- **Repository:** <https://github.com/mongodb/bson-rust>
- **Commit studied:** `bfd09bcf3b9c5bfcaeaea509323e6263f508a167`
- **Original License:** MIT
- **Original Copyright:**
  - Copyright (c) 2015 Y. T. CHUNG `<zonyitoo@gmail.com>`
  - MongoDB, Inc. and `mongodb/bson-rust` contributors

Data model conventions (`Bson`, `Document`, `ObjectId`, `Binary`, `BinarySubtype`, `Decimal128`,
`Timestamp`, `Regex`, `DbPointer`), zero-copy `RawDocument` / `RawArray` traversal semantics,
Extended JSON v2 conversion rules, and BSON Corpus Specification test vectors were studied from
`mongodb/bson-rust` and re-implemented idiomatically in pure Blood.

## Specifications Implemented Clean-Room

- **BSON Specification Version 1.1** (<https://bsonspec.org/spec.html>) — all 21 element types
  (`0x01`–`0x13`, `0xFF`, `0x7F`), binary subtypes `0x00`–`0x09` (including `BinaryOld` inner
  length framing and `Vector` subtype `0x09`), reserved (`0x0A`–`0x7F`), and user-defined
  (`0x80`–`0xFF`).
- **IEEE 754-2008 Decimal128 (BID128)** & **MongoDB BSON Decimal128 Specification** — exact
  16-byte little-endian storage, 34-digit significand, exponent bias `6176` (`-6176..=6111`),
  canonical formatting, exact trailing-zero rounding, subnormals, clamping, `Infinity`, and `NaN`.
- **MongoDB Extended JSON v2 Specification** — Canonical and Relaxed serialization and strict
  parsing for all 17 Extended JSON wrapper types (`$oid`, `$numberInt`, `$numberLong`,
  `$numberDouble`, `$numberDecimal`, `$binary`, `$uuid`, `$date`, `$timestamp`,
  `$regularExpression`, `$code`/`$scope`, `$symbol`, `$undefined`, `$minKey`, `$maxKey`,
  `$dbPointer`).
- **MongoDB BSON Corpus Specification** — valid, degenerate, `decodeErrors`, and `parseErrors`
  conformance vectors across all BSON types.
