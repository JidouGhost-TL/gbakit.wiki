> **[← Home](Home)** · **[Getting Started](Getting-Started)** · **[Common Data Formats](Common-Data-Formats)** · **[Architecture](Architecture)**

# GBA Text, Font, Scene, Map, Entity & Script Format Taxonomy

Clean-room technical survey of Game Boy Advance **Text & Font** architectures (Part A) and **Scene / Level / Map / Metatile / Entity / OAM / Script / Archive** binary formats (Part B), derived empirically from **1,698 unique eligible retail GBA header families** (**14.23 GB** of original ROMs) and **20 deep-dive iconic retail titles** spanning 16 major studios.

All ROM offsets, hex dumps, decoded strings, binary struct layouts, and corpus-wide prevalence counts in this document are verified directly against retail ROM bytes by [catalog_text_and_scene_formats.py](../scripts/catalog_text_and_scene_formats.py) and archived in [text-and-scene-taxonomy.json](../data/text-and-scene-taxonomy.json).

---

## 1. Corpus-Wide Prevalence Summary (1,698 Unique Retail Families)

Because the GBA executes directly from memory-mapped Cartridge ROM (`0x08000000`, XIP) without a mandatory filesystem (unlike Nintendo DS NitroFS), retail studios converged on a distinct set of binary idioms.

### 1.1 Text Encoding & Compression Prevalence

| Metric / Feature | Retail Families | % of 1,698 | Notes & Methodology |
|---|---:|---:|---|
| **Plain ASCII prose (uncompressed, ≥80 strings)** | **641** | **37.75%** | Dominant in Western titles (THQ, Activision, Ubisoft, WayForward, Vicarious Visions) and select Nintendo/Konami titles (*Minish Cap*, *Mario & Luigi*, *Castlevania: AoS*, *Advance Wars*) |
| **Shift-JIS Japanese runs (uncompressed, ≥25 runs)** | **285** | **16.78%** | Standard in Japanese RPGs/sims/visual novels; also appears as residual untranslated banks in localized ROMs (e.g., `AWRE`, `BE8E`) |
| **LZ77-compressed ASCII text blocks (`SWI 0x11/0x12`)** | **158** | **9.31%** | Verified via live decompression of `0x10`-prefixed streams containing prose (e.g., *Gyakuten Saiban 2/3*, *Mother 1+2*, *Castlevania: CotM*, *RPG Tsukuru Advance*) |
| **Custom 1-byte linear charmaps (non-ASCII base)** | **56** | **3.30%** | Includes Capcom Mega Man (`0x0B`/`0x25` & `0x5F`/`0x79`), Breath of Fire (`0x48`), Game Freak Gen 3 (`0xBB`/`0xD5`), Tactics Ogre (`0x00`/`0x1A`), Yoshi's Island (`0xD8`), Medabots (`0x1B`) |
| **Game Freak Gen 3 charmap cluster (`0xBB`='A', `0xFF`=END)** | **5** | **0.29%** | Exact match across `AXPE`, `BPEE`, `BPGE`, `BPRE`, **plus** Game Freak's *Drill Dozer* (`V49E`) |
| **Custom 16-bit Huffman trees (`right == 0xFFFF` leaves)** | **106** | **6.24%** | Signature of Intelligent Systems (*Fire Emblem*) and other Japanese RPG/simulation engines using custom canonical Huffman tables |
| **BIOS Decompression / Unpacking SWIs** | **3,083 / 3,091** | **99.74%** | Cross-referenced with `corpus-engine-signatures.json`; `SWI 0x10` (BitUnPack for 1bpp/2bpp fonts), `SWI 0x11/0x12` (LZ77), `SWI 0x13` (Huffman), `SWI 0x14/0x15` (RLE) |

> **Calibration Note on 16-bit / VWF Heuristics**: Naive regex scanning for UTF-16LE ASCII pairs (`[0x20..0x7A]\x00`) fires on 1,171/1,698 ROMs (68.96%) because uncompressed 16-bit GBA screenblock tilemaps (`tile_id < 0x80, palette = 0`) share the same alternating-zero byte pattern. Genuine 16-bit text encodings (such as `AMTE` *Metroid Fusion*, `A3UJ` *Mother 3*, `ASBJ` *Gyakuten Saiban*, and `BHGE` *Gunstar Super Heroes* UTF-16LE) must therefore be verified via relative-difference or code-table analysis rather than raw byte-pair density.

### 1.2 Scene, Pointer-Table & Archive Container Prevalence

| Structural Pattern | Retail Families | % of 1,698 | Total Detected Instances |
|---|---:|---:|---:|
| **Link-time ROM pointer tables (`0x08xxxxxx`, ≥32 entries)** | **1,649** | **97.11%** | **61,483** tables |
| **Large ROM pointer tables (`0x08xxxxxx`, ≥200 entries)** | **1,315** | **77.44%** | — |
| **Headerless relative `u32` offset TOCs (≥32 monotonic entries)** | **1,425** | **83.92%** | **95,950** tables |
| **Compact relative `u16` offset TOCs (≥24 entries, sampled)** | **1,020** | **60.07%** | — |
| **FourCC `GAX2` (Shin'en Audio/Engine)** | **150** | **8.83%** | Audio + engine signature |
| **FourCC `PACK` (packfile / credits)** | **72** | **4.24%** | e.g., `A9RE` (*Road Rash: Jailbreak*) packfile |
| **FourCC `TEXT` (text chunk / debug)** | **54** | **3.18%** | e.g., `A8TJ` (*RPG Tsukuru Advance*) |
| **FourCC `GBAMOD30` / `GBAMOD2.` (Logik State)** | **32** | **1.88%** | Tracker module container |
| **FourCC `RIFF` (IFF/RIFF asset/script/audio chunks)** | **12** | **0.71%** | e.g., `AJNE` (`RIFF`/`XGF `/`SPRT`), `A4NE` (`RIFF`/`SCR `/`CODE`), `AETE` (`RIFF`/`WAVE`) |
| **Studio Signature `WAYF` (`WAYFORWARD`)** | **7** | **0.41%** | WayForward engine block (`B3GE`, `AG4E`, `AQHE`, `ASZE`) |

### 1.3 Top Publishers by Primary Text Strategy

| Maker Code (Publisher) | Plain ASCII | Shift-JIS | LZ77 ASCII | Custom Huffman | Custom 1-Byte / Encoded |
|---|---:|---:|---:|---:|---:|
| `01` (Nintendo) | 24 | 10 | 13 | 11 | 61 (incl. 5 Gen 3) |
| `78` (THQ) | 95 | 1 | 1 | 16 | 13 |
| `A4` (Konami) | 37 | 35 | 7 | 4 | 17 |
| `52` (Activision) | 46 | 0 | 0 | 6 | 5 |
| `EB` (Atlus) | 4 | 3 | 4 | 6 | 5 |
| `B2` (Bandai) | 4 | 7 | 5 | 2 | 2 |

---

## 2. Part A — Text & Font Architectures

GBA hardware provides no native text mode or font ROM. Every title must render glyphs into BG tile VRAM (`0x06000000`) or OBJ tile VRAM (`0x06010000`) as 4bpp (32 bytes/8×8 tile) or 8bpp (64 bytes/8×8 tile) graphics. Across the corpus, retail games fall into four distinct text/font architectures.

### 2.1 Fixed-Width 8×8 / 8×16 Tilemap Fonts

The simplest and lowest-CPU approach maps character codes directly to VRAM tile indices in a BG screenblock (`SCR` entry = `char_code - base_offset + tile_base | (palette << 12)`):

1. **ASCII-Offset Tilemap Fonts**: Characters `0x20..0x7E` map linearly to tile indices `0..94`. Glyphs are stored in ROM as 1bpp (8 bytes/glyph, unpacked via `SWI 0x10 BitUnPack` to 4bpp VRAM) or 4bpp LZ77-compressed sheets (`SWI 0x11`). Standard in Western action/sports titles (`BH9E`, `AI2E`, `B3GE`) and HUD layers (`BHGE` @ `0x08C67F`, `ASOE` @ `0x682944`).
2. **Custom 1-Byte Linear Charmaps (`.tbl` Encoding)**: Very common in Japanese studios porting or sharing engines from GBC/SNES. Rather than ASCII (`'A'=0x41`), uppercase/lowercase/kana are packed contiguously starting at an arbitrary tile index so the renderer avoids subtraction or sparse gaps:
   - **Capcom Mega Man GBA Lineage**:
     - *Mega Man Battle Network* (`AREE`): `0x00=' '`, `0x5F='A'`, `0x79='a'`, inline script opcodes `0xE5..0xFF`. Verified at `0x6D0FC0`: `"The virus that<E5><0A>s<E8>causing all this<E8>should be close..."` (`0xE8`=newline, `0xEB`=wait, `0xEE <id>`=portrait).
     - *Mega Man Zero* (`AZCE`), *MMZ2* (`A62E`), *MMBN2* (`AE2E`), *MMBN3 Blue/White* (`A3XE`, `A6BE`), *Battle Chip Challenge* (`A89E`): `0x00=' '`, `0x0B='A'`, `0x25='a'`. Verified in `AZCE` @ `0x2BA77D`: `"Abort and escape mission<F0><E9><FF>Press A button to Escape<F0><E9><FF>"`.
   - **Capcom *Breath of Fire* (`ABFE`, `AB2E`) & *Shining Force* (`AF5E`)**: Linear custom base `'A'=0x48`.
   - **Quest / Atlus *Tactics Ogre: The Knight of Lodis* (`ATOE`)**: `0x00='A'`, `0x1A='a'`, `0x89=' '`, `0x88='\n'`, `0xFF=END`. Verified @ `0x74AEB0`: `"enough members to attack\n...Team formation complete...\n\n...Yes<FF>No<FF>"`.
   - **Natsume *Medabots* (`A8BE`, `A9BE`)**: Linear custom base `'A'=0x1B`.
   - **Nintendo *Super Mario Advance 3: Yoshi's Island* (`A3AE`)**: Linear custom base `'A'=0xD8`.
3. **16-Bit Custom & Shift-JIS Code Units**: Required when a single text bank mixes Latin, hiragana, katakana, and hundreds/thousands of kanji:
   - **Nintendo R&D1 *Metroid Fusion* (`AMTE`)**: 16-bit LE custom charmap (`0x0040=' '`, `0x0081='A'`, `0x00C1='a'`, `0xFE00=NL`, `0xFD00=page`, `0x81xx=color`). Verified @ `0x70E8F0` (Spanish bank): `"la<FE00><8103>vacuna metroide<8100><004E><FD00>Los Metroi"`.
   - **Brownie Brown / HAL *Mother 3* (`A3UJ`)**: 16-bit LE custom charmap (`0x00DC='A'`, verified @ `0xD2AED0`: `00E8 00EA 00EF 00E3 00E0 00ED` = `"MOTHER"`).
   - **Capcom *Gyakuten Saiban* (`ASBJ`)**: 16-bit LE unified script/character bytecode where values `< 0x0080` execute courtroom/portrait/BGM script commands and values `>= 0x0080` index a 16×16 1bpp/2bpp kanji+kana glyph sheet.
   - **Treasure *Gunstar Super Heroes* (`BHGE`)**: Dual encoding — plain ASCII HUD labels (`0x08C67F`: `"STAGE - AREA"`, `"SCORE"`) paired with **UTF-16LE** story/dialogue strings (`0x5827D4`: `"Gunstar..."`).

### 2.2 Variable-Width Fonts (VWF) & Software 4bpp VRAM Blitting

Because 240×160 GBA screens fit only 30 fixed 8-pixel columns, nearly all text-heavy RPGs, tactical RPGs, and visual novels implement a **software Variable-Width Font (VWF) renderer**:

1. **Glyph Storage**:
   - **1bpp** (1 bit per pixel: 16 bytes for an 8×16 glyph, 32 bytes for 16×16) — fastest to shift/mask and smallest in ROM (*Golden Sun*, *Zelda: Minish Cap*).
   - **2bpp** (2 bits per pixel: 0=transparent, 1=foreground, 2=drop-shadow/outline, 3=anti-alias/accent; 32 bytes for 8×16, 64 bytes for 16×16) — standard for high-legibility RPGs (*Pokémon Gen 3*, *Fire Emblem*, *FFTA*).
2. **Per-Glyph Width Table**: Either a flat `u8[N]` array indexed by character code, or embedded per-glyph inside a descriptor struct.
3. **Blitting Pipeline**: Maintain a pixel cursor `x_px`. For each character, read `w = width_table[ch]`, shift each 1bpp/2bpp glyph row across the `(x_px & 7)` sub-tile boundary into two adjacent 4bpp VRAM tile buffers (`tile[x_px >> 3]` and `tile[(x_px >> 3) + 1]`), map 1bpp/2bpp pixel values to 4bpp palette indices (e.g., `0→0, 1→fg, 2→shadow`), DMA-upload to BG VRAM, and advance `x_px += w`.

#### Verified VWF Binary Layouts

**A. Game Freak Pokémon Gen 3 (`BPEE` *Pokémon Emerald*, also `BPRE`, `BPGE`, `AXPE`, `V49E`)**
- **Charmap**: 1-byte proprietary (`0x00=' '`, `0x1B='é'`, `0xA1..0xAA='0'..'9'`, `0xBB..0xD4='A'..'Z'`, `0xD5..0xEE='a'..'z'`, `0xFA=scroll`, `0xFB=para`, `0xFC=ext control`, `0xFD=dynamic var`, `0xFE=newline`, `0xFF=END`).
- **Verified String** (`BPEE @ 0x1E881B`): `"PROF. BIRCH?\pOh! What an adorable POKéMON..."` (`0xCA 0xC9 0xC5 0x1B 0xC7 0xC9 0xC8`).
- **Verified VWF Width Table** (`BPEE @ 0x633B03`): Flat `u8[256]` array indexed directly by charmap byte:
  - `width[0x00]` (`' '`) = `3 px`
  - `width[0xA1..0xAA]` (`'0'..'9'`) = `[5, 5, 5, 4, 5, 5, 5, 5, 5, 5]`
  - `width[0xBB..0xC4]` (`'A'..'J'`) = `[5, 5, 5, 4, 4, 5, 4, 5, 5, 5]`
  - `width[0xD5..0xDE]` (`'a'..'j'`) = `[5, 5, 5, 3, 3, 3, 3, 3, 3, 3]`

**B. Intelligent Systems Fire Emblem (`BE8E` *Fire Emblem: The Sacred Stones*)**
- Uses a **256-entry hash-bucket pointer table** (`BE8E @ 0x58C76C`) to support both 1-byte ASCII and 2-byte Shift-JIS kanji via singly-linked glyph structs!
```rust
#[repr(C)]
pub struct FeGbaGlyph {
    pub next_glyph: u32,    // +0x00: 0x08xxxxxx pointer to next glyph in bucket (0 = end)
    pub second_byte: u8,    // +0x04: Shift-JIS trail byte (0x00 for 1-byte ASCII)
    pub width_px: u8,       // +0x05: Variable advance width in pixels (e.g., 'A'=4..6, 'a'=5)
    pub _pad: u16,          // +0x06: Alignment padding (0x0000)
    pub bitmap_2bpp: [u8; 64], // +0x08: 16x16 2bpp glyph bitmap (4 bytes/row * 16 rows)
}
```
- Verified in `BE8E @ 0x58C76C`: `'A'` (`0x41`) → `0x589D2C` (`next=0, id=0x00, width=4 px`), `'a'` (`0x61`) → `0x58A62C` (`next=0, id=0x00, width=5 px`).

**C. Camelot *Golden Sun* (`AGSE`)**
- 1bpp VWF glyph sheet + flat ASCII-indexed width table verified at `AGSE @ 0x0370B4`:
  - `' '` = `5 px`, `'A'..'J'` = `[6, 6, 6, 6, 6, 6, 6, 6, 4, 6]`, `'a'..'j'` = `[6, 6, 6, 6, 6, 5, 6, 6, 4, 4]`.

**D. Square Enix *Final Fantasy Tactics Advance* (`AFXE`)**
- 2bpp VWF glyph sheet + width table verified at `AFXE @ 0x98D318` (widths `2..8 px`: `[3, 6, 6, 3, 3, 3, 2, 2, 3, 3, 6, 4, 8, 8, 6, ...]`).

### 2.3 Compressed Text Architectures

Text-heavy RPGs (especially multi-language or 100,000+ word scripts) compress dialogue to fit within 8 MB or 16 MB cartridges:

1. **BIOS LZ77 (`SWI 0x11 / 0x12`, header byte `0x10`)**:
   - Observed in **158 / 1,698 (9.31%)** retail families for plain ASCII alone (plus many more for custom-charmap or Shift-JIS blocks). Entire dialogue scenes or per-map string banks are compressed as a single `0x10`-prefixed LZ77 stream and decompressed into EWRAM (`0x02000000`) on map load.
2. **Intelligent Systems Custom Canonical Huffman (`BE8E` *Fire Emblem: The Sacred Stones*)**:
   - Instead of BIOS `SWI 0x13` (which operates on 4-bit or 8-bit fixed symbols per block), Fire Emblem stores **one global static Huffman tree** in ROM and compresses every individual string independently as an LSB-first bitstream!
   - **Verified ROM Layout (`BE8E`)**:
     - Code literal pool (`0x0006DC`): `0x0815D488` (pointer to root pointer) and `0x0006E0`: `0x0815A72C` (tree base).
     - **Huffman Tree** (`0x15A72C..0x15D484`): **2,903 nodes**, each 4 bytes:
       ```rust
       #[repr(C)]
       pub struct FeHuffNode {
           pub left_or_sym: u16,  // Child node index (bit=0), OR decoded 8/16-bit symbol if right == 0xFFFF
           pub right_or_leaf: u16,// Child node index (bit=1), OR 0xFFFF sentinel for leaf node
       }
       ```
     - **Root Pointer** (`0x15D488`): `0x0815D484` (node index `2902`, children `(2900, 2901)`).
     - **String Pointer Table** (`0x15D488`, 3,404 entries): Monotonic `0x08xxxxxx` pointers (`0x0E8414..0x15D484`, avg 140.8 bytes/string).
     - **Live Clean-Room Decoded Examples (`BE8E`)**:
       - `text[0x020] @ 0x0E8519`: `"Level lost.\x1f"`
       - `text[0x212] @ 0x0E92FF`: `"3 years ago\x1f"`
       - `text[0x903] @ 0x0F4B36`: `"\r\x10+\x01\rBehold, the secret strike of\x01Frelia's pegasus knights!\x1f\x03\x01Triangle..."` (`0x01`=NL, `0x03`=wait, `0x10 0x2B`=portrait, `0x1F`=pause/end).
3. **Camelot 255-Tree Context (Bigram) Huffman (`AGSE` *Golden Sun*)**:
   - Achieves higher compression than order-0 Huffman by using a **separate Huffman tree for each preceding character** (order-1 Markov/context Huffman).
   - **Verified ROM Layout (`AGSE`)**: `0x029EE4` holds a **255-entry monotonic `0x08xxxxxx` pointer table** (`0x02A2E4..0x02DE4B`, avg 59.6 bytes per context tree). Given previous symbol `prev`, the decoder traverses `tree_table[prev]` to emit the next character.
4. **DTE / MTE Dictionary & Hybrid Compression (`AFXE` *FFTA*, `AREE` *MMBN*)**:
   - Control bytes or high-bit code units index common bigrams/words or trigger LZ77/Huffman bank decompression into EWRAM.

### 2.4 String Pointer Tables & Inline Control Codes

| Topology | Prevalence | Example Titles & Verified Offsets |
|---|---:|---|
| **Absolute `0x08xxxxxx` Pointer Table** | **97.11%** (general tables) | `BE8E @ 0x15D488` (3,404 ptrs), `A2CE @ 0x506B38` (2,895 ptrs), `A88E @ 0x3BBF5C` (707 ptrs), `AWRE @ 0x27D434` |
| **Relative `u32` Offset Table** | **83.92%** (general TOCs) | `BZME @ 0x9B1DEC` (`0x24494, 0x246FC, 0x24710...` → `"dant, Zelda...\nWelcome..."`) |
| **Relative `u16` Offset Table** | **60.07%** (sampled) | Per-room/per-scene compact dialogue archives (Capcom *MMBN*, *MMZ*, RPG map text banks) |

**Inline Control Codes Observed Across Retail ROMs**:
- **`BZME` (*Zelda: Minish Cap*)**: `0x00`=END, `0x0A`=newline, `0x06 0x00`=substitute player name (`"Link"`), `0x07 <u8>`=text color. Verified @ `0x9B2789`: `" not the end of Zelda\nand \x06\x00's adventures in Hyrule.\x00"`.
- **`A2CE` (*Castlevania: Aria of Sorrow*)**: 2-byte prefix `0x01 0x00` per string, inline control codes `0x03 <u8>` (portrait/speaker), `0x06` (pause/page), `0x07 <u8>` (highlight/event), terminated by `0x00 0x00`. Verified @ `0x0F1450`: `\x01\x00\x03\x01\x07\x02She's still unconscious.\x06\x05\x04\n\x00\x00`.
- **`AWRE` (*Advance Wars*)**: Plain ASCII with `0x0D`=newline, `0x0F 0x00`=end-of-box. Verified @ `0x28072C`: `"Welcome to Design Maps mode!\x0f\x00\x00\x00This is where you can\rdesign..."`.
- **`BPEE` (*Pokémon Emerald*)**: `0xFA`=scroll line, `0xFB`=clear box, `0xFC <subcmd> [args]`=color/speed/sound/pause, `0xFD <var_id>`=string buffer (`STR_VAR_1..3`, player/rival name), `0xFE`=newline, `0xFF`=END.

---

## 3. Part B — Scenes, Levels, Maps, Metatiles, Entities, OAM & Scripts

### 3.1 Map & Level Layering Architecture

GBA's PPU provides four hardware background layers (`BG0..BG3`, each backed by `32×32` to `64×64` 16-bit `SCR` entries of 8×8 tiles). Storing entire levels as raw 8×8 tilemaps is prohibitively large, so retail GBA games universally use **hierarchical metatile compression**:

```
8x8 Hardware Tiles (4bpp VRAM)
  └──► 16x16 Metatile (2x2 SCR u16s = 8 bytes, or 2 layers = 16 bytes)
         └──► [Optional] 32x32 / 96x96 Macro-Chunk (Sonic Advance, platformers)
                └──► Level / Room Grid (16-bit metatile IDs + collision/behavior attributes)
                       └──► Multi-Layer Parallax BGs (BG0 foreground, BG1/BG2 playfield, BG3 sky/backdrop)
```

#### Empirically Verified Map & Room Formats

**A. Game Freak *Pokémon Emerald* (`BPEE`) — 16×16 Two-Layer Metatile Overworld**
- **Hierarchy**: `MapGroups` (`0x485D60`) → `MapHeader` (28 bytes, e.g. `0x4824B8`) → `MapLayout` (`0x3E0524`) → `Tileset` (`0x3DF704` primary + `0x3DF71C` secondary).
```rust
#[repr(C)]
pub struct PkmnMapHeader {
    pub map_layout: u32,    // +0x00: 0x08xxxxxx -> PkmnMapLayout
    pub map_events: u32,    // +0x04: 0x08xxxxxx -> PkmnMapEvents
    pub map_scripts: u32,   // +0x08: 0x08xxxxxx -> MapScript header list
    pub connections: u32,   // +0x0C: 0x08xxxxxx -> Adjacent map connections (or 0)
    pub music_id: u16,      // +0x10
    pub layout_id: u16,     // +0x12
    pub region_sec_id: u8,  // +0x14
    pub cave: u8,           // +0x15
    pub weather: u8,        // +0x16
    pub map_type: u8,       // +0x17
    pub flags: u16,         // +0x18
    pub battle_scene: u8,   // +0x1A
    pub _pad: u8,           // +0x1B
}

#[repr(C)]
pub struct PkmnMapLayout {
    pub width: u32,             // +0x00: Width in 16x16 metatiles (verified: 30)
    pub height: u32,            // +0x04: Height in 16x16 metatiles (verified: 30)
    pub border_metatiles: u32,  // +0x08: 2x2 repeating border block (0x3DFE14)
    pub map_grid: u32,          // +0x0C: u16[width * height] (0x3DFE1C): bits 0..9=metatile_id, 10..11=collision, 12..15=elevation
    pub primary_tileset: u32,   // +0x10: Metatiles 0..511 (0x3DF704)
    pub secondary_tileset: u32, // +0x14: Metatiles 512..1023 (0x3DF71C)
}
```
- Each 16×16 metatile combines 8 `u16` SCR entries (4 bottom layer + 4 top layer = 16 bytes) plus a `u16` behavior/attribute word (tall grass, surf water, ledge jump, warp trigger, PC/signpost).

**B. Nintendo R&D1 *Metroid Fusion* (`AMTE`) — Multi-Layer RLE Room + Dedicated Clipdata Grid**
- **Verified Room Header** (`AMTE @ 0x3C2D00`, 60 bytes):
  - `tileset = 11`, room dimensions `34 × 14` metatiles.
  - Four independent RLE-compressed 16-bit metatile layer pointers:
    - `BG0` (`0x46FB93` — foreground/effects)
    - `BG1` (`0x46FA93` — main solid terrain)
    - `BG2` (`0x46F9D8` — background architecture)
    - `Clipdata` (`0x46F99C` — **dedicated collision & tile-behavior layer**: solid, slope, crumble block, bomb block, speed-booster block, water, door transition).
  - Decoupling `Clipdata` from visual `BG1` lets designers place hidden destructible blocks and slopes without duplicating visual metatiles.

**C. Intelligent Systems *Fire Emblem* (`BE8E`) & *Advance Wars* (`AWRE`) — Tactical Grid Maps**
- `BE8E` stores chapter assets (LZ77-compressed map grids, metatile ObjectSets, TileConfigs, palettes) in a master 254-entry pointer table at `0x9A2E00` (first entry `0x1C33CC` begins with BIOS LZ77 header `10 00 1E 00` → 7,680 bytes). Each metatile maps to a terrain-type ID (Plain, Forest, Fort, Mountain) that drives movement cost, defense, and avoid tables.
- `AWRE` uses a 3,079-entry asset/map/dialogue pointer table (`0x3AE4EC`) alongside compact terrain ID grids + pre-deployed unit lists.

**D. Dimps / Sega *Sonic Advance* (`ASOE`) — Chunked Metatile + Heightmap/Angle Collision**
- Level pointer table (`ASOE @ 0x0B7F4C`, 72 entries) indexes high-speed platformer stages built from 8×8 tiles → 12×12 (96×96 px) macro-chunks → stage layout grids, paired with **per-tile 8-pixel heightmaps and 8-bit surface angle tables** for 360° loop physics.

### 3.2 Entity, Actor & Object Spawn Tables

Retail GBA games store room/map actors as flat fixed-size C-struct arrays referenced by the room/map header:

1. **Compact 3-Byte Tuples — *Metroid Fusion* (`AMTE`)**:
   - Referenced from `RoomHeader + 0x20` (verified @ `0x46FB90`).
   - Each spawn entry is just **3 bytes**: `(y_tile: u8, x_tile: u8, slot_and_id: u8)`, terminated by `0xFF 0xFF 0xFF`. Sprite graphics/AI are pre-loaded via the room's SpriteSet ID, keeping per-room spawn tables tiny.
2. **Rich 24-Byte ObjectEvent Structs — *Pokémon Emerald* (`BPEE`)**:
   - `MapEvents` (`0x5261B8`) separates four distinct entity arrays: `9` ObjectEvents (`0x525FD0`), `6` WarpEvents (`0x5260A8`), `8` CoordEvents (step-on triggers), and `8` BgEvents (signposts/hidden items).
   - Verified `ObjectEvent` (`0x525FD0`, 24 bytes): `01 1a 00 00 10 00 12 00 03 02 11 00 00 00 00 00 fd c3 1d 08 d8 02 00 00`:
     ```rust
     #[repr(C)]
     pub struct PkmnObjectEvent {
         pub local_id: u8,        // +0x00: 0x01
         pub graphics_id: u8,     // +0x01: 0x1A (overworld sprite sheet)
         pub in_connection: u8,   // +0x02
         pub _pad: u8,            // +0x03
         pub x: i16,              // +0x04: 16 (metatile X)
         pub y: i16,              // +0x06: 18 (metatile Y)
         pub elevation: u8,       // +0x08: 3
         pub movement_type: u8,   // +0x09: 2 (wander/look around)
         pub movement_range: u8,  // +0x0A: 0x11 (x=1, y=1)
         pub _pad2: u8,           // +0x0B
         pub trainer_type: u16,   // +0x0C: 0
         pub sight_radius: u16,   // +0x0E: 0
         pub script_ptr: u32,     // +0x10: 0x081DC3FD (NPC interaction bytecode!)
         pub flag_id: u16,        // +0x14: 0x02D8 (visibility persistence flag)
         pub _pad3: u16,          // +0x16
     }
     ```

### 3.3 OAM Metasprite & Animation Frame Tables

Because GBA hardware OAM (`0x07000000`) supports 128 individual sprites up to 64×64 pixels, complex characters and bosses are assembled from **multi-OAM metasprites** driven by animation frame tables:

- **Frame Sequence Table (`A2CE` *Castlevania: Aria of Sorrow*, verified @ `0x638FB8`)**:
  - 1,077-entry `0x08xxxxxx` pointer table (`0x20C818..0x2589D8`).
  - Verified entry 0 (`0x20C818`): `0600 0100  00 03 0000  01 03 0000  02 03 0000  03 03 0000  02 03 0000  01 03 0000`
  - Layout: `[frame_count: u16, loop_flags: u16]` followed by `frame_count` 4-byte keyframes `{metasprite_id: u8, duration_frames: u8, flags: u16}` (here 6 frames of 3 ticks each: `0→1→2→3→2→1` ping-pong!).
- **Multi-OAM Assembly Structs**: Each `metasprite_id` indexes an array of `(rel_y: i8, rel_x: i8, attr0_shape: u16, attr1_size_flip: u16, attr2_tile_pal: u16)` tuples (typically 6 or 8 bytes per OAM piece) plus optional `hitbox`/`hurtbox` rectangles `(x1, y1, x2, y2)` and palette-swap indices.

### 3.4 Event, Dialogue & AI Script Bytecode VMs

Across RPGs, tactical RPGs, and visual novels, game logic is driven by compact **bytecode virtual machines** stored in ROM and interpreted frame-by-frame:

1. **Register/Flag Event VM — *Pokémon Emerald* (`BPEE`)**:
   - Verified NPC script bytecode @ `0x1DC3FD` (referenced directly from `ObjectEvent.script_ptr` at `0x525FE0`):
     `0F 00 37 C8 1D 08  09 02  02`
     - `0x0F 0x00 0x081DC837`: `loadword 0, 0x081DC837` (load dialogue string pointer into script bank 0)
     - `0x09 0x02`: `callstd 2` (invoke standard NPC `MSGBOX_NPC` lock/faceplayer/message/release routine)
     - `0x02`: `end` (terminate script execution)
   - Followed immediately at `0x1DC406` by movement-step bytecodes (`0x08`, `0x0A`, `0x09` = walk/face directions).
2. **Inline Dialogue + Cutscene VMs — *Mega Man Battle Network* (`AREE`) & *Castlevania: AoS* (`A2CE`)**:
   - Rather than separating script and text, control opcodes (`0xE5..0xFF` in `AREE`; `0x01..0x07` in `A2CE`) are interleaved directly in the text stream to change portraits, play SFX, branch on flags, and trigger shop/battle callbacks.
3. **Chunked Script Containers — *Harvest Moon: Friends of Mineral Town* (`A4NE`)**:
   - Verified @ `0x03EF48`: RIFF-tagged script bytecode chunk (`RIFF` / `SCR ` / `CODE`).

### 3.5 Studio Asset Archive & Packfile Containers

Empirical corpus-wide scanning proves that GBA studios used **three tiers of asset packaging**:

| Tier | Prevalence | Structure | Verified Corpus Examples |
|---|---:|---|---|
| **Tier 1: Link-Time XIP Pointer Tables** | **97.11%** (1,649 ROMs) | Compiler/linker emits `const void* table[]` of `0x08xxxxxx` ROM addresses; zero runtime filesystem overhead | `BE8E @ 0x9A2E00` (254 assets), `AGSE @ 0x320000` (Camelot master table, 974 assets), `AWRE @ 0x3AE4EC` (3,079 assets), `BPEE @ 0x485D60` |
| **Tier 2: Headerless Relative Offset TOCs** | **83.92%** (`u32`), **60.07%** (`u16`) | `[count?: u32] [off_0, off_1, ..., off_N]` relative to archive base; relocatable, supports per-entry compression flags in high bit | `B3GE @ 0x25154C` (WayForward 334-entry `u32` TOC, paired with `WAYFORWARD` block @ `0x24EAD4`), `BH9E @ 0x042138` (Vicarious Visions 68-entry `u32` TOC), `BZME @ 0x9B1DEC` |
| **Tier 3: FourCC-Tagged Packfiles & IFF/RIFF** | **~5%** (non-audio) | Explicit 4-byte ASCII magic + size/TOC header | `A9RE @ 0x101FBC` (`"PACK"` + monotonic `u32` offset table `0x1D34, 0x2122, 0x25B2...`), `AJNE @ 0x3D2000` (`RIFF` / `XGF ` / `LIST` / `SPRT` / `cdpt`), `A4NE @ 0x03EF48` (`RIFF` / `SCR ` / `CODE`) |

---

## 4. Deep-Dive Reference Matrix (20 Iconic Retail GBA Titles)

| Game Code | Title | Studio | Text Encoding & Compression | Font Architecture | Scene / Map / Script / Archive Highlights |
|---|---|---|---|---|---|
| `BPEE` | *Pokémon Emerald* | Game Freak | Custom 1-byte (`0xBB`='A', `0xD5`='a', `0xFF`=END); `0x1E881B` | 2bpp VWF + `u8[256]` width table (`0x633B03`) | `MapGroup` `0x485D60` → 28B `MapHeader` `0x4824B8` → `30×30` 16×16 metatiles + 24B `ObjectEvent` `0x525FD0` + bytecode VM `0x1DC3FD` |
| `BE8E` | *Fire Emblem: Sacred Stones* | Intelligent Systems | Custom canonical Huffman (2,903-node tree `0x15A72C`, root `0x15D484`, 3,404 ptrs `0x15D488`) | 2bpp VWF linked-list glyph structs (`0x58C76C`) | 254-entry chapter LZ77 asset table (`0x9A2E00`), tactical terrain grids, event script opcodes |
| `AGSE` | *Golden Sun* | Camelot | Custom 255-tree context/bigram Huffman (`0x029EE4`) | 1bpp VWF + ASCII width table (`0x0370B4`) | 974-entry master asset packfile (`0x320000`), LZ77 map layers + metatile blocks |
| `BZME` | *Zelda: The Minish Cap* | Flagship / Capcom | Plain ASCII + binary control codes (`0x06 0x00`=Link, `0x07`=color); `0x9B2789` | 1bpp/2bpp VWF | Relative `u32` string TOC (`0x9B1DEC`), multi-layer 16×16 metatile rooms, room entity/exit lists |
| `A88E` | *Mario & Luigi: Superstar Saga* | AlphaDream | Plain ASCII null-terminated strings in categorized ptr tables (`0x3BBF5C`, 707 entries) | VWF bitmap font | Multi-layer isometric/2D room maps, OAM metasprite anims, battle/event bytecode |
| `A3UJ` | *Mother 3* | Brownie Brown / HAL | 16-bit LE custom charmap (`0x00DC`='A'; `0xD2AED0`) | 1bpp/2bpp VWF Japanese+Latin | 16×16 metatile maps, OAM sprite tables, control-code dialogue VM |
| `AFXE` | *Final Fantasy Tactics Advance* | Square Enix | Compressed dialogue banks (LZ77 + custom dict/Huffman) | 2bpp VWF + width table (`0x98D318`) | 257-entry pointer tables (`0x0319A0`), isometric height/terrain grids, unit anim tables |
| `AMTE` | *Metroid Fusion* | Nintendo R&D1 | 16-bit LE custom charmap (`0x0081`='A', `0x00C1`='a'; `0x70E8F0`) + ASCII credits | 2bpp VWF + fixed HUD | 60B `RoomHeader` (`0x3C2D00`, `34×14`), RLE `BG0/BG1/BG2` + dedicated `Clipdata` (`0x46F99C`), 3B sprite tuples (`0x46FB90`) |
| `A2CE` | *Castlevania: Aria of Sorrow* | Konami KCE Tokyo | Plain ASCII + `0x01 0x00` header + inline opcodes `0x03..0x07`; 2,895 ptrs (`0x506B38`) | VWF bitmap font | 1,077-entry animation frame ptr table (`0x638FB8`), 4B keyframes `{id, dur, flags}`, 16×16 room maps |
| `AREE` | *Mega Man Battle Network* | Capcom | Custom 1-byte (`0x5F`='A', `0x79`='a'; `0x6D0FC0`) + inline VM opcodes `0xE5..0xFF` | 8×16 fixed-width 1bpp/2bpp | Relative `u16` per-map dialogue archives, isometric/overworld maps + warp triggers |
| `AZCE` | *Mega Man Zero* | Inti Creates / Capcom | Custom 1-byte (`0x0B`='A', `0x25`='a'; `0x2BA77D`) + `0xF0 0xE9 0xFF` controls | 8×16 / VWF bitmap font | 16×16 metatile stage maps + collision layer, entity spawns, multi-OAM metasprites |
| `ASBJ` | *Gyakuten Saiban* | Capcom | 16-bit LE unified script/kanji bytecode (`<0x80` = opcodes) | 16×16 1bpp/2bpp kanji sheet | 257-entry code/script ptr table (`0x11DC10`), court/portrait/cross-examination VM |
| `AWRE` | *Advance Wars* | Intelligent Systems | Plain ASCII (`0x0D`=NL, `0x0F`=END; `0x28072C`, ptr `0x27D434`) + residual SJIS | VWF bitmap font | 3,079-entry asset/map ptr table (`0x3AE4EC`), tactical terrain grids + unit lists |
| `ASOE` | *Sonic Advance* | Dimps / Sega | Tile-graphic UI + minimal ASCII zone labels (`0x682944`) | 4bpp tile/sprite HUD font | 72-entry level ptr table (`0x0B7F4C`), 96×96 chunked metatiles + heightmap/angle collision |
| `A7KE` | *Kirby: Nightmare in Dream Land* | HAL Laboratory | Tile-graphic / sprite font UI | 4bpp sprite/tile HUD font | BIOS LZ77 + HAL compressed 16×16 metatile/slope rooms, door/enemy spawn tables |
| `ATOE` | *Tactics Ogre: Knight of Lodis* | Quest / Atlus | Custom 1-byte (`0x00`='A', `0x1A`='a', `0x89`=' ', `0xFF`=END; `0x74AEB0`) | VWF bitmap font | Tactical isometric map grids, unit/class tables, event scripts |
| `B3GE` | *Sigma Star Saga* | WayForward | Plain ASCII dialogue | VWF / bitmap font | `WAYFORWARD` 32B signature (`0x24EAD4`) + 334-entry relative `u32` archive TOC (`0x25154C`) |
| `BH9E` | *Tony Hawk's American Sk8land* | Vicarious Visions | Plain ASCII strings | Bitmap / VWF font | 68-entry relative `u32` asset TOC (`0x042138`), hybrid 3D/2D scene containers |
| `AI2E` | *Iridion II* | Shin'en Multimedia | Multi-language plain ASCII (En/De/Fr/Es/It) | Fixed/VWF bitmap font | Shin'en packed assets + `GAX2` audio driver |
| `BHGE` | *Gunstar Super Heroes* | Treasure | Dual Plain ASCII HUD (`0x08C67F`) + **UTF-16LE** dialogue (`0x5827D4`) | 1bpp/2bpp VWF + HUD tiles | Multi-OAM boss metasprites, LZ77 stage layers & script tables |

---

## 5. Reproducibility

To regenerate [text-and-scene-taxonomy.json](../data/text-and-scene-taxonomy.json) against a read-only GBA corpus directory:

```bash
python3 scripts/catalog_text_and_scene_formats.py \
  --corpus-dir "$GBA_CORPUS_DIR" \
  --index-json data/reconciled-index.json \
  --out-json data/text-and-scene-taxonomy.json \
  --workers 8
```
