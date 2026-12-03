# Delta Force 2 BMS File Format

`.bms` is the binary mission file used by the DF2 engine. It contains a fixed header, an
item array, waypoint-list records, and the event trigger/action tables. The companion `.mis`
text file uses the same event rows in text form.

All integer fields are little-endian. Offsets are from the start of the file.

## Header

The header is `0x208` bytes. The fields that have been identified are:

| Offset | Field | Notes |
| --- | --- | --- |
| `0x04` | Mission name | |
| `0x24` | Designer | |
| `0x44` | Terrain name | |
| `0x54` | Dialogue bank | |
| `0x74` | `terrain_color` | Climate index: 0 green, 1 desert, 2 winter |
| `0x78` | `attrib` | |
| `0x88` | Water level | |
| `0x98` | Item count | Counts at `0x98`, `0x9c`, `0xa0`, `0xa4` sum to the item count |
| `0x9c` | Item count | |
| `0xa0` | Item count | |
| `0xa4` | Item count | |

The four counts describe the four item runs. The engine writes items in four passes by type,
so the runs are not interchangeable.

## Item array

The item array follows the header. Each item is `0x60` bytes:

| Offset | Field | Type | Notes |
| --- | --- | --- | --- |
| `0x00` | `type_id` | u32 | |
| `0x04` | `name_index` | u32 | |
| `0x08` | `id` | u32 | |
| `0x0c` | `bmsi_attributes` | u32 | See below |
| `0x10` | position X | i32 | 16.16 fixed point, not metres |
| `0x14` | position Y | i32 | 16.16 fixed point |
| `0x18` | position Z | i32 | 16.16 fixed point |
| `0x1c` | `wpdistance` | u32 | |
| `0x20` | `waccuracy2` | u32 | |
| `0x24` | `perception2` | u32 | |
| `0x28` | `perfectionist2` | u32 | |
| `0x2c` | `edistances[0]` | u32 | |
| `0x30` | `edistances[1]` | u32 | |
| `0x34` | `facing` | i16 | Degrees, modulo 360 |
| `0x36` | `pitch` | i16 | |
| `0x38` | `fov` | u16 | |
| `0x3a` | `movetimer` | u16 | |
| `0x3c` | `crouchtimer` | u16 | |
| `0x3e` | `shoottimer` | u16 | |
| `0x40` | `attention` | u16 | |
| `0x42` | `alert_state` | u8 | 2 is the only value seen; treated as condition red |
| `0x43` | `team` | u8 | |
| `0x44` | `nomorethan` | u8 | |
| `0x45` | `nolessthan` | u8 | |
| `0x46` | `weapon_type` | u8 | |
| `0x47` | `sweapon_type` | u8 | |
| `0x48` | `group_id` | u8 | |
| `0x49` | `waypoint_id` | u8 | |
| `0x4a` | `wpnumber` | u8 | |
| `0x4b` | `obliqueness` | u8 | |
| `0x4c` | `map_symbol` | u8 | One byte, 0–8 observed |
| `0x50` | `group_rel` | u32 | |
| `0x54` | `advancetimer` | u32 | |
| `0x58` | `ttoolindex` | u32 | |

`map_symbol` is one byte. Bytes `0x4d`–`0x4f` are zero in the corpus; reading a u32 at
`0x4c` reads the correct byte and then three bytes of padding.

An all-zero item terminates the array. The tables begin immediately after the last item.
A header count that disagrees with the array makes every following table offset unproven.

### `bmsi_attributes`

| Bit | Meaning |
| --- | --- |
| `0x0001` | Blind |
| `0x0002` | Guard |
| `0x0004` | Break left |
| `0x0008` | Break right |
| `0x0010` | Remove if fewer players |
| `0x0020` | Remove if more players |
| `0x0040` | Remove in multiplayer |
| `0x0100` | Stander |
| `0x0200` | Proner |
| `0x0400` | Silent |
| `0x0800` | Berserk |
| `0x1000` | Climber |
| `0x2000` | No water |
| `0x4000` | Deaf |

`0x80` is set by a control with no caption.

## Tables after the item array

After the item array, in order:

| Bytes | Content |
| --- | --- |
| `128 × 0x88` | Waypoint-list table |
| `64 × 0x20` | 64 records, default in every retail file; vestigial |
| `32 × 0x14` | 32 names of 20 bytes, empty in every retail file; vestigial |
| `3 × i32` | Event count, trigger-row count, action-row count |
| `n × 0x18` | Event records |
| `t × 32` | Trigger rows |
| `a × 32` | Action rows |

The section ends at the file's last byte in the retail corpus.

### Waypoint-list table

One `0x88` record per route:

| Offset | Field | Type |
| --- | --- | --- |
| `0x00` | `attrib` | u32 |
| `0x04` | point count | i32 |
| `0x08` | point indices | i32 × up to 32 |

Slot 0 is the empty record the item scan stops on, so routes are numbered from 1. An orphan
waypoint whose `waypoint_id` is 0 is not a route.

Each point index is a position in the **third item run**, the one holding the `6xxx` items.
It is not a position in the whole item array. A record's slot equals the `waypoint_id` of the
items it names.

Point order is the record's order. Each point item also carries its own order in `wpnumber`;
the two agree across the measured corpus, but some lists have gaps in `wpnumber`, so a reader
that sorts by `wpnumber` can reorder routes. The table is authoritative.

`attrib`:

| Bit | Meaning |
| --- | --- |
| 0 | Waypoint does not loop; clear means walk back to the first point and repeat |
| 1 | Blue team waypoints |
| 2 | Red team waypoints |

### Areas

An area is a pair of `6013` items sharing a `wpnumber`, which is the area id. There is no
area table. A lone corner, or one with `wpnumber` 0, does not become an area. Ids may be
sparse.

The `64 × 0x20` table after the waypoint lists is default in every retail file and does not
limit area ids.

## Events

An event record is `0x18` bytes:

| Offset | Field | Type |
| --- | --- | --- |
| `0x00` | `attrib` | u32 |
| `0x04` | first trigger row | i32 |
| `0x08` | first action row | i32 |
| `0x0e` | `reset_value` | u16 |
| `0x12` | `delay_value` | u16 |
| `0x15` | trigger count | u8 |
| `0x16` | action count | u8 |

The engine uses other words in the record as live state: reset countdown at `0x0c`, delay
countdown at `0x10`, and fired flag at `0x14`. That is why the file stores the timers at
`0x0e` and `0x12`.

`attrib`:

| Bit | Meaning |
| --- | --- |
| 0 | Re-arm after `reset_value` |
| 1 | Pre-mission |
| 2 | Post-mission |

Events have no names in a `.bms`. The `.mis` text file carries names.

### Trigger and action rows

A trigger row is 32 bytes, eight integers:

`flags, type, condition, group X, operand Y, operand Z, -1, 0`

An action row is 32 bytes:

`flags, type, group or area X, value Y, -1, -1, AI subtype, 0`

Trigger `flags`:

| Bit | Meaning |
| --- | --- |
| 0 | NOT |
| 1 | OR |
| 2 | XOR |

With neither OR nor XOR set, the row is AND. The connective joins this row to the next one;
the last row's connective is never read.

Trigger `type`:

| Value | Meaning |
| --- | --- |
| 0 | Null |
| 1 | Group |
| 2 | Event |
| 3 | Campaign variable |
| 4 | Second time |
| 5 | Squadmates |

Only group rows use `condition` (1–13). An event row names its event in X.

Action `type` is 0–18. The AI subtype is 1–19 and is used by `change-ai`, `area-ai-red` and
`area-ai-blue`. The `.mis` text writer moves the subtype from the editor's third word to
column 6, so the text and binary action rows store it in different columns.

## Corpus notes

- 216 local `.bms` files, 124 distinct by bytes, 118 distinct missions.
- The section ends at the file's last byte in all of them.
- Groups 1 and 2 are the players by editor default.
- `alert_state` 2 is the only value seen.

## Open items

- The `64 × 0x20` records and the `32 × 0x14` name table are not used by any retail file.
- The BSP child indices and the splitting plane in 3DI collision volumes are still open;
  see [3DI v8 Measured Corrections](3DI%20v8%20Measured%20Corrections.md).
