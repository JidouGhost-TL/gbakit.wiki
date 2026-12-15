# How to Apply a GBA Patch (`.bps`, `.ips`, `.ups`)

> **[← Home](Home)** · **[Browser Workbench Guide](Workbench-Guide)** · **[Playing & Dumping Saves](Playing-and-Dumping-Saves)** · **[Debug Menus](Debug-Menus)**

Apply a `.bps`, `.ips`, or `.ups` patch to a Game Boy Advance (`.gba`) ROM to install a fan translation, a debug-menu unlock, a Classic NES unlock, or a gameplay mod — with no programming or Rust required.

Patches distributed on this wiki contain **only byte differences** (no copyrighted game data), so you must supply your own unmodified `.gba` ROM dump.

---

## Prerequisites

- An **unzipped** `.gba` ROM matching the exact region and revision listed for the patch.
- A `.bps`, `.ips`, or `.ups` patch file.
- One of the following patchers:
  - **[Offline Browser Workbench ↗](https://jidoughost-tl.github.io/gbakit/workbench/)** — zero install, runs 100% locally in WebAssembly (**0 bytes uploaded**).
  - **`gbakit` CLI** — download from **[GitHub Releases ↗](https://github.com/JidouGhost-TL/gbakit/releases)** or build from source (see **[Getting Started](Getting-Started)**).

---

## Understand `.bps` vs. `.ips` vs. `.ups`

| Format | Max ROM Size | Checksum Validation | When to Use |
| --- | --- | --- | --- |
| **`.bps` (Beat Patch System)** | **Full 32 MiB** (and larger) | **Automatic CRC-32** check on both source and output ROMs | **Recommended for all GBA mods**, especially expanded (`> 16 MiB`) ROMs and public fan translations. Refuses to patch the wrong ROM revision. |
| **`.ups` (Universal Patching System)** | **Full 32 MiB** (and larger) | **Automatic CRC-32** check on source and output ROMs | Older GBA ROM-hacking standard (common in *Fire Emblem* and *Pokémon* communities). Fully supported by `gbakit`. |
| **`.ips` (International Patching System)** | **16 MiB ceiling (`0xFFFFFF`)** | **None** (applies offsets blindly) | Legacy small single-hunk patches (such as 15–55 byte debug-menu micro-patches) strictly below `16 MiB`. **Cannot** patch offsets at or above `0x1000000` (16 MiB)! |

> **Why BPS is required for expanded GBA ROMs:** Many GBA translations and mods expand an 8 MiB or 16 MiB cartridge to **32 MiB** (`gbakit rom expand --next-pow2`) to add room for longer English scripts, fonts, or graphics. Because `.ips` uses 24-bit offsets (`0x000000..0xFFFFFF`), it physically cannot address bytes past 16 MiB. Always use **`.bps`** (or `.ups`) for expanded 32 MiB GBA ROMs.

---

## Step 1: Unzip and Back Up Your ROM

1. **Extract from `.zip` / `.7z`:** If your ROM is inside a compressed archive, extract the raw `.gba` file first. Patchers cannot patch zipped archives.
2. **Keep a clean backup:** Store your unmodified `.gba` file in a backup folder and work on a copy.

---

## Step 2: Match Your ROM Region, Revision, and Checksum

GBA games often have multiple regional builds (`E` = USA, `P` = Europe, `J` = Japan) and revisions (`Rev 0`, `Rev 1`, `Rev 2`). Applying a patch to the wrong revision will either fail safely (`.bps`/`.ups`) or produce a crashing ROM (`.ips`).

Check your ROM's Game Code, revision, and SHA-256 hash:

- **In your browser:** Drop your `.gba` file onto the **[Offline Browser Workbench ↗](https://jidoughost-tl.github.io/gbakit/workbench/)** → **1. ROM Inspector & Tools** to see its Game Code, Revision, Header Checksum (`0xBD`), and SHA-256.
- **In a terminal:**
  - `gbakit info "game.gba"` (prints Title, Game Code, Revision, and `0xBD` Header CRC)
  - **Linux:** `sha256sum "game.gba"`
  - **macOS:** `shasum -a 256 "game.gba"`
  - **Windows PowerShell:** `Get-FileHash -Algorithm SHA256 -LiteralPath "game.gba"`

---

## Step 3: Apply the Patch

### Option A: Offline Browser Workbench (Easiest — No Install)

1. Open the **[Offline GBA Browser Workbench ↗](https://jidoughost-tl.github.io/gbakit/workbench/)**.
2. Drag and drop your clean `.gba` ROM onto the top dropzone (or click to browse).
3. Switch to **5. Patcher & Mod Studio**.
4. Drop your `.bps`, `.ips`, or `.ups` patch file onto the patcher dropzone (or select a built-in patch such as a debug menu or Classic NES unlock).
5. Click **Apply & Download Patched ROM**.

Everything runs locally inside your browser tab via WebAssembly — your ROM is never uploaded. For `.bps` and `.ups` files, the Workbench verifies both the source and target CRC-32 checksums before downloading.

### Option B: `gbakit` CLI

Use `gbakit patch apply` with the exact argument order **`<PATCH> <INPUT> <NEW_OUTPUT>`**:

```bash
# Works automatically for .bps, .ups, and .ips patches
gbakit patch apply "translation.bps" "original.gba" "patched.gba"
```

On Windows PowerShell:

```powershell
.\gbakit.exe patch apply "translation.bps" "original.gba" "patched.gba"
```

- **Built-in debug-menu patches (90 titles):** You don't even need a separate patch file — run `gbakit patch test "original.gba"` to check compatibility, then `gbakit patch debug-menu "original.gba" -o "game-debug.gba"`.
- **Classic NES / Famicom Mini (`F***`) unlock:** Run `gbakit patch classic-nes-unlock "original.gba" -o "unlocked.gba"`.

### Option C: Emulator Soft-Patching (Emulators Only)

Emulators such as **mGBA**, **BizHawk**, and **RetroArch (`mGBA` core)** can soft-patch on the fly without modifying your ROM file: place the `.bps`, `.ips`, or `.ups` file in the **same folder** as the `.gba` ROM with the **exact same base filename** (for example, `Game.gba` and `Game.bps`), then launch `Game.gba`.

> **Flashcarts & Hardware (EverDrive GBA, EZ-Flash Omega, Analogue Pocket):** Hardware flashcarts and FPGA handhelds generally **do not** auto-apply soft patches. Always **hard-patch** your ROM with Option A or Option B to produce a standalone `.gba` file before copying it to your SD card.

---

## Step 4: Test Your Patched ROM

Launch `patched.gba` in **mGBA**, **BizHawk**, **RetroArch**, or on real GBA hardware.

- **Verify the `0xBD` header checksum (optional):** Real GBA hardware and strict emulators refuse to boot if header byte `0xBD` is wrong. Check it with `gbakit checksum patched.gba`.
- **Back up your existing `.sav` file first:** Most translations and gameplay mods use standard GBA saves, but debug menus or balance mods can alter flags or inventory. See **[Playing & Dumping Saves](Playing-and-Dumping-Saves)**.

---

## Troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| `.bps` or `.ups` patch fails with a CRC-32 mismatch | Your ROM is a different region/revision (`Rev 0` vs `Rev 1`), already patched, or still zipped | Unzip the `.gba` file, verify its Game Code/Revision/SHA-256 against the patch README, and start from a clean dump. |
| `.ips` patch succeeds, but the game white-screens or crashes | `.ips` has no source checksum check and was applied to the wrong revision, or tried to patch past 16 MiB | Check your ROM's exact revision/SHA-256, or switch to a `.bps` patch if the ROM is > 16 MiB. |
| White screen / Nintendo logo garbled on real GBA hardware | `0xBD` header complement checksum was altered without recomputing | Run `gbakit checksum patched.gba --fix -o patched-fixed.gba --force`. |
| Classic NES / Famicom Mini game shows `"Game Pak error"` on flashcart/emulator | Stage 2 anti-piracy ROM mirroring check failed | Run `gbakit patch classic-nes-unlock` or use Tab 1 of the Browser Workbench (see **[ROM Expansion & Classic NES Unlock](ROM-Expansion-and-Classic-NES-Unlock)**). |

---

## Related

- **[Browser Workbench Guide](Workbench-Guide)** — full click-by-click walkthrough of all 6 tabs
- **[Playing & Dumping Saves](Playing-and-Dumping-Saves)** — emulator & flashcart save management
- **[Debug Menus](Debug-Menus)** — 90 verified one-command debug-menu micro-patches
- **[ROM Expansion & Classic NES Unlock](ROM-Expansion-and-Classic-NES-Unlock)** — expanding to 32 MiB and unlocking `F***` cartridges
