# Getting Started with `gbakit`

[`gbakit`](https://github.com/JidouGhost-TL/gbakit) is an open-source, clean-room Rust toolkit and CLI for inspecting Game Boy Advance (AGB) ROMs, decompressing/recompressing GBA BIOS assets, decoding PPU graphics, extracting DirectSound / `m4a` audio, and verifying/repairing GBA battery saves (`.sav`), built on top of [`formatkit`](https://github.com/JidouGhost-TL/formatkit) (`=0.1.2`).

## Building from Source

Requires Rust `1.94.1` or newer:

```sh
git clone https://github.com/JidouGhost-TL/gbakit.git
cd gbakit
cargo build --release
cargo test --workspace
```

The CLI binary is built at `target/release/gbakit`.

## CLI Quick Reference

### Inspect a GBA ROM Header & SDK Save Tags
```sh
gbakit inspect path/to/game.gba
```
Prints the 192-byte AGB header (title, game code, maker code, complement checksum status) and all detected Nintendo SDK save media tags (`EEPROM_V`, `SRAM_V`, `FLASH_V`, `FLASH512_V`, `FLASH1M_V`).

### Decompress GBA BIOS Streams (`LZ77 0x10`, `RLE 0x30`, `Huffman 0x24/0x28`)
```sh
gbakit decompress path/to/game.gba --offset 0x12340 -o asset.bin
```

### Verify, Decode & Repair Battery Saves (`.sav`)
[`gba-saves`](Architecture) embeds **31 clean-room verified GBA save definitions** (lookup by 4-letter game code or custom JSON file):
```sh
gbakit save verify AHRE path/to/save.sav
gbakit save decode AHRE path/to/save.sav
gbakit save fix    AHRE path/to/damaged.sav -o repaired.sav
```

### Extract DirectSound PCM Audio to WAV
```sh
gbakit sound wav path/to/game.gba --offset 0x45678 -o sample.wav
```

### Render a 4bpp Tile + BGR555 Palette to PPM
```sh
gbakit gfx tile4 path/to/vram.bin --offset 0x0 --palette 0x10000 -o tile.ppm
```

## Using `gbakit` as a Rust Library

Add `gbakit` (or individual crates: `gba-rom`, `gba-compress`, `gba-gfx`, `gba-sound`, `gba-save`, `gba-saves`) to your `Cargo.toml`:

```rust
use gbakit::rom::{AgbHeader, scan_save_tags};
use gbakit::compress::{decode_lz77, encode_lz77_vram, DEFAULT_MAX_OUTPUT};
use gbakit::saves;
use gbakit::save::{verify_save, fix_checksums};

let header = AgbHeader::parse(&rom_bytes)?;
let tags = scan_save_tags(&rom_bytes);
let decompressed = decode_lz77(&rom_bytes[0x1000..], DEFAULT_MAX_OUTPUT)?;

if let Some(def) = saves::find("AHRE") {
    let report = verify_save(&def, &sav_bytes)?;
    println!("valid: {}", report.all_valid());
}
```
