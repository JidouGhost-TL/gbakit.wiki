# How to Edit and Repair GBA Saves

Decode, edit, export, and repair checksums on Game Boy Advance battery save files (`.sav`, `.srm`, `.eep`, `.fla`) across **1,451 built-in retail save definitions** — either in your browser with zero installation or from the command line.

> **Learning objectives:** By the end of this guide, you will be able to:
> 1. Back up and safely inspect a GBA save file in the **Offline Browser Workbench** or via `gbakit save probe` and `gbakit save decode`.
> 2. Edit save fields and repair broken checksums using either the browser GUI or the `gbakit save` CLI while preserving emulator/flashcart file geometry.
> 3. Understand what `gbakit save fix` repairs automatically versus what it safely refuses.

---

## Before you start: Back up your save & check file size

1. **Always work on a copy.** Copy your `.sav` / `.srm` file to `backup.sav` before editing anything.
2. **mGBA & EverDrive / Flashcart Save Size Note:**
   - Native GBA save chips come in five sizes: **EEPROM** (`512 B` or `8 KiB`), **SRAM** (`32 KiB`), and **Flash** (`64 KiB` or `128 KiB`).
   - Many emulators (including mGBA) and flashcarts (such as EverDrive GBA or EZ-Flash) pad `.sav` / `.srm` files to a fixed size (commonly `64 KiB` or `128 KiB`) or append a 16-byte Real-Time Clock (RTC) footer.
   - **Do NOT run `gbakit save trim`** if you plan to load the edited save directly back into an emulator or flashcart that expects a padded size! Only use `save trim` when converting a padded dump down to raw native chip size for archiving or sharing.

---

## Option 1: Edit or repair in your browser (No install)

The fastest way to inspect, edit, or repair a save file is the **[Offline GBA Browser Workbench ↗](https://jidoughost-tl.github.io/gbakit/workbench/)** (100% local WebAssembly — **0 bytes uploaded**).

1. Open the **[Browser Workbench ↗](https://jidoughost-tl.github.io/gbakit/workbench/)** and click **3. Save Editor**. (You do not need to load a ROM.)
2. Drop your `.sav`, `.srm`, `.eep`, `.fla`, or `.bin` file onto **Load .sav File** (or click to browse).
3. Use **Search Save Definitions (Game Code or Title)** to find your game (for example, `BPEE` for *Pokémon Emerald* or `AGSE` for *Golden Sun*) and select it in **Save Definition**.
   - Not sure which 4-character Game Code matches your cartridge? Look it up in **[Save Data](Save-Data)** or check the 4th character for region (`E` = USA, `P` = Europe, `J` = Japan).
4. Review the status badges (valid vs. checksum mismatch) and edit any writable field in the **Decoded Save Fields** table.
5. Export your updated save:
   - Click **Fix Checksums** if you only want to repair broken checksums or sync mirrored slots.
   - Click **Apply Edits & Download .sav** to write your field edits, recalculate all checksums and `CopyGroup` mirrors, and download the repaired file.

For a full walkthrough of all six Workbench tabs, see **[Using the Offline Browser Workbench](Workbench-Guide)**.

---

## Option 2: Edit or repair from the CLI (`gbakit save`)

### Prerequisites

- `gbakit` CLI installed (see **[Getting Started](Getting-Started)**).
- A working copy of your save file (`cp original.sav work.sav`).

### Step 1: Identify the game code and verify the save

If you do not know which game a save file belongs to, probe it first:

```bash
gbakit save probe work.sav
```

Once you have the 4-character game code (e.g., `BPEE`), verify the save's magic signatures and checksums:

```bash
gbakit save verify BPEE work.sav
```

### Step 2: Decode fields to discover field names

List every mapped field name, offset, type, and current value:

```bash
gbakit save decode BPEE work.sav
```

*(For machine-readable output in scripts, append `--json` to any `gbakit save` command.)*

### Step 3: Edit a field (`save set`) or round-trip via JSON (`save export` / `save import`)

Change a single field directly — `gbakit` writes the updated value, syncs any mirrored `CopyGroup` slots, and recomputes all declared checksums automatically:

```bash
gbakit save set work.sav play_time_hours 42 --format BPEE -o edited.sav
```

To edit many fields at once, export the save to JSON, edit the JSON file in any text editor, and import it back:

```bash
gbakit save export work.sav --format BPEE -o save.json
# ... edit save.json ...
gbakit save import save.edited.json --format BPEE -o edited.sav
```

You can also export any of the 1,451 built-in definitions to a declarative `formatkit.schema/1` JSON file for `gbakit schema decode` / `patch` / `verify`:

```bash
gbakit save export-schema BPEE -o bpee.schema.json
```

### Step 4: Repair a damaged save (`save fix`)

If a save file has a mismatched checksum (for example after manual hex editing or a partial flashcart write), repair it into a new file:

```bash
gbakit save fix BPEE damaged.sav -o repaired.sav
```

Verify the repaired file before loading it into your emulator or flashcart:

```bash
gbakit save verify BPEE repaired.sav
```

*(Only if you specifically need raw native chip size rather than an emulator/flashcart padded file, trim trailing padding with `gbakit save trim padded.sav --game BPEE -o trimmed.sav --force`.)*

---

## What `save fix` repairs vs. what it refuses

`gbakit save fix` uses transactional repair (`fix_checksums_safe`) with built-in safety guards so it never fabricates a bogus save out of corrupted data:

| Condition | Behavior | Why |
| --- | --- | --- |
| Valid magic signature + mismatched checksum | **Repairs** checksum(s) and writes output | Recomputes declared checksums (across 54+ algorithms, including encrypted `XorKeyMask` / `DynamicRotate` SRAM and `eeprom_rev8` 8-byte block-reversed EEPROM) |
| Mirrored save slots (`CopyGroup`) out of sync | **Repairs** by syncing mirrors and recomputing all slot checksums | Prevents the game from silently discarding your edit or falling back to an older mirror copy |
| Blank / erased save (`0x00` or `0xFF` fill) | **Refuses** repair | Anti-fabrication guard: a blank chip has no save data to recover |
| Missing or corrupted magic signature | **Refuses** repair | Cannot safely guess where valid records start; repairing checksums over garbage would still fail in-game |
| Overwritten gameplay bytes (e.g., zeroed inventory) | **Does not** reconstruct lost gameplay data | `save fix` only fixes integrity metadata (checksums/mirrors), not erased game state |

> **Note:** Checksum verification confirms structural integrity against `gbakit`'s reverse-engineered schema, but always boot the repaired save in your emulator or flashcart to confirm the game accepts it cleanly.

---

## Troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| Game says "Save file is corrupted" after loading in mGBA / EverDrive | Save file was trimmed or resized to a different byte length than the emulator/flashcart expects | Restore the padded size (skip `save trim`) and re-test from your backup copy. |
| `save set` refuses to edit a field | The field overlaps a magic signature or checksum (`editable: false` guard) | Edit only writable gameplay fields; checksums are updated automatically on write. |
| `save fix` refuses with blank/magic error | Input file is all `0x00`/`0xFF` or wrong game code was passed | Double-check the 4-character game code (including region letter: `E`/`P`/`J`) using `gbakit save probe` or `gbakit info game.gba`. |
| Same game code exists in multiple regions | Region is encoded in the 4th character (`E` = USA, `P` = Europe, `J` = Japan) | Match the exact 4-character code from your ROM header (`gbakit info game.gba`). |

---

## Related

- **[Save Data](Save-Data)** — searchable registry of all 1,451 built-in save definitions and 531 deep save maps.
- **[Late-Game Saves & Unlocks](Late-Game-Saves)** — downloadable late-game `.sav` files and zero-patch hidden unlocks.
- **[Using the Offline Browser Workbench](Workbench-Guide)** — full click-by-click guide to all six Workbench tabs.
- **[Getting Started with `gbakit`](Getting-Started)** — install the CLI and inspect your first ROM.
