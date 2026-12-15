# GBA Text & Fonts Guide

> **[← Home](Home)** · **[Translation Starter Guide](Translation-Starter-Guide)** · **[Full Corpus Browser Entry](https://jidoughost-tl.github.io/gbakit/text-and-fonts.html)** · **[Getting Started](Getting-Started)** · **[Common Data Formats](Common-Data-Formats)** · **[Engine & SDK Communities](Engine-SDK-Communities)**

The Game Boy Advance PPU has **no hardware text mode, no built-in ASCII character generator, and no BIOS font ROM**. Every letter rendered on screen is drawn by game software into 4bpp (32 bytes/tile) or 8bpp (64 bytes/tile) BG tile VRAM (`0x06000000`) or OBJ sprite VRAM (`0x06010000`). Across **1,698 unique retail GBA header families**, studios converged on four text & font architectures.

---

## 1. The Four GBA Text & Font Architectures

### 1. Fixed-Width Tilemap Fonts (ASCII, Shift-JIS, Custom `.tbl`)
The fastest, lowest-CPU approach maps character codes directly onto VRAM tile indices in a BG screenblock (`tile_idx = char_code - base + tile_base | (pal << 12)`):
- **Plain ASCII (`0x20..0x7E`):** Observed as primary text in **602 families (35.5%)** — standard across Western publishers (THQ, Activision, Ubisoft, WayForward, Vicarious Visions) and HUD layers. Glyphs are stored as 1bpp ROM bitmaps unpacked via BIOS `SWI 0x10` (`BitUnPack`) or LZ77-compressed 4bpp tilesets (`SWI 0x11`).
- **Shift-JIS (Japanese):** Primary in **161 families (9.5%)** (with uncompressed Shift-JIS runs present in **285** families, including residual untranslated banks in localized ROMs).
- **Custom 1-Byte `.tbl` Charmaps:** Common in Japanese engines ported from GBC/SNES that pack letters contiguously from a non-ASCII base — e.g. Capcom's *Mega Man Battle Network* (`'A' = 0x5F`) & *Mega Man Zero* (`'A' = 0x0B`), Game Freak's Gen 3 charmap (`'A' = 0xBB`, `0xFF = END`), and Quest's *Tactics Ogre* (`'A' = 0x00`).

### 2. Variable-Width Fonts (VWF) & Software 4bpp Blitting
Because the 240×160 GBA screen fits only 30 fixed 8-pixel columns, text-heavy RPGs and adventure games implement a **software VWF blitter**:
- **Glyph Bitmaps:** Stored in ROM as **1bpp** (16 bytes for an 8×16 glyph — smallest and fastest, e.g. *Golden Sun*, *Minish Cap*) or **2bpp** (32–64 bytes per glyph for foreground + drop shadow + anti-aliasing, e.g. *Pokémon Gen 3*, *Fire Emblem*, *FFTA*).
- **Per-Glyph Width Tables:** Either a flat `u8[N]` table indexed by character code (e.g. *Pokémon Emerald* `BPEE @ 0x633B03`, *Golden Sun* `AGSE @ 0x0370B4`, *FFTA* `AFXE @ 0x98D318`) or an embedded width field inside a linked glyph struct (*Fire Emblem: The Sacred Stones* `BE8E @ 0x58C76C`).
- **Blitting Pipeline:** For each glyph, the CPU shifts 1bpp/2bpp rows across the `(x_px & 7)` sub-tile boundary into two adjacent 4bpp VRAM tiles, maps pixel bits to palette indices, DMAs to VRAM, and advances `x_px += width[ch]`.

### 3. Compressed Text (BIOS LZ77, Custom Huffman, Bigram Huffman)
Large RPG scripts compress dialogue banks to fit 8–16 MiB ROMs:
- **BIOS LZ77 (`SWI 0x11/0x12`, `0x10` header):** Verified uncompressed-on-load ASCII blocks in **158 families (9.3%)**; entire scene banks decompress into EWRAM (`0x02000000`) on map load.
- **Custom 16-Bit Canonical Huffman:** Detected in **106 families (6.2%)**. Intelligent Systems' *Fire Emblem* stores a single global 2,903-node `u16`-pair tree (`right == 0xFFFF` leaves) and compresses each string independently as an LSB-first bitstream.
- **Order-1 Context (Bigram) Huffman:** Camelot's *Golden Sun* (`AGSE @ 0x029EE4`) uses a 255-tree pointer table — one Huffman tree per preceding character — for higher compression than order-0 Huffman.

### 4. 16-Bit Custom & UTF-16LE Encodings
Used when a single bank mixes Latin, hiragana, katakana, kanji, and inline script opcodes:
- ***Metroid Fusion* (`AMTE`):** 16-bit LE custom charmap (`0x0040 = ' '`, `0x0081 = 'A'`, `0x00C1 = 'a'`, `0xFE00 = NL`, `0x81xx = color`).
- ***Mother 3* (`A3UJ`):** 16-bit LE custom charmap (`0x00DC = 'A'`) unifying Japanese kana/kanji and Latin glyphs.
- ***Gyakuten Saiban* (`ASBJ`):** 16-bit LE unified courtroom script + 16×16 kanji index bytecode.
- ***Gunstar Super Heroes* (`BHGE`):** Dual encoding — plain ASCII HUD labels (`0x08C67F`) paired with **UTF-16LE** story dialogue (`0x5827D4`).

---

## 2. Studio & Company Text / Font Lineage

Derived from our 1,698-family corpus taxonomy and 20 verified retail deep dives (every matched game page now carries its own **Text, Fonts & Scene Data** section):

| Studio / Company | Representative Titles | Primary Encoding & Compression | Font / VWF & Scene Packaging |
| --- | --- | --- | --- |
| **Game Freak** | [Pokémon Emerald](Pokemon-Emerald-Version) (`BPEE`), *FireRed/LeafGreen*, *Drill Dozer* (`V49E`) | Custom 1-byte Gen 3 charmap (`'A' = 0xBB`, `0xFF = END`) | 2bpp VWF + flat `u8[256]` width table (`0x633B03`); map group pointer tables + bytecode script VM |
| **Intelligent Systems** | [Fire Emblem: Sacred Stones](Fire-Emblem-The-Sacred-Stones-BE8E) (`BE8E`), [Advance Wars](Advance-Wars) (`AWRE`) | Custom 16-bit canonical Huffman (*FE*) · Plain ASCII + residual Shift-JIS (*AW*) | 256-bucket linked 16×16 2bpp VWF structs (*FE* `0x58C76C`); 3,000+ entry `0x08xxxxxx` pointer tables |
| **Camelot** | [Golden Sun](Golden-Sun) (`AGSE`) | 255-tree order-1 bigram/context Huffman (`0x029EE4`) | 1bpp VWF + flat ASCII width table (`0x0370B4`); 974-entry master asset pack (`0x320000`) |
| **Capcom / Flagship / Inti Creates** | [Zelda: Minish Cap](Legend-of-Zelda-The-The-Minish-Cap) (`BZME`), [Mega Man Battle Network](Megaman-Battle-Network) (`AREE`), [Mega Man Zero](Megaman-Zero-AZCE) (`AZCE`), [Gyakuten Saiban](Gyakuten-Saiban) (`ASBJ`) | Plain ASCII + binary control codes (*Minish Cap*) · Custom 1-byte `.tbl` (`0x5F`/`0x0B`) + inline VM (*MMBN/MMZ*) · 16-bit script/kanji (*GS*) | 1bpp/2bpp VWF & 16×16 kanji sheets; relative `u32` string tables (`0x9B1DEC`) & pointer tables |
| **Nintendo R&D1 / AlphaDream / HAL** | [Metroid Fusion](Metroid-Fusion) (`AMTE`), [Mario & Luigi: Superstar Saga](Mario-and-Luigi-Superstar-Saga) (`A88E`), [Mother 3](Mother-3) (`A3UJ`), [Kirby: Nightmare in Dream Land](Kirby-Nightmare-in-Dream-Land) (`A7KE`) | 16-bit LE custom charmap (*Metroid*, *Mother 3*) · Plain ASCII (*M&L*) · Tile-graphic UI (*Kirby*) | 60-byte room headers + RLE/LZ77 layers (*Metroid*); categorized `0x08xxxxxx` pointer tables |
| **Konami KCE** | [Castlevania: Aria of Sorrow](Castlevania-Aria-of-Sorrow) (`A2CE`), *Boktai* | Plain ASCII (`0x01 0x00` prefix + `0x03..0x07` control codes) · Shift-JIS | 2,895-entry string pointer table (`0x506B38`) & 1,077-entry animation frame table (`0x638FB8`) |
| **Square Enix / Quest** | [Final Fantasy Tactics Advance](Final-Fantasy-Tactics-Advance) (`AFXE`), [Tactics Ogre](Tactics-Ogre-The-Knight-of-Lodis) (`ATOE`) | BIOS LZ77 + dictionary/Huffman (*FFTA*) · Custom 1-byte charmap `'A' = 0x00` (*Tactics Ogre*) | 2bpp VWF + width table (`0x98D318`); large `0x08xxxxxx` ROM pointer tables |
| **WayForward** | [Sigma Star Saga](Sigma-Star-Saga) (`B3GE`) | Plain ASCII null-terminated dialogue | Relative `u32` archive TOCs (`0x25154C`, 334 entries) + `WAYF` engine signature |
| **Vicarious Visions** | [Tony Hawk's American Sk8land](Tony-Hawks-American-Sk8land) (`BH9E`) | Plain ASCII strings | Relative `u32` packed asset TOCs (`0x042138`, 68 entries) |
| **Treasure / Shin'en / Dimps** | [Gunstar Super Heroes](Gunstar-Super-Heroes) (`BHGE`), [Iridion II](Iridion-II) (`AI2E`), [Sonic Advance](Sonic-Advance) (`ASOE`) | Dual ASCII HUD + UTF-16LE dialogue (*GSH*) · Multi-language ASCII (*Iridion II*) · Tile UI (*Sonic*) | `GAX2` engine blocks (150 families); 72-entry level pointer tables (`0x0B7F4C`) |

### Top Publishers by Primary Text Strategy (1,698 Families)

| Publisher (Maker Code) | Plain ASCII | Shift-JIS | LZ77 ASCII | Custom Huffman | 16-bit / UTF-16LE | Custom / Compressed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 78 (THQ) | 95 | 1 | 1 | 16 | 26 | 13 |
| A4 (Konami) | 37 | 35 | 7 | 4 | 39 | 17 |
| 01 (Nintendo) | 24 | 10 | 13 | 11 | 18 | 61 |
| 52 (Activision) | 46 | 0 | 0 | 6 | 7 | 5 |
| 41 (Ubisoft) | 42 | 2 | 2 | 1 | 13 | 3 |
| 70 (Infogrames / Atari) | 31 | 1 | 1 | 1 | 17 | 7 |
| 20 (Destination Software) | 24 | 2 | 0 | 5 | 13 | 10 |
| 69 (Other) | 24 | 0 | 0 | 0 | 22 | 2 |

> **Scene & Archive Packaging across 1,698 Families:** **1,649** families (97.1%) use link-time `0x08xxxxxx` ROM pointer tables (`61,483` tables total), and **1,425** (83.9%) use headerless relative `u32` offset TOCs (`95,950` tables). See **[Engine & SDK Communities](Engine-SDK-Communities)** for per-engine rollups.

---

## 3. Working with GBA Text & Fonts in `gbakit`

`gbakit text` (`gba-text` crate) provides `.tbl` charmap decoding/encoding, pointer-table scanning, capacity-checked ROM string write-back (in-place or relocated into `0xFF` free space with automatic pointer patching), and 1bpp/2bpp VWF font sheet dumping and replacement:

```bash
# List all 8 built-in charmaps (ascii, pokemon-gen3-en, shift-jis, capcom-megaman-en, breath-of-fire-en, tactics-ogre-en, metroid-fusion-en, utf16-le) or load any custom .tbl:
gbakit text tables [--json]

# Scan a ROM for string pointer tables matching a charmap:
gbakit text scan path/to/game.gba --table pokemon-gen3-en --min-entries 10 [--json]

# Extract a string at a known ROM offset:
gbakit text extract path/to/game.gba --offset 0x1C582D --table pokemon-gen3-en

# Replace a string in-place or relocate into 0xFF free space and patch all ROM pointers:
gbakit text replace path/to/game.gba --offset 0x1C582D --table pokemon-gen3-en \
  --text "Custom GBA text!" --allow-relocate -o modded.gba [--json]

# Dump or re-inject 1bpp / 2bpp bitmap & VWF font sheets as PNG/PPM:
gbakit text font-dump    path/to/game.gba --offset 0x200000 --count 128 --width 8 --height 16 --bpp 2 -o font.png
gbakit text font-replace path/to/game.gba --offset 0x200000 --image font.png --count 128 --width 8 --height 16 --bpp 2 -o modded.gba
```

For an end-to-end fan-translation recipe combining `gbakit text`, `gbakit assets tile-usage`, `gbakit assets replace-batch`, `gbakit ppu split`, and IPS/BPS patch export, see the **[Translation Starter Guide](Translation-Starter-Guide)**.

*Updated 2026-12-15*
