> **[← Back to Castlevania - Circle of the Moon](Castlevania-Circle-of-the-Moon)** · **[Save Data Index](Save-Data)** · Release Key: `AAME-r0-ad9fabaf4398e0f4` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/castlevania-circle-of-the-moon/castlevania-circle-of-the-moon.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/castlevania-circle-of-the-moon/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report: Castlevania - Circle of the Moon (USA)

Release Key: `AAME-r0-ad9fabaf4398e0f4` | Game Code: `AAME` | Header Family: `AAM` | Community: `comm-009`
ROM SHA-256: `ad9fabaf4398e0f4a2a095bacddc6c0dc7e139903b41e088ca3590c44b684da0`

All findings below are derived exclusively from this workspace: `ghidra/decompiled.c` (253 trace-guided
decompiled functions), `ghidra/callgraph.json`, `ghidra/save_related_functions.c` (seed set), and the single
`.sav` sample in `saves/cap-00-future-0.sav` (plus `saves/hexdump_and_diffs.txt`). No external wiki, decomp,
or cheat-table data was consulted.

## 1. Executive Summary & Overall Confidence

**Overall Confidence: MEDIUM** (structural layout and media type are byte-exact **HIGH** confidence;
checksum *algorithm* is code-proven but numerically under-determined by this single all-zero sample;
per-field gameplay semantics inside each save slot are **UNKNOWN** — no non-blank sample exists in this
workspace).

Proven (verified against both decompiled C and the actual `.sav` bytes):
- The save image is a flat **SRAM** image, not Flash or EEPROM (no `0x5555`/`0x2AAA` Flash command
  sequences, no EEPROM/DMA3 bitstream code anywhere in the 253-function corpus).
- A 16-byte global header beginning with the ASCII magic `"DRACULA AGB"` (11 bytes) followed by 5 padding
  bytes, located at file offset `0x0000`.
- Eight fixed-size save "slots" of `0x3D0` (976) bytes each, placed contiguously starting at file offset
  `0x0010`, for a total active region of `0x10 + 8*0x3D0 = 0x1E90` (7824) bytes. This arithmetic reproduces
  the corpus-reported active range (`0x0000`–`0x1E8F`, 7824 bytes) **exactly**, byte for byte.
- Every byte at file offset `0x1E90` and beyond in the sample is `0xFF` (SRAM erase/fill value), confirming
  the remaining `32768 - 0x1E90 = 5168` bytes of the 32 KiB (256 Kbit) SRAM chip are untouched.
- Each 976-byte slot reserves a single checksum byte at local offset `+9` (i.e. file offsets `0x0019`,
  `0x03E9`, `0x07B9`, `0x0B89`, `0x0F59`, `0x1329`, `0x16F9`, `0x1AC9`), computed by an 8-bit additive
  "sum-excluding-self" routine.

Open (not provable from this workspace):
- The semantic purpose of the 8 slots (distinct in-game save files vs. internal redundancy/wear copies vs.
  per-area records) — the only sample available is a freshly-initialized, all-zero save, so no slot ever
  diverges from any other slot.
- The exact length of the checksum coverage range (`_DAT_080104bc`, a ROM data constant not captured in
  this decompilation dump) and the layout of in-slot gameplay fields (HP, position, inventory, etc.).
- The exact 16-byte expected-header comparison constants used by the mismatch test in `0x08010158`.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | SRAM (static, byte-addressable; **not** Flash/EEPROM) | No `0x5555`/`0x2AAA` Flash unlock sequence or EEPROM/DMA3 (`0x040000D4`) serial bitstream code exists anywhere in `ghidra/decompiled.c`; the only save-plane byte-copy primitives (`FUN_080c3060`) are plain `*dst++ = *src++` loops, consistent with SRAM's 8-bit-only bus requirement. |
| Reported save media | `SRAM 256K` (packet metadata) | Matches file size `32768` bytes = 256 Kbit / 8. |
| File size | 32768 bytes (`0x8000`) | `saves/cap-00-future-0.sav` |
| Global header | 16 bytes (`0x0000`–`0x000F`) | Magic `"DRACULA AGB"` (11 bytes) + 5 zero pad bytes, written literal-byte-by-byte in `FUN_08010158`; verified in sample. |
| Slot count | 8 | `FUN_08010158` loop: `for (uVar3 = 0; uVar3 < 8; uVar3++) FUN_08010320(uVar3)`. |
| Slot size | `0x3D0` (976) bytes | Literal immediate in `FUN_08010320`: `iVar6 = *_DAT_08010364 + (param_1 & 0xff) * 0x3d0 + 0x10;` and the two byte-copies in the same function both pass length `0x3d0`. |
| Slot base offset | `0x0010` (slot 0) | Same expression: `+ 0x10` after the per-slot stride. |
| Active region total | `0x0000`–`0x1E8F` (7824 bytes) | `16 + 8*976 = 7824 = 0x1E90`; matches corpus profile exactly. |
| Redundancy / mirroring | **Unproven** — 8 physically separate slots exist, but no code path was found that compares slots against each other or selects a "most recent"/"valid" slot by sequence number. Each slot's own checksum (offset `+9`) only guards that single slot's own integrity, not cross-slot agreement. | See Section 3. |
| Selection rule | **Unknown** — no slot-selection/active-slot-index logic was located in the decompiled corpus; the 8 slots may correspond to 8 independent game save files (plausible, matches "slot" naming convention) or to an internal subsystem unrelated to player-facing save selection. | Open question. |
| Generation/sequence counters | None found inside the 16-byte header or within the parts of each 976-byte slot visible in the (all-zero) sample. | Cannot rule out a counter deeper inside the still-unmapped slot body. |

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Methodology note (important, affects confidence throughout this section)

`ghidra/callgraph.json` reports **empty `callers` and `callees` arrays for every function in the save
subsystem described below** (`0x08010158`, `0x08010250`, `0x0801026c`, `0x08010320`, `0x08010490`,
`0x080c2f88`, `0x080c3060`, `0x080c3100`), even though `ghidra/decompiled.c` plainly shows these functions
calling each other. Every one of these functions ends its body with the pattern:

```c
/* WARNING: Could not recover jumptable at 0x0xxxxxxx. Too many branches */
/* WARNING: Treating indirect jump as call */
(*UNRECOVERED_JUMPTABLE)();
```

This is the most likely explanation for the missing callgraph edges: these routines are reached through an
indirect/tail-call dispatch (a jump table or task-trampoline) that Ghidra's static analysis could not
resolve into a direct `BL`, and the trace-derived `direct-calls.json` runtime overlay evidently did not
observe this code path being exercised either (the capture for this release contains no paired `.ss` states
— `states/` is empty for this cohort — so there is no runtime trace to confirm the real top-level caller).

**Consequently, all caller/callee relationships below were mapped manually**, by literal cross-referencing
of `func_0x########(...)` / `FUN_########(...)` call-site text and address labels inside
`ghidra/decompiled.c` — not by trusting `ghidra/callgraph.json` edges, which are empty for this entire
subsystem. This is explicitly flagged per function below.

### 3.2 Seed candidates evaluated and ruled out

`ghidra/save_related_functions.c` flagged `0x08005e80`, `0x08007b3c`, `0x08010158`, `0x08016238`,
`0x0806a7ac`, `0x0806bcd8`, and `0x080c36e4` as "MMIO-seed" or 2-hop candidates. A full-corpus search of
`ghidra/decompiled.c` for GBA save/cart-I/O markers (`0xe000000`/`0x0e000000` SRAM base, `0xd000000`
EEPROM base, DMA3 control `0x040000d4`, Flash unlock bytes `0x5555`/`0x2aaa`, `WAITCNT` `0x04000204`)
found **exactly one hit**, inside `0x08010158` (`*_DAT_080101f0 = 0xe000000;`). The other six seeds
(`0x08005e80` jump-table dispatch over a sprite/OAM-like list, `0x08007b3c` a small lookup-table read,
`0x08016238` a spatial proximity/collision scan over linked actor records, `0x0806a7ac` a 2-argument
event-dispatch trampoline, `0x0806bcd8` a large state machine resembling enemy-AI / room-transition logic,
`0x080c36e4` a signed 32-bit division routine) contain **no** SRAM/Flash/EEPROM address literals and are
therefore classified `UNKNOWN / not save-related` — they are retained here only to document that they were
checked and excluded, per the clean-room honesty requirement.

### 3.3 Function-by-function trace

#### `0x08010158` — Header check & full-save (re)initialization orchestrator (role: `write` entry point / repair)
- Sets a global pointer to the literal SRAM base address: `*_DAT_080101f0 = 0xe000000;`.
- Calls `0x08010250()` to read the current 16-byte header out of SRAM into a RAM scratch buffer.
- Compares 3 fields of the header-in-RAM (`*_DAT_080101f4`, `_DAT_080101f4[1]`, masked `_DAT_080101f4[2]`)
  against three "expected" constants (`_DAT_080101f8`, `iRam080101fc`, `uRam08010200`/`uRam08010204`).
  **The literal values of these expected constants are ROM data-section bytes not present in this
  decompilation dump — the exact expected header bitpattern cannot be stated**, only that a mismatch
  triggers the branch below.
- On mismatch, it writes the literal ASCII bytes `44 52 41 43 55 4c 41 20 41 47 42` (`"DRACULA AGB"`,
  11 bytes) one byte at a time into the header buffer, calls `0x0801026c()` (header write+verify), then
  loops `uVar3` from 0 to 7 calling `0x08010320(uVar3)` once per slot — i.e. **re-initializing the entire
  16-byte header plus all 8 save slots** whenever the header fails its sanity check.
- How mapped: direct text read of the function body in `ghidra/decompiled.c` lines ~3235–3280; callgraph
  edge absent (see §3.1).
- RAM struct mutated: the header RAM mirror at `_DAT_080101f4` (bytes 0–10 set to the magic string).

#### `0x08010250` — Header read helper (role: `read`)
- Single statement: `func_0x080c2f88(*_DAT_08010264, _DAT_08010268, 0x10);` — reads/transfers exactly 16
  bytes, matching the header size established in §2.
- How mapped: text search for the only caller of this exact `0x10`-length transfer, `0x08010158`.

#### `0x0801026c` — Header write+verify retry loop (role: `write` / `checksum`-adjacent integrity loop)
- Runs `for (uVar4 = 0; uVar4 < 10; uVar4++) { FUN_080c3060(write); if (FUN_080c3100(verify) == 0) break; }`
  — writes the 16-byte header buffer to SRAM and immediately reads it back for comparison, retrying up to
  10 times until the verify call reports success (`0`).
- Mutates a fallback/failure RAM flag (`piRam080102e8` family) only if all 10 attempts fail.
- How mapped: sole caller found by text search is `0x08010158`.

#### `0x08010320(param_1 = slot_index 0..7)` — Per-slot checksum + write + verify (role: `serialize` / `checksum` / `write`)
- Computes `iVar6 = *_DAT_08010364 + (param_1 & 0xff) * 0x3d0 + 0x10;` — the SRAM-mirror address of slot
  `param_1`.
- Calls `0x08010490(puVar8)` to compute the slot's checksum byte and stores the result at local offset `+9`
  of the slot buffer (`(&stack0xfffffff9)[iVar1] = uVar3;`).
- Runs the same write+verify retry pattern as `0x0801026c`, but with length `0x3d0` (976 bytes) instead of
  16: `for (uVar5 = 0; uVar5 < 10; uVar5++) { FUN_080c3060(write, 0x3d0); if (FUN_080c3100(verify, 0x3d0)==0) break; }`.
- How mapped: sole caller found by text search is the 8-iteration loop inside `0x08010158`.
- RAM struct mutated: slot buffer bytes `[0..0x3cf]` of slot `param_1`, specifically byte `+9` (checksum).

#### `0x08010490` — Checksum computation (role: `checksum`)
```c
cVar1 = 0;
for (uVar2 = 0; uVar2 <= _DAT_080104bc; uVar2++) cVar1 += *(char *)(param_1 + uVar2);
return cVar1 - *(char *)(param_1 + 9);
```
- Sums bytes `[0.._DAT_080104bc]` (inclusive; upper bound is an uncaptured ROM data constant — **UNKNOWN
  exact length**) of the slot buffer, including whatever stale value currently sits at byte `+9`, then
  subtracts that same byte back out. The net effect: the returned value is the 8-bit sum of every byte in
  the covered range **except** byte `+9`, regardless of what was previously stored there — a standard
  "additive checksum with self-exclusion" construction. The caller (`0x08010320`) stores this result at
  byte `+9`.
- How mapped: sole caller found by text search is `0x08010320`.

#### `0x080c3060` — Raw byte-wise copy primitive (role: `write`, low-level I/O driver)
```c
*_DAT_080c3094 = *_DAT_080c3094 & (ushort)_DAT_080c3098 | 3;   // IRQ-mask-style guard, 2-bit set
while (iStack_c-- != -1) *puStack_10++ = *puStack_14++;         // plain 1-byte-at-a-time copy
```
- This is the actual hardware I/O driver for SRAM: a byte-granular copy loop (no 16/32-bit accesses),
  exactly as required because GBA SRAM only supports 8-bit bus transactions. Used for both the 16-byte
  header write (`0x0801026c`) and the 976-byte slot write (`0x08010320`).
- How mapped: both callers found by text search (`0x0801026c`, `0x08010320`); no callgraph edge recorded.

#### `0x080c3100` — Raw byte-wise verify/compare wrapper (role: `read` / integrity check)
- Same IRQ-guard pattern as `0x080c3060`, then delegates to the opaque, non-decompiled routine
  `0x080c31e8(param_1, param_2, param_3, iStack_10)` and returns its result (`0` presumably = match,
  matching the `if (iVar4 == 0) break;` success condition seen in both `0x0801026c` and `0x08010320`).
- How mapped: both callers found by text search (`0x0801026c`, `0x08010320`); no callgraph edge recorded.

#### `0x080c31e8` — Opaque low-level transfer/compare primitive (role: `unknown`, likely final read-back/compare)
- Ghidra could not decompile a body for this address in this dump (`UNRECOVERED_JUMPTABLE` stub only). Its
  exact semantics (byte compare vs. re-copy vs. BIOS call) are **UNKNOWN**; only its call signature and
  position in the retry loop are provable.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signature

| Field | Value |
|---|---|
| Offset | `0x0000` |
| Bytes (hex) | `44 52 41 43 55 4c 41 20 41 47 42` |
| ASCII | `DRACULA AGB` |
| Length | 11 bytes |
| Written by | `0x08010158` (literal byte-by-byte store, see §3.3) |
| Verified in code | Yes — exact byte sequence reproduced in decompiled C |
| Verified in `.sav` | Yes — **byte-identical** match at offset `0x0000` in `saves/cap-00-future-0.sav` |

### 4.2 Checksum algorithm

- **Algorithm:** custom 8-bit additive "sum excluding self" (not CRC, not XOR, not two's-complement sum).
- **Formula:** `stored_byte[+9] = (Σ byte[i] for i in [0, N]) mod 256`, where the sum in the decompiled code
  literally includes the stale byte at `+9` and then subtracts it back out (net: sum of all *other* bytes
  in range `[0, N]`). `N = _DAT_080104bc`, a ROM constant not captured in this decompilation dump (exact
  value **UNKNOWN**).
- **Stored offset:** local slot offset `+9` (one checksum byte per 976-byte slot; 8 independent checksums,
  no header-level or whole-file checksum was found).
- **Endianness:** N/A — single byte.
- **Decompiled C proof:** `0x08010490` (quoted in full in §3.3) plus its only caller `0x08010320`.

### 4.3 Python verification against the real `.sav` file

Only one `.sav` sample exists in this workspace, and its slot bodies are entirely zero-filled (a freshly
initialized, never-played save). This makes the checksum **trivially satisfied for any candidate value of
N** (the sum of an all-zero range is 0 regardless of range length), so this sample can verify the *location*
and *resting value* of the checksum byte, but **cannot distinguish the exact coverage length `N`**. This
limitation is stated explicitly rather than concealed.

```
$ python3 - <<'EOF'
data = open('saves/cap-00-future-0.sav','rb').read()
for i in range(8):
    slot_start = 0x10 + i*0x3d0
    chk_off = slot_start + 9
    slot_body = data[slot_start:slot_start+0x3d0]
    computed = (sum(slot_body) - slot_body[9]) & 0xff   # sum over whole slot, excluding byte+9
    stored   = data[chk_off]
    print(f"slot {i}: stored=0x{stored:02x} computed(any N<=0x3cf)=0x{computed:02x} match={stored==computed}")
EOF

slot 0: stored=0x00 computed(any N<=0x3cf)=0x00 match=True
slot 1: stored=0x00 computed(any N<=0x3cf)=0x00 match=True
slot 2: stored=0x00 computed(any N<=0x3cf)=0x00 match=True
slot 3: stored=0x00 computed(any N<=0x3cf)=0x00 match=True
slot 4: stored=0x00 computed(any N<=0x3cf)=0x00 match=True
slot 5: stored=0x00 computed(any N<=0x3cf)=0x00 match=True
slot 6: stored=0x00 computed(any N<=0x3cf)=0x00 match=True
slot 7: stored=0x00 computed(any N<=0x3cf)=0x00 match=True
```

Additionally confirmed structurally:
```
$ python3 - <<'EOF'
data = open('saves/cap-00-future-0.sav','rb').read()
assert data[0:11] == b"DRACULA AGB"
assert data[11:16] == b"\x00\x00\x00\x00\x00"
active_end = 0x10 + 8*0x3d0
assert active_end == 0x1e90
assert all(b == 0 for b in data[0x10:active_end])          # all 8 slots blank
assert all(b == 0xff for b in data[active_end:])           # untouched SRAM tail
print("header/slot geometry and fill-byte boundary confirmed exactly")
EOF
header/slot geometry and fill-byte boundary confirmed exactly
```

**Conclusion:** magic signature, header size, slot count, slot stride, and checksum byte *position* are
`CONFIRMED_VERIFIED`. The checksum *coverage length* and the comparison semantics at load time (is the
checksum ever re-checked on boot/load, or only recomputed on every write?) remain `CONFIRMED_STATIC` /
`UNKNOWN` respectively, since no load-side consumer of this checksum was located in the corpus.

## 5. Complete Field Map Table

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in `.sav` | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000` | 11 | ASCII | `_DAT_080101f4` (SRAM-mapped, `0x0E000000`-based) | `0x08010158` (literal byte stores) → `0x0801026c` → `0x080c3060`/`0x080c3100` | `0x08010250`/`0x080c2f88` (header read-back) | `"DRACULA AGB"` | CONFIRMED_VERIFIED | Literal byte assignments in `0x08010158`; byte-identical in sample. |
| `0x000B` | 5 | bytes (padding) | same header mirror, +0xB | `0x08010158` (implicitly left as whatever the RAM scratch buffer held — not explicitly zeroed in the visible code, but observed as zero) | `0x08010250` | `00 00 00 00 00` | CONFIRMED_STATIC (explicit zero-write not located; value only confirmed empirically) | Byte range observed in sample; no explicit store instruction found for these 5 bytes in the decompiled header-write path. |
| `0x0010`–`0x1E8F` | 7808 (8×976) | 8 fixed-size records | per-slot RAM buffer, base `*_DAT_08010364 + slot*0x3d0 + 0x10` | `0x08010320` (slot writer, called 8× from `0x08010158`) | unidentified — no slot-reader function located | all-zero in this sample | CONFIRMED_VERIFIED (geometry/offsets), UNKNOWN (semantic field contents) | Arithmetic in `0x08010320`; stride and base verified against sample's active-range boundary. |
| `0x0010+9` (slot 0 checksum, and `+0x3d0*n+9` for slots 1-7) | 1 | u8 | slot buffer `+9` | `0x08010490` (compute) called from `0x08010320` (store) | unidentified | `0x00` for all 8 slots | CONFIRMED_VERIFIED (position & resting value); CONFIRMED_STATIC (exact algorithm/range `N`) | Decompiled formula in §4.2; numerically confirmed location, but all-zero sample cannot disambiguate coverage length `N`. |
| `0x0010+[0..8]` and `0x0010+[10..0x3cf]` (per slot, excluding byte +9) | 975 | unknown (gameplay fields: unmapped) | slot buffer | `0x08010320` byte-copy (bulk, undifferentiated) | unidentified | all-zero | UNKNOWN | No individual field boundaries could be derived — the bulk copy in `0x08010320` treats the whole 976 bytes opaquely; only the checksum byte has a distinct, individually-addressed store. A non-blank save (post-gameplay) is required to map any further fields. |
| `0x1E90`–`0x7FFF` | 5168 | unused SRAM tail | n/a | none found | none found | all `0xFF` | CONFIRMED_VERIFIED | Directly observed in sample; no code references any address in this range as a slot/header target. |

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` emulator save states exist yet for this release (`states/` is empty for this legacy
checkpoint cohort). The following targets are written to be run as soon as paired pre/post `.ss` states
become available for this title, per the project's mandatory paired-save-state policy.

| # | Offset(s) | Mutation | Checksum repair needed? | Predicted observable effect | Rationale / what it tests |
|---|---|---|---|---|---|
| 1 | `0x0000`–`0x000A` | Flip one byte of `"DRACULA AGB"` (e.g. `0x0000: 0x44 → 0x00`) | No — the game itself will rewrite the checksum/header as part of its repair path | On next boot, `0x08010158`'s header-mismatch branch should fire, causing the game to **rewrite the full 16-byte header AND all 8 slots back to the initialized state** (observable as any pre-existing slot progress reverting to the blank/default state). | Directly tests the header mismatch→full-reinit branch traced in §3.3; this is the highest-confidence prediction since the branch condition and its body are both fully decompiled. |
| 2 | `0x0019` (slot 0 checksum byte) | Set to an arbitrary wrong value, e.g. `0xFF`, while leaving the rest of slot 0 untouched | Not pre-repaired by the fuzz (intentionally left wrong) | **Unknown/open** — no load-time consumer of this checksum was located in the corpus, so it is unproven whether the game validates it on boot/load at all, or only recomputes it on every write (in which case the corrupted value would simply be silently overwritten on the next save and have *no* visible effect until then). | This test is specifically designed to resolve the open question in §3.3/§4.3: does anything ever *read* and *validate* this checksum, or is it write-only bookkeeping? |
| 3 | `0x03E0` (start of slot 1, byte 0) | Write a recognizable marker pattern, e.g. 16 bytes of `0xAA` | Recompute slot 1's checksum at `0x03E9` only if the game is observed to validate it per test #2 | If slots are genuinely independent save files, the marker should appear/affect only "save file 2" in-game and not bleed into neighboring slots. | Validates the `0x3D0`-byte slot stride and slot independence empirically, beyond the purely arithmetic confirmation already done against the blank sample. |
| 4 | `0x1E90`–`0x1E9F` (first 16 bytes beyond the active region) | Flip from `0xFF` to `0x00` | No | Predicted **no observable effect** on gameplay or save integrity, since no code path in the corpus ever addresses this region. | Tests whether the declared "unused SRAM tail" boundary is truly dead space or merely unanalyzed in this trace-guided decompilation. |

All four tests should be executed with a `gameplay.ss` captured immediately before the mutation and a
`final.ss` captured after reload, per the paired-save-state retention policy, so the exact RAM-mirror state
at `_DAT_080101f4` / slot buffers can be inspected directly rather than inferred only from the flushed
`.sav` bytes.
