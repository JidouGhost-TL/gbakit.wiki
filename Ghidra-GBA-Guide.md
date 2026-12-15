# Ghidra Reverse-Engineering Guide (`ghidra-gba v0.3.0`)

> **[← Home](Home)** · **[Hardware MMIO](Ghidra-Hardware-MMIO)** · **[How to Map a ROM](How-To-Map-a-ROM)** · **[How to Mod Code](How-To-Mod-Code)** · **[`ghidra-gba` Repo ↗](https://github.com/JidouGhost-TL/ghidra-gba)**

Set up and use **[`ghidra-gba` `v0.3.0` ↗](https://github.com/JidouGhost-TL/ghidra-gba)** on **Ghidra 12.1.3** to load GBA cartridge ROMs with full memory-map and MMIO register labels, import `gbakit` asset maps so Ghidra never mis-disassembles graphics/audio as code, recover callback tables, annotate ARM/Thumb BIOS SWIs and M4A sound routines, and seed execution evidence from CDL traces.

---

## 1. Requirements & Installation

- **Ghidra `12.1.3`**
- **JDK `21`**

### Build & Install the Extension `.zip`

1. Build from source (or download the prebuilt `.zip` from **[`ghidra-gba` Releases ↗](https://github.com/JidouGhost-TL/ghidra-gba/releases)**):
   ```sh
   git clone https://github.com/JidouGhost-TL/ghidra-gba.git
   cd ghidra-gba
   GHIDRA_INSTALL_DIR=/path/to/ghidra_12.1.3_PUBLIC ./build.sh buildExtension test
   ```
   The extension archive is written to `dist/ghidra_12.1.3_PUBLIC_*_ghidra-gba.zip`.
2. Open Ghidra and go to **File → Install Extensions…**.
3. Click **+** (Add Extension), select the built `*_ghidra-gba.zip`, check the box next to **`ghidra-gba`**, and **restart Ghidra**.

---

## 2. Importing a GBA ROM (`GbaRomLoader`)

Drag and drop any unzipped `.gba` ROM into your Ghidra project. `GbaRomLoader` auto-detects GBA cartridges via the 156-byte boot logo (`0x04..0x9F`), fixed byte `0x96` (`0xB2`), and `0xBD` header complement checksum, and selects `ARM:LE:32:v4t` automatically.

### Memory Map & Pre-Labeled Registers

`GbaRomLoader` creates the complete GBA bus layout and pre-labels **104 canonical GBA MMIO registers** (see **[Hardware MMIO](Ghidra-Hardware-MMIO)**):

| Block | Base Address | Size | Permissions | Purpose |
| --- | --- | ---: | --- | --- |
| `EWRAM` | `0x02000000` | `256 KiB` | `RWX` | External Work RAM (also MultiBoot target) |
| `IWRAM` | `0x03000000` | `32 KiB` | `RWX` | Fast 32-bit Internal Work RAM (stack, ARM mixers, IRQ handlers) |
| `IO_MMIO` | `0x04000000` | `1 KiB` | `RW` (volatile) | 104 labeled PPU, DMA, Timer, Sound, SIO, Keypad, and Interrupt registers |
| `PALETTE_RAM` | `0x05000000` | `1 KiB` | `RW` | 512 BGR555 colors (BG + OBJ) |
| `VRAM` | `0x06000000` | `96 KiB` | `RW` | BG tiles/maps (`64 KiB`) + OBJ tiles (`32 KiB`) |
| `OAM` | `0x07000000` | `1 KiB` | `RW` | 128 hardware sprites + 32 affine matrices |
| `ROM` | `0x08000000` | ROM size (up to `32 MiB`) | `RX` | Cartridge ROM (Wait State 0); primary ARM `crt0` seeded at `0x08000000` (`gba_rom_entry`) plus 64 KiB-aligned multi-cart secondary `crt0` entries |
| `SRAM` | `0x0E000000` | `64 KiB` | `RW` | Cartridge battery-backed SRAM window |

---

## 3. Built-In Analyzers (`v0.3.0`)

Once imported, Auto-Analysis runs `ghidra-gba`'s clean-room analyzer suite:

- **`GbaAssetMapAnalyzer` & `ImportGbaAssetMapScript.java`:** Imports `gbakit` `.asset-map.json` or `.asset-map.json.gz` files (`formatkit.asset-map.v1`), maps ROM offsets to `0x08000000 + offset`, creates `asset_<format>_<offset>` symbols and plate comments, and types non-code asset ranges as byte arrays (clearing bogus speculative disassembly so Ghidra does not mistake compressed graphics, palettes, or audio banks for code).
- **`GbaCallbackTableAnalyzer`:** Scans unanalyzed 4-byte-aligned ROM data (skipping header, existing code, padding, and annotated `gbakit` non-code assets) for contiguous runs of `>= 4` valid ROM code pointers targeting validated Thumb (`PUSH {..., lr}`) or ARM (`STMFD sp!, {..., lr}`) function prologues, labeling them `cb_table_<addr>` and creating functions at newly discovered callback targets.
- **`GbaBiosSwiAnalyzer` & `GbaRuntimeLibraryAnalyzer`:** Annotates all canonical ARM and Thumb BIOS `swi`/`svc` calls (`0x00` `SoftReset` .. `0x2A` `SoundGetJumpList`, including `VBlankIntrWait`, `CpuSet`, `CpuFastSet`, `LZ77UnCompWram`/`Vram`, `HuffUnComp`, `RLUnCompWram`/`Vram`) and auto-labels `libagbsyscall.a` Thumb/ARM interworking veneers, `libgcc` div/mod, `newlib` `memcpy`/`memset`, and ARM ADS `__rt_*` helpers.
- **`GbaSoundEngineAnalyzer`:** Detects 4-byte-aligned M4A/Sappy `"Smsh"` (`0x68736D53`) `SoundInfo.ident` markers, labels `SOUND_INFO_PTR` (`0x03007FF0`), and classifies referencing routines (`m4aSoundMain`, `m4aSoundVSync`, `m4aSoundInit`, `m4aSoundVSyncOff`, `m4aSoundVSyncOn`) with zero false positives.
- **Compiler-tuned Thumb Analyzers:**
  - `GbaThumbSwitchAnalyzer`: Recovers `agbcc`/GCC 2.95, GCC 3.x, and ARM ADS/SDT inline Thumb switch tables with bounds checking.
  - `GbaVeneerAnalyzer`: Labels GCC `__call_via_rX` indirect-call veneers and resolves SN Systems ProDG Thumb long-branch veneers.
  - `GbaO0FrameAnalyzer`: Recognizes unoptimized `-O0` Thumb frame-pointer prologues (`push {r7, lr}; mov r7, sp`).
- **`GbaCdlSeedAnalyzer` & `SeedGbaCdlScript.java`:** Two-pass ARM/Thumb (`TMode`) execution-evidence seeder supporting TSV PC lists (`address_hex \t arm|thumb [\t label]`) and `.cdl` / `.cdl.gz` bitmasks (`CDL_CODE=0x01`, stripping optional 9-byte `CDLv2` headers) while skipping `>= 64 B` `0x00`/`0xFF` padding runs.

---

## 4. Combining `gbakit` Asset Maps + CDL Seeds in Ghidra

### In the GUI

1. Generate (or download from the **[Public JSON API](AI-Agents-and-Skills)**) an asset map for your ROM:
   ```bash
   gbakit map generate game.gba --with-code-refs -o game.asset-map.json --force
   ```
2. Before clicking **Analyze** in Ghidra's Auto-Analysis dialog:
   - Under **GBA gbakit Asset-Map Importer**, point to `game.asset-map.json` (or `.json.gz`).
   - *(Optional)* Under **GBA CDL/Trace Execution Evidence**, point to your `.cdl`, `.cdl.gz`, or `.tsv` trace file.
3. Click **Analyze**. Ghidra marks all mapped graphics, audio, and tables as data first, seeds executed ARM/Thumb code from your CDL, and discovers callback tables and switch dispatchers cleanly.

### Headless Analysis & Decompilation Export

Run `analyzeHeadless` with `ImportGbaAssetMapScript.java`, `SeedGbaCdlScript.java`, and `ExportGbaDecomp.java` (which clips `>= 64 B` `0x00`/`0xFF` padding slides before exporting `functions.tsv` and `decompiled.c.gz`):

```sh
export GHIDRA_INSTALL_DIR=/path/to/ghidra_12.1.3_PUBLIC
export GHIDRA_HEADLESS_MAXMEM=4G

"$GHIDRA_INSTALL_DIR/support/analyzeHeadless" /path/to/proj_dir my_gba_project \
  -import game.gba \
  -preScript ImportGbaAssetMapScript.java game.asset-map.json.gz \
  -preScript SeedGbaCdlScript.java game.cdl.gz \
  -postScript ExportGbaDecomp.java out/decompiled.c.gz out/decomp_meta.json 15 240 out/functions.tsv
```

> **Heap note (Ghidra 12.1.3):** Always set **`GHIDRA_HEADLESS_MAXMEM=4G`** (not `MAXMEM`) when analyzing 16–32 MiB GBA ROMs so `analyzeHeadless` does not fall back to a 2 GiB heap.

---

## Related

- **[Hardware MMIO](Ghidra-Hardware-MMIO)** — complete table of the 104 pre-labeled GBA registers
- **[How to Map a ROM](How-To-Map-a-ROM)** — build and merge `formatkit.asset-map.v1` files for Ghidra
- **[How to Mod ARM7TDMI / Thumb-1 Code](How-To-Mod-Code)** — turn Ghidra findings into byte-guarded `code_mods` and `.bps` patches
- **[`ghidra-gba` on GitHub ↗](https://github.com/JidouGhost-TL/ghidra-gba)** — source code, JUnit suite, and releases
