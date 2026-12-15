# How to Mod ARM7TDMI / Thumb-1 Code with `gbakit`

> **[← Home](Home)** · **[Ghidra GBA Guide](Ghidra-GBA-Guide)** · **[Translation Starter Guide](Translation-Starter-Guide)** · **[AI Agents & Skills](AI-Agents-and-Skills)**

Locate verified `0xFF` free space, assemble an ARM7TDMI / Thumb-1 hook externally (`devkitARM` / `arm-none-eabi-as` or `armips`), apply byte-guarded `code_mods` atomically with `gbakit assets replace-batch`, recompute the `0xBD` header checksum, and export a verified `.bps` patch.

---

## Prerequisites

- **`gbakit` CLI** (`v0.2.9+`) installed (see **[Getting Started](Getting-Started)**).
- An ARM7TDMI assembler on your `PATH`:
  - **GNU Binutils (`devkitARM` / `arm-none-eabi-as` + `arm-none-eabi-objcopy`)**, or
  - **`armips`** (popular for GBA ROM-hacking hook scripts).
- Optional: **Ghidra 12.1.3** with **[`ghidra-gba`](Ghidra-GBA-Guide)** to inspect target functions, literal pools, and call sites.
- A clean backup copy of your `.gba` ROM.

---

## 1. GBA ROM Bus Addressing (`0x08000000` Wait State 0)

Unlike banked 8-bit/16-bit consoles, the GBA maps up to **32 MiB** of cartridge ROM linearly at **Wait State 0 (`0x08000000..0x09FFFFFF`)**:

```text
cpu_address = 0x08000000 + file_offset
file_offset = cpu_address - 0x08000000
```

- **Example:** Ghidra address `0x08012340` is raw `.gba` file offset `0x012340`.
- **Thumb bit-0 rule:** In ARM7TDMI, Thumb function pointers in pointer tables, `BX rN` targets, and `LDR pc, [...]` vectors have **bit 0 set** (`0x08012341` points to Thumb code at file offset `0x012340`).
- **Header protection (`0x00..0xBF`):** Never overwrite the 192-byte AGB header unless intentionally changing the entry branch (`0x00..0x03`) or metadata. If bytes `0xA0..0xBC` change, header checksum `0xBD` must be recomputed.

---

## 2. Find Safe `0xFF` Free Space (or Expand the ROM)

Before placing new code, confirm you are writing into genuinely unused `0xFF` padding:

1. **Inspect free space & boot reachability:**
   ```bash
   gbakit info game.gba --json
   gbakit analyze trace game.gba --json
   gbakit rom tables game.gba --min-entries 8
   ```
2. **Or query the public `rom-map.json`:** Check `summary.max_free_run_bytes` and `banks` from `/data/rom-maps/<slug>.json` (see **[AI Agents & Skills](AI-Agents-and-Skills)**).
3. **Need more space?** Safely expand an 8 MiB or 16 MiB ROM up to the 32 MiB GBA bus limit (fills new space with `0xFF` by default):
   ```bash
   gbakit rom expand game.gba --next-pow2 -o work.gba --json
   ```
   *(See **[ROM Expansion & Classic NES Unlock](ROM-Expansion-and-Classic-NES-Unlock)** for Classic NES `F***` mirroring notes.)*

---

## 3. Assemble a Thumb-1 / ARM7TDMI Hook

### Option A: GNU `arm-none-eabi-as` (devkitARM / Linux / macOS)

Write `hook.s` (Thumb-1 example):

```asm
.syntax unified
.cpu arm7tdmi
.thumb

hook:
    push {r0-r3, lr}
    @ ... Thumb-1 hook body (replay displaced instructions + custom logic) ...
    pop  {r0-r3, pc}
```

Assemble to a flat binary and print the hex bytes for `batch.json`:

```bash
arm-none-eabi-as -mcpu=arm7tdmi -mthumb hook.s -o hook.o
arm-none-eabi-objcopy -O binary hook.o hook.bin
python3 -c 'print(" ".join(f"{b:02X}" for b in open("hook.bin","rb").read()))'
```

### Option B: `armips`

If you use `armips`, assemble your hook to a binary or `.ips`/`.bps` patch, then either paste the resulting hex bytes into `code_mods` (with an `expected` guard) or reference the patch file directly (`{"label": "armips-hook", "patch": "hook.bps"}`) inside `batch.json`.

> **Thumb `BL` range note:** A 4-byte Thumb `BL` instruction can reach `±4 MiB` (`±0x400000`) from the call site. If your free space is further away (e.g., in an expanded 32 MiB region), use a small 8-byte Thumb veneer (`ldr rN, [pc, #0]; bx rN; .word target|1`, ensuring 4-byte alignment) or an ARM branch veneer.

---

## 4. Apply Byte-Guarded `code_mods` Atomically (`replace-batch`)

Use `gbakit assets replace-batch` instead of raw hex edits so every code patch is **byte-guarded**, **collision-checked**, and **combined atomically** with any graphic, text, or data-table edits.

First ensure you have an asset map (`asset-map.json`) from the public JSON API or `gbakit map generate game.gba -o asset-map.json --force`.

Create `batch.json`:

```json
{
  "order": "code-mods-first",
  "allow_overlap": false,
  "code_mods": [
    {
      "label": "install-thumb-hook",
      "offset": "0x012340",
      "expected": "00 B5 00 00",
      "bytes": "00 F0 10 F8"
    },
    {
      "label": "hook-body-in-free-space",
      "offset": "0x7F0000",
      "expected": "FF FF FF FF",
      "bytes": "0F B5 0F BD"
    }
  ],
  "replacements": []
}
```

Key `BatchSpec` rules:

- **`"order": "code-mods-first"`** (default) applies `code_mods` before `replacements` (or use `"replacements-first"`).
- **`"expected"` byte guard:** `gbakit` checks that the base ROM has those exact bytes at `"offset"` before writing `"bytes"`. If you accidentally supply the wrong ROM revision, the command aborts cleanly with exit code `1`.
- **`"allow_overlap": false`** prevents two code mods — or a code mod and a graphic/table replacement — from silently overwriting each other (or the `0x00..0xC0` AGB header).
- **External patches:** You can also include `"patch": "path/to/mod.bps"` (or `.ips`) inside `code_mods`. Relative paths resolve relative to **`batch.json`'s parent directory**.

Run `replace-batch`:

```bash
gbakit assets replace-batch game.gba asset-map.json \
  --spec batch.json \
  -o patched.gba \
  --map-out asset-map.patched.json \
  --force --json
```

`replace-batch` automatically recomputes the GBA `0xBD` header complement checksum once after all hunks and replacements are applied.

---

## 5. Verify Checksum & Export a Distributable `.bps` Patch

If you modified the ROM outside `replace-batch`, verify or repair the `0xBD` header checksum directly:

```bash
gbakit checksum patched.gba --json
# Repair if needed:
gbakit checksum patched.gba --fix -o patched.gba --force --json
```

Create a `.bps` patch (supports full 32 MiB ROMs and includes source/target CRC-32 checks) and round-trip verify it:

```bash
gbakit patch create game.gba patched.gba -o my-codemod.bps --format bps
gbakit patch apply my-codemod.bps game.gba check.gba
sha256sum patched.gba check.gba
```

Confirm both SHA-256 hashes match, then test `patched.gba` in **mGBA** or on real hardware.

---

## Troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| `replace-batch` aborts with an `expected` byte mismatch | Wrong ROM region/revision (`Rev 0` vs `Rev 1`), or Ghidra address `0x08xxxxxx` was not converted to file offset | Subtract `0x08000000` from Ghidra ROM addresses and confirm your ROM's Game Code/Revision with `gbakit info`. |
| Hook jumps into garbage or crashes with undefined instruction | Missing bit `0` (`target \| 1`) on a Thumb `BX`/pointer-table target, or 2-byte/4-byte alignment issue on `ldr [pc]` | Ensure Thumb targets have bit 0 set for `BX`/pointers, and align `.word` literal pools to 4 bytes (`.balign 4`). |
| `replace-batch` refuses overlap inside `0x00..0xC0` | Intentional header/entry-branch edit blocked by default header guard | Pass `--allow-overlap` (or `"allow_overlap": true`) only when intentionally patching the AGB header, then verify `gbakit checksum`. |
| `.ips` patch fails on an expanded 32 MiB ROM | `.ips` has a hard 16 MiB (`0xFFFFFF`) offset limit | Use `--format bps` (recommended) or `--format ups` on `gbakit patch create`. |

---

## Related

- **[Ghidra GBA Guide](Ghidra-GBA-Guide)** — disassemble ARM7TDMI/Thumb code with `ghidra-gba v0.3.0`
- **[How Debug-Menu Patches Work](Debug-Menu-Patches)** — real-world examples of 15–55 byte Thumb scene/jump-table hooks
- **[AI Agents & Skills](AI-Agents-and-Skills)** — `gbakit-codemod.md` skill reference
- **[ROM Expansion & Classic NES Unlock](ROM-Expansion-and-Classic-NES-Unlock)** — expanding to 32 MiB safely
