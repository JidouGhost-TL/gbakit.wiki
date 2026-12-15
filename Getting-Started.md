# Getting Started with `gbakit`

Inspect your first Game Boy Advance ROM and battery save file in under 5 minutes using `gbakit` — either in your browser with zero setup or from the command line.

## What you'll build

By the end of this tutorial, you will:

1. **Inspect a GBA ROM** to read its cartridge header, 4-letter game code, save chip type, and physical cartridge sensors using either the offline Browser Workbench or the `gbakit` CLI in under 5 minutes.
2. **Verify and decode a battery save (`.sav`) file** against `gbakit`'s 1,451 built-in save definitions without writing a custom binary parser.
3. **Generate and verify a whole-ROM asset map** (`formatkit.asset-map.v1`) to locate compressed graphics, audio, text, and structured data tables.

**Time:** ~5 minutes  
**Difficulty:** Beginner

## Prerequisites

Choose one of two paths:

- **Zero-install browser path:** Any modern web browser (Chrome, Firefox, Safari, or Edge) and a GBA ROM (`.gba`) or save file (`.sav`) from your own cartridge dump. Files stay 100% local in WebAssembly (WASM) — nothing is uploaded.
- **Command-line path:** Rust `1.94.1` or newer (`rustup` / `cargo`), Git, and a local `.gba` ROM file (plus an optional `.sav` file).

---

## Step 1: Launch the Offline Browser Workbench (or install the CLI)

### Option A: Open the Browser Workbench (fastest — no install)

Open the **[Offline GBA Browser Workbench ↗](https://jidoughost-tl.github.io/gbakit/workbench/)** in your browser. It runs the full `gbakit` Rust engine locally in WebAssembly across six tabs (**ROM Inspector & Tools**, **Asset Browser & Previewer**, **Save Editor**, **Data Tables & Schema CSV**, **Patcher & Mod Studio**, and **Audio / BGM Player**) — **0 bytes uploaded**.

For a complete click-by-click walkthrough of every tab, follow the **[Browser Workbench Guide](Workbench-Guide)**, or continue to Option B to run the same workflow from your terminal.

### Option B: Install or build the `gbakit` CLI

Download a prebuilt binary from **[GitHub Releases ↗](https://github.com/JidouGhost-TL/gbakit/releases)** (when published for your platform), or compile from source with Rust `1.94.1+`:

```bash
git clone https://github.com/JidouGhost-TL/gbakit.git
cd gbakit
cargo build --release -p gbakit-cli
```

Verify the binary runs:

```bash
./target/release/gbakit --version
```

You should see:

```text
gbakit 0.2.9
```

*(For the rest of this tutorial, `gbakit` refers to `./target/release/gbakit` or `gbakit` on your `PATH`.)*

---

## Step 2: Inspect a GBA ROM header and cartridge hardware

Every GBA cartridge starts with a 192-byte **AGB header** (`AGB` is Nintendo's internal hardware code for the Game Boy Advance). The header stores the title, a 4-character **game code** (such as `BPEE` for *Pokémon Emerald*), a maker code, and an 8-bit **header complement checksum** at byte offset `0xBD` that the GBA BIOS checks on boot.

Run `gbakit info` on your ROM:

```bash
gbakit info game.gba
```

You should see a summary of the header, detected **save media tags** (the non-volatile chip inside the cartridge: `EEPROM`, `SRAM`, or `Flash`), and any detected cartridge peripherals (such as Real-Time Clock, Solar Sensor, Gyro, or Wireless Adapter RFU):

```text
Title:       POKEMON EMER
Game Code:   BPEE
Maker Code:  01
Revision:    0
Header CRC:  0x3D (OK)
ROM Size:    16777216 bytes (16.00 MiB)
Save Tags:   FLASH1M_V103
Peripherals: RTC (GPIO)
```

Add `--json` to any `gbakit` command to get deterministic machine-readable output for scripts:

```bash
gbakit info game.gba --json
```

---

## Step 3: Verify and decode a battery save (`.sav`)

A `.sav` file is a raw dump of the cartridge's battery-backed or flash save chip. Most GBA games protect save slots with a checksum so the game rejects corrupted saves.

`gbakit` embeds **1,451 built-in save definitions** (`17,879` mapped fields, `98.41%` with 4+ fields) covering `100.0%` of active battery-backed retail GBA cartridges. Pass the 4-character game code from Step 2 to verify a `.sav` file:

```bash
gbakit save verify BPEE game.sav
```

You should see:

```text
Game:   BPEE
Status: VALID (all checksums verified)
```

Now decode its human-readable fields:

```bash
gbakit save decode BPEE game.sav
```

If a save file has a broken checksum (for example after manual hex editing), repair it safely into a new file:

```bash
gbakit save fix BPEE damaged.sav -o repaired.sav
```

> **Tip:** If you do not know which game a `.sav` file belongs to, run `gbakit save probe mystery.sav` to identify matching titles and chip geometry automatically.

---

## Step 4: Generate and verify a whole-ROM asset map

A GBA ROM packs code, compressed graphics, audio banks, text scripts, and data tables into one flat binary image. `gbakit` scans **149 registered formats** and writes a declarative **`formatkit.asset-map.v1`** JSON index of everything it finds, explicitly marking remaining gaps with zero silent omissions.

Generate an asset map for your ROM:

```bash
gbakit map generate game.gba -o game.asset-map.json
```

Verify that every entry in the map matches the ROM's byte bounds, hashes, and test-decodes cleanly:

```bash
gbakit map verify game.gba game.asset-map.json
```

You should see:

```text
Map verification: PASS (0 errors)
```

You can also render a human-readable Markdown summary of the map (pass `--rom` to include verification results):

```bash
gbakit map markdown game.asset-map.json --rom game.gba -o game-assets.md
```

---

## Quick Win: Rip Sprites, Music, or Unlock a Debug Menu

Want an immediate visual or audio payoff from any ROM? Try one of these single commands:

```bash
# 1. Rip detected 4bpp/8bpp tilesets, palettes, and tilemaps to PNGs
gbakit gfx rip game.gba -o ripped_gfx/

# 2. Export an M4A / Sappy ROM's instrument bank as a playable SoundFont 2 (.sf2)
gbakit audio soundfont game.gba -o game.sf2

# 3. Unlock a hidden developer debug menu (for any of the 90 supported retail titles)
gbakit patch debug-menu game.gba -o game-debug.gba
```

---

## Complete example

Here is the full 5-minute inspection session from a single terminal:

```bash
# 1. Inspect the ROM header, save chip tags, and peripherals
gbakit info game.gba

# 2. Verify and decode a matching battery save file
gbakit save verify BPEE game.sav
gbakit save decode BPEE game.sav

# 3. Generate and verify a whole-ROM asset map
gbakit map generate game.gba -o game.asset-map.json
gbakit map verify game.gba game.asset-map.json
```

---

## What you learned

By completing this tutorial, you can now:

- Inspect any GBA ROM's AGB header, save chip tags, and cartridge peripherals using the offline Browser Workbench or `gbakit info` in under 5 minutes.
- Verify, decode, and safely repair GBA `.sav` files using `gbakit`'s 1,451 built-in save definitions.
- Generate and verify a declarative `formatkit.asset-map.v1` asset map across 149 registered GBA formats.

## Next steps

- **Use the zero-install GUI:** Walk through all six tabs in the **[Browser Workbench Guide](Workbench-Guide)**.
- **Edit or repair battery saves:** Follow **[How to Edit & Repair Saves](How-To-Edit-Saves)** for browser + CLI save workflows and mGBA/EverDrive sizing tips.
- **Start a fan translation or ROM mod:** Follow the **[Translation Starter Guide](Translation-Starter-Guide)** to extract/replace text, audit shared background tiles, batch-apply edits, inspect PPU layers, and export IPS/BPS patches.
- **Explore reverse-engineered data:** Browse **[Save Data](Save-Data)** (1,451 definitions), **[Debug Menus](Debug-Menus)** (90 verified micro-patches), **[Button-Combo Cheats](Button-Combo-Cheats)** (193 verified cheats), **[Audio Engines](Audio-Engines)** (21 engines), and **[Common Data Formats](Common-Data-Formats)** (149 formats · 49 flagship data schemas).
- **Decompile ARM/Thumb code:** Pair your `.asset-map.json` with the companion Ghidra 12.1.3 extension **[`ghidra-gba` `v0.3.0` ↗](https://github.com/JidouGhost-TL/ghidra-gba)**.
- **Read the crate architecture:** See **[Architecture](Architecture)** for how `gbakit` and `formatkit` fit together.
