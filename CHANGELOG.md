# Changelog

All notable changes to `ipp_print` (`Blood-Libs/ipp-print`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & Zero-Alloc Binary/UTF-8 Utilities (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `IppError` covering truncation, missing `EndOfAttributes`, invalid
    tags, attribute-before-group, fixed value length mismatches, invalid boolean/resolution units,
    malformed language strings, RFC 8010 string length limits, strict RFC 3629 UTF-8 validation,
    malformed collections, `CollectionDepthExceeded`, orphan additional values, and writer bounds/state.
  - Zero-alloc big-endian signed/unsigned load/store helpers, slice comparison, and strict UTF-8 validation.
- **RFC 8010 / RFC 8011 Protocol Model (`model.blood`):**
  - `IppVersion` (`v1_0`..`v2_2`) and 8-byte `IppHeader` parser/encoder.
  - Complete `Operation` enum (54 RFC 8011 / PWG operations + 17 CUPS `0x4001..=0x4028` extensions).
  - Complete `StatusCode` enum (`0x0000..=0x0007`, `0x0400..=0x0420`, `0x0500..=0x050F`, plus lossless `Unknown { raw }`) with `is_success`, `is_client_error`, and `is_server_error`.
  - Complete `DelimiterTag` (`0x01..=0x0A`) and `ValueTag` (`0x10..=0x4A`) enums.
  - Structured `@derive(Copy)` values: 11-byte RFC 2579 `IppDateTime` (with `is_valid()`), 9-byte
    `IppResolution` (`dpi`/`dpcm`), 8-byte `IppRangeOfInteger`, and zero-copy `IppLangStringView`.
  - Domain enums (`PrinterState`, `JobState`, `Orientation`, `PrintQuality`, `Finishings`, `ResolutionUnits`) and standard RFC 8011 attribute name constants.
- **Zero-Allocation Streaming Parser (`parser.blood`):**
  - `@derive(Copy)` `IppMessageView`, `IppGroupIter`, `IppGroupView`, `IppAttrIter`, `IppAttrView`,
    and `IppValueView` with O(1) bitmask collection-nesting validation (`MAX_COLLECTION_DEPTH = 32`),
    multi-valued attribute tracking (`raw_name`, `attr_name`, `is_additional`), zero-alloc `find_attr`,
    and O(1) trailing document `payload()` slicing.
- **Streaming & Growable Writers (`writer.blood`):**
  - Zero-allocation `@derive(Copy)` `SliceIppWriter` encoding directly into caller `mut [u8]`.
  - Growable `IppWriter` backed by `std.bytes.Bytes` emitting `Vec<u8>`.
  - Zero-allocation `reencode_message_into_slice` canonical round-trip re-encoder.
- **Verification Suite (`ipp_tests.blood`, `property_tests.blood`):**
  - 22 tests covering all header/version/operation/status combinations, all 10 delimiter tags, all
    27 value tags, multi-valued attributes, nested & multi-valued collections up to depth 32 (and
    rejection at 33), trailing payloads, `SliceIppWriter` vs `IppWriter` byte parity, strict UTF-8
    and malformed input rejection, `@budget(max_heap_allocs: 0)` proofs for both parser and
    `SliceIppWriter`, `std.Tape` round-trip property testing, and zero-trap fuzzing.
