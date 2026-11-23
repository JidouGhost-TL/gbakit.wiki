> **[← Back to Tactics Ogre - The Knight of Lodis](Tactics-Ogre-The-Knight-of-Lodis)** · **[Save Data Index](Save-Data)** · Release Key: `ATOE-r0-c5b439c2530331f3` · Confidence: `LOW`

**Sample save file:** [download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/tactics-ogre-the-knight-of-lodis/tactics-ogre-the-knight-of-lodis.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/tactics-ogre-the-knight-of-lodis/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report: Tactics Ogre - The Knight of Lodis (USA) [ATOE]

Release Key: `ATOE-r0-c5b439c2530331f3`

## 1. Executive Summary & Overall Confidence

**Overall Confidence: LOW**

This packet contains **no verifiable save-format evidence**. Both primary evidence sources are empty or negative:

- The only `.sav` sample, `saves/cap-00-future-0.sav` (65536 bytes), is **100% `0xFF`** — every single byte is the factory-blank fill value. `saves/hexdump_and_diffs.txt` independently confirms **0 active (non-blank) byte ranges**. There is no written save data of any kind to analyze, diff, or checksum against.
- `ghidra/save_related_functions.c` lists exactly 2 "MMIO-seed" candidate functions (`FUN_08159c34`, `FUN_08159d7c`), each flagged with **zero callers and zero callees** in `ghidra/callgraph.json`. On inspection, both functions are **not save I/O at all** — they are a matched pair of generic signed/unsigned 32-bit integer division routines (restoring-division shift-and-subtract algorithms), consistent with compiler-emitted `__divsi3`/`__udivsi3`-style runtime support code. Each calls a division-by-zero trap stub (`func_0x08159bb0`, an unresolved external/library symbol) when the divisor is zero. Neither function touches any GBA save-hardware address space.
- A corpus-wide search of `ghidra/decompiled.c` (370 decompiled functions, address range `0x08000768`–`0x0815d448`) for every standard GBA save-I/O signature — SRAM/Flash region `0x0E000000`, EEPROM region `0x0D000000`, DMA3 control (`0x040000D4`), the Flash command bytes `0x5555`/`0x2AAA`, any `0x04000xxx` I/O-register reference, any `DAT_02xxxxxx`/`DAT_03xxxxxx` (EWRAM/IWRAM) global reference, and the strings `checksum`/`crc` — returned **zero matches**.
- The declared SDK save tag `FLASH_V126@2415824` (ROM file offset `0x24DCD0` → ROM address `0x0824DCD0`) lies **far outside the trace-covered decompiled address range** (`0x08000768`–`0x0815d448`). The emulator trace that seeded this decompilation never executed code anywhere near the declared Flash SDK tag, so there is no decompiled caller chain reaching it in this packet.

**What was proven:** The `.sav` capture is unwritten/blank, and the two functions nominated as MMIO seeds are false positives (division routines, not save I/O).

**What remains entirely open:** The actual save-writer/reader/checksum routines, the slot/redundancy layout, the field map, and the real behavior of the `FLASH_V126` SDK tag. None of this can be derived from the current workspace. A re-capture with gameplay that actually reaches an in-game save action (and a trace that covers the `0x0824DCD0` region) is required before any further mapping is possible.

## 2. Physical Media, Slot Geometry & Redundancy

- **Declared SDK tag:** `FLASH_V126` at ROM file offset `2415824` (`0x24DCD0`), suggesting the title's SDK was built against a 128KB (or 64KB) Macronix/Sanyo-style Flash driver revision 126. This is a **string/tag-table hint only** — it is not corroborated by any reachable decompiled code in this packet.
- **Capture size:** `saves/cap-00-future-0.sav` is 65536 bytes (64KB), consistent with either a 64KB Flash part (`flash512`) or a half-populated 128KB Flash part. It is **not** consistent with EEPROM (512B/8KB) or standard SRAM (32KB) sizes, which weakly supports `flash512`/`flash1m`-family media — but this is inferred solely from the file's byte length, not from any driver code.
- **Fill byte:** `0xFF` across the entire 64KB capture (confirmed in Python, see §4). This is the expected erased-Flash/erased-SRAM idle state, and is consistent with a save region that has **never been written** by the game (no completed save operation observed in this capture).
- **Slot/copy count, mirroring, generation counters, selection rule:** **UNKNOWN.** With zero non-blank bytes, there is no magic signature, slot header, or sequence counter to observe. No slot geometry can be inferred.

## 3. Save Writer, Reader & Caller-Chain Architecture

No save-related I/O driver function could be identified in this packet.

### 3.1 Candidate functions re-examined and rejected

| Address | Claimed role | Actual role (clean-room re-derivation) | Evidence |
|---|---|---|---|
| `0x08159c34` | MMIO-seed (save-bus candidate) | Signed 32-bit integer division (restoring shift/subtract algorithm); calls `func_0x08159bb0()` (div-by-zero trap) when divisor is 0; negates result based on operand signs | Full decompilation in `ghidra/save_related_functions.c` / `ghidra/decompiled.c` shows only ALU shift/subtract/sign-fixup logic — no memory access to `0x0E0xxxxx`, `0x0D0xxxxx`, or `0x0400xxxx` at all |
| `0x08159d7c` | MMIO-seed (save-bus candidate) | Unsigned 32-bit integer division, same restoring-division algorithm, unsigned variant (no sign correction) of `0x08159c34` | Same evidence; structurally a matched compiler-runtime pair with `0x08159c34` |

Both functions have **zero callers and zero callees** per `ghidra/callgraph.json` (`"callers": [], "callees": []` for both addresses), meaning the trace that produced this decompilation never observed either function being called, nor observed them calling anything else. They cannot be used to reconstruct any save caller chain.

### 3.2 Hardware I/O driver (SRAM/Flash/EEPROM)

**Not found.** A corpus-wide grep of `ghidra/decompiled.c` for every standard GBA save-hardware signature returned no hits:

- SRAM/Flash address space `0x0E000000` region literals: 0 matches
- EEPROM address space `0x0D000000` region literals: 0 matches
- DMA3 control register `0x040000D4`: 0 matches
- Flash unlock command bytes `0x5555`/`0x2AAA`: 0 matches
- Any `0x04000xxx` I/O register literal: 0 matches

This means the 370 functions decompiled in this packet — all drawn from the trace-covered region `0x08000768`–`0x0815d448` — contain **no code path that touches GBA save hardware**, under clean-room interpretation of the available decompilation.

### 3.3 Serialization / deserialization & checksum routines

**Not found.** Grep of `ghidra/decompiled.c` for `checksum`/`crc` (case-insensitive) returned 0 matches. No accumulator/XOR/sum loop was identified among the two pre-extracted candidate functions (both are confirmed division routines, see §3.1). The remaining 368 functions in `ghidra/decompiled.c` were not pre-tagged as save-related by the trace-seeding process, and clean-room policy for this packet restricts save-specific claims to the pre-extracted seed set plus directly-traceable callgraph neighbors — of which there are none (0 callers, 0 callees on both seeds).

### 3.4 Caller chains

**None traceable.** `ghidra/callgraph.json` shows both seed addresses with empty `callers` and `callees` arrays. There is no in-RAM save-struct mutation path to document, because no function in this packet writes to any address consistent with a save mirror, and no caller reaches either seed function.

### 3.5 Why the SDK tag's own code is unreachable

The declared SDK tag `FLASH_V126` sits at ROM address `0x0824DCD0`. The decompiled/traced code in this packet spans only `0x08000768`–`0x0815d448` — roughly 8.3MB below the tag's location in ROM-address terms is incorrect framing; concretely, `0x0824DCD0` is about `0x8F888` (~587KB) past the highest traced address `0x0815d448`. The emulator trace that generated this packet's decompilation simply never executed, or never disassembled, any code in the region containing or calling the Flash SDK driver referenced by that tag. No caller chain to the SDK tag exists in this packet by construction.

## 4. Magic Signatures & Checksum / Integrity Algorithm

**No magic signature or checksum could be identified** — the capture contains no written data to search.

### Python verification (actual output against `saves/cap-00-future-0.sav`)

```
>>> data = open('saves/cap-00-future-0.sav','rb').read()
>>> len(data)
65536
>>> all(b == 0xFF for b in data)
True
>>> from collections import Counter
>>> Counter(data).most_common(5)
[(255, 65536)]
```

Every byte in the 65536-byte capture is `0xFF`. There is no magic/signature byte sequence, no non-default value anywhere, and therefore **no checksum field or covered range can be defined, let alone verified**. `saves/hexdump_and_diffs.txt` independently reports `Active ranges (0):` for this file, corroborating the Python result.

No checksum algorithm, formula, seed, endianness, or covered range can be asserted. Any claim here would be fabrication; this section is intentionally left as `UNKNOWN` per the clean-room honesty requirement.

## 5. Complete Field Map Table

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000`–`0xFFFF` (entire 64KB capture) | 65536 | `bytes` | unknown | none identified | none identified | `0xFF` repeated 65536 times (verified in Python, §4) | `UNKNOWN` | No field boundaries observable; the capture has never been written by the game. Byte-level uniformity (`0xFF`) is the only confirmed fact, consistent with erased Flash/unwritten SRAM idle state, not with any mapped field. |

No other rows can be populated. There is no basis in this packet for naming, sizing, or typing any individual field — doing so would require inventing structure not present in either the decompiled code or the `.sav` bytes, which the clean-room rules explicitly prohibit.

## 6. Save Fuzzing & Counterfactual Verification Plan

Because this packet provides **zero paired `.ss` save states** (`states/` is empty — "0 states" per the packet metadata) and a **wholly unwritten `.sav`**, no byte-offset mutation, checksum repair, or reload-based counterfactual can be meaningfully proposed yet. Any mutation plan written against an all-`0xFF` buffer with no known field layout would be pure speculation rather than a falsifiable test.

**Recommended prerequisite steps before a fuzzing plan can be written (process recommendations, not findings):**

1. Re-capture with a playthrough that reaches and completes at least one in-game save action, producing a `.sav` with non-`0xFF` content and (per standing instructions) paired `sav-XX-pre.ss` / `sav-XX-post.ss` states with `.identity.json` sidecars, plus `gameplay.ss` and `final.ss`.
2. Re-run (or extend) the trace-guided decompilation so it covers the code path that is actually invoked by the save action, including the region around ROM address `0x0824DCD0` where the `FLASH_V126` SDK tag resides, so a real hardware I/O driver and checksum routine (if any) can be identified via the standard GBA signatures (`0x0E000000` SRAM/Flash, `0x0D000000`+DMA3 EEPROM, `0x5555`/`0x2AAA` Flash unlock sequence).
3. Once a non-blank `.sav` and a reachable caller chain exist, build the mutation plan around: (a) flipping low-order bytes of any candidate counter/stat field and checking for an observable in-game effect on reload, (b) corrupting any candidate checksum/magic byte and confirming the game's reject/repair behavior, and (c) a save/load mutation control (same mutation applied twice: once before save-flush, once after, to see whether the write path silently overwrites or preserves it).

Until step 1 produces real save bytes, there is nothing concrete to fuzz in this release's workspace.

## Appendix: Evidence Inventory

- `saves/cap-00-future-0.sav` — 65536 bytes, verified 100% `0xFF` via Python (`all(b==0xFF for b in data)` → `True`).
- `saves/hexdump_and_diffs.txt` — corroborates 0 active byte ranges.
- `ghidra/decompiled.c` — 370 functions, address range `0x08000768`–`0x0815d448`; grepped for all standard save-hardware/checksum signatures with 0 matches outside the two seed functions (which are division routines).
- `ghidra/callgraph.json` — 370 entries; both seed addresses (`0x08159c34`, `0x08159d7c`) confirmed to have empty `callers`/`callees` arrays.
- `ghidra/save_related_functions.c` — the 2 pre-extracted seed functions, re-derived in this report as integer division routines, not save I/O.
- `states/` — empty; no paired save states available for this release in this packet.
