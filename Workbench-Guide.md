# Using the Offline Browser Workbench

Inspect Game Boy Advance ROMs, browse and preview mapped assets, edit and repair battery saves, edit structured data tables as CSV, synthesize BGM tracks, and build `.bps` / `.ips` patches directly in your browser using the **[Offline GBA Browser Workbench ↗](https://jidoughost-tl.github.io/gbakit/workbench/)**.

## What you'll do

In this tutorial, you will load a `.gba` ROM (or `.sav` file) in the Browser Workbench, walk through all six tabs, preview graphics and audio, repair or edit a battery save, and export a playable patch — with zero command-line installation.

> **Learning objectives:** By the end of this tutorial, you will be able to:
> 1. Inspect a GBA ROM's cartridge header, `0xBD` checksum, save media tags, and free space locally in your browser without uploading any files.
> 2. Browse, preview, and surgically replace mapped graphics, tilemaps, audio, or `gba.data.schema` tables using the **Asset Browser & Previewer** and **Data Tables & Schema CSV** tabs.
> 3. Decode, edit, and checksum-repair a GBA `.sav` / `.srm` / `.eep` file in the **Save Editor** tab, and build or apply `.bps` / `.ips` / `.ups` patches in the **Patcher & Mod Studio** tab.

**Time:** ~5 minutes  
**Difficulty:** Beginner

## Prerequisites

- A modern desktop browser with WebAssembly enabled (Chrome, Firefox, Edge, or Safari).
- An **unzipped** Game Boy Advance ROM (`.gba`) that you legally own. Extract the file from any `.zip` or `.7z` archive first.
- *(Optional)* A battery save file (`.sav`, `.srm`, `.eep`, `.fla`, or `.bin`) from an emulator or flash cartridge if you want to try the Save Editor. (The Save Editor works standalone even without a ROM loaded.)

## How local execution works

The Workbench runs the full `gbakit` Rust engine compiled to WebAssembly (`gbakit-wasm`) directly inside your browser tab (**0 Bytes Uploaded · 100% Local WASM**):

- **Your ROMs and saves never leave your device.** All header parsing, asset scanning, graphics decoding, audio synthesis, save editing, and binary patching happen locally in browser memory with zero network uploads.
- **Mod queues stay in your browser.** Queued multi-asset edits in the **Patcher & Mod Studio** tab are persisted locally in IndexedDB, and can be exported or imported as `.gbakit-mod.json` files.

---

## Tab 1: ROM Inspector & Tools

1. Open the **[Offline GBA Browser Workbench ↗](https://jidoughost-tl.github.io/gbakit/workbench/)**.
2. Drag and drop your `.gba` file onto the top dropzone (or click to browse). One loaded ROM powers all six tabs.
3. Stay on **1. ROM Inspector & Tools** to review:
   - **ROM Header & Metadata:** Title, 4-character **Game Code** (e.g., `BPEE`), Maker Code, Revision, ROM size, and **Header Checksum (`0xBD`)** status.
   - **Audio Engines, Peripherals & SDK Save Tags:** Detected sound drivers, cartridge peripherals (Real-Time Clock, Solar Sensor, Gyro, Wireless Adapter RFU), and SDK save chip tags (`EEPROM_V...`, `SRAM_V...`, `FLASH1M_V...`).
   - **Free Space & Classic NES Protection:** Largest contiguous `0xFF` free-space runs and whether the ROM is a Classic NES / Famicom Mini (`F***`) title.
4. *(Optional)* Use the built-in ROM tools at the bottom of Tab 1:
   - **ROM Expander:** Choose a target size (`Next Pow2`, `4 MiB`, `8 MiB`, `16 MiB`, or `32 MiB`) and fill byte (`0xFF` recommended), then click **Expand & Download .gba**. Keep **Load expanded ROM into workbench** checked to continue editing the expanded image immediately.
   - **Classic NES / Famicom Mini Unlock:** Generate an unlock `.ips` patch or unlocked `.gba` ROM for `F***` cartridges (see [ROM Expansion & Classic NES Unlock](ROM-Expansion-and-Classic-NES-Unlock)).

---

## Tab 2: Asset Browser & Previewer

1. Switch to **2. Asset Browser & Previewer**.
2. Click **Generate Asset Map** to scan the loaded ROM across 149 registered GBA formats, or click **Import Asset Map JSON** to load an existing `formatkit.asset-map.v1` file.
3. Filter the **Discovered Assets** list using the search box (by ID, `0x` offset, or format/codec) or the semantic category pills across the top.
4. Click any entry to inspect it in **Preview & Surgical Replace**:
   - **Graphics / Tiles:** Pick a detected **Palette** and **Sub-Palette (16-color BGR555)**, adjust **Tiles / Row** (`Auto`, `1`–`32`, or `Custom`) and **Zoom** (`1x`, `2x`, `4x`).
   - **Composite Tilemaps:** When a tilemap entry is selected, choose a paired **Composite Tileset**, set **Map Width (Tiles)** (`16`, `32`, or `64`) and `8bpp` if needed, then click **Render Composite**.
   - **Inline Audio Preview:** When an audio entry is selected, click **Play**, **Stop**, or **Download .wav**.
   - **Archive / Table Inspector & Inline `gba.data.schema` Editor:** Browse archive entries or edit structured JSON directly, then click **Patch Schema & Download .gba** or **Queue Schema Edit to Mod Studio**.
   - **Hex + ASCII Inspector:** Jump to any `0x` offset at the bottom of Tab 2 to inspect raw ROM bytes 256 bytes at a time.
5. Export or replace an asset:
   - Click **Extract / Download Bytes** to save the raw/decoded asset.
   - Click **Choose Replacement File**, leave **Allow Relocate** checked if your replacement is larger than the original slot, then click **Repack & Download .gba**, **Download IPS/BPS Patch**, or **Queue to Mod Studio** to combine multiple edits in Tab 5.

---

## Tab 3: Save Editor

The **3. Save Editor** tab works standalone — you do not need to load a ROM first.

1. Switch to **3. Save Editor**.
2. Drop your `.sav`, `.srm`, `.eep`, `.fla`, or `.bin` file onto **Load .sav File** (or click to browse).
   - If a ROM is already loaded, the matching save definition is pre-selected. Otherwise, use **Search Save Definitions (Game Code or Title)** and pick your game from **Save Definition** (1,451 built-in retail definitions).
3. Check the status badges at the top of the card to see whether the save's magic signatures and checksums are valid or need repair.
4. Edit any writable value in the **Decoded Save Fields** table (protected magic/checksum bytes are marked read-only so you cannot accidentally corrupt the header).
5. Save your changes:
   - Click **Fix Checksums** to recompute checksums and synchronize mirrored `CopyGroup` slots without changing field values.
   - Click **Apply Edits & Download .sav** to write your edits, recalculate all checksums/mirrors, and download the repaired save file.
   - Click **Export formatkit.schema/1 JSON** if you want to reuse the game's save schema in the CLI (`gbakit schema`).

> **mGBA & EverDrive / Flashcart Save Size Tip:** Emulators like mGBA and flashcarts like EverDrive GBA often pad `.sav` / `.srm` files to a fixed size (such as 64 KiB or 128 KiB). The Save Editor preserves your file's geometry on export so it drops straight back into your emulator or SD card. Always keep a backup copy of your original save before overwriting it! For full CLI save-editing recipes and troubleshooting, see **[How to Edit & Repair Saves](How-To-Edit-Saves)**.

---

## Tab 4: Data Tables & Schema CSV

1. Switch to **4. Data Tables & Schema CSV**.
2. To load one of the **49 bundled retail-verified flagship schemas** (such as RPG item/monster/move tables), choose it from **Bundled Flagship Schemas** and click **Load**.
3. Or scan any loaded ROM for unknown tables: select **All (Pointer + Record)**, **Pointer Tables Only**, or **Record Tables Only**, set minimum entries, and click **Scan Loaded ROM**, then export a table's schema.
4. Click **Decode to CSV** to render the table rows in the **Editable CSV** box.
5. Edit values directly in the CSV text area (or paste from a spreadsheet), then click **Patch CSV & Download** to write the updated table back into a downloadable `.gba` ROM.

---

## Tab 5: Patcher & Mod Studio

Tab 5 has three cards for applying, creating, and combining patches:

- **Apply Patch (IPS / BPS / UPS):** Drop your original `.gba` ROM (or click **Use Loaded ROM as Original**) and drop a `.ips`, `.bps`, or `.ups` patch file, then click **Apply Patch & Download ROM**. Format detection and BPS CRC-32 validation happen automatically.
- **Create Patch (IPS / BPS / UPS):** Drop the original `.gba` and your modified `.gba`, select **Patch Format** (`BPS` is recommended — it verifies CRC-32 checksums and supports ROMs > 16 MiB), and click **Create & Download Patch**.
- **Multi-Asset Mod Studio (IndexedDB Persisted):** Review all edits queued from Tab 2, export/import your project as `.gbakit-mod.json`, and click **Build Combined Patch** (`.bps` / `.ips` / `.ups`) or **Build Patched .gba**.

> **Note:** Prefer **BPS** over **IPS** whenever your ROM is larger than 16 MiB (for example after expanding to 32 MiB in Tab 1), because IPS uses 24-bit offsets and cannot patch past `0xFFFFFF`.

---

## Tab 6: Audio / BGM Player

1. Switch to **6. Audio / BGM Player** with a ROM loaded. The Workbench lazily scans the ROM across **21 GBA sound engines** (M4A/Sappy, GAX, MusyX, Krawall, Engine 0x05, and more) and populates **Discovered Tracks**.
2. Click any track in the table, pick a **Render Length** (`2s`, `5s`, `10s`, or `15s`), and click **Render Track WAV**.
3. Use the **Channel Mixer (Mute / Solo 0..7)** on the right to isolate individual instruments or channels, or click **Reset Mixer** to re-enable all channels.
4. Click **Download WAV** to save the rendered track to disk.

---

## When to graduate to the `gbakit` CLI

| Need | Browser Workbench | `gbakit` CLI |
| --- | --- | --- |
| Zero-install ROM inspection, save repair, and quick edits | Yes | Requires binary download or Rust build |
| Interactive graphics, tilemap, and audio previews | Yes | Outputs PNG/WAV/SF2 files to disk |
| Automated builds, Git diffs, and CI pipelines | Manual export/import | Scriptable (`gbakit assets replace-batch`, `gbakit patch create`) |
| Unlocking the 90 embedded debug-menu micro-patches | Apply exported IPS in Tab 5 | One command (`gbakit patch debug-menu game.gba -o out.gba`) |
| Large fan translations (hundreds of scripts/assets + ASM hooks) | `.gbakit-mod.json` queue | Full batch workflow (`Translation-Starter-Guide`) |

---

## What you learned

By completing this tutorial, you can now:

- Inspect any GBA ROM's header, checksum, peripherals, and free space locally in WebAssembly without uploading files.
- Browse, preview, and replace mapped graphics, tilemaps, audio, and `gba.data.schema` tables.
- Edit and checksum-repair battery save files across 1,451 retail titles.
- Apply or create `.bps`, `.ips`, and `.ups` patches and build multi-asset mods in your browser.

## Next steps

- **[How to Edit & Repair Saves](How-To-Edit-Saves)** — full GUI + CLI save editing, mGBA/EverDrive sizing rules, and checksum repair details.
- **[Getting Started with `gbakit`](Getting-Started)** — install and run the `gbakit` CLI from your terminal.
- **[Translation Starter Guide](Translation-Starter-Guide)** — end-to-end fan-translation workflow with text relocation, shared-tile auditing, and atomic batch builds.
- **[Debug Menus](Debug-Menus)** — browse all 90 verified debug-menu micro-patches.
