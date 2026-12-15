# Frequently Asked Questions (FAQ)

> **[← Home](Home)** · **[Getting Started](Getting-Started)** · **[Browser Workbench Guide](Workbench-Guide)** · **[Glossary](Glossary)**

Quick answers to the most common questions about `gbakit`, the Offline Browser Workbench, GBA saves, patching, audio, and reverse engineering.

---

### 1. Do I need to install Rust or use the command line?

**No.** For inspecting ROMs, previewing graphics/tilemaps, playing and exporting BGM, editing or repairing battery saves, editing flagship data-table CSVs, expanding ROMs, unlocking Classic NES cartridges, and applying `.bps`/`.ips`/`.ups` patches, just open the **[Offline Browser Workbench ↗](https://jidoughost-tl.github.io/gbakit/workbench/)** in any modern desktop browser. You only need the `gbakit` CLI (prebuilt binaries on **[GitHub Releases ↗](https://github.com/JidouGhost-TL/gbakit/releases)**, or compiled with Rust `1.94.1+`) for scripted pipelines, batch builds (`replace-batch`), PPU layer splitting, or AI agent workflows.

### 2. Are my ROMs or save files uploaded to a server?

**Never — 0 bytes are uploaded.** The Browser Workbench runs `gbakit-wasm` (the compiled Rust engine) 100% locally inside your browser tab via WebAssembly. Your `.gba` ROMs and `.sav` files stay in local browser memory, and queued Mod Studio projects are saved locally in your browser's IndexedDB.

### 3. Does `gbakit` include copyrighted ROMs or game assets?

**No.** Neither `gbakit`, `gbakit-wiki`, nor `ghidra-gba` distributes copyrighted ROMs. All patches contain only byte differences, all asset maps and save definitions are clean-room JSON specifications, and you must supply your own legally dumped `.gba` ROMs and `.sav` files.

### 4. Should I use `.bps`, `.ups`, or `.ips` patches?

**Always prefer `.bps`** for GBA mods and public fan translations. `.bps` (and `.ups`) supports full **32 MiB** expanded GBA ROMs and automatically verifies source and target CRC-32 checksums so you cannot accidentally corrupt the wrong ROM revision. `.ips` has a hard **16 MiB (`0xFFFFFF`)** offset ceiling and performs no source-ROM checksum verification. See **[How to Apply a Patch](How-To-Apply-a-Patch)**.

### 5. Why is my EverDrive / EZ-Flash / mGBA `.sav` file a different size than the native save chip?

Emulators and flashcarts often pad smaller saves (like 8 KiB EEPROM or 32 KiB SRAM) to fixed `64 KiB` or `128 KiB` blocks, and mGBA appends a **16-byte RTC footer** to Real-Time Clock games (making a 128 KiB Flash save `131,088 B`). `gbakit` and the Browser Workbench **preserve your file's exact padding and RTC footer** on export so edited saves drop straight back into your emulator or flashcart. Do **not** run `gbakit save trim` unless you specifically want to strip padding down to raw native chip size. See **[Playing & Dumping Saves](Playing-and-Dumping-Saves)**.

### 6. What does `(unver)` mean on a Save Data checksum — can I still edit that save?

In **[Save Data](Save-Data)**:
- **`(OK)`** means the checksum algorithm and byte range are live-verified against real `.sav` dumps; `gbakit save fix` and the Workbench **Fix Checksums** button recompute it automatically.
- **`(unver)`** means a candidate checksum offset was found statically but not yet confirmed against a live `.sav` dump. You can still decode and inspect fields safely and test edits on a **backup copy**, though `save fix` will not rewrite unverified checksums.

### 7. Why does `gbakit` support 21 audio engines instead of just M4A / Sappy?

While Nintendo's **M4A / Sappy** engine powers roughly half of the GBA library (871 canonical ROMs), hundreds of major retail titles use third-party ARM7TDMI engines such as **Shin'en GAX** (182 ROMs), **Factor 5 MusyX** (108 ROMs), **Krawall** (95 ROMs), **Engine Software EIRE** (74 ROMs), **Konami KCE** (29 ROMs), **Natsume Hybrid** (28 ROMs), **Logik State GBAModPlay** (25 ROMs), and **Torus Games** (20 ROMs). Supporting all **[21 engines](Audio-Engines)** raises synth-capable corpus coverage to **93.54%** (`1,535 / 1,641` audio-capable ROMs).

### 8. Why do GBA ROM pointers start with `0x08000000`?

The GBA CPU maps cartridge ROM linearly onto **Wait State 0** starting at `0x08000000` through `0x09FFFFFF` (32 MiB max). A raw file offset `0x12340` inside a `.gba` file is read by the ARM7TDMI CPU at address `0x08012340`. Subtract `0x08000000` to convert a Ghidra/pointer-table address into a `.gba` file offset. Note that Thumb function pointers also have **bit 0 set** (`0x08012341` → Thumb code at file offset `0x012340`).

### 9. Why won't my patched ROM boot on real GBA hardware (white screen or garbled Nintendo logo)?

Two common causes:
1. **Bad `0xBD` header complement checksum:** If header bytes `0xA0..0xBC` changed, real hardware refuses to boot until byte `0xBD` is recomputed. Run `gbakit checksum patched.gba --fix -o fixed.gba --force`.
2. **Classic NES / Famicom Mini (`F***`) anti-piracy:** Expanding or running `F***` ROMs on flashcarts triggers a Stage 2 ROM-mirroring check. Run `gbakit patch classic-nes-unlock` (see **[ROM Expansion & Classic NES Unlock](ROM-Expansion-and-Classic-NES-Unlock)**).

### 10. Why did RetroArch ignore my edited `.sav` file (or overwrite it)?

Two checks:
1. RetroArch's `mGBA` core names saves **`<RomName>.srm`** inside RetroArch's `saves/` folder (it is binary-identical to mGBA's `.sav` — just rename the extension).
2. Always **close the emulator completely** before replacing a save file, and boot from the title screen rather than loading a save state (`.ss0` / `.state`), because loading a save state overwrites in-memory SRAM with the state's older copy.

### 11. What is the difference between `gbakit assets export` and `gbakit assets extract`?

- **`gbakit assets export`** dumps all identified/mapped assets from a ROM into a directory alongside an `export-manifest.json` index.
- **`gbakit assets extract`** extracts mapped assets — or a single entry via `--id <ENTRY_ID>` — including decoding `gba.data.schema` tables directly into editable JSON.

### 12. Where can I ask questions, report a bug, or share a project?

Join the **[Community Discord ↗](https://discord.gg/khwxFSVNrS)** or open an issue on **[JidouGhost-TL/gbakit ↗](https://github.com/JidouGhost-TL/gbakit/issues)** (or **[`ghidra-gba` ↗](https://github.com/JidouGhost-TL/ghidra-gba/issues)** for Ghidra extension issues). Please include your `gbakit --version` and ROM Game Code — never attach copyrighted ROM files.
