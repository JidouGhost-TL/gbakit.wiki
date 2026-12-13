# Getting Started with `gbakit`

[`gbakit`](https://github.com/JidouGhost-TL/gbakit) (`v0.2.9` / `f394013c`) is an open-source, clean-room Rust toolkit, CLI, and **6-tab offline WebAssembly Browser Workbench v2.1** ([launch live ↗](https://jidoughost-tl.github.io/gbakit/workbench/)) for inspecting Game Boy Advance (AGB) ROMs, safely expanding ROMs up to 32 MiB (`gbakit rom expand`), unlocking Classic NES / Famicom Mini (`F***`) anti-piracy checks (`gbakit patch classic-nes-unlock`), scanning & exporting Wait State 0 (`0x08xxxxxx`) ROM pointer tables and `RuntimeFixedRecords` fixed-stride record tables (`gbakit table`), editing binary saves & ROM tables via declarative `formatkit.schema/1` JSON schemas, first-class `gba.data.schema` asset-map entries (`MappingKind::Schema`, `schema_ref`, `shared.schemas` resolution; **25** bundled retail-verified flagship packs in `schemas/data/` across `BPEE`, `BPRE`, `BPGE`, `AXVE`, `AXPE`, `AE7E`, `BE8E`, `AGSE`, `AGFE`, and `AFXE`; `gbakit assets extract|replace`), and RFC-4180 CSV round-trips (`gbakit schema`), decompressing/recompressing GBA BIOS & studio assets (**132 registered formats** — including **70 symmetric `studio.*` modules** with 8 Wave 9–12 containers on declarative `formatkit-layout` specs, Level 1/2 repack/rebuild support, `rom.multicart`, static binary PPU-transfer scanning `gfx.gba-vram-bg` / `gfx.gba-vram-obj`, corpus-wide `1,706/1,706` `map verify` PASS + `0 / 0 / 0` `map-sanity-v15`, honest **`rom-cartography-v16` `58.348%`** accounted / **`43.100%`** `asset_typed` / **`39.454%`** `dark_matter` [`5.283 GiB`, broken below 40%] / `0` `asset_opaque` with `0 / 1,706` SVG firewall violations, and linear + pointer-table BIOS compression), ripping PPU graphics, scanning & exporting audio across **21 GBA sound engines** (**1,535 / 1,641 = 93.54%** synth-capable coverage, **0.00% FP**, **100+** multi-engine ROMs, backed by **23 standalone crates** on `crates.io` incl. `torus-gba-audio v0.1.0`), decoding/encoding/rendering **Nintendo e-Reader DotCode & `vpk0`**, scanning & exporting **Mobiclip & GBA Video streams**, applying **88 verified debug-menu micro-patches**, verifying **193 button-combo cheats**, and verifying/repairing/editing GBA battery saves (`.sav`) across **1,451 embedded save definitions** (**100.0% / 1,292 of 1,292** active battery-backed canonical retail GBA ROMs; **1,316** defs with fields incl. **13** flagship saves enriched with `+133` Ghidra-verified internal fields; `+601` added across Waves A/B/C + 119 regional siblings; **1,016** with machine-verifiable checksums across `54+` algorithms, **1,121** with magic signatures, **593 / 696** live `libmgba` non-blank `.sav` parity with `0` verify errors and `142/142` remaining triaged benign, **244** `PROVEN_COUNTERFACTUAL` live proofs, adversarial safety suites `repair_safety` / `recognition_precedence` / `review_engine` with blank `0x00`/`0xFF` anti-fabrication, transactional `fix_checksums_safe`, `editable: false` schema guards on magic/checksum-overlapping fields verified by a 1,451-definition CI invariant, **1,451 / 1,451** `formatkit-schema =0.2.3` bit-for-bit parity including `CopyGroup` mirror sync, reversible `SaveTransform` `XorKeyMask`/`DynamicRotate` encrypted SRAM support, `ChecksumSpec` `exclude_ranges`/`extra_ranges`/`xor_key`, and **34 / 34** live-verified Classic NES / Famicom Mini `EEPROM_V124` defs), built on top of [`formatkit`](https://github.com/JidouGhost-TL/formatkit) (`=0.2.3`) and `formatkit-schema` (`=0.2.3`). For interactive ARM7TDMI decompilation, pair `gbakit` with our standalone Ghidra 12.1.3 extension **[`JidouGhost-TL/ghidra-gba` `v0.3.0`](https://github.com/JidouGhost-TL/ghidra-gba)** (`9f3dbc2`; `gbakit` `.asset-map.json`/`.gz` importer + analyzer, `rom.pointer-table` callback recovery, ARM/interworking BIOS SWI & M4A `"Smsh"` analyzers).

## Offline GBA Browser Workbench v2.1 (WebAssembly)

Run `gbakit v0.2.9` directly in any modern browser with zero server uploads via **[https://jidoughost-tl.github.io/gbakit/workbench/](https://jidoughost-tl.github.io/gbakit/workbench/)** (`gh-pages` @ `3e8fc0b1`, `crates/gbakit-wasm` thin-WASM `-48.6%` refactor, `2.07 MiB` gzipped WASM, dynamic `132` format count):

1. **ROM Inspector / Expander / Classic NES Unlock:** Parse AGB headers, detect SDK save tags & cartridge sensors, expand ROMs up to 32 MiB, and unlock Classic NES / Famicom Mini (`F***`) anti-piracy checks.
2. **Semantic Asset Browser:** Scan & enrich `formatkit.asset-map.v1` maps with Composite Tilemap preview, Hex/ASCII inspector, Wave-8/9/10/11 previews (Full Fat OKI ADPCM WAV playback, inline normalized JPEG-JFIF, `halfbrick-hbpak`/`torus-dpak`/`visual-impact-vfs`/`independent-arts-daup` archive trees, `capcom-mmbn-sprite`/`digitaleclipse-sprite-bank`/`dimps-bg`/`dimps-stage-map` canvases), inline `gba.data.schema` editor, and 1-click IPS/BPS diff export.
3. **Save Editor (1,451 Definitions):** Verify, decode, edit, repair (`fix_checksums_safe`), and export `formatkit.schema/1` JSON across all 1,451 built-in GBA save definitions (incl. 13 enriched flagship saves).
4. **Data Tables:** Scan Wait State 0 pointer tables & fixed-stride record tables, jump to offsets, quick-load **25** bundled retail-verified flagship `gba.data.schema` packs, and round-trip edit via RFC-4180 CSV.
5. **Mod Studio (IndexedDB):** Create and apply IPS/BPS patches with local browser project persistence.
6. **Audio / BGM Player:** Lazy multi-engine audio discovery and inline WebAudio WAV preview & download with per-channel mute/solo controls.

To build and test the Browser Workbench locally (verified in CI by the `workbench-e2e` job):
```sh
wasm-pack build crates/gbakit-wasm --target web --release
npm --prefix web run build
npm --prefix web run e2e   # 4 adversarial Playwright suites (0/0/0/0 console/page/HTTP/external errors)
```

## Building from Source

Requires Rust `1.94.1` or newer:

```sh
git clone https://github.com/JidouGhost-TL/gbakit.git
cd gbakit
cargo build --release
cargo test --workspace
```

The CLI binary is built at `target/release/gbakit`. You can also run the release verification and end-to-end CLI smoke gates locally:

```sh
python3 tools/check-release.py    # Version/pin, dual MIT/Apache-2.0 license, privacy & artifact checks
python3 tools/release-smoke.py    # 14/14 end-to-end CLI smoke checks
```

## CLI Quick Reference

### Inspect a GBA ROM Header, SDK Save Tags & Hardware Accessories
```sh
gbakit inspect path/to/game.gba [--json]
```
Prints the 192-byte AGB header (title, game code, maker code, complement checksum status), all detected Nintendo SDK save media tags (`EEPROM_V`, `SRAM_V`, `FLASH_V`, `FLASH512_V`, `FLASH1M_V`), and **automatically detects cartridge physical sensors & niche accessories directly from ROM bytes** (RTC, Solar, Tilt, Gyro, Rumble, Game Boy Player `libgbp`/logo, Mobile Adapter GB, Wireless Adapter RFU, e-Reader, Battle Chip Gate, Play-Yan/MP3).

### Decompress GBA BIOS Streams (`LZ77 0x10`, `RLE 0x30`, `Huffman 0x24/0x28`)
```sh
gbakit compress decode-lz77 path/to/game.gba 0x12340 asset.bin
gbakit compress decode-rle  path/to/game.gba 0x24000 map.bin
```

### Multi-Engine Audio Scanning, Export & SoundFont Compilation (`gbakit audio`)
`gbakit` auto-detects and extracts audio across **21 GBA sound engines** including multi-engine / multi-cart ROMs (`--all`) (see **[Audio Engines](Audio-Engines)** for full details):
```sh
# Auto-detect the GBA sound engine (or all engines on multi-cart ROMs) and list songs, samples, or soundbanks:
gbakit audio scan path/to/game.gba [--all] [--json]

# Export sequences (MIDI / MOD / S3M) and 16-bit WAV samples from any supported engine:
gbakit audio export path/to/game.gba -o out_audio/ [--song <id>]

# Compile a ready-to-play SoundFont 2 (.sf2) bank directly from a GBA ROM:
gbakit audio soundfont path/to/game.gba -o game.sf2 [--json]

# Replace a GBA audio sample from a 16-bit WAV (PCM8, Pokémon Gen 3 DPCM, or IMA ADPCM4):
gbakit audio replace path/to/game.gba --offset 0x45678 --wav new.wav -o modded.gba [--codec pcm8|dpcm|pcm8-unsigned|ima-adpcm|ima-adpcm-arm] [--allow-relocate] [--json]

# Low-level DirectSound WaveData PCM extraction or m4a song header inspection:
gbakit sound wav path/to/game.gba --offset 0x45678 -o sample.wav
gbakit sound m4a path/to/game.gba --song-header 0x123400
```

### Rip & Replace 4bpp/8bpp PPU Graphics, Palettes, Tilemaps & Sprites (`gbakit gfx`)
```sh
# Scan and rip palettes, 4bpp/8bpp tilesets, tilemaps, and sprites from a GBA ROM:
gbakit gfx rip path/to/game.gba -o out_gfx/ [--palettes] [--tilesets] [--tilemaps] [--sprites] [--json]

# Replace a 4bpp/8bpp tileset (and optional BGR555 palette) from PNG/PPM with BIOS recompression & pointer patching:
gbakit gfx replace path/to/game.gba --offset 0x12340 --image sprite.png -o modded.gba [--bpp 4|8] [--palette-offset 0x10000] [--write-palette] [--allow-relocate] [--json]

# Render a single 4bpp tile + BGR555 palette to PPM:
gbakit gfx tile4 path/to/vram.bin --offset 0x0 --palette 0x10000 -o tile.ppm
```

### Text, Charmaps (`.tbl`) & VWF Font Sheets (`gbakit text`)
```sh
# List all 8 built-in charmaps (ascii, pokemon-gen3-en, shift-jis, capcom-megaman-en, breath-of-fire-en, tactics-ogre-en, metroid-fusion-en, utf16-le) and scan pointer tables:
gbakit text tables [--json]
gbakit text scan path/to/game.gba --table pokemon-gen3-en [--min-entries 10] [--json]

# Extract or replace strings in-place or via 0xFF free-space relocation + pointer patching:
gbakit text extract path/to/game.gba --offset 0x1C582D --table pokemon-gen3-en [--json]
gbakit text replace path/to/game.gba --offset 0x1C582D --table pokemon-gen3-en --text "Custom text!" --allow-relocate -o modded.gba [--json]

# Dump or re-inject 1bpp/2bpp bitmap/VWF font sheets as PNG/PPM:
gbakit text font-dump    path/to/game.gba --offset 0x200000 --count 128 --width 8 --height 16 --bpp 2 -o font.png
gbakit text font-replace path/to/game.gba --offset 0x200000 --image font.png --count 128 --width 8 --height 16 --bpp 2 -o modded.gba
```

### Live `libmgba` Modding Write-Back Proof
> Every write-back pipeline (`gbakit gfx replace`, `gbakit audio replace`, and `gbakit text replace`) is verified end-to-end by modifying retail GBA ROMs and booting them in headless `libmgba.so.0.10` (both in-place and `0xFF` free-space relocation with automatic 32-bit ROM pointer patching). See **[Modding Showcase](Modding-Showcase)** for before/after screenshots, exact ROM offsets, pointer counts, and 600-frame DirectSound PCM diffs.

### Safe GBA ROM Expansion (`gbakit rom expand`)
Expand any GBA ROM up to the 32 MiB Wait State 0 flat bus ceiling (`0x08000000..=0x09FFFFFF`) with `0xFF` erased NOR flash padding (immediately usable by `--allow-relocate`; see **[ROM Expansion & Classic NES Unlock](ROM-Expansion-and-Classic-NES-Unlock)** for `>16 MiB` BPS/UPS guidance):
```sh
# Expand to the next standard power-of-two size (1/2/4/8/16/32 MiB) with 0xFF fill:
gbakit rom expand path/to/game.gba --next-pow2 -o expanded.gba [--json]

# Expand to an explicit size (or 4-byte-aligned --exact size) with custom --fill byte:
gbakit rom expand path/to/game.gba --size 16M -o expanded-16m.gba [--fill 0xFF] [--exact] [--json]
```

### Debug Menu Micro-Patches, Classic NES Unlock & Unified IPS / UPS / BPS Patching (`gbakit patch`)
[`gba-patches`](Debug-Menus) embeds **88 clean-room verified `.ips` debug-menu micro-patches** (Waves 1–14), a generic **Classic NES / Famicom Mini (`F***`)** Stage 2 anti-piracy unlocker & IPS generator (**33/33** retail verified; see **[ROM Expansion & Classic NES Unlock](ROM-Expansion-and-Classic-NES-Unlock)**), and unified IPS, UPS, and BPS patching:
```sh
# Unlock all 4 Classic NES / Famicom Mini anti-piracy checks (ROM-mirror, SRAM, EEPROM, SMC) as .ips or .gba:
gbakit patch classic-nes-unlock pacman.gba -o pacman-unlock.ips [--ips] [--mirror-only] [--json]
gbakit patch classic-nes-unlock pacman.gba -o pacman-unlocked.gba

# List all 88 embedded debug / test / sound-test micro-patches:
gbakit patch list-debug-menus [--json]

# Auto-detect a ROM by header and apply its embedded debug-menu patch:
gbakit patch debug-menu path/to/game.gba -o game-debug.gba

# Dry-run / verify patch application against a ROM:
gbakit patch test path/to/game.gba [--json]

# Apply or create standalone IPS, UPS, or BPS patches:
gbakit patch apply  patch.ips original.gba patched.gba
gbakit patch create original.gba modified.gba -o patch.bps --format bps
```

### Verified Button-Combo Cheats (`gbakit cheat`)
[`gba-patches`](Button-Combo-Cheats) also embeds **193 clean-room 4-way counterfactually verified button-combo cheats** (143 Visual+RAM + 50 RAM, zero ROM patching required):
```sh
# List all 193 embedded verified retail GBA button-combo cheats:
gbakit cheat list [--json]

# Inspect & verify frame-accurate timing, input sequence, and target RAM address for a title:
gbakit cheat verify A2CE [--json]
```

### Inspect, Probe & Trim Battery Saves (`gbakit save`)
Inspect physical cartridge save geometry and strip flat emulator padding:
```sh
# Probe loose save geometry and identify matching games:
gbakit save probe mystery.sav [--json]

# Inspect detected geometry, trailing padding fill byte, and slot validity:
gbakit save info path/to/save.sav [--json]

# Strip flat emulator padding (e.g. 64KB/128KB dumps of 512B/8KB EEPROMs or 32KB SRAMs):
gbakit save trim padded.sav -o canonical.sav [--force] [--size <bytes>] [--game <code>]
```

### Nintendo e-Reader DotCode & `vpk0` (`gbakit ereader`)
Backed by [`gba-ereader`](https://github.com/JidouGhost-TL/gba-ereader-rs) (`0.1.0`) — ROM-verified Olympus/Nintendo DotCode + `vpk0` + GF(256) `0x187` RS(64,48) + printable renderer (17,546 B ARM goldens + live retail `PSAE` optical scan boot proof):
```sh
# Decode a raw e-Reader DotCode strip (optionally decompressing vpk0 payload):
gbakit ereader decode strip.raw -o payload.bin [--decompress]

# Encode a payload into a short or long e-Reader DotCode strip:
gbakit ereader encode payload.bin -o strip.raw [--short|--long]

# Render a DotCode strip to a printable BMP/PBM/PGM image at 300/600/1200 DPI:
gbakit ereader render strip.raw -o card.bmp [--dpi 300|600|1200]

# Decode or encode standalone vpk0 streams:
gbakit ereader vpk-decode data.vpk -o data.bin
gbakit ereader vpk-encode data.bin -o data.vpk [--method 0|1]
```

### Mobiclip & GBA Video (`gbakit video`)
Backed by [`mobiclip`](https://github.com/JidouGhost-TL/mobiclip-rs) (`0.1.0`) — ActImagine Mobiclip GBA v1 (35 retail games / 188 streams, audio + BGR555 video) + GBA v2 (64 MiB GBA Matrix mapper + `VXGB`/`SFCD` + byte-exact FastAudio, 32/32 GBA Video carts, 52 ARM golden files):
```sh
# Scan a GBA ROM or GBA Video cartridge for Mobiclip v1/v2 or SFCD video streams:
gbakit video scan path/to/game.gba [--json]

# Export decoded video frames and audio tracks:
gbakit video export path/to/game.gba -o out_video/ [--max-frames <n>]
```

### Multi-Process TCP Link-Cable & Wireless Adapter Bridge (`gbakit link`)
Relay live multi-process GBA multiplayer sessions over TCP (`GBALINK1` binary protocol: 16-bit Multi-Play `SIOMULTI`, Single-Cartridge MultiBoot `SWI 0x25`, 8/32-bit Normal SPI `SIODATA32`, and Nintendo Wireless Adapter `AGB-015` / `RFU_Vxxxx` via `--mode rfu`) and dissect recorded hardware SIO/RFU captures (see **[Link Cable & Multiplayer Communications](Link-Multiplayer)** for all 5 live hardware proofs & screenshots):
```sh
# Start the multi-process TCP link-cable relay (16-bit Multi-Play, MultiBoot SWI 0x25, 8/32-bit Normal SPI):
gbakit link bridge --listen 127.0.0.1:5000 --players 2 --log session.jsonl

# Start the virtual GBA Wireless Adapter (AGB-015 / RFU_Vxxxx) RFU hub:
gbakit link bridge --mode rfu --listen 127.0.0.1:1989 --players 2 --log rfu.jsonl

# Dissect a recorded SIO or RFU link capture (JSONL or JSON) with bus timing, CRC-16 & protocol detection:
gbakit link dissect session.jsonl [--json]
gbakit link dissect rfu.jsonl [--json]
```

### Declarative ROM Asset Maps, `gba.data.schema`, Multi-Cart, PPU-Transfer & BIOS Scanning (`gbakit map` & `gbakit assets`)
Generate, merge, verify, and render `formatkit.asset-map.v1` ROM asset maps across all **132** registered formats — including first-class **`gba.data.schema`** entries (`MappingKind::Schema`, `AssetMapping::schema_ref`, `shared.schemas` resolution; **25** retail-ROM-verified flagship packs in `schemas/data/` across `BPEE`, `BPRE`, `BPGE`, `AXVE`, `AXPE`, `AE7E`, `BE8E`, `AGSE`, `AGFE`, and `AFXE`, 4-step verification gate in `gbakit map verify` with bit-exact no-op patch checks, plus structured JSON/CSV extraction & byte-preserving replacement via `gbakit assets extract|replace`), 64 KiB bank-aligned `rom.multicart` recursive sub-ROM dispatch, linear + pointer-table BIOS compression (`LZ77`/`Huffman`/`RLE`), pure-Rust static binary PPU-transfer scanning (`gfx.gba-vram-bg` / `gfx.gba-vram-obj`), noisy trailing-padding classifiers, and **70 symmetric studio modules** (Waves 1–12):
```sh
# Auto-generate (or non-destructively --merge) a formatkit.asset-map.v1 JSON map:
gbakit map generate path/to/game.gba -o game.asset-map.json [--merge]

# Verify bounds, hashes, test-decodes, and gba.data.schema 4-step checks against the ROM:
gbakit map verify   path/to/game.gba game.asset-map.json [--json]
gbakit map markdown game.asset-map.json -o game-assets.md

# Extract or replace a first-class gba.data.schema (or other) entry from an asset map:
gbakit assets extract path/to/game.gba --map game.asset-map.json --id <entry-id> -o out.json
gbakit assets replace path/to/game.gba --map game.asset-map.json --id <entry-id> --input edited.json -o modded.gba
```

### Verify, Decode, Repair & Export Battery Saves (`.sav`)
[`gba-saves`](Architecture) embeds **1,451** clean-room save definitions covering **100.0% (`1,292 / 1,292`)** of active battery-backed canonical retail GBA ROMs (`+601` added across Waves A/B/C + 119 regional siblings; **1,016** with machine-verifiable checksums across `54+` algorithms, **1,121** with magic signatures, **593 / 696** live `libmgba` non-blank `.sav` parity with `0` verify errors, **244** `PROVEN_COUNTERFACTUAL` live proofs, reversible `SaveTransform` `XorKeyMask`/`DynamicRotate` encrypted SRAM, `ChecksumSpec` `exclude_ranges`/`extra_ranges`/`xor_key`, and **34 / 34** live-verified Classic NES / Famicom Mini `EEPROM_V124` definitions; lookup by 4-letter game code or custom JSON file):
```sh
gbakit save verify AHRE path/to/save.sav
gbakit save decode AHRE path/to/save.sav
gbakit save fix    AHRE path/to/damaged.sav -o repaired.sav

# Export any of the 1,451 embedded save definitions as a formatkit.schema/1 JSON schema
# (1,451 / 1,451 bit-for-bit parity verified in CI, including CopyGroup mirror-slot sync):
gbakit save export-schema AHRE -o ahre.schema.json [--json]
```

### Declarative Binary Schemas & CSV Round-Trip Editing (`gbakit schema`)
Built on **`formatkit-schema =0.2.3`**, `gbakit schema` verifies, decodes, and patches any binary file (battery `.sav` or ROM data table) described by a `formatkit.schema/1` JSON document with sparse byte conservation, `CopyGroup` mirror synchronization, checksum re-signing, and RFC-4180 CSV round-trip editing:
```sh
# Verify checksums, magic bytes, and structural constraints against a schema:
gbakit schema verify path/to/save.sav --schema ahre.schema.json [--json]

# Decode fields (optionally exporting directly to RFC-4180 CSV):
gbakit schema decode path/to/save.sav --schema ahre.schema.json [--csv fields.csv] [--json]

# Patch individual fields (--set) or bulk-edit from a modified CSV (--csv) with automatic checksum repair:
gbakit schema patch path/to/save.sav --schema ahre.schema.json \
  --set slot0.gold=9999 -o edited.sav [--json]
gbakit schema patch path/to/save.sav --schema ahre.schema.json \
  --csv fields_edited.csv -o edited.sav [--json]
```

### ROM Pointer-Table & Fixed-Stride Record-Table Scanners (`gbakit table`)
Discover Wait State 0 (`0x08xxxxxx`) ROM pointer tables and `RuntimeFixedRecords` fixed-stride structured data tables (with automatic `u8`/`u16`/`u32`/`rom_pointer` column inference) and export them directly to editable `formatkit.schema/1` schemas for CSV round-trip ROM modding:
```sh
# Scan a GBA ROM for pointer tables, fixed-stride record tables, or both:
gbakit table scan path/to/game.gba [--kind pointer|record|all] [--min-entries 16] [--limit 25] [--json]

# Export a Wait State 0 pointer table or fixed-stride record table to formatkit.schema/1 JSON:
gbakit table export-schema path/to/game.gba --offset 0x123400 --count 64 --kind pointer -o ptrs.schema.json
gbakit table export-schema path/to/game.gba --offset 0x200000 --count 128 --stride 28 --kind record -o items.schema.json

# Edit the exported ROM table via CSV round-trip with gbakit schema:
gbakit schema decode path/to/game.gba --schema items.schema.json --csv items.csv
gbakit schema patch  path/to/game.gba --schema items.schema.json --csv items_edited.csv -o modded.gba
```

## Using `gbakit` as a Rust Library

Add `gbakit` (or individual crates: `gba-rom`, `gba-compress`, `gba-gfx`, `gba-sound`, `gba-save`, `gba-saves`, `gba-patches`) to your `Cargo.toml`:

```rust
use gbakit::rom::{AgbHeader, scan_sdk_save_tags};
use gbakit::compress::{decode_lz77, DEFAULT_MAX_OUTPUT};
use gbakit::saves;
use gbakit::save::{verify_save, fix_checksums};
use gbakit::patches;

let header = AgbHeader::parse(&rom_bytes)?;
let tags = scan_sdk_save_tags(&rom_bytes);
let decompressed = decode_lz77(&rom_bytes[0x1000..], DEFAULT_MAX_OUTPUT)?;

if let Some(def) = saves::find("AHRE")? {
    let report = verify_save(&def, &sav_bytes)?;
    println!("valid: {}", report.valid);
}

if let Some(patch) = patches::find_for_rom(&rom_bytes) {
    let debug_rom = patch.apply(&rom_bytes)?;
    println!("unlocked debug menu for {} ({} bytes)", patch.display_name, debug_rom.len());
}
```

## Deep-Dive Technical References

- **[Audio Engines (21 GBA Sound Engines & 23 Standalone Crates)](Audio-Engines):** Full coverage of M4A/Sappy (+ Dynamic-`MPlayStart`), Shin'en GAX, Factor 5 MusyX, Krawall, Konami KCE, Rareware, Logik State GBAModPlay, Southpaw, Nintendo R&D1 "Kaede", Paragon 5, Nintendo EAD SMA, Engine Software (Stereo EIRE v1.x/v2.0 + Mono EIRE), Cosmigo Sonix, Natsume Hybrid PSG+PCM, Michael Delaney / Allister Brimble Stereo, Full Fat DirectSound, Hudson JP, Skyworks Hybrid PSG+PCM, Webfoot Stereo DirectSound, Skyworks 4-Ch Streaming PCM, and Torus Games Stereo DirectSound (`torus-gba-audio v0.1.0`).
- **[`ghidra-gba` `v0.3.0` (Ghidra 12.1.3 Extension, `9f3dbc2`)](https://github.com/JidouGhost-TL/ghidra-gba):** Standalone clean-room Ghidra 12.1.3 extension (`38/38` JUnit PASS) with auto-detecting `GbaRomLoader`, `gbakit` `.asset-map.json`/`.gz` importer + analyzer, `rom.pointer-table` callback/handler recovery analyzer, ARM/interworking BIOS SWI & M4A `"Smsh"` sound-engine analyzers, header protection, compiler-tuned analyzers (Thumb switch-table helpers, `__call_via_rN` veneers, runtime-helper auto-labeling), 104 MMIO register labels, multi-cart `crt0` detection, two-pass ARM/Thumb CDL execution-evidence seeder, and `>= 64 B` `0x00`/`0xFF` padding clip guard.
- **[Debug Menus & Error Handlers (88 Verified Micro-Patches + 9 Assertion Screens)](Debug-Menus):** Complete catalog of all 88 clean-room `.ips` debug / test / sound-test patches across Waves 1–14, plus the 709-title remnants triage and 9 Ghidra-verified on-screen assertion/crash handlers.
- **[Button-Combo Cheats (193 Verified Retail Titles)](Button-Combo-Cheats):** Complete catalog of all 193 4-way counterfactually verified button-combo cheats (143 Visual+RAM + 50 RAM) across Waves 1–3.
- **[Cartridge Hardware & Niche Accessories](Cartridge-Hardware):** 78 physical PCB sensor titles (RTC, Solar, Tilt, Gyro, Rumble) + 343 niche-accessory ROMs (Game Boy Player `libgbp`/DRM, Mobile Adapter GB, Play-Yan/MP3, e-Reader, Battle Chip Gate, Wireless RFU, `SIO_UART`).
- **[Link Cable & Multiplayer Communications](Link-Multiplayer):** All 5 GBA multiplayer architectures — 16-bit Multi-Play (`SIOMULTI`, 2–4 players), Single-Cartridge MultiBoot (`SWI 0x25`), Normal Mode 8/32-bit SPI (`SIODATA32`), GameCube Joybus (`DOL-011`), and Nintendo Wireless Adapter (`AGB-015` / `RFU_Vxxxx`, `--mode rfu`) — with live multi-process hardware proofs.
  - **[Nintendo Wireless Adapter (AGB-015 RFU)](Wireless-Adapter-RFU):** RF frame breakdown, 20-command SIO protocol, and catalog of 123 titles.
  - **[GameCube Joybus Protocol (DOL-011)](GameCube-Joybus):** 1-wire 56 kbaud PWM wire timing, command specification, and catalog of 894 titles.

## Community & Support

Come discuss the wonders of GBA RE, modding, etc. — also the best way to report issues or bugs, or ask for help on your own project: **https://discord.gg/khwxFSVNrS**
