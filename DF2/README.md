# Delta Force 2 File Format Notes

DF2-specific file formats and measured corrections to the shared format pages.

This folder is for layouts that are specific to `Delta Force 2` and are not covered by the
shared format documents. The shared `Shared/3DI File Format.md` page remains the canonical
3DI overview; [3DI v8 Measured Corrections](3DI%20v8%20Measured%20Corrections.md) only records
where retail DF2 v8 files disagree with that page.

## Scope

| Document | Covers |
| --- | --- |
| [TRN File Format](TRN%20File%20Format.md) | The plaintext `.trn` terrain manifest and the image formats it names |
| [BMS File Format](BMS%20File%20Format.md) | The binary `.bms` mission layout: header, items, waypoint lists, areas and events |
| [3DI v8 Measured Corrections](3DI%20v8%20Measured%20Corrections.md) | DF2 v8 model fields that differ from the shared 3DI page |
| [Executable Offsets](Executable%20Offsets.md) | Build-specific `Df2.exe` function, table and data offsets |

## Method

The layouts here were derived from static analysis and validated against a corpus of retail
DF2 files. Where a field is inferred rather than confirmed, the document says so. No retail
assets, executables or extracted data are included.

The corpus counts quoted in these documents are measurements over the retail DF2 data the
author had available. They are useful as confidence checks, not as format requirements.

## Conventions

- All integer fields are little-endian unless stated otherwise.
- File offsets are from the start of the file.
- `3DI` model-space units are 256 per metre. That is a measured engine scale, not a field in
  the file.
- Fixed-point encodings are called out per field. The common ones are:
  - normal components: 1.14 signed fixed point, divide by `16384`
  - mesh origins and hardpoints: 24.8 signed fixed point, divide by `256`
  - UV coordinates: 16.16 signed fixed point, divide by `65536`; already normalised
  - terrain heights: 0.5 m per raw heightmap unit

## Status

The terrain manifest, the `.bms` event tables and the 3DI v8 material and collision fields
are confirmed against multiple retail files. The open items are listed at the end of each
document.

Corrections and additional measurements are welcome.
