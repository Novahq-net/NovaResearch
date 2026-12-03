# Delta Force 2 3DI v8 Measured Corrections

This page records where retail DF2 v8 `.3di` files disagree with the v8 tables in
[Shared/3DI File Format.md](../Shared/3DI%20File%20Format.md). The shared page remains the
canonical 3DI overview; this page is the DF2-specific correction set.

The corrections below come from parsing the retail corpus, not from decompiled source. No
retail assets or executable code are included.

## Corpus

- 642 of 644 retail models parse with exact end-of-buffer alignment. The two failures are
  `0x07494433` (V7-signature) LAMP variants, not v8 models.
- 18,115 material records.
- 23,461 collision planes.
- 3,124 bounded collision volumes.

## Material record

The v8 material record is 120 bytes. The fields that carry the material's colour, texture
selection and special blending are:

| Offset | Field | Type | Notes |
| --- | --- | --- | --- |
| `0x00` | Name | char[16] | Null-terminated / padded |
| `0x10` | Flags | u32 | See the flag table below |
| `0x28` | Colour, climate 0 | u8[3] | Green |
| `0x2b` | Colour, climate 1 | u8[3] | Desert |
| `0x2e` | Colour, climate 2 | u8[3] | Winter |
| `0x31` | Colour, climate 3 | u8[3] | Present but unused by the observed missions |
| `0x34` | Texture index, green | u8 | |
| `0x35` | Texture index, desert | u8 | |
| `0x36` | Texture index, winter | u8 | |
| `0x37` | Alpha texture index | u8 | Untextured `AlphaBlend` materials only |
| `0x3d` | Flat brightness | u8 | `FlatLit` only: brightness × 256 / 65536 |
| `0x41` | Opacity | u8 | `SpecialBlend` only |

**The bytes at `0x14` and `0x18` are not the file's diffuse colour and texture index.** The
current v8 table places `DiffuseColor` at `0x14` and `TextureIndex` at `0x18`; in retail v8
files the per-climate colours are at `0x28`–`0x33` and the per-climate texture bytes are at
`0x34`–`0x36`. Treat `0x14`/`0x18` as unconfirmed runtime fields, not as the on-disk source of
the material's colour or texture.

The per-climate bytes are the important part: a model can name a different image for green,
desert and winter. 1,420 records in 63 models draw differently by climate. Of those, 1,402
name a different image by content rather than just by index, 18 change flat colour, and 51
are drawn in one climate and hidden in another.

For an untextured `AlphaBlend` material, the alpha texture is the byte at `0x37`, the colour
is the climate triple at `0x28`–`0x33`, and the engine blends with the alpha texture's raw
palette index. The texture's palette is ignored for this purpose.

`SpecialBlend` is the fake-shadow material. Its opacity is the byte at `0x41`; its colour is
normally black. Dropping the flag makes window and door panes render as opaque fallback
surfaces.

## Material flags

The v8 page currently stops at bit 15. Retail v8 files also use the high surface bits that
the v10 table lists, in the same positions:

| Bit | Mask | Meaning |
| --- | --- | --- |
| 16 | `0x00010000` | Bullet-impact surface type 14a |
| 17 | `0x00020000` | Bullet-impact surface type 13 |
| 18 | `0x00040000` | Bullet-impact surface type 12 |
| 19 | `0x00080000` | Bullet-impact surface type 17 (foliage / leaves) |
| 24 | `0x01000000` | Face is shot-through |
| 26 | `0x04000000` | Bullet-impact surface type 14b (scope / window panes) |
| 27 | `0x08000000` | Bullet-impact surface type 16 (cloth / flag) |
| 28 | `0x10000000` | Second special case in the shot / blast tests |

The corpus uses exactly this region: bit 16 appears on 1,576 materials, bit 17 on 1,228,
bit 18 on 889 and bit 26 on 851, with 43 distinct patterns. Surface identity therefore lives
on the material, not on the collision volume.

For `AlphaBlend`:

- Textured `AlphaBlend` uses the texture's second byte as per-pixel alpha and writes depth
  where alpha exceeds 127.
- Untextured `AlphaBlend` uses the alpha map at `0x37`, the flat colour at `0x28`, and the
  blend `dst + (colour - dst) * index / 255`, with no lighting and no depth write.

## CollisionVolume

The v8 `CollisionVolume` is 80 bytes, but the current v8 table's box at `0x08` and its BSP
split fields do not describe the retail bytes.

| Offset | Field | Type | Notes |
| --- | --- | --- | --- |
| `0x00` | Flags | u32 | |
| `0x04` | Type | u32 | |
| `0x08` | Bounding sphere centre | i32[3] | |
| `0x14` | Remainder of sphere / bounds data | byte[24] | Not fully decoded; the words at `0x18` and `0x1c` are identical across every volume |
| `0x2c` | Unknown | u32 | Always zero |
| `0x30` | AABB | i32[6] | `MinX, MaxX, MinY, MaxY, MinZ, MaxZ`, 16.16 metres |
| `0x48` | Plane count | u32 | Number of shared plane records this volume owns |
| `0x4c` | Unknown | u32 | Always zero |

Read as a box at `0x08`, the volumes come out inverted and zero-thickness. Read at `0x30`,
the AABB agrees with the volume's own planes on 99.0% of 3,124 bounded volumes; at `0x08` it
agrees on 0%.

The plane runs are contiguous in volume order. The BSP child indices and the splitting plane
are not decoded; the raw 80 bytes should be retained.

## Units and axes

- 256 model units = 1 m. A standing character measures 467–470 units (1.83 m).
- Vertex components are `int16` in 1/256 m.
- Normals are 1.14 fixed point, divide by 16,384.
- Mesh origins and hardpoints are 24.8 fixed point, divide by 256.
- Face UVs are 16.16 fixed point, divide by 65,536, and are already normalised. Do not divide
  by the texture width.
- Model forward is +X, up is +Z. Converting to a Y-up target is a rotation about X:
  `(x, y, z) -> (x, z, -y)`. It is not the reflection `(x, z, y)`.

## Face indices

Face vertex and normal indices are sub-object local. They index the owning mesh's vertex and
normal block, not the whole LOD array. Add the running sum of the preceding sub-objects'
counts before using them globally.

## Open items

- The BSP child indices and splitting plane in `CollisionVolume` are not decoded.
- The words at `0x2c` and `0x4c` in `CollisionVolume` are always zero but unnamed.
- The runtime meaning of the material words at `0x14` and `0x18` is unknown; they are not the
  file's colour or texture source.
- The fourth colour triple at `0x31` is not used by the observed missions.
