# Delta Force 2 Executable Offsets

A build-specific address map for `Df2.exe`. It records function entry points, table bases,
structure offsets and observed behaviour. It does not contain code bytes or decompiled
listings.

## Build

| Field | Value |
| --- | --- |
| File | `Df2.exe` (unpacked) |
| Size | 921,600 bytes |
| Format | PE32, Intel 80386 |
| SHA-256 | `4bcec0a2c02e19111df4a5e137e3470397752557d64863dc1c94c135b0602cb5` |
| Image base | `0x400000` |
| PE timestamp | `0x38c42b6e` (2000-03-06) |

All addresses below are virtual addresses in this image. For the `.text` and `.data`
sections, `file offset = VA - 0x400000`. Addresses in other DF2 builds may differ.

This page covers the mission, weapon, actor and creature maps. It is not a complete
function inventory; specialised rendering, audio and vehicle addresses are omitted until
they are re-verified.

## Mission logic

| Address | Purpose |
| --- | --- |
| `0x41af30` | Event evaluator |
| `0x41acb0` | Trigger-row fold |
| `0x41ad40` | Event update |
| `0x41b700` | Action executor |
| `0x41700a` | Trigger-type text jump table |
| `0x417499` | Group-condition text jump table |
| `0x4170ad` | Action-type text jump table |
| `0x4172a8` | AI-subtype text jump table |
| `0x41763c`, `0x417d12` | Trigger/action sentence builders |
| `0x41c8b0` | `.mis` text writer |
| `0x4193c9`–`0x419818` | `.bms` exporter |
| `0x41974b` | Timer scale (`×50`) in the `.bms` exporter |
| `0x41b0cc` | Group-condition dispatch table |
| `0x41b0ae` | `finished-route` handler; returns false |
| `0x41b08b` | `second-time` condition |
| `0x41b092` | `squadmates` condition |
| `0x415420` | `holds` condition |
| `0x4184c0` | `change-ai` action |
| `0x4185b0` | AI attribute setter |
| `0x4045c0`, `0x4045a0` | Group-level alert setters |
| `0x415220` | `change-team` action |
| `0x418900` | `area-ai-red` / `area-ai-blue` |
| `0x418be0` | `teleport` action |
| `0x418040` | `redirect` action |
| `0x418230` | `set-speed` action |
| `0x41ac30` | `shot` flag setter |
| `0x4152a0` | `in-area` action |
| `0x416380` | `kill` action |
| `0x468750` | `play-wav-list` action |
| `0x419440` | Dialogue-bank lookup used by `play-wav-list` |

Group state lives at `0xd81b20` + `64 × group`: alert at `+4`, total at `+8`, alive at
`+0xc`. `0x404310` recomputes the totals. `0x4151a0` moves an object between groups.

## Weapons, projectiles and cut content

| Address | Purpose |
| --- | --- |
| `0x4758f0` | Weapon/projectile/name table initialiser |
| `0x4dc5e0` | Weapon table, 57 rows × `0x5c` bytes |
| `0x4d95b8` | Projectile table, 39 records × 100 bytes |
| `0x4da4f8` | Weapon-name table, 39 records × `0xd8` bytes |
| `0x416a30` | Fire dispatcher |
| `0x407000` | Spawn helper |
| `0x451ae0` | Projectile spawner |
| `0x452120` | Projectile spawner follow-up: flags and fields |
| `0x453460` | Damage function |
| `0x453510` | Round-hit path |
| `0x453528` | Bulletproof-item stop |
| `0x453860` | Impact/blast path |
| `0x4550c0` | Knife kind-2 blast |
| `0x455180` | Kind-4 blast handler |
| `0x460b20` | Loadout binder |
| `0x4666f0` | Loadout-to-weapon lookup |
| `0x4ddc70` | Loadout-number → weapon-index table |
| `0x4d961c` | Projectile record 1; invisible/silent placeholder |
| `0x445980` | Animation chooser |
| `0x4502b1` | Held-model draw |
| `0x4bfbc8` | Move-name table |
| `0x4bfe6c`–`0x4bff3c` | Ladder animation names, spaced `0x34` |

Weapon-name record layout: long name at `+4`, short name at `+0x44`, category at `+0x94`.
The initialiser sets `DAT_005151cc = 0x39` (57 weapon rows), `DAT_00512e9c = 0x27` (39
projectile records) and `DAT_00512ea0 = 0x27` (39 names). Rows 39–52 are named by the HUD list
but are outside this table.

Projectile record 1 at `0x4d961c` has type `1`, `+0x10 = 20` m/s, `+0x1c = 100` ticks,
`+0x24 = 0`, `+0x30 = 0`, `+0x34 = 0`. The spawner copies those fields; flags `0` select the
no-visual branch and sound id `0` means no launch or impact sound.

The fire dispatcher has no case for weapon 2 (thrown knife) or weapon 46 (climbing gear).
Both fall to the empty default. Weapon row 2 is category `1` and row 3 is category `0`; the
loadout binder accepts categories `2`, `3`, `4`, `4/5` and `6`, so neither can be equipped
through it.

## Actors and AI

| Address | Purpose |
| --- | --- |
| `0x4017d0` | Soldier think |
| `0x4017c0` | Not the soldier think; bare return |
| `0x4af08c` | Soldier think vtable entry |
| `0x417830` | Target scorer |
| `0x417e20` | Aim error |
| `0x417650` | Fire gate |
| `0x416f60` | Soldier fire routine |
| `0x4063d0` | Line-of-sight test |
| `0x446550` | Per-tick actor driver |
| `0x4467d0` | Pickup scan |
| `0x446050` | Authoritative pickup |
| `0x4463aa` | Goal-item pickup |
| `0x4162f0` | Drop |
| `0x402025` | Death drop |
| `0x41f6db` | Drop on player removal |
| `0x4af030` | AI-function table |
| `0x4c36f0` | Mover-function table |

An AI/mover table record is 16 bytes: `{name[4], 0, reversed name, handler at +12}`. The
movers are reached only through the table, not by direct calls.

## Creatures

| Actor | AI | Mover | Notes |
| --- | --- | --- | --- |
| Penguin (`peng`, id 104076) | `0x42f030` | `0x42f430` | Land/walk, dive, swim, climb out, surface; state at `+0xc0` |
| Seagull (`sgul`, id 104050) | `0x42d2e0` | `0x42d610` | Flock; leader within 64 m; packet `0x36` |
| Sparrow (`spar`, id 104051) | `0x42d030` | `0x42d0d0` | Ambient, one-way; despawns above 100 m; packet `0x36` |
| Vulture (`vult`, id 104052) | `0x42dfe0` | `0x42e1c0` | Targets corpses within 999 m; packet `0x36` |
| Fir tree with bird (`btre`, id 101052) | `0x42d170` | none | Spawns three sparrows; runtime id `0xfd3` |
| `slgt` / `glight` (id 104016) | `0x42ccf0` | `0x42cfa0` | Not a bird; packet `0x38` |

Penguin fields: item state `+0xc0` (0 land, 1 dive, 2 swim, 3 climb out, 4 surface),
desired heading `+0xa0`, speed `+0x9c`, yaw `+0x30`, pitch `+0x34`, roll `+0x38`, vertical
velocity `+0xbc`, leg phase `+0xb0`, waddle phase `+0xb4`, bob `+0xb8`; dead is bit 4 of
`+0x64`, hp at `+0x6c`. The route state is the AI block's `+0xc0`; the AI block is at
`item+0xc`, so the two `+0xc0` fields are different. The land branch walks at
`0x8000` (0.5 m/s). Death adds `0x3000000` to roll a tick until the roll reaches 90°.

Bird fields: positions `+0x24/+0x28/+0x2c`, yaw `+0x30`, pitch `+0x34`, roll `+0x38`,
velocity `+0x3c/+0x40`, speed `+0x90`, desired speed `+0x9c`, desired heading `+0xa0`,
bank `+0xb0`, bank direction `+0xb4`, hard-turn flag `+0xb8`, think interval `+0xfc`, flags
`+0x100`; the AI block is at `item+0xc`, with target at `AI+0x54` and target position at
`AI+0x58/+0x5c/+0x60`. Angles are 32-bit, so `0x1000000` = 2.8125°, `0x40000000` = 90°.

The fir tree spawns three birds at the tree's x/y and z + `0x40000` (4.0 m), with a common
random heading, `0x40000000` (90°) apart, plus a per-bird random `0..0xf000000` offset. It
uses the `0xfd3` item template at `DAT_00aaa410`, stride `0x140`, and plays sound `0x4c`.

## Shared helpers

| Address | Purpose |
| --- | --- |
| `0x46e950` | Terrain height at x/y |
| `0x41e9e0` | Yaw → sin/cos |
| `0x41e880` | 3D distance |
| `0x41e930` | `atan2` |
| `0x41ea20` | `rand` |
| `0x467da0` | Positional sound |
| `0x418110` | Remove actor |
| `0x414850` | Spawn actor |
| `0x41ac00` | Record group relationship |
| `0x42b320` | Turn yaw toward desired heading |
| `0x42b3a0` | Ramp speed toward desired speed |
| `0x42b400` | Move actor |

## Console / guess

| Address | Purpose |
| --- | --- |
| `0x473eb0` | `guess` command |
| `0x4d8630` | Command table, stride `0x28`, handler at `+0x20`, ends at `0x4d89a0` |
| `0x473820` | `console_find_command` |
| `0x473860` | `console_execute` |
| `0x473960` | `console_print` |
| `0x4d8b70` | Console global |
| `0x50ba24`, `0x50ba28`, `0x50ba2c` | Console globals |

No retail `0xC0` key binding for the console was found, and the submit callback to
`console_execute` is not confirmed.

## Data-file offsets

These are file offsets, not executable addresses.

`DF2GAME.BIN` is `RTXT`, 998 16-byte string records at `0x10`, string base `0x3e70`, and
directory names at `0x70a4`.

| String | Index | Offset |
| --- | ---: | ---: |
| `NO WEAPON` | 435 | `0x59c8` |
| `KNIFE` | 436 | `0x59d2` |
| `KNIFE, THROWN` | 437 | `0x59d8` |
| `GARROTE` | 438 | `0x59e6` |
| `CLIMBING GEAR` | 481 | `0x5ca5` |
| `M4, MASTER KEY, SEMI AUTO` | 487 | `0x5d07` |
| `None` | 488 | `0x5d21` |
| `Throwning Knife` | 491 | `0x5d37` |
| `Climbing Gear` | 522 | `0x5e0c` |

`DF2WPN.BIN` is `RTXT`, 210 records of 16 bytes, string base `0xD30`; the first strings are
`Null`, `INSERTION`, `CP ALPHA`. `DF2ITEMS.BIN` has no throw or climb strings. `ITEMS.DEF`
and `med/ITEMS.DEF` contain only `Knife`/`PKnife`; `med/meditems.bin` contains `Ladder` and
`Ladder Down` map objects. `HUD.DEF` is layout only.

## Open items

- Addresses are for the build listed above; other releases need re-verification.
- The full meaning of weapon rows 42–48 and 50 is not decoded.
- The BSP child indices and splitting plane in 3DI collision volumes remain open.
- The submit path and retail activation of the `guess` console command are not confirmed.
