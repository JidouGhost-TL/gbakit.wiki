> **[← Back to Sonic Advance](Sonic-Advance-ASOJ)** · **[Save Data Index](Save-Data)** · Release Key: `ASOJ-r0-017573e07c55da4b` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/sonic-advance-asoj/sonic-advance-asoj.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sonic-advance-asoj/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report — Sonic Advance (Japan) (En,Ja) [ASOJ]

Release key: `ASOJ-r0-017573e07c55da4b`
ROM SHA-256: `017573e07c55da4b13ab8cd98b55710c41d471fd5399d2af1663707a9d02252e`

All findings below are derived exclusively from the files present in this workspace
(`saves/*.sav`, `ghidra/decompiled.c`, `ghidra/save_related_functions.c`,
`ghidra/callgraph.json`) plus standard, publicly documented GBA hardware behavior
(Flash cart I/O at `0x0E000000`, EEPROM/DMA3, memory map). No third-party
game-specific research was consulted.

## 1. Executive Summary & Overall Confidence

**Overall Confidence: MEDIUM**

What was proven:
- The cartridge uses a **Flash 512K (64KB)** save chip at `0x0E000000`, driven by a
  standard AMD/SST-style command-sequence Flash driver (chip-ID autoselect, 4KB
  sector erase, single-byte program, multi-byte program-with-verify-retry). This
  driver is fully present in `ghidra/decompiled.c` and matches the generic GBA Flash
  hardware protocol byte-for-byte (`0xAA`/`0x55` unlock + `0x90`/`0xF0`/`0x80+0x30`/`0xA0`
  command bytes), independent of any game-specific knowledge.
- The two real `.sav` samples in `saves/` show a blank-flash boot (`cap-00`, all `0xFF`)
  followed by a post-save capture (`cap-01`) whose first `0x1000` bytes contain a
  4-byte ASCII magic `"PIRO"`, a 216-entry table of an identical 4-byte filler value,
  ten identical 16-byte blank records, and one distinct 32-byte trailer record. This
  layout was reconstructed and independently verified in Python directly against the
  binary (`saves/cap-01-future-1.sav`).

What remains open:
- The **higher-level serialize/build routine** that actually assembles the `"PIRO"`
  payload and calls into the Flash driver is **not present** in the 86-function
  decompilation set handed to this packet (the seed-extraction was hop-limited to the
  Flash transport layer). Consequently we cannot show RAM-mirror addresses, nor the
  exact caller instruction, for any field in the payload.
- Nearly every traced function in the Flash driver ends in an `UNRECOVERED_JUMPTABLE`
  indirect call (Ghidra could not resolve a computed jump table), so **static caller
  edges into the Flash driver are almost entirely absent** from `ghidra/callgraph.json`.
  The real dispatcher (very likely an SDK-style `flash_command[]` function-pointer
  table indexed by an opcode) is outside the provided decompilation.
- **No checksum, CRC, or integrity field was found** — neither in the traced Flash
  driver code nor as a numerically-consistent byte range in the `.sav` data (verified
  with sum8/xor8/sum16 sweeps below). This is reported as `UNKNOWN`, not assumed absent.
- Only one non-blank sample exists, captured from what looks like a first/default save
  (all record fields are at default/blank values). No field has yet been observed with
  a *non-default* value, so field semantics beyond structural shape are `HYPOTHESIS`.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media type | Flash 512K (64KB) | Packet metadata (`Observed Save Media: Flash 512K`) + Flash command bytes in code targeting `0xE000000` |
| Total `.sav` size | `65536` bytes (`0x10000`) | `saves/*.sav` file size |
| SDK save tag in ROM | none detected | Packet metadata |
| Active (non-`0xFF`) byte span | `0x0000`–`0x0FFF` (4096 bytes); remaining `0xF000`–`0xFFFF` is unmodified erase fill | Python scan of `saves/cap-01-future-1.sav` |
| Number of save "slots"/copies | **1** observed — no duplicate/mirrored copy of the `"PIRO"` block was found elsewhere in the 64KB image | Full-file ASCII/pattern scan found exactly one `b"PIRO"` occurrence |
| Redundancy / mirroring | **None observed.** `cap-00` (pre-save) is fully erased (`0xFF`); `cap-01` (post-save) has exactly one populated region at the start of the chip. No second/backup slot, no alternating bank, no generation counter field was identified. | Diff of `cap-00` vs `cap-01`; full-file scan |
| Generation / sequence counters | None identified | No repeating incrementing field found in the only populated record set (all 10 records are blank/default) |
| Slot selection rule | N/A (single slot observed) | — |

Erase-chip evidence: the Flash sector-erase routine (`0x08099250`, see §3) erases in
**4KB sectors** (standard GBA Flash sector size), and the active region (`0x0000`–`0x0FFF`)
is exactly one sector, consistent with a single-sector "header + slot table" layout.

## 3. Save Writer, Reader & Caller-Chain Architecture

All addresses below come from `ghidra/decompiled.c` / `ghidra/save_related_functions.c`.
This is a classic GBA **Flash command-sequence driver** (AMD/SST-style `0xAA`/`0x55`
unlock bytes), a generic hardware pattern, not game-specific code.

### 3.1 Low-level hardware I/O driver functions

| Addr | Role | Decompiled evidence |
|---|---|---|
| `0x08098c5c` | **Chip ID autoselect** — writes unlock sequence `0xAA`→`0x55`→`0x90` (Software ID Entry), busy-waits a short down-counter, reads two ID bytes via `func_0x08099860` (byte-read helper) at a chip-specific base and at `0xE000000`, then writes `0xAA`→`0x55`→`0xF0` (Software ID Exit / reset), returns `(mfr_id<<8)\|device_id`. | `ghidra/decompiled.c:3392-3424` |
| `0x08098cf4` | **Chip-table dispatch** — calls `FUN_08098c5c()` to read the ID, then linearly scans a chip-descriptor array (`piVar2`) comparing the 16-bit ID field at offset `+0x28`; on match (or end-of-table sentinel `'\0'`) copies 5 chip parameters (`+0x0..+0x13`) plus a function-pointer at `+0x14` into globals `_DAT_08098d70.._DAT_08098d84`, then tail-calls that pointer. This is the classic "detect installed Flash part, select matching driver vtable" pattern. | `ghidra/decompiled.c:3431-3463` |
| `0x08098ed4` | **Timing-critical bank-switch copy helper** — copies a block using a `^1`-toggled pointer (bank/WAITCNT-style double-buffer swap) in a countdown loop. Called explicitly only from `0x08099250` (sector erase) to save/restore state around the erase busy-wait; the identical loop body is also *inlined* (not called) inside `0x08098fbc` and `0x080990dc`. | `ghidra/decompiled.c:3552-3567`; call site `ghidra/decompiled.c:3687` |
| `0x08098fbc` | **Multi-byte Flash program (bank-relative form)** — builds a target address `(param_1<<shift)+param_2+0xE000000` and calls `func_0x08099858(addr, param_3, param_4, &localbuf+1)` — the generic "write N bytes with retry buffer" transport primitive. | `ghidra/decompiled.c:3574-3598` |
| `0x080990dc` | **Multi-byte Flash program (fixed-base form)** — same shape as `0x08098fbc` but with `param_2` as the literal destination and the bank-shifted value added to the *source* side; this is the retry-path variant invoked by `0x08099194`. | `ghidra/decompiled.c:3605-3629` |
| `0x08099194` | **Write-with-verify, 3 retries** — calls `func_0x08099854` (compare/verify primitive) up to 3 times, falling back to `FUN_080990dc` (re-program) whenever verification reports nonzero (failure), breaking out as soon as both the compare and the reprogram succeed. Classic Flash "program, verify, retry on mismatch" loop. | `ghidra/decompiled.c:3636-3651` |
| `0x08099250` | **4KB sector erase** — only runs when `(param_1 & 0xffff) < 0x10` (i.e. sector index 0–15, consistent with 16×4KB = 64KB total chip size); writes `0xAA`→`0x55`→`0x80`, `0xAA`→`0x55`→`0x30` (Sector Erase command) at `(param_1<<shift)+0xE000000`, calls the bank-switch helper `0x08098ed4`, then calls `func_0x08099858(2, addr, 0xff, ...)` to poll erase completion. | `ghidra/decompiled.c:3658-3697` |
| `0x080992ec` | **Single-byte Flash program** — writes `0xAA`→`0x55`→`0xA0` (Byte Program command) then programs one byte via `func_0x08099858(1, dst, src_byte, ...)`. | `ghidra/decompiled.c:3704-3721` |

Shared low-level primitives (bodies are themselves `UNRECOVERED_JUMPTABLE` thunks —
likely BIOS/SWI wrappers resolved only at link/runtime):
- `func_0x08099854` — byte **compare/verify**.
- `func_0x08099858` — generic **N-byte write/poll** transport (address, data, count, scratch).
- `func_0x08099860` — generic **byte read**.
- `0x080997e8` — `software_interrupt(0x0B)` (BIOS `CpuSet`, used for the bank-switch copy).
- `0x08099824` — `software_interrupt(0x05)` (BIOS `VBlankIntrWait`/`Halt`-class SWI, used for erase timing).

No EEPROM (`0x0D000000`/DMA3 `0x040000D4`) or raw SRAM byte-copy pattern was found —
only the Flash command-sequence pattern targeting `0x0E000000`, consistent with the
packet's `Observed Save Media: Flash 512K` metadata.

### 3.2 Serialization / deserialization & checksum routines

**Not present in the provided decompilation.** The 86 functions available are limited
to the Flash transport layer above plus one unrelated subsystem (see note below). No
function in `ghidra/decompiled.c` references the ASCII bytes `"PIRO"`, the repeated
table filler `0x00008CA0`, or the `0xC350` trailer value, so the routine(s) that build
the in-RAM save image before handing it to the Flash driver could not be located or
traced. This is explicitly `UNKNOWN`, not assumed to not exist.

### 3.3 Caller-chain mapping, using `ghidra/callgraph.json`

Static callers recovered for the Flash driver cluster are limited to the three
internal edges below (everything else terminates in an unresolved indirect jump):

```
0x08098cf4 (chip detect/select) --calls--> 0x08098c5c (chip ID autoselect)
0x08099250 (sector erase)       --calls--> 0x08098ed4 (bank-switch copy helper)
0x08099194 (write+verify+retry) --calls--> 0x080990dc (multi-byte program, retry path)
```

`ghidra/callgraph.json` reports **zero callers** for every other Flash-driver function
(`0x08098fbc`, `0x08099250` itself, `0x080992ec`, and all of the `func_0x080998xx`
thunks). This is not an artifact of incomplete search depth — `decompiled.c` shows the
*reason*: essentially every public entry point in this cluster ends in
`/* WARNING: Could not recover jumptable ... Too many branches */` followed by
`(*UNRECOVERED_JUMPTABLE)(...)`. The real game-side call sites almost certainly invoke
this driver through a computed function-pointer table (an SDK-style
`flash_driver_opsopcode` dispatch), which Ghidra's static analysis cannot
resolve into caller edges. **We therefore cannot show how any specific caller mutates
an in-RAM save struct before flushing** — that mutation happens upstream of the
traceable code in this packet.

**Unrelated cluster, explicitly excluded:** `ghidra/callgraph.json` also contains a
densely-connected cluster (`0x0806a708` → `0x080535c8`, `0x08053640`, `0x08054208`,
`0x0806a6b0` → `0x08052878`, plus `0x08001588`/`0x080034cc`/`0x08004158`/`0x08006b54`)
that manipulates **`0x03000000`-range IWRAM buffers** with fixed sizes `0x1140`/`0x500`/
`0x200` and 0x30-byte-stride channel records — the address space and record shapes are
consistent with an audio/sound-mixer subsystem, not save data, and it never touches
`0xE000000`/`0x0D000000`/SRAM. It is noted here only to document that it was examined
and ruled out, per the packet's "every relevant function" requirement.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### Magic signature

| Offset | Bytes (hex) | ASCII | Verified in code | Verified in `.sav` |
|---|---|---|---|---|
| `0x0000` | `50 49 52 4F` | `"PIRO"` | No (writer not in decompilation) | **Yes** — present verbatim in `saves/cap-01-future-1.sav` |

### Checksum / integrity algorithm

**Result: UNKNOWN — no checksum/CRC field was identified.**

No candidate checksum routine exists in the available decompilation (see §3.2), and no
byte range in the populated region (`0x0000`–`0x041F`) numerically matches a
plausible self-contained checksum of any neighboring data under the common encodings
tested. Verification performed directly against `saves/cap-01-future-1.sav`:

```
$ python3 - <<'EOF'
d = open("saves/cap-01-future-1.sav", "rb").read()
def sum8(b):  return sum(b) & 0xff
def xor8(b):
    x = 0
    for c in b: x ^= c
    return x
def sum16le(b):
    s = 0
    for i in range(0, len(b) - 1, 2):
        s += int.from_bytes(b[i:i+2], "little")
    return s & 0xffff

print("sum8  (0x000-0x420):", hex(sum8(d[0:0x420])))
print("xor8  (0x000-0x420):", hex(xor8(d[0:0x420])))
print("sum16 (0x000-0x420):", hex(sum16le(d[0:0x420])))
print("sum8  (0x000-0x1000):", hex(sum8(d[0:0x1000])))
print("xor8  (0x000-0x1000):", hex(xor8(d[0:0x1000])))
EOF
```

Output:

```
sum8  (0x000-0x420): 0x50
xor8  (0x000-0x420): 0x4
sum16 (0x000-0x420): 0x4e98
sum8  (0x000-0x1000): 0xd7
xor8  (0x000-0x1000): 0x5f
```

None of these computed values appear anywhere else in the file as a plausible stored
checksum (no byte or 16-bit field in the populated region equals `0x50`, `0x04`,
`0x4e98`, `0xd7`, or `0x5f`, nor their byte-swapped/complemented forms). This does not
prove the absence of a checksum (a second, independent sample with differing payload
bytes would be required to rule a cumulative-sum/CRC scheme in or out with certainty),
but no evidence for one currently exists. Flagged `UNKNOWN` per the clean-room honesty
requirement, not asserted as "no checksum."

## 5. Complete Field Map Table

All offsets below are relative to the start of the `.sav` file, derived from direct
byte-level analysis of `saves/cap-01-future-1.sav` (cross-checked against the fully
blank `saves/cap-00-future-0.sav`). RAM mirror addresses are `UNKNOWN` throughout
because the higher-level serializer that would reference them is not present in
`ghidra/decompiled.c` (see §3.2/§3.3).

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in `.sav` | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000` | 4 | ASCII | `UNKNOWN` | `UNKNOWN` (not in provided decompilation) | `UNKNOWN` | `"PIRO"` (`50 49 52 4F`) | `CONFIRMED_VERIFIED` (bytes), writer `UNKNOWN` | Directly read from `saves/cap-01-future-1.sav`; absent (all `0xFF`) in blank `cap-00` |
| `0x0004`–`0x001F` | 28 | bytes (reserved) | `UNKNOWN` | `UNKNOWN` | `UNKNOWN` | all `0x00` | `HYPOTHESIS` | Observed contiguous zero run following the magic; no field boundaries identifiable within it |
| `0x0020`–`0x037F` | 864 (216 × 4) | array of `u32_le` | `UNKNOWN` | `UNKNOWN` | `UNKNOWN` | every entry = `0x00008CA0` (identical across all 216 entries) | `HYPOTHESIS` | Byte-scanned in 4-byte strides; every entry bit-identical — consistent with a block-initialized default/sentinel table, semantics unknown |
| `0x0380`–`0x041F` | 160 (10 × 16) | 10 fixed-size records | `UNKNOWN` | `UNKNOWN` | `UNKNOWN` | all 10 records bit-identical, see sub-fields below | `HYPOTHESIS` | Byte-scanned in 16-byte strides starting immediately after the `0x8CA0` table |
| &nbsp;&nbsp;↳ `+0x0` (per record) | 4 | `u32_le` | `UNKNOWN` | `UNKNOWN` | `UNKNOWN` | `0x00000000` in all 10 records | `HYPOTHESIS` | Candidate score/ID/counter sub-field (all default/blank) |
| &nbsp;&nbsp;↳ `+0x4` (per record) | 8 | ASCII | `UNKNOWN` | `UNKNOWN` | `UNKNOWN` | `"        "` (8×`0x20`) in all 10 records | `HYPOTHESIS` | Fixed-width, space-padded ASCII field — candidate name/label slot, currently blank-default |
| &nbsp;&nbsp;↳ `+0xC` (per record) | 1 | `u8` (flag/sentinel) | `UNKNOWN` | `UNKNOWN` | `UNKNOWN` | `0xFF` in all 10 records | `HYPOTHESIS` | Only non-zero, non-space byte inside each record; candidate "slot unused" flag or string terminator |
| &nbsp;&nbsp;↳ `+0xD`–`+0xF` (per record) | 3 | bytes (padding) | `UNKNOWN` | `UNKNOWN` | `UNKNOWN` | all `0x00` | `HYPOTHESIS` | Trailing alignment padding to 16-byte record stride |
| `0x0420` | 4 | `u32_le` | `UNKNOWN` | `UNKNOWN` | `UNKNOWN` | `0x0000C350` (= 50000 decimal) | `HYPOTHESIS` | Only field in the file with a distinct, non-default-looking value; candidate default score/threshold constant |
| `0x0424`–`0x042B` | 8 | bytes (reserved) | `UNKNOWN` | `UNKNOWN` | `UNKNOWN` | all `0x00` | `HYPOTHESIS` | Zero-fill between trailer sub-fields |
| `0x042C` | 2 | `u16_le` | `UNKNOWN` | `UNKNOWN` | `UNKNOWN` | `0x4016` (16406 decimal) | `UNKNOWN` | Distinct nonzero 16-bit value; no corroborating code, semantics unresolved |
| `0x042E` | 2 | `u16_le` | `UNKNOWN` | `UNKNOWN` | `UNKNOWN` | `0xD24C` (53836 decimal) | `UNKNOWN` | Distinct nonzero 16-bit value; no corroborating code, semantics unresolved |
| `0x0430`–`0x0FFF` | 3024 | bytes | `UNKNOWN` | `UNKNOWN` | `UNKNOWN` | all `0x00` | `CONFIRMED_VERIFIED` (bytes only) | Confirmed zero-filled (not erase-value `0xFF`) by full byte scan — i.e. explicitly written as part of the same flush, not left untouched |
| `0x1000`–`0xFFFF` | 61440 | bytes (unwritten) | n/a | n/a | n/a | all `0xFF` (erase fill) | `CONFIRMED_VERIFIED` | Full byte scan; matches `cap-00`'s fully-erased state — never written by this save operation |

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` save states exist for this release in `states/` (the directory is
empty for this legacy checkpoint cohort per the packet). The plan below is written to
be executed against freshly captured pre/post `.ss` pairs once this release is
re-queued for state-paired capture.

| # | Target offset(s) | Mutation | Checksum repair needed? | Predicted observable effect | Rationale |
|---|---|---|---|---|---|
| 1 | `0x0000`–`0x0003` | Corrupt `"PIRO"` to `"XXXX"`, reload | `UNKNOWN` (no checksum identified) | If the game validates the magic, expect a fallback to a "corrupt save" / fresh-format path on next boot; if it doesn't check it, expect no observable change and the magic to be silently rewritten on next flush | Directly tests whether `"PIRO"` is read back and validated, or only ever written |
| 2 | `0x0020`–`0x0023` (first table entry) | Change `a0 8c 00 00` → `00 00 00 00`, reload | `UNKNOWN` | If this table is read at boot, watch for a crash, a changed default value somewhere in-game, or no visible effect (if it's write-only/unused-sentinel) | Tests whether the 216-entry `0x8CA0` table is ever read, since no reader was found in the available decompilation |
| 3 | `0x0384`–`0x038B` (record 0 "name" field) | Overwrite 8 spaces with a printable ASCII string, reload | `UNKNOWN` | If any menu/list renders this record, the substituted text should appear on-screen; absence of any visible change suggests the field is unused in this build or gated by the `+0xC` flag | Tests the name-field hypothesis directly and cheaply (purely cosmetic, easy to screenshot-diff) |
| 4 | `0x038C` (record 0 flag byte, `0xFF`) | Set to `0x00` or `0x01`, reload | `UNKNOWN` | If `0xFF` means "slot unused," clearing it may cause the game to treat the (blank) record as populated — look for a new/changed entry appearing in any list UI | Tests the "unused slot sentinel" hypothesis for the `0xFF` flag byte |
| 5 | `0x0420`–`0x0423` | Change `50 c3 00 00` (50000) to `01 00 00 00` (1) | `UNKNOWN` | If this is a displayed default score/threshold, expect a visible numeric change somewhere; if it's an internal-only constant, expect no visible change | Tests the "default score constant" hypothesis for the one visually distinct value in the file |
| 6 | Any offset in `0x0430`–`0x0FFF` | Flip a byte from `0x00` to `0xFF` | `UNKNOWN` | Any visible change would indicate this zero-filled tail is actually meaningful (not pure padding); no change after several repeats would reinforce the "pure padding/reserved" reading | Distinguishes "intentionally zeroed structured data" from "padding that happens to be zero" |
| 7 | Fresh boot with **no** save write, dump chip state before/after title-screen idle | n/a (control) | n/a | Confirms whether *any* flash write occurs without explicit player action (e.g., an automatic "format on first boot" write), which would explain why `cap-01` is already populated with all-default values despite being described as a single capture step | Matched-duration control to distinguish "game formats Flash on cold boot" from "this packet's capture harness triggered an explicit save" |
| 8 | Repeat capture 2–3× from the same blank ROM, diff all outputs byte-for-byte | n/a (determinism control) | n/a | Byte-identical outputs across repeats would support "fixed default image, no per-boot randomness/counter"; any differing byte would be a strong checksum/counter candidate for follow-up | Directly addresses the "only one real sample" limitation noted throughout this report |

Each mutation should be paired with the required `sav-XX-pre.ss` / `sav-XX-post.ss`
states plus `gameplay.ss`/`final.ss`, respecting the aggregate 4-screenshot/job cap and
the mandatory paired-state retention rule for this project.

## 7. Open Questions

1. What code builds the `"PIRO"` payload, the 216×`0x00008CA0` table, and the
   10-record block? It is not present in the provided 86-function decompilation.
2. What is the real caller of the Flash driver (the resolved target of the
   `UNRECOVERED_JUMPTABLE` dispatches)? Almost certainly an indexed function-pointer
   table outside the extracted function set.
3. Is there a checksum/CRC at all? Only one real sample exists; a second sample with
   different payload bytes is required to test any cumulative-sum/CRC hypothesis with
   confidence.
4. What do the two distinct trailer values (`0x0000C350` = 50000, `0x4016`, `0xD24C`
   at `0x0420`/`0x042C`/`0x042E`) represent? No corroborating code was found.
5. Is the `0xFF` byte at `+0xC` of each 16-byte record a per-slot "unused" flag, a
   string terminator, or something else? All 10 observed records are identical, so no
   contrastive evidence exists yet.
6. Why are 10 identical records present — is 10 a meaningful count (e.g. a fixed-size
   ranking/roster table), or an artifact of this specific capture? Cannot be
   determined from a single sample.
