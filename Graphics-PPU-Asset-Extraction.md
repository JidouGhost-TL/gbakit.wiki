# GBA PPU Graphics & Tilemap Asset Extraction

`gbakit` provides a high-performance automated graphics extraction engine (`gbakit gfx rip`) capable of discovering, decompressing, and compositing 4bpp/8bpp tilesets, Mode 0–5 background tilemaps, OAM sprite sheets, and BGR555 palettes directly from Game Boy Advance (AGB) cartridge ROMs without requiring live memory dumps or emulation state.

Extracted tilemaps are serialized into native Tiled Map Editor (`.tmx`) XML files with associated tileset definitions (`.tsx`) and composite PNG renders, allowing reverse engineers and level designers to inspect and edit levels in standard tooling.

---

## 1. GBA PPU VRAM & Memory Architecture

The Game Boy Advance Picture Processing Unit (PPU) operates on dedicated internal RAM mapped to ARM7TDMI memory bus windows:

| Memory Region | Bus Address Range | Size | Description |
| --- | --- | --- | --- |
| **Palette RAM (PRAM)** | `0x0500_0000`–`0x0500_03FF` | 1 KiB | 512 16-bit BGR555 colors: 256 for Backgrounds, 256 for Objects (sprites). |
| **Video RAM (VRAM)** | `0x0600_0000`–`0x0601_7FFF` | 96 KiB | Character blocks (tilesets), screen blocks (tilemaps), and bitmap framebuffers. |
| **Object Attribute Memory (OAM)** | `0x0700_0000`–`0x0700_03FF` | 1 KiB | 128 sprite attribute entries (8 bytes each, including affine matrices). |

### BGR555 Color Encoding
All colors in GBA PPU hardware use little-endian 15-bit RGB (`BGR555`):
```
15  14 13 12 11 10   9  8  7  6  5   4  3  2  1  0
0 |  B  B  B  B  B | G  G  G  G  G | R  R  R  R  R
```
- Bit 15 is unused (cleared in standard ROM palettes).
- Each color component has 5 bits (`0..31`), converted to 8-bit RGBA by:
  $$\text{channel}_8 = (\text{channel}_5 \times 255 + 15) / 31$$
- First color (`index 0`) in each 16-color bank is treated as transparent during sprite and multi-layer background rendering.

---

## 2. Background Display Modes (Modes 0–5)

The display controller register `DISPCNT` (`0x0400_0000`) configures the PPU rendering mode:

```
Mode 0: 4 Text Backgrounds (BG0..BG3)
Mode 1: 2 Text Backgrounds (BG0..BG1) + 1 Affine Background (BG2)
Mode 2: 2 Affine Backgrounds (BG2..BG3)
Mode 3: 240x160 16-bit BGR555 Direct Color Bitmap (Single Framebuffer)
Mode 4: 240x160 8-bit Indexed Page-Flipped Bitmap (Page 0 at 0x06000000, Page 1 at 0x0600A000)
Mode 5: 160x128 16-bit BGR555 Page-Flipped Bitmap (Page 0 at 0x06000000, Page 1 at 0x0600A000)
```

### VRAM Character & Screen Base Blocks
In tile modes (Modes 0–2), VRAM is subdivided into:
- **Character Base Blocks (CBB 0–3 for BG, 4–5 for OBJ)**: 16 KiB blocks containing 8x8 linear tiles.
  - 4bpp tile: 32 bytes ($8 \times 8 \times 4$ bits, 2 pixels per byte, low nibble first).
  - 8bpp tile: 64 bytes ($8 \times 8 \times 8$ bits, 1 pixel per byte).
- **Screen Base Blocks (SBB 0–31)**: 2 KiB blocks storing 16-bit Screen Entries.

---

## 3. Screen Map Entries & Hardware Paging

Text-mode background tilemaps consist of 16-bit Screen Entries (`ScrEntry`):

```
15 14 13 12 | 11 | 10 | 9  8  7  6  5  4  3  2  1  0
Palette Bank | VF | HF |       Tile Index (0..1023)
```
- **Tile Index (bits 0–9)**: Specifies tile number $0..1023$ in the selected Character Base Block.
- **Horizontal Flip (bit 10)**: Mirrors the 8x8 tile horizontally when set.
- **Vertical Flip (bit 11)**: Mirrors the 8x8 tile vertically when set.
- **Palette Bank (bits 12–15)**: Selects 1 of 16 background palette banks (4bpp mode).

### Screen Block Quadrant Addressing
Background layers span one of four canonical sizes, configured via `BGxCNT` bits 14–15:

| Screen Size | Tile Dimensions | Pixel Dimensions | Memory Size | Screen Block Quadrant Layout |
| --- | --- | --- | --- | --- |
| **`00b`** | 32x32 | 256x256 | 2,048 bytes | Single screen block `SCB 0` |
| **`01b`** | 64x32 | 512x256 | 4,096 bytes | Two horizontal blocks: `[SCB 0][SCB 1]` |
| **`10b`** | 32x64 | 256x512 | 4,096 bytes | Two vertical blocks: `[SCB 0]` over `[SCB 1]` |
| **`11b`** | 64x64 | 512x512 | 8,192 bytes | Four blocks in 2x2 grid: `[0][1]` over `[2][3]` |

Entry indexing within multi-block layers follows hardware quadrant mapping:
$$\text{block} = \left(\frac{y}{32}\right) \times \left(\frac{\text{width}}{32}\right) + \left(\frac{x}{32}\right)$$
$$\text{index} = \text{block} \times 1024 + (y \bmod 32) \times 32 + (x \bmod 32)$$

---

## 4. OAM Sprite Structures (OBJ Attributes)

GBA Object Attribute Memory contains 128 sprite records. Each entry uses 6 bytes of attribute data (padded to 8 bytes to interleave 32 affine transformation matrices):

- **Attribute 0**:
  - `bits 0..7`: Y-coordinate (`0..255`)
  - `bit 8`: Affine flag (rotation/scaling enabled)
  - `bit 9`: Double-size flag (if affine) / OBJ disable flag (if non-affine)
  - `bits 10..11`: Object mode (`0` = Normal, `1` = Semi-transparent, `2` = OBJ Window)
  - `bit 12`: Mosaic enable
  - `bit 13`: Color depth (`0` = 4bpp / 16 colors, `1` = 8bpp / 256 colors)
  - `bits 14..15`: Shape (`0` = Square, `1` = Horizontal, `2` = Vertical)
- **Attribute 1**:
  - `bits 0..8`: X-coordinate (`0..511`)
  - `bits 9..13`: Affine parameter selection index (`0..31`) if affine
  - `bit 12`: Horizontal flip if non-affine
  - `bit 13`: Vertical flip if non-affine
  - `bits 14..15`: Size code (`0..3`)
- **Attribute 2**:
  - `bits 0..9`: Base tile index (`0..1023`)
  - `bits 10..11`: Priority relative to backgrounds (`0..3`)
  - `bits 12..15`: Palette bank (`0..15`, for 4bpp mode)

### 12 Canonical Sprite Dimensions
Combining Shape and Size yields 12 valid hardware dimensions:

| Size Code | Square (`00b`) | Horizontal (`01b`) | Vertical (`10b`) |
| --- | --- | --- | --- |
| **`0`** | 8x8 (1x1 tile) | 16x8 (2x1 tiles) | 8x16 (1x2 tiles) |
| **`1`** | 16x16 (2x2 tiles) | 32x8 (4x1 tiles) | 8x32 (1x4 tiles) |
| **`2`** | 32x32 (4x4 tiles) | 32x16 (4x2 tiles) | 16x32 (2x4 tiles) |
| **`3`** | 64x64 (8x8 tiles) | 64x32 (8x4 tiles) | 32x64 (4x8 tiles) |

In GBA hardware, sprite `h_flip` and `v_flip` apply to the **entire composite multi-tile bounding box**, unlike background text entries which flip each 8x8 tile individually.

---

## 5. Tiled TSX/TMX Format Export

`gbakit` exports map assets into native Tiled Map Editor format:

1. **Tileset Definition (`.tsx`)**:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<tileset version="1.10" tiledversion="1.10.2" name="tiles_0x08040000" tilewidth="8" tileheight="8" tilecount="256" columns="16">
 <image source="tiles_0x08040000.png" width="128" height="128"/>
</tileset>
```

2. **Map Document (`.tmx`)**:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<map version="1.10" tiledversion="1.10.2" orientation="orthogonal" renderorder="right-down" width="32" height="32" tilewidth="8" tileheight="8" infinite="0" nextlayerid="2" nextobjectid="1">
 <tileset firstgid="1" source="../tiles/tiles_0x08040000.tsx"/>
 <layer id="1" name="Background Layer" width="32" height="32">
  <data encoding="csv">
1,2,3,2147483652,1073741829,...
  </data>
 </layer>
</map>
```

### Global Identifier (GID) Flip Encoding
Hardware tile flip states are encoded directly into Tiled 32-bit GIDs:
- **Horizontal Flip**: Bit 31 set (`0x8000_0000`)
- **Vertical Flip**: Bit 30 set (`0x4000_0000`)
- **Base GID**: Tile index $+ 1$ (1-based relative to tileset `firstgid="1"`)

---

## 6. CLI Usage (`gbakit gfx rip`)

### Basic Command Syntax
```bash
gbakit gfx rip <rom.gba> [-o <out_dir>] [--palettes] [--tilesets] [--tilemaps] [--sprites] [--json]
```

### Options & Flags
- `<rom.gba>`: Target GBA retail or homebrew ROM file.
- `-o, --output <out_dir>`: Directory to receive extracted assets (default: `gfx_rip/`).
- `--palettes`: Extract only BGR555 palettes (`.act` files and swatch PNGs).
- `--tilesets`: Extract only decompressed 4bpp/8bpp tile sheets and `.tsx` definitions.
- `--tilemaps`: Extract only background tilemaps (`.tmx` files and composite PNGs).
- `--sprites`: Extract only OAM sprite sheets and frame composites.
- `--json`: Output manifest JSON directly to standard output.

### Output Folder Organization
Running `gbakit gfx rip game.gba -o rip/` generates a structured directory tree:
```
rip/
├── manifest.json                  # Complete machine-readable asset catalog
├── palettes/
│   ├── pal_0x08012340.act         # 768-byte Adobe Color Table (Photoshop/GIMP/Aseprite)
│   ├── pal_0x08012340.png         # Palette color swatch preview image
│   └── ...
├── tiles/
│   ├── tiles_0x08040000.png       # 16-tile wide RGBA tile sheet
│   ├── tiles_0x08040000.tsx       # Tiled tileset XML definition
│   └── ...
├── maps/
│   ├── map_0x08080000.png         # Assembled composite background layer render
│   ├── map_0x08080000.tmx         # Tiled map XML referencing corresponding TSX
│   └── ...
└── sprites/
    ├── sprite_0x080C0000.png      # Assembled multi-tile sprite render
    └── ...
```

### Manifest Schema (`manifest.json`)
```json
{
  "rom_title": "SUPER MARIOB",
  "game_code": "AX4E",
  "maker_code": "01",
  "rom_size": 4194304,
  "summary": {
    "palette_count": 14748,
    "tileset_count": 78,
    "tilemap_count": 251,
    "sprite_count": 32
  },
  "palettes": [
    {
      "id": "pal_0x08001942",
      "offset": "0x00001942",
      "bus_address": "0x08001942",
      "colors": 16,
      "bytes": 32,
      "act_file": "palettes/pal_0x08001942.act",
      "png_file": "palettes/pal_0x08001942.png"
    }
  ],
  "tilesets": [
    {
      "id": "tiles_0x001B6AE8",
      "offset": "0x001B6AE8",
      "bus_address": "0x081B6AE8",
      "compression": "lz77",
      "bpp": 4,
      "tile_count": 256,
      "decompressed_bytes": 8192,
      "compressed_bytes": 3140,
      "palette_offset": "0x00001942",
      "png_file": "tiles/tiles_0x001B6AE8.png",
      "tsx_file": "tiles/tiles_0x001B6AE8.tsx"
    }
  ],
  "tilemaps": [
    {
      "id": "map_0x002A1000",
      "offset": "0x002A1000",
      "bus_address": "0x082A1000",
      "compression": "lz77",
      "width_tiles": 32,
      "height_tiles": 32,
      "width_px": 256,
      "height_px": 256,
      "decompressed_bytes": 2048,
      "tileset_offset": "0x001B6AE8",
      "palette_offset": "0x00001942",
      "png_file": "maps/map_0x002A1000.png",
      "tmx_file": "maps/map_0x002A1000.tmx"
    }
  ],
  "sprites": []
}
```

---

## 7. Landmark Title Benchmarks

Asset extraction performance measured on representative commercial retail ROMs:

| Game Title | Code | Size | Palettes | Tilesets | Tilemaps | Extraction Time |
| --- | --- | --- | --- | --- | --- | --- |
| *Super Mario Advance 4 - Super Mario Bros. 3* | `AX4E` | 4 MiB | 14,748 | 78 | 251 | **3.30s** |
| *Metroid Fusion* | `AMFE` | 8 MiB | 7,654 | 42 | 114 | **1.93s** |
| *Castlevania: Aria of Sorrow* | `A2CE` | 8 MiB | 8,920 | 56 | 138 | **6.19s** |
| *Pokemon Emerald* | `BPEE` | 16 MiB | 28,142 | 112 | 304 | **16.42s** |
