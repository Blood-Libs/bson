# Changelog

All notable changes to `bson` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- Complete BSON 1.1 data model (`Bson`, `Document`, `ElementType`, `Binary`, `BinarySubtype`,
  `ObjectId`, `Decimal128`, `Timestamp`, `DateTime`, `Regex`, `DbPointer`) covering all 21 element
  types (`0x01`..`0x13`, `0xFF`, `0x7F`) and binary subtypes `0x00`..`0x09`, `Reserved(u8)`, and
  `UserDefined(u8)`.
- Single-buffer BSON 1.1 binary encoder with in-place 4-byte little-endian length backpatching
  (zero temporary buffers for nested documents, arrays, or code-with-scope) and stack-formatted
  array index CStrings.
- Strict BSON 1.1 binary decoder with configurable `DecodeOptions` (`max_doc_size`, `max_depth`,
  `strict_array_keys`), UTF-8 validation, NUL-terminator checks, `BinaryOld` inner length
  validation, and framed streaming support (`decode_prefix`).
- Zero-copy `RawDocument`, `RawArray`, `RawIter`, and `RawElement` views with upfront or lazy
  validation and verified `@budget(max_heap_allocs: 0)` lookup and iteration paths.
- Full IEEE 754-2008 BID128 `Decimal128` parser and canonical formatter implemented with pure
  64-bit `mul_wide` / `div_rem_wide` / `carrying_add` arithmetic.
- MongoDB Extended JSON v2 Canonical & Relaxed serializer and strict parser (`to_canonical_extjson`,
  `to_relaxed_extjson`, `from_extjson`, `document_from_extjson`), including full RFC 3339 /
  ISO-8601 DateTime conversion across years `0000..=9999` and Y10K canonical fallback.
- Comprehensive test suite porting BSON Corpus Specification vectors (valid, degenerate,
  `decodeErrors`, `parseErrors`, `decimal128-1..7`), zero-allocation budget proofs, and `std.Tape`
  property/fuzz tests.
