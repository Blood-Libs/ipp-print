# NOTICE

`ipp_print` (`Blood-Libs/ipp-print`) is an independent, clean-room pure Blood implementation of
the Internet Printing Protocol (IPP 1.0/1.1/2.0/2.1/2.2, RFC 8010 & RFC 8011) binary wire codec,
featuring zero-allocation streaming views (`IppMessageView`, `IppGroupIter`, `IppAttrIter`) and
both zero-allocation (`SliceIppWriter`) and growable (`IppWriter`) encoders.

## Upstream Reference Studied

- **Project:** `ancwrd1/ipp.rs` (crate `ipp` `8.0.0`, repository trunk `9.0.0`)
  - **Repository:** <https://github.com/ancwrd1/ipp.rs>
  - **Crate `ipp 8.0.0` VCS commit:** `ec961c9330ca9fc0aa0315f12fdb45e1bbc2749f`
  - **Repository HEAD commit studied:** `981d7a047af13d16489a7c2c47660a3fcc029712` (includes `MAX_COLLECTION_DEPTH = 32` stack-safety guard)
  - **Original Author:** Dmitry Pankratov (`dmitry@pankratov.net`)
  - **Original License:** `MIT OR Apache-2.0` (`MIT/Apache-2.0`)

## Specifications Implemented

- **RFC 8010** — *Internet Printing Protocol/1.1: Encoding and Transport* (binary framing, 8-byte
  header, delimiter tags `0x01..=0x0A`, out-of-band value tags `0x10..=0x17`, integer/boolean/enum
  tags `0x21..=0x23`, octet-string & structured tags `0x30..=0x37`, character-string tags
  `0x41..=0x4A`, multi-valued attributes via `name-length == 0`, nested `begCollection` /
  `memberAttrName` / `endCollection` collections, trailing document payload).
- **RFC 8011** — *Internet Printing Protocol/1.1: Model and Semantics* (operations, status codes,
  standard attribute names, domain enums `printer-state`, `job-state`, `orientation-requested`,
  `print-quality`, `finishings`).
- **RFC 2579** — *Textual Conventions for SMIv2* (11-byte `DateAndTime` wire layout for IPP `dateTime`).
- **RFC 3380 / PWG IPP 2.0–2.2 / CUPS IPP Extensions** — extended operations (`0x0013..=0x0041`,
  CUPS `0x4001..=0x4028`), extended status codes (`0x0000..=0x050F`), and out-of-band tags
  (`NotSettable`, `DeleteAttribute`, `AdminDefine`).

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see `LICENSE`).
