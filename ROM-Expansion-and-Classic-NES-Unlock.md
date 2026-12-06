# ROM Expansion & Classic NES / Famicom Mini Unlock (`gbakit v0.2.4`)

> **[← Home](Home)** · **[Getting Started](Getting-Started)** · **[Modding Showcase](Modding-Showcase)** · **[Common Data Formats](Common-Data-Formats)**

`gbakit v0.2.4` (`3bf815eb`) adds two dedicated ROM modding and patching workflows:
1. **`gbakit rom expand`** — safe GBA cartridge ROM expansion up to the 32 MiB Wait State 0 flat bus limit (`0x08000000..=0x09FFFFFF`) with automatic `--allow-relocate` free-space discovery.
2. **`gbakit patch classic-nes-unlock`** — a generic, one-size clean-room Stage 2 anti-piracy unlocker and `.ips` generator for Nintendo's **Classic NES Series / Famicom Mini (`F***`)** cartridges.

---

## 1. Safe GBA ROM Expansion (`gbakit rom expand`)

The Game Boy Advance Wait State 0 cartridge bus maps up to **32 MiB** (`0x08000000..=0x09FFFFFF`) of flat ROM address space. Standard retail cartridge mask ROMs use power-of-two sizes (`1 MiB`, `2 MiB`, `4 MiB`, `8 MiB`, `16 MiB`, or `32 MiB`), and erased NOR flash reads as `0xFF`.

### CLI Usage

```sh
# Expand a ROM to the next standard power-of-two size (e.g. 8 MiB -> 16 MiB) with 0xFF fill:
gbakit rom expand game.gba --next-pow2 -o game-expanded.gba [--json]

# Expand a ROM to an explicit target size (supports K/M/KiB/MiB suffixes or raw byte counts):
gbakit rom expand game.gba --size 16M -o game-16m.gba [--fill 0xFF] [--json]

# Expand to a 4-byte-aligned non-power-of-two size (for custom/test builds):
gbakit rom expand game.gba --size 12M --exact -o game-12m.gba
```

### Options & Behavior

| Flag | Default | Description |
| --- | --- | --- |
| `--size <spec>` / `-s` | *(required unless `--next-pow2`)* | Target expanded size (`1M`..`32M` or byte count; must be `> input.len()` and `<= 32 MiB`). |
| `--next-pow2` | `false` | Automatically expand to the next power-of-two cartridge size (`1/2/4/8/16/32 MiB`). |
| `--fill <byte>` | `0xFF` | Fill byte written to the appended free-space tail (`0xFF` matches erased NOR flash). |
| `--exact` | `false` | Allow any 4-byte-aligned size up to `32 MiB` instead of enforcing power-of-two sizes. |
| `-o` / `--output <path>` | *(required)* | Output expanded `.gba` path. |
| `--json` | `false` | Emit structured `ExpandReport` JSON (`original_size`, `expanded_size`, `added_bytes`, bus range, advisories). |

### Integration with `--allow-relocate` & Patch Distribution (`>16 MiB`)

- **Zero-config relocation:** Because `gbakit rom expand` fills the appended tail with `0xFF` by default, `gbakit gfx replace`, `gbakit audio replace`, `gbakit text replace`, and `replace_extent_in_rom` (`--allow-relocate`) immediately discover and allocate into the newly expanded tail without manual offset hunting.
- **IPS 16 MiB ceiling (`>16 MiB` → use BPS or UPS):** The legacy IPS format uses 24-bit offsets and cannot address bytes at or above `0x01000000` (`16 MiB`). When expanding past 16 MiB (e.g., to `32 MiB`), `gbakit rom expand` emits a non-fatal advisory recommending **BPS** or **UPS** for patch distribution:
  ```sh
  gbakit patch create original.gba expanded-mod.gba -o mod.bps --format bps
  ```

---

## 2. Classic NES / Famicom Mini (`F***`) Unlock (`gbakit patch classic-nes-unlock`)

Expanding a protected 1 MiB Classic NES / Famicom Mini ROM (or running it on a flashcart with writable SRAM / without EEPROM / on a non-prefetch emulator) trips built-in anti-piracy and anti-emulation checks. `gbakit patch classic-nes-unlock` unlocks **100% of protected `F***` releases** generically with zero per-game keys or hardcoded offsets.

### Two-Stage Compressed Boot Architecture

Every Nintendo Classic NES / Famicom Mini ROM (`46/47` retail releases, excluding iQue `FICC`) uses a two-stage compressed boot loader:
1. **Stage 1 (BIOS `SWI 0x11` LZ77):** Uncompressed boot code (`0x080000CC` on 1 MiB / `0x080000D4` on 4 MiB) calls BIOS `LZ77UnCompWram` to unpack Stage 1 (`276 B` on all 35 protected ROMs) into IWRAM `0x03007400`, setting `r6` to the Stage 2 source pointer.
2. **Stage 2 (Headerless Yaz0-style LZSS, `compress.yaz0-raw`):** Stage 1 sets `WAITCNT` (`0x04000204`) = `0x4014` and decompresses Stage 2 (`28–51 KiB`) into VRAM `0x06000000..dst_end`, then jumps to `0x06000080`. Stage 2 runs boot init (Check 4) and DMAs runtime segments into IWRAM `0x03000000` (NES CPU/PPU emulator + Check 1) and EWRAM `0x02F30000` (`EEPROM_V124` + Checks 2 & 3).

Because all four checks reside inside the Yaz0-compressed Stage 2 payload, a raw byte search on the `.gba` file will not find them. `gbakit` decompresses Stage 1 → locates and decompresses Stage 2 (`gba_compress::yaz0`) → applies the exact single-pattern patches → recompresses Stage 2 in-place (zero-padding any slack), or falls back to relocating Stage 2 into free/tail ROM space via a 12-byte boot trampoline at `entry + 0x28` (`0x080000F4` on 1 MiB / `0x080000FC` on 4 MiB) without disturbing `[0x0800011C]` (which the runtime uses to locate the embedded NES ROM).

### All Four Anti-Piracy Checks (6 Bytes Total)

Four single-pattern signatures match **100%** of occurrences with **0 multi-matches** and **0 false negatives** across all 35 protected retail `F***` ROMs (`27` 1 MiB cart titles + `8` FDS titles):

| Check | Scope | Runtime Location (`FP7E`) | Mechanism & Failure Symptom | Patch Size & Edit |
| --- | --- | --- | --- | --- |
| **1. ROM-Mirror (`$4016` Joypad Strobe)** | `27/27` 1 MiB cart titles *(absent on all 8 FDS titles)* | IWRAM `0x03003274..0x0300329C` | Compares `ROM[0x08000000 + off]` vs `ROM[0x08300000 + off]` on every NES `$4016` controller strobe. Expanding past 1 MiB breaks the 3 MiB mirror, causing **controls to silently freeze** on the title screen. | **1 B**: `0x08` → `0xE8` (`stmeq r1!, {r2, lr}` → `stm r1!, {r2, lr}`) |
| **2. Writable SRAM Probe** | `35/35` protected titles | EWRAM `0x02F302B0..0x02F302F6` | Writes/reads back `0x0000..0xFFFF` at `0x0E000000`. Writable flashcart SRAM completes with `r4 = 0x10000`, tripping **`"Game Pak Error"`**. | **2 B**: `13 D1` → `13 E0` (`bne` → unconditional `b`) |
| **3. EEPROM Block Write-Verify** | `35/35` protected titles | EWRAM `0x02F302F8..0x02F3032A` | Reads & verifies build ID in EEPROM block (`0x1F` for 4K, larger block for 64K). Non-zero status trips **`"Game Pak Error"`**. | **2 B**: `05 0C` → `00 25` (`lsrs r5, r0, #16` → `movs r5, #0`) |
| **4. ARM7TDMI Pipeline SMC** | `35/35` protected titles | VRAM `0x0600025C..0x06000278` | Overwrites an instruction already in the ARM7TDMI 3-stage fetch pipeline. Without prefetch emulation, stores `0x00` to `[sp + 0x9b6]` and **hangs on a black screen**. | **1 B**: `0x00` → `0xFF` (`mov r1, #0` → `mov r1, #0xff`) |

### Why the Quadratic / PRNG Tail Is Safe Free Space

All 35 protected ROMs fill unused trailing ROM space with a deterministic quadratic recurrence (`8b00 8b20 8a40 ...`). **No code verifies or checksums this tail.** Its sole purpose is anti-`0xFF` filler so that Check 1 (`0x08000000` vs `0x08300000`) mismatches on an unmirrored `0xFF` flashcart even when the frame counter indexes into unused ROM space.
- Overwriting the tail while keeping the original 1 MiB / 4 MiB ROM size trips **0 checks**.
- Expanding a 1 MiB cart ROM to 2–32 MiB trips **Check 1**; patching Check 1 (`--mirror-only` or full unlock) makes both the tail and expanded space completely safe.

### CLI Usage

```sh
# Generate a standalone .ips unlock patch (auto-detected from .ips extension, or pass --ips):
gbakit patch classic-nes-unlock pacman.gba -o pacman-unlock.ips [--json]

# Produce a directly unlocked .gba ROM (patches all 4 checks):
gbakit patch classic-nes-unlock pacman.gba -o pacman-unlocked.gba [--json]

# Patch ONLY Check 1 (ROM-mirror) for safe ROM expansion while keeping original SRAM/EEPROM/SMC checks:
gbakit patch classic-nes-unlock pacman.gba -o pacman-mirror.ips --mirror-only

# Full expansion workflow for a 1 MiB Classic NES cart (unlock + expand to 8 MiB):
gbakit patch classic-nes-unlock pacman.gba -o pacman-unlocked.gba
gbakit rom expand pacman-unlocked.gba --size 8M -o pacman-8m.gba
```

### Verification (`33/33` Retail Corpus + Live `libmgba` Proof)

- **Corpus verification:** Verified across **33 / 33** canonical manifest `F***` ROMs (`24` protected 1 MiB cart + `6` protected FDS + `3` unprotected Wave 1 JP cleanly detected as already unlocked; `0` multi-matches, `0` false negatives).
- **Live `libmgba.so.0.10` proof (`FP7E` *Classic NES Series: Pac-Man*):**
  - Unpatched 8 MiB expanded `FP7E` boots to title (`90b180c2d27a8777`), but pressing `START` freezes controls (Check 1 tripped).
  - Unlocked 8 MiB expanded `FP7E` (both `--mirror-only` 1 B and full 6 B unlock with tail wiped and no EEPROM) boots cleanly and starts gameplay **pixel-identical to retail** (`c446b04a4c4beabe`).
