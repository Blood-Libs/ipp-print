# `ipp_print` — Pure Blood Zero-Alloc IPP (RFC 8010 / RFC 8011) Wire Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/ipp-print/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/ipp-print/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/ipp-print@v0.1.0 --name ipp_print`
> **Docs & Benchmarks:** [blood-libs.github.io/ipp-print/](https://blood-libs.github.io/ipp-print/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.277 ms | 0.886 ms | **Blood 3.19× faster** |
| WASM32 `Oz` gz | 4.0 KiB | 25.7 KiB | -85% |
| Native ELF / RSS | 153.6 KiB / 1860 KiB | 330.8 KiB / 2116 KiB | -54% ELF |
| LLVM Tests | 22/22 passed (0.91s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation binary wire codec for the **Internet Printing Protocol (IPP 1.0 / 1.1 /
2.0 / 2.1 / 2.2, RFC 8010 & RFC 8011)** in pure **Blood `v0.0.26`**, inspired by `ancwrd1/ipp.rs`
(`ipp 8.0.0`).

## Capabilities & Wire Coverage

- **8-byte IPP Header (`model.blood`):**
  - `IppVersion` (`v1_0`, `v1_1`, `v2_0`, `v2_1`, `v2_2`, arbitrary `(major, minor)`).
  - `Operation` enum covering standard RFC 8011 / PWG operations (`PrintJob`, `PrintUri`,
    `ValidateJob`, `CreateJob`, `SendDocument`, `SendUri`, `CancelJob`, `GetJobAttributes`,
    `GetJobs`, `GetPrinterAttributes`, `HoldJob`, `ReleaseJob`, `RestartJob`, `PausePrinter`,
    `ResumePrinter`, `PurgeJobs`, subscriptions, documents, etc.) and CUPS extensions (`0x4001..=0x4028`).
  - `StatusCode` enum covering `0x0000..=0x0007`, `0x0400..=0x0420`, `0x0500..=0x050F`, plus
    lossless `Unknown { raw }` with `is_success()`, `is_client_error()`, and `is_server_error()`.
- **All Delimiter Tags (`0x01..=0x0A`):**
  - `OperationAttributes` (`0x01`), `JobAttributes` (`0x02`), `EndOfAttributes` (`0x03`),
    `PrinterAttributes` (`0x04`), `UnsupportedAttributes` (`0x05`), `SubscriptionAttributes` (`0x06`),
    `EventNotificationAttributes` (`0x07`), `ResourceAttributes` (`0x08`), `DocumentAttributes` (`0x09`),
    and `SystemAttributes` (`0x0A`) — including empty groups and repeated groups (e.g. `Get-Jobs`).
- **All RFC 8010 / RFC 3380 Value Tags (`0x10..=0x4A`):**
  - **Out-of-band (`0x10..=0x17`):** `Unsupported`, `Default`, `Unknown`, `NoValue`, `NotSettable`,
    `DeleteAttribute`, `AdminDefine`.
  - **Integer (`0x21..=0x23`):** `Integer(i32)`, `Boolean(bool)`, `Enum(i32)` + domain enums
    (`PrinterState`, `JobState`, `Orientation`, `PrintQuality`, `Finishings`).
  - **Octet-string & structured (`0x30..=0x37`):** `OctetString`, RFC 2579 `IppDateTime` (11 bytes
    with `is_valid()`), `IppResolution` (9 bytes, `dpi` / `dpcm`), `IppRangeOfInteger` (8 bytes),
    `BegCollection` / `MemberAttrName` / `EndCollection` (bounded to `MAX_COLLECTION_DEPTH = 32`
    using an O(1) `u64` bitmask state machine), `TextWithLanguage`, and `NameWithLanguage`.
  - **Character-string (`0x41..=0x4A`):** `TextWithoutLanguage`, `NameWithoutLanguage`, `Keyword`,
    `Uri`, `UriScheme`, `Charset`, `NaturalLanguage`, `MimeMediaType`, `MemberAttrName` (with
    strict RFC 3629 UTF-8 and RFC 8010 max-length validation).
  - **Multi-valued attributes:** full support for `name-length == 0` continuations on scalars,
    structured values, top-level collections, and collection members.
- **Zero-Allocation Streaming Reader & Writers (`parser.blood`, `writer.blood`):**
  - `IppMessageView`, `IppGroupIter`, `IppGroupView`, `IppAttrIter`, `IppAttrView`, `IppValueView`,
    and `SliceIppWriter` are all `@derive(Copy)` and perform **0 heap allocations** — proven by
    `@budget(max_heap_allocs: 0)` tests in the Blood BIR VM.
  - O(1) trailing document `payload()` slice immediately after `0x03 EndOfAttributes`.
  - Growable `IppWriter` (backed by `std.bytes.Bytes`) and zero-alloc `SliceIppWriter` +
    `reencode_message_into_slice`.
- **Pure & Freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies,
  zero I/O — works identically on native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown`
  (`0` host imports).

## Installation

Add `ipp_print` to your `package.blood`:

```blood
Package {
    name: "my_ipp_service"
    src: "."
    deps: [
        Dep { name: "ipp_print", git: "https://github.com/Blood-Libs/ipp-print", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Parsing & Streaming Attributes

```blood
let view: ipp_print.IppMessageView = ipp_print.IppMessageView.parse(wire_bytes)?
let hdr: ipp_print.IppHeader = view.header()

let git: ipp_print.IppGroupIter = view.groups()
loop {
    let .Some(grp) = git.next() else { break }
    let ait: ipp_print.IppAttrIter = grp.attrs()
    loop {
        let .Some(entry) = ait.next()? else { break }
        let _ = (grp.tag, entry.attr_name, entry.tag, entry.collection_depth)
    }
}

let doc_payload: [u8] = view.payload()
let _ = (hdr.request_id, doc_payload.len())
```

### Zero-Alloc Encoding (`SliceIppWriter`) & Dynamic Encoding (`IppWriter`)

```blood
// Zero-alloc encoding into a stack buffer
let buf: [u8; 512] = [0u8; 512]
let sw: ipp_print.SliceIppWriter = ipp_print.SliceIppWriter.begin_request(
    mut buf, ipp_print.IppVersion.v2_0(), .PrintJob, 1u32,
)?
sw.begin_group(mut buf, .OperationAttributes)?
sw.write_string(mut buf, .Charset, "attributes-charset", "utf-8")?
sw.write_string(mut buf, .NaturalLanguage, "attributes-natural-language", "en-us")?
sw.write_string(mut buf, .Uri, "printer-uri", "ipps://printer.local:631/ipp/print")?
let n: u64 = sw.finish_with_payload(mut buf, pdf_bytes)?

// Growable encoding with IppWriter
let w: ipp_print.IppWriter = ipp_print.IppWriter.new_response(
    ipp_print.IppVersion.v2_0(), .SuccessfulOk, 1u32,
)
w.begin_operation_group("utf-8", "en-us", "")?
w.begin_group(.PrinterAttributes)?
w.write_enum("printer-state", ipp_print.PrinterState.Idle.to_raw())?
w.write_boolean("color-supported", true)?
let msg: Vec<u8> = w.finish()?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `IppError` taxonomy, big-endian signed/unsigned helpers, slice equality, strict RFC 3629 UTF-8 validator |
| `model.blood` | `IppVersion`, `IppHeader`, `Operation` (RFC 8011 + CUPS), `StatusCode` (`0x0000..=0x050F`), `DelimiterTag`, `ValueTag`, `IppDateTime`, `IppResolution`, `IppRangeOfInteger`, `IppLangStringView`, domain enums, RFC 8011 attribute name constants |
| `parser.blood` | Zero-alloc `IppMessageView`, `IppGroupIter`, `IppGroupView`, `IppAttrIter`, `IppAttrView`, `IppValueView`, `find_attr`, O(1) bitmask collection validator (`MAX_COLLECTION_DEPTH = 32`), and trailing `payload()` slice |
| `writer.blood` | Zero-alloc `SliceIppWriter`, growable `IppWriter`, and zero-alloc `reencode_message_into_slice` |
| `ipp_tests.blood` | 18 unit tests covering all headers/ops/status codes, all delimiter & value tags, multi-value continuations, nested collections (up to depth 32 + depth 33 rejection), trailing payloads, writer parity, UTF-8 edge cases, and malformed input rejection |
| `property_tests.blood` | 4 tests: `@budget(max_heap_allocs: 0)` proofs for parsing & `SliceIppWriter` re-encoding, `std.Tape` round-trip property testing, and zero-trap fuzzing |

## Feature Parity vs Upstream (`ancwrd1/ipp.rs`, `ipp 8.0.0`)

| Feature | Status | Notes |
|---|---|---|
| 8B Header, IPP 1.0–2.2, RFC 8011 + CUPS Operations, Status Codes | Full | Adds `0x050A..=0x050F` & lossless `StatusCode.Unknown { raw }` |
| All Delimiter Tags (`0x01..=0x0A`) & All Value Tags (`0x10..=0x4A`) | Full | Full typed decoding for all out-of-band tags (`0x10..=0x17`) + strict boolean/resolution/UTF-8 checks |
| Multi-valued attributes & nested collections | Beyond upstream | O(1) stack-safe bitmask up to depth `32` (matches `ipp 9.0.0` DoS guard); supports multi-valued members inside collections without `step_by(2)` desync |
| Zero-allocation streaming view & encoder | Beyond upstream | `IppMessageView`, `IppGroupIter`, `IppAttrIter`, `SliceIppWriter` proven `@budget(max_heap_allocs: 0)`; `ipp 8.0.0` allocates per-name/per-value `Vec`/`String`/`BTreeMap` and requires `R: 'static` |
| HTTP/TLS client transport (`reqwest`/`ureq`) | Out of scope | Pure wire codec (`caps: []`, zero I/O, freestanding `wasm32-unknown-unknown`) |

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `ipp` 8.0.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`1165935749165916537`), ABBA interleaving, and `5×` liveness gates. Full harness and all 172 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 170-ipp-print Benchmark Workload (RFC 8010 / RFC 8011 Internet Printing Protocol Wire Codec)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.277 ms/call | 0.886 ms/call | **Blood 3.19× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1860 KiB | 2116 KiB | -12% |
| **Native ELF binary** (stripped release) | 153.6 KiB | 330.8 KiB | -54% |
| **Release build time** (cold) | 1.6s | 6.2s | 3.9× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.371 ms/call | 1.252 ms/call | **Blood 3.37× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 14.2 KiB / **5.2 KiB** | 51.5 KiB / 18.1 KiB | -71% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 8.3 KiB / **4.0 KiB** | 60.1 KiB / 25.7 KiB | -85% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=22 executed=22 passed=22 failed=0 skipped=0 refused=0` (0.91s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 3.19× faster natively** (`0.277 ms` vs `0.886 ms`) and **Blood is 3.37× faster in WASM32** (-85% `Oz` gz), with `0 unsafe`, `caps: []`, -54% native ELF, and -12% Peak RSS.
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

Licensed under the MIT License (`LICENSE`). See `NOTICE.md` for upstream attributions.
