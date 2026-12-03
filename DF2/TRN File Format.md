# Delta Force 2 TRN File Format

The `.trn` file is a plaintext terrain manifest. It is not a proprietary binary container:
it names a set of images and environment values, and those images carry the actual terrain,
detail, sky and water data.

A `.trn` file lives inside the same `.pff` archive as the images it names. The key names and
the image formats below were confirmed against retail DF2 terrain sets.

## Manifest

The file is line-oriented text. Values are written next to a key, generally `key value`.
Whitespace and quoting follow the usual DF2 text conventions.

Confirmed keys:

| Key | Meaning |
| --- | --- |
| `terrain_name` | Display name |
| `terrain_creator` | Author string |
| `color_map` | Base colour / pre-shaded terrain image |
| `elev_map` | Heightmap |
| `detail_map` | Per-texel detail index image |
| `detail_color` | Detail-colour tile strip |
| `detail_elev` | Detail-elevation / grass-stretch tile strip |
| `char_data` | Ground-character table per detail index |
| `sky_map` | Cloud layer |
| `sky_palette` | Sky gradient lookup strip |
| `sky_height` | Sky height scalar |
| `horizon` | Horizon scalar |
| `water_map` | Water ripple tile |
| `water_height` | Water height scalar |
| `filter` | Colour filter, RGB |
| `gamma` | Gamma scalar |
| `saturation` | Saturation scalar |
| `sun_slope` | Sun slope scalar |

Some sets also carry:

| Key | Meaning |
| --- | --- |
| `moon_sun_object sun` | Celestial object selection |
| `scale_bits 21` | Scale setting |
| `camouflage Green` | Camouflage setting |

## Referenced files

The base names are referenced by the manifest. The common naming convention is:

| Suffix | Role |
| --- | --- |
| `_c` | Colour map |
| `_d` | Elevation / heightmap |
| `_m` | Detail map |
| `_dm` | Detail-elevation strip |
| `_cm` | Detail-colour strip |

### `color_map` — `<terrain>_c.jpg`

JPEG, normally 1024×1024, RGB. The image is pre-shaded: lighting and shadows are baked into
the colour map rather than reconstructed from the heightmap.

### `elev_map` — `<terrain>_d.pcx`

PCX, normally 1024×1024, 8-bit greyscale. This is the heightmap. The `_d` suffix means
elevation; the `_m` image is the detail map, not the heightmap.

One raw heightmap unit is 0.5 m in world space. That scale is measured from retail terrain
and is not stored in the `.trn` file.

### `detail_map` — `<terrain>_m.pcx`

PCX, normally 1024×1024, 8-bit palettised. Each texel is an index into the terrain's detail
set. The embedded palette is a near-universal system palette, not per-terrain colour data;
it should not be used to infer the terrain's colours.

The index selects a tile in `detail_color` and `detail_elev`. It is valid only against the
strip named by the same `.trn`. Substituting another set's strip produces plausible-looking
but wrong detail and grass heights.

### `detail_color` — `<set>_cm.tga`

TGA, normally 64×16384 RGBA. The strip is 256 stacked 64×64 tiles. Tile *N* is selected by
detail index *N*.

The alpha channel is the blend amount over the colour map: soft ground is around 80–150,
hard surfaces are near 255, and fully transparent means no detail.

### `detail_elev` — `<set>_dm.pcx`

PCX, normally 64×16384 greyscale. The strip is 256 stacked 64×64 tiles. Tile *N* is the
grass stretch height for detail index *N*.

The conversion from the stored greyscale value to world height is not recovered as a constant
in the format. It is a calibration in the consumer.

### `char_data` — `<set>_cm.cal`

Plaintext, 256 lines of `material,param`. Line *N* describes detail index *N−1*.

Observed material vocabulary:

| Value | Meaning |
| --- | --- |
| `Gs2`, `Gs3` | Grass |
| `Dt2` | Dirt |
| `Rk2` | Rock |
| `Md3` | Mud |
| `rd1` | Railroad |
| `ct1` | Concrete |
| `null` | No character / unused |

`param` is 40 on the hard surfaces (`rd1`, `ct1`) and 0 on the others in the observed data.

### `sky_map` — `clouds<NN>.pcx`

PCX, normally 512×512, palettised. Cloud layer.

### `sky_palette` — `skygrd<NN>.tga`

TGA, 16×257, 24-bit. Sky gradient lookup strip.

### `water_map` — `ripple1.pcx`

PCX, 256×256, palettised. Water ripple tile.

## Environment values

`sky_height`, `horizon`, `water_height`, `filter`, `gamma`, `saturation` and `sun_slope` are
plain scalars in the manifest. `filter` is an RGB triple.

## Open items

- The greyscale-to-world scale for `detail_elev` is not recovered from the file.
- The exact accepted syntax for quoted values and comments has not been exhaustively tested.
- The `moon_sun_object`, `scale_bits` and `camouflage` keys are attested but their full
  value vocabularies are not mapped.
