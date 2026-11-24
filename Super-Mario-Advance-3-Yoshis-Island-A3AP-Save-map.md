> **[← Back to Super Mario Advance 3 - Yoshi's Island](Super-Mario-Advance-3-Yoshis-Island-A3AP)** · **[Save Data Index](Save-Data)** · Release Key: `A3AP-r0-c80b956254d01759` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/super-mario-advance-3-yoshis-island-a3ap/super-mario-advance-3-yoshis-island-a3ap.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/super-mario-advance-3-yoshis-island-a3ap/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report — Super Mario Advance 3: Yoshi's Island (Europe, En/Fr/De/Es/It)

- Release Key: `A3AP-r0-c80b956254d01759`
- Game Code / Header Family: `A3AP` / `A3A`
- ROM SHA-256: `c80b956254d01759dda43395b455e4c39abdb8a5335405159ea33680f02e84ee`
- Save Media (as supplied): `EEPROM 64K` (8192-byte `.sav`)

All findings below are derived exclusively from the files in this workspace: `saves/cap-00-future-0.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c`, `ghidra/save_related_functions.c`, `ghidra/callgraph.json`, and standard public GBA hardware facts (EEPROM bus at `0x0D000000` via DMA3 `0x040000D4`, SRAM/Flash at `0x0E000000`, EWRAM `0x02000000`, IWRAM `0x03000000`). No third-party game-specific wiki, decompilation, or walkthrough material was consulted.

## 1. Executive Summary & Overall Confidence

**Overall Confidence: MEDIUM**

What was **proven** (code + byte-level verification against the real `.sav`):

- The complete low-level EEPROM I/O stack: bitstream read/write primitives, a generic DMA3 transfer helper, an IRQ-disable/restore wrapper, a write-with-readback-verify routine, and two retry-wrapped "bulk record" read/write entry points.
- Two distinct **checksum algorithms** are implemented in the save-validation code, and **both were verified byte-for-byte against the actual `.sav` file** (see §4). This is the strongest result in this report.
- The EEPROM's 8192-byte address space is organized into fixed-size, 8-byte "records" (consistent with a 1024-record / 64 Kbit EEPROM), and the capture shows a clear, reproducible **primary/backup redundancy pattern**: every structure that is checksum-protected exists twice, byte-identical, at a fixed offset apart.
- The top-level boot sequence: `FUN_08002418` (RAM/BIOS init) unconditionally calls `func_0x080fc2d8`, which is the save-subsystem's "validate everything, repair on mismatch" entry point, confirming all of this logic runs once at boot/title before any gameplay.

What **remains open** (HYPOTHESIS / UNKNOWN):

- The exact semantic meaning of several fixed/constant-looking fields (e.g. the `0x00004E20` field in the file-slot header, and the 4-byte prefix `00 03 09 94` preceding the `"0PYA"` tag in each per-slot level-data block). These values did not match any checksum/complement/XOR formula tested against the bytes around them, and only **one** `.sav` sample is present in this workspace, so no cross-sample diffing was possible to separate "constant" fields from "variable" ones.
- The internal layout of the 768-byte per-file-slot level/progress data beyond its first 8-byte tag header; the Ghidra decompilation of `FUN_080fbdf0`/`FUN_080fc180` shows byte/halfword copies and clears into a `0x300`-byte RAM buffer but the per-field semantics (per-level completion flags, coin counts, etc.) are not exposed by the pointer-aliased (`_DAT_*`) Ghidra output available here.
- Whether the "global config" 8-byte record (offset `0x10`/`0x20`) represents sound/options settings, a "last played file" pointer, or something else — only its checksum mechanics are confirmed, not its payload semantics.

## 2. Physical Media, Slot Geometry & Redundancy

- **Media**: EEPROM, addressed in 8-byte records by the low-level driver (`FUN_0813249c`/`FUN_0813254c`/`FUN_08132628`/`FUN_08132680`). The supplied `.sav` is 8192 bytes = 1024 records of 8 bytes, consistent with a 64-Kbit EEPROM (`EEPROM 64K` as declared).
- **Written extent**: Only records `0`–`319` (byte offsets `0x0000`–`0x09FF`) contain any non-zero/non-erase content in the sample; all bytes from `0x0A00` to the end of the file (`0x1FFF`) are `0x00`. Bytes inside the written extent that have never been touched read back as `0xFF` (the classic EEPROM "erased" value), while bytes past the written extent read back as `0x00` in this capture — most likely an artifact of how the emulator/capture tool materializes a never-allocated backing file, not a real hardware distinction. **Confidence: CONFIRMED_STATIC (byte observation); the 0x00-vs-0xFF distinction's cause is HYPOTHESIS.**
- **Record/slot map** (all offsets verified against `saves/cap-00-future-0.sav`):

| Offset range | Size | Role | Redundancy |
|---|---|---|---|
| `0x0000`–`0x000F` | 16B | Unwritten (`0xFF`) | — |
| `0x0010`–`0x0017` | 8B | Global config record — **primary** | paired with backup below |
| `0x0018`–`0x001F` | 8B | Unwritten (`0xFF`) | — |
| `0x0020`–`0x0027` | 8B | Global config record — **backup** (byte-identical to primary) | — |
| `0x0028`–`0x007F` | 88B | Unwritten (`0xFF`) | — |
| `0x0080`–`0x0097` | 24B | File-slot-table header record — **primary** | paired with backup below |
| `0x0098`–`0x00BF` | 40B | Unwritten (`0xFF`) | — |
| `0x00C0`–`0x00D7` | 24B | File-slot-table header record — **backup** (byte-identical to primary) | — |
| `0x00D8`–`0x00FF` | 40B | Unwritten (`0xFF`) | — |
| `0x0100`–`0x027F` | 384B | **File Slot 0**, primary copy (level/progress data, 8-byte tag header + body) | paired with backup below |
| `0x0280`–`0x03FF` | 384B | **File Slot 0**, backup copy (byte-identical header to primary) | — |
| `0x0400`–`0x057F` | 384B | **File Slot 1**, primary copy | paired with backup below |
| `0x0580`–`0x06FF` | 384B | **File Slot 1**, backup copy | — |
| `0x0700`–`0x087F` | 384B | **File Slot 2**, primary copy | paired with backup below |
| `0x0880`–`0x09FF` | 384B | **File Slot 2**, backup copy | — |
| `0x0A00`–`0x1FFF` | 5632B | Never written in this sample | — |

**How the slot geometry was mapped (confidence: CONFIRMED_STATIC for the stride, CONFIRMED_VERIFIED for the byte-identity of each primary/backup pair):**
`FUN_080fc2d8` (the master boot-time validator, §3) loops exactly 3 times calling `FUN_080fbdf0` once per iteration — the literal `3` loop bound matches the 3 observed 768-byte file-slot regions. `FUN_080fbdf0` copies a `0x300`-byte (768-byte) RAM buffer out via `FUN_080fb1ec`/`FUN_080fb290`, matching the 768-byte slot stride measured directly in the file (`0x400-0x100 = 0x300`, `0x700-0x400 = 0x300`). Within each 768-byte slot, the primary/backup split at the halfway point (`+0x180 = 384`) was found empirically: every slot's first 8 bytes at offset `+0` and `+0x180` are byte-identical (`0003099430505941` in all 6 cases, verified in Python), and the same primary/backup byte-identity holds for the global-config record (`0x10`≡`0x20`) and the file-header record (`0x80`≡`0xC0`).

**Selection rule**: Not directly observable from a single static capture (no divergent primary/backup pair exists in this sample to show which one "wins"). From the code in `FUN_080fb3ac` and `FUN_080fb85c` (§3), the rule is: read the primary copy, validate its checksum; if invalid, read the backup copy and validate; if the backup is valid, copy it into the primary slot (self-healing). If **both** fail checksum, the code falls through to re-initializing the record from a fixed default and rewriting both copies. **Confidence: CONFIRMED_STATIC** (proven by code control flow; not exercised against a corrupted sample in this workspace).

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level EEPROM hardware I/O driver (`ghidra/save_related_functions.c`)

| Addr | Role | Notes |
|---|---|---|
| `0x0813241c` | **DMA3 bitstream transfer primitive.** Programs a transfer via the EEPROM serial bus at `0x0D000000`, then polls a status halfword for the DMA-busy bit (`& 0x8000`) until clear. This is the generic "shift N bits in/out over the EEPROM serial line" building block. | Confidence: CONFIRMED_STATIC |
| `0x0813249c` | **EEPROM record READ.** Builds a 6-bit (or similarly short) address bitstream for the given record index, sends it via two `FUN_0813241c` calls (address-select phase, then 64-bit/8-byte data-read phase from `0x0D000000`), then unpacks 4×16-bit words of data (MSB-first bit-serial unpack) into the caller's output buffer. Bounds-checks `param_1` (record index) against a stored EEPROM record-count constant before proceeding. | Confidence: CONFIRMED_STATIC |
| `0x0813254c` | **EEPROM record WRITE.** Serializes the 8-byte payload (`param_2`) plus the target record address into a write bitstream, wraps the actual bus write with an IRQ-disable (`FUN_08132350`) / IRQ-restore (`FUN_081323d8`) pair, writes via `FUN_0813241c`, then polls the EEPROM "busy" bit at `0x0D000000` (bit 0) until the write completes (or a cancel flag is set), consistent with the real EEPROM write-cycle-busy protocol. | Confidence: CONFIRMED_STATIC |
| `0x08132350` / `0x081323d8` | **IRQ-disable / IRQ-restore pair**, bracketing the EEPROM write's critical DMA section (standard GBA practice — EEPROM transfers must not be interrupted). | Confidence: CONFIRMED_STATIC |
| `0x08132628` | **Write verify (read-back-compare).** Calls `FUN_0813249c` to read back the record just written and compares all 4 words against the data that was supposed to be written; returns a non-zero status on mismatch. | Confidence: CONFIRMED_STATIC |
| `0x08132680` | **Write-with-retry.** Calls `FUN_0813254c` (write) then `FUN_08132628` (verify); retries up to 3 times total before giving up and returning the last failure status. This is the "safe single-record write" primitive. | Confidence: CONFIRMED_STATIC |

Caller graph for this layer (from `ghidra/callgraph.json`): `0x08132680 → {0x0813254c → {0x08132350, 0x081323d8, 0x0813241c}, 0x08132628 → {0x0813249c → {0x0813241c}}}`. `0x08132680` itself has **no caller inside the 163 traced functions** of `ghidra/decompiled.c`; its only observed callers are the higher-level `FUN_080fb318`/`FUN_080fb290` wrappers described next, reached via the `func_0x08132680(...)` pseudo-call syntax that Ghidra emits for cross-module calls not re-decompiled inline.

### 3.2 Mid-level "N-record" read/write wrappers (`ghidra/decompiled.c`)

| Addr | Role | Caller-chain mapping |
|---|---|---|
| `0x080fb290` | **Read N consecutive 8-byte records**, retrying each record up to 3 times via `func_0x0813249c`; calls `func_0x080fb0d8()` (an error/abort handler) on persistent failure. | Callers (from `callgraph.json`): `0x080fb3ac`, `0x080fb85c`, `0x080fbdf0` — i.e. every high-level validator reads through this wrapper. |
| `0x080fb318` | **Write N consecutive 8-byte records**, retrying each record up to 3 times via `func_0x08132680`; calls `func_0x080fb1a8()`/`func_0x080fb11c()` (distinct error handlers depending on record count) on persistent failure. | Callers: `0x080fb3ac`, `0x080fb5f0`, `0x080fb6f4`, `0x080fb768`, `0x080fbc98`, `0x080fbd44` — every write path in the save subsystem funnels through this one function. |
| `0x080fb1ec` | memset-style RAM clear (used to zero RAM mirrors before re-reading/re-initializing). | Callers: `0x080fb674`, `0x080fbdf0`, `0x080fc180`. |
| `0x080fb20c` | memcpy-style RAM copy (used to stage data between RAM mirror and the record buffer passed to `0x080fb290`/`0x080fb318`). | Callers: `0x080fb7dc`, `0x080fb85c`, `0x080fbdf0`, `0x080fc180`. |
| `0x080fb23c` | Thin read wrapper around `func_0x08132318` with its own 3-retry loop before falling back to `func_0x080fb0d8()`. Used to probe a single status byte before a bigger structure read. | Callers: `0x080fb3ac`, `0x080fb7dc`, `0x080fb85c`, `0x080fbdf0`. |

### 3.3 High-level validators (the checksum/repair logic) and how each mutates the in-RAM mirror before flushing

| Addr | Role | How it mutates RAM (`0x02xxxxxx`/`0x03xxxxxx`) before flush |
|---|---|---|
| `0x080fb5f0` | **Global config writer.** Takes `(field_index, value)`. Writes `value` into byte `field_index` of **two** separate in-RAM mirrors (`_DAT_080fb65c`+idx and `_DAT_080fb660+_DAT_080fb664`+idx — almost certainly the "current" and "shadow/pending" copies of the same 6-byte payload), recomputes the one's-complement-sum16 checksum over the 6 payload bytes, stores it at the head of the record buffer, then calls `FUN_080fb318(2, buf, 1)` to flush to EEPROM record 2 (primary), and conditionally also `FUN_080fb318(4, buf, 1)` to flush to record 4 (backup) when the backup is not already in sync. | Confidence: CONFIRMED_VERIFIED (checksum formula proven in §4). |
| `0x080fb3ac` | **Global config validator/repairer**, run at boot. Reads record 2 (`FUN_080fb290`), XORs/validates a "cancel" flag, computes the same checksum over the 6 payload bytes and compares to the stored value; on mismatch, falls through to read record 4 (backup) and repeat; if the backup also fails, it synthesizes a fresh record (zeroing fields, computing `~sum` over the payload) and writes it back via `FUN_080fb318` to both records 2 and 4. | Confidence: CONFIRMED_STATIC (control flow); CONFIRMED_VERIFIED for the checksum math itself. |
| `0x080fb674` | **File-slot-header "promote backup to primary" helper.** Zero-clears a 24-byte (`0x18`) RAM buffer, byte-copies the candidate (passed-in) 24-byte record into it, then patches 4 fixed fields at fixed sub-offsets (consistent with re-stamping the tag/const/counter fields described in §4 after a raw copy). | Confidence: CONFIRMED_STATIC. |
| `0x080fb6f4` / `0x080fb768` | **File-slot-header record writer (primary / backup variants).** Looks up a small 2-byte-per-entry jump/offset table to locate the destination record index, writes the 24-byte record via `FUN_080fb318(..., 3)` (3 records × 8 bytes = 24 bytes), and — if a separate "slot occupancy" byte differs from expectation — also calls `FUN_080fb5f0` to update the global config record. This is the direct evidence that a file-slot write can cascade into a global-config write (cross-structure dependency). | Confidence: CONFIRMED_STATIC. |
| `0x080fb7dc` | **File-slot-header checksum compute + stage.** Zeroes the checksum halfword inside the 24-byte RAM buffer, sums all 24 bytes (`sVar2`), stores the sum back into the same halfword (self-referential additive checksum, verified in §4), stages the buffer via `FUN_080fb20c`, then calls `FUN_080fb6f4()` and conditionally `FUN_080fb768()` to flush both copies. | Confidence: CONFIRMED_VERIFIED (checksum formula proven in §4). |
| `0x080fb85c` | **File-slot-header validator/repairer**, run at boot (called once by `0x080fc2d8`, immediately after the global-config validator). Reads the primary 24-byte record, memcmp's its tag/body against an expected reference embedded in ROM, recomputes the additive checksum and compares; on any mismatch cascades through the backup copy, then (if both fail) rebuilds via `FUN_080fb674`+`FUN_080fb7dc` and re-flushes. | Confidence: CONFIRMED_STATIC (control flow); CONFIRMED_VERIFIED for the checksum math. |
| `0x080fbc98` / `0x080fbd44` | **Per-file-slot level-data record writer (primary / backup variants).** Looks up a record index from a small table indexed by `(file_slot, level_group)` and writes a 30-byte (`0x1e`) chunk via `FUN_080fb318(..., 0x1e)`; on a detected mismatch also calls `FUN_080fb5f0` to bump the global config record — i.e. the global config record appears to also track "which file slot/level group was last touched." | Confidence: CONFIRMED_STATIC. |
| `0x080fbdf0` | **Per-file-slot level-data validator/repairer**, called 3 times (once per file slot) by `0x080fc2d8`. Clears a `0x300`-byte (768-byte) RAM buffer, reads the slot's primary copy, validates a per-slot tag/magic byte sequence plus an additive checksum (`FUN_080fbc6c`, a plain 16-bit sum over `0x78` = 120 halfwords = 240 bytes of the staged buffer), and on mismatch falls through to the backup copy and ultimately to `FUN_080fbb64` (a scoring/aggregation pass, not itself a checksum). | Confidence: CONFIRMED_STATIC. |
| `0x080fc180` | **Fresh file-slot initializer.** Clears a `0xF0`-byte (240-byte) sub-buffer, zero-stamps a long list of fixed-offset fields (consistent with level-complete flags / item counts / a bitmask table), recomputes the `FUN_080fbc6c` checksum, and conditionally writes the backup copy via `FUN_080fbd44`. Invoked from inside `FUN_080fbdf0`'s repair path. | Confidence: CONFIRMED_STATIC. |
| `0x080fc2d8` | **Master save-subsystem boot entry point.** Calls `FUN_080fb3ac()` (global config), then `FUN_080fb85c()` (file-slot header table), then loops exactly 3 times calling `FUN_080fbdf0()` (one per file slot). | Confidence: CONFIRMED_VERIFIED — `0x080fc2d8` is called unconditionally from `FUN_08002418` (the game's RAM/BIOS initialization routine, decompiled.c line ~156), which is itself part of the ROM's boot path. This nails down the trigger context: **the entire save-validation chain runs once per power-on/soft-reset, before the title screen.** |

### 3.4 Full caller chain summary (boot → hardware)

```
FUN_08002418 (RAM/BIOS init, boot)
  -> func_0x080fc2d8  [master save validator]
       -> FUN_080fb3ac        [global config validate/repair]
            -> FUN_080fb23c   -> func_0x08132318 (status probe, 3x retry)
            -> FUN_080fb290   -> func_0x0813249c -> FUN_0813241c  [EEPROM record read]
            -> FUN_080fb318   -> func_0x08132680 -> {0x0813254c (write) -> 0x08132350/0x081323d8/0x0813241c,
                                                      0x08132628 (verify) -> 0x0813249c -> 0x0813241c}
       -> FUN_080fb85c        [file-slot header validate/repair]
            -> FUN_080fb20c, FUN_080fb23c, FUN_080fb290, FUN_080fb5f0, FUN_080fb674,
               FUN_080fb6f4, FUN_080fb768, FUN_080fb7dc   (all funnel down to FUN_080fb290/FUN_080fb318)
       -> FUN_080fbdf0 x3     [per-file-slot level-data validate/repair, one call per slot]
            -> FUN_080fb1ec, FUN_080fb20c, FUN_080fb23c, FUN_080fb290, FUN_080fbc6c,
               FUN_080fbc98, FUN_080fbd44, FUN_080fc180, FUN_080fbb64
```

This chain was built by intersecting the static call lists in `ghidra/callgraph.json` with the explicit `func_0x08132680(...)`/`FUN_080fb318(...)` call sites visible in `ghidra/decompiled.c`, then confirming the top via a text search for who calls `func_0x080fc2d8` (exactly one caller found: `FUN_08002418`).

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic/tag strings observed in the `.sav`

| Offset | Bytes (hex) | ASCII | Context |
|---|---|---|---|
| `0x0080`, `0x00C0` | `30 50 57 4d 33 41 4d 53` | `"0PWM3AMS"` | First 8 bytes of the 24-byte file-slot-table header record (primary and backup). |
| `0x0104`, `0x0284`, `0x0404`, `0x0584`, `0x0704`, `0x0884` | `30 50 59 41` | `"0PYA"` | Bytes 4–7 of the 8-byte tag header at the start of each of the 6 file-slot primary/backup regions. |

These strings were found purely by inspecting the raw bytes of `saves/cap-00-future-0.sav`; no outside source was used to interpret them. `verified_in_code` is marked `false` in the JSON because the ASCII bytes themselves are not visible as string literals anywhere in `ghidra/decompiled.c` (the available decompilation is pointer/offset-based, `_DAT_*`-labelled, with no recovered rodata strings) — only the surrounding checksum/record-handling code that **operates on** these bytes was traced.

### 4.2 Checksum Algorithm A — "6+2" one's-complement sum16 (global config record)

- **Formula**: `stored_checksum (2 bytes, big-endian, at record offset 0–1) == (0xFFFF − sum(payload_bytes[2..8])) & 0xFFFF`
- **Covered range**: bytes 2–7 of the 8-byte record (6 payload bytes).
- **Stored location**: bytes 0–1 of the same record.
- **Code proof**: `FUN_080fb5f0` (decompiled.c lines ~1770–1799) computes `uVar2 = sum(pbVar3[0..5])` then stores `~uVar2` — a 16-bit one's complement — immediately before calling `FUN_080fb318` to flush. `FUN_080fb3ac` performs the mirror-image check on read (lines ~1649–1763).
- **Python verification** (run against `saves/cap-00-future-0.sav`):

```
Record @ 0x10: fe c8 01 01 01 01 da 59
  payload[2:8]        = 01 01 01 01 da 59
  stored checksum      = 0xFEC8   (bytes[0:2], big-endian)
  computed checksum     = (0xFFFF - sum(payload)) & 0xFFFF = 0xFEC8
  MATCH
Record @ 0x20 (backup): identical bytes to 0x10 -> MATCH
```

**Confidence: CONFIRMED_VERIFIED.**

### 4.3 Checksum Algorithm B — self-referential additive sum16 (file-slot-table header record)

- **Formula**: `stored_checksum (2 bytes, big-endian, at record offset 14–15) == sum(all 24 bytes of the record, with bytes 14–15 temporarily set to 0) & 0xFFFF`
- **Covered range**: the full 24-byte record (with the checksum field itself zeroed during computation — a standard "self-inclusive" checksum pattern).
- **Stored location**: bytes 14–15.
- **Code proof**: `FUN_080fb7dc` (decompiled.c lines ~1917–1951) explicitly zeroes `*(short *)(iVar1 + _DAT_080fb84c) = 0;` then sums all 24 bytes (`bVar6 < 0x18` loop) and stores the sum back into that same halfword. `FUN_080fb85c` performs the matching validation on read.
- **Python verification**:

```
Record @ 0x80 (primary): 30 50 57 4d 33 41 4d 53 00 00 4e 20 00 00 02 a9 00 00 00 00 00 00 00 03
  stored checksum (bytes[14:16], BE) = 0x02A9
  computed (sum of all 24 bytes, bytes[14:16] zeroed) = 0x02A9
  MATCH
Record @ 0xC0 (backup): identical bytes -> MATCH
```

**Confidence: CONFIRMED_VERIFIED.**

### 4.4 Per-file-slot level-data checksum (`FUN_080fbc6c`)

- **Formula (code-level only)**: plain additive 16-bit sum over `0x78` (120) halfwords (240 bytes) of a staged RAM buffer, no complement.
- **Status**: the summed region is a RAM-side staging buffer assembled by `FUN_080fb20c`/`FUN_080fb1ec` from parts of the 768-byte EEPROM slot plus fixed constants; it is **not** a contiguous 240-byte span of the raw `.sav` file, so it could not be verified directly against `saves/cap-00-future-0.sav` bytes with the tools available in this workspace (no RAM/emulator trace capturing the assembled buffer is present in `states/`, which is empty for this release).

**Confidence: CONFIRMED_STATIC** (algorithm proven from code) but **NOT verified against file bytes** — flagged as an open item in §6/open_questions.

### 4.5 Unidentified constant-looking fields

- `0x0088` (and its backup `0x00C8`): `00 00 4E 20` (= 20000 decimal, big-endian) — tested against every checksum/XOR/complement hypothesis over every other span in the 24-byte record; no match found. Byte-identical between primary and backup, so either a true constant (version/build tag) or a field that has simply never changed in this single sample.
- `0x0100` (and the 5 other slot-header starts): `00 03 09 94` preceding the `"0PYA"` tag — same treatment, same result (no match found).

**Confidence: HYPOTHESIS/UNKNOWN** — see §6 for the counterfactual test that would resolve this (vary gameplay state, re-capture, diff).

## 5. Complete Field Map Table

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in `.sav` | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000`–`0x000F` | 16B | bytes | unknown | none observed | none observed | all `0xFF` | UNKNOWN | Untouched EEPROM region; no code path writes here in the traced function set. |
| `0x0010`–`0x0017` | 8B | checksum(2B,BE) + bytes(6B) | `0x02xxxxxx` (exact mirror addr not recovered — `_DAT_080fb65c`/`_DAT_080fb660`) | `FUN_080fb5f0` → `FUN_080fb318(record=2)` | `FUN_080fb3ac` → `FUN_080fb290(record=2)` | `fe c8 01 01 01 01 da 59` | CONFIRMED_VERIFIED | Checksum formula proven in §4.2; payload semantics (what the 6 bytes mean) unresolved — single sample only. |
| `0x0018`–`0x001F` | 8B | bytes | — | none | none | all `0xFF` | UNKNOWN | Gap between primary/backup global-config records. |
| `0x0020`–`0x0027` | 8B | checksum(2B,BE) + bytes(6B) | same as `0x0010` (backup mirror) | `FUN_080fb5f0` → `FUN_080fb318(record=4)` | `FUN_080fb3ac` fallback path → `FUN_080fb290(record=4)` | `fe c8 01 01 01 01 da 59` (identical to `0x0010`) | CONFIRMED_VERIFIED | Backup copy of the global config record; byte-identical, same checksum formula. |
| `0x0028`–`0x007F` | 88B | bytes | — | none | none | all `0xFF` | UNKNOWN | Reserved/unused gap before the file-slot header table. |
| `0x0080`–`0x0087` | 8B | ascii | — | `FUN_080fb674`/`FUN_080fb7dc` → `FUN_080fb6f4` → `FUN_080fb318` | `FUN_080fb85c` → `FUN_080fb290` | `"0PWM3AMS"` | CONFIRMED_VERIFIED (presence+checksum coverage); tag meaning HYPOTHESIS | Magic/signature tag covering the record; part of the checksummed span (§4.3). |
| `0x0088`–`0x008B` | 4B | u32 BE (hypothesis) | — | same as above | same as above | `00 00 4E 20` (20000) | HYPOTHESIS | Constant across primary/backup; no checksum/derivation relationship found against any other field in the record. |
| `0x008C`–`0x008D` | 2B | bytes | — | same as above | same as above | `00 00` | UNKNOWN | Part of checksummed span; value always 0 in this sample. |
| `0x008E`–`0x008F` | 2B | u16 BE (hypothesis) | — | same as above | same as above | `02 A9` (681) | HYPOTHESIS | Looks like data, but is actually consumed as the **checksum field** for the whole 24-byte record (§4.3) — verified. |
| `0x0090`–`0x0096` | 7B | bytes | — | same as above | same as above | all `0x00` | UNKNOWN | Reserved/padding inside the checksummed span. |
| `0x0097` | 1B | u8 | — | same as above | same as above | `0x03` | HYPOTHESIS | Could be a slot-table version/count field (literal `3` matches the 3-file-slot loop bound in `FUN_080fc2d8`), but not independently confirmed. |
| `0x0098`–`0x00BF` | 40B | bytes | — | none | none | all `0xFF` | UNKNOWN | Gap between primary and backup file-slot header records. |
| `0x00C0`–`0x00D7` | 24B | (same layout as `0x0080`) | — | `FUN_080fb768` → `FUN_080fb318` | `FUN_080fb85c` fallback → `FUN_080fb290` | identical to `0x0080`–`0x0097` | CONFIRMED_VERIFIED | Backup copy; same checksum formula, verified independently. |
| `0x00D8`–`0x00FF` | 40B | bytes | — | none | none | all `0xFF` | UNKNOWN | Gap before File Slot 0. |
| `0x0100`–`0x0103` | 4B | bytes (hypothesis) | — | `FUN_080fbc98`/`FUN_080fbd44` → `FUN_080fb318` | `FUN_080fbdf0` → `FUN_080fb290` | `00 03 09 94` | HYPOTHESIS | No checksum/derivation match found; constant across all 6 slot copies in this sample. |
| `0x0104`–`0x0107` | 4B | ascii | — | same as above | same as above | `"0PYA"` | CONFIRMED_VERIFIED (presence) | Per-slot magic/signature tag, identical across all 3 file slots × 2 copies. |
| `0x0108`–`0x0127` | 32B | bytes | — | `FUN_080fc180` (fresh-init path) | `FUN_080fbdf0` | all `0x00` | UNKNOWN | Zero-filled in this sample; `FUN_080fc180` shows ~15 distinct fixed-offset field writes in this region (level flags / counters per its code), not individually resolved to byte offsets with confidence here. |
| `0x0128` | 1B | bitflags (hypothesis) | — | `FUN_080fc180` | `FUN_080fbdf0` | `0x80` | HYPOTHESIS | Single set high bit; plausible "slot initialized/valid" flag; not proven against a slot where this bit is clear. |
| `0x0129`–`0x027F` | ~342B | bytes | — | (same writer chain) | (same reader chain) | all `0x00` | UNKNOWN | Not independently resolved; likely per-level progress data per `FUN_080fbdf0`'s 30-byte (`0x1e`) sub-chunk writes, but sub-offsets not recovered. |
| `0x0280`–`0x03FF` | 384B | (mirrors `0x0100`–`0x027F`) | — | `FUN_080fbc98` backup path | `FUN_080fbdf0` fallback | byte-identical to `0x0100`–`0x027F` | CONFIRMED_VERIFIED (byte-identity) | Backup copy of File Slot 0. |
| `0x0400`–`0x057F` | 384B | (mirrors File Slot 0 primary layout) | — | same writer family, slot index 1 | same reader family | byte-identical header (`00 03 09 94 30 50 59 41`) to Slot 0 | CONFIRMED_VERIFIED (byte-identity of header) | File Slot 1, primary copy. |
| `0x0580`–`0x06FF` | 384B | (mirrors Slot 1 primary) | — | backup path | fallback path | byte-identical to `0x0400`-header | CONFIRMED_VERIFIED | File Slot 1, backup copy. |
| `0x0700`–`0x087F` | 384B | (mirrors Slot 0/1 primary layout) | — | slot index 2 | slot index 2 | byte-identical header to Slots 0/1 | CONFIRMED_VERIFIED | File Slot 2, primary copy. |
| `0x0880`–`0x09FF` | 384B | (mirrors Slot 2 primary) | — | backup path | fallback path | byte-identical to `0x0700`-header | CONFIRMED_VERIFIED | File Slot 2, backup copy. |
| `0x0A00`–`0x1FFF` | 5632B | bytes | — | none observed | none observed | all `0x00` | UNKNOWN | Never written by any traced function; consistent with "3 file slots max" and no further EEPROM usage by this title within the traced function set. |

## 6. Save Fuzzing & Counterfactual Verification Plan

All mutations below should be applied to a **copy** of `saves/cap-00-future-0.sav`, loaded into the emulator from the paired `gameplay.ss`/pre-save `.ss` states once those are captured for this release (the `states/` directory is currently empty for this checkpoint — no paired `.ss` states are available yet in this workspace, so none of the predictions below have been empirically run; this is a plan, not a result).

1. **Global config checksum repair test** (validates Algorithm A, §4.2)
   - Mutation: flip one bit in payload byte `0x0012` (e.g. `0x01 → 0x03`) without touching the checksum at `0x0010`–`0x0011`.
   - Checksum repair: recompute `(0xFFFF − sum(bytes[0x12:0x18])) & 0xFFFF` and write it (big-endian) to `0x0010`–`0x0011`.
   - Predicted effect (unrepaired): `FUN_080fb3ac` detects the mismatch on next boot, falls back to the backup record at `0x0020` (still valid/unmutated), and silently restores `0x0010` from it — i.e. **the mutation should be invisible** after one boot cycle unless the backup (`0x0020`) is mutated identically.
   - Predicted effect (both copies mutated identically, checksum repaired): no visible behavior change is predicted unless byte `0x0012` is proven to correspond to a visible setting (e.g. sound on/off, text language) — currently unknown; this is itself a secondary test of what the field controls.

2. **File-slot header tamper + both-copies-corrupt test** (validates the redundancy/repair policy of §2 and Algorithm B)
   - Mutation: corrupt the checksum field at `0x008E`-`0x008F` on **both** the primary (`0x0080`) and backup (`0x00C0`) records (e.g. zero them).
   - Predicted effect: `FUN_080fb85c` fails validation on both copies and takes the "rebuild from scratch" path (`FUN_080fb674` + `FUN_080fb7dc`) — predict the file-select screen either shows all 3 slots as "new/empty" or the game visibly re-initializes the slot table on next boot. This is the clearest externally-observable counterfactual in this report.

3. **Per-slot tag corruption test** (tests whether `"0PYA"` at `0x0104` is load-bearing or decorative)
   - Mutation: corrupt `0x0104`–`0x0107` (the `"0PYA"` ascii bytes) in the File Slot 0 primary copy only, leave the backup at `0x0284` intact.
   - Predicted effect: on boot, `FUN_080fbdf0` should detect the primary/backup mismatch (via `FUN_080fbc6c`'s additive checksum over the staged buffer) and silently restore Slot 0's primary from its backup — i.e. **no visible change**, serving as a direct test of whether the tag bytes are included in the `FUN_080fbc6c` checksum span.

4. **Unidentified constant-field mutation** (resolves the `0x0088`/`0x0100` open questions from §4.5)
   - Mutation: change `0x0088`–`0x008B` from `00 00 4E 20` to some other value in both primary and backup copies, with the Algorithm B checksum correctly repaired.
   - Predicted effect: **unknown by design** — this is an information-gathering mutation. If the game boots normally with no visible difference, the field is likely a build/version stamp. If the game detects an "invalid version" and force-rebuilds the slot table (same visible signature as test 2), the field is a guarded version/magic check not caught by the additive checksum alone.
   - Required follow-up: capture a **second** independent `.sav` from a different playthrough/session to see whether this field (and the `0x0100` `00 03 09 94` field) ever actually varies — this cannot be determined from the single sample available in this workspace.

5. **Protocol negative — out-of-range record write**
   - Not a byte mutation but a code-level observation worth stating as a negative test: `FUN_0813249c`/`FUN_0813254c` both bounds-check the record index against a stored record-count constant before touching the bus (`if (param_1 < *(ushort*)(...))`), so a save file artificially extended beyond the 1024-record (8192-byte) boundary should be silently ignored by the read/write primitives rather than causing an out-of-bounds bus access — a fresh/restore-repeat control worth confirming empirically once `.ss` states exist for this release.
