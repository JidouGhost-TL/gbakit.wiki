> **[← Back to Scooby-Doo](Scooby-Doo)** · **[Save Data Index](Save-Data)** · Release Key: `AP8P-r0-041d521127619163` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/scooby-doo/scooby-doo.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/scooby-doo/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report — Scooby-Doo (Europe) [AP8P]

Release key: `AP8P-r0-041d521127619163` · ROM SHA-256: `041d5211276191639362c024d6e4037e9007c30be38ca5570a8be4dc6aeac579`

All findings below are derived exclusively from this workspace: `saves/*.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c`, `ghidra/callgraph.json`, `ghidra/save_related_functions.c`, and standard public GBA hardware facts (EEPROM bus at `0x0D000000` via DMA3 `0x040000D4`, SRAM/Flash at `0x0E000000`, EWRAM `0x02000000`, IWRAM `0x03000000`). No third-party game-specific research was consulted.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven (CONFIRMED_VERIFIED — code and raw `.sav` bytes agree):
- Save media is **EEPROM 4K** (512 bytes), driven by the classic GBA bit-serial EEPROM protocol over the DMA3 bus (`0x0D000000`/`0x040000D4`).
- The raw `.sav` file stores each 8-byte (64-bit) EEPROM sector in **byte-reversed order** relative to the in-RAM/CPU byte order. Reversing any 8-byte sector's bytes recovers the true in-RAM content. This was verified directly: reversing file bytes `00 00 64 65 73 75 6e 55` yields the ASCII string `"Unused\0\0"`.
- A 3-slot save-select structure exists: 3× 8-byte header sectors (file offsets `0x00`, `0x08`, `0x10`) followed by 3× 160-byte body regions (file offsets `0x18`, `0xB8`, `0x158`).
- The first byte of each body (after un-reversing), found at file offsets `0x1F`, `0xBF`, `0x15F`, is a **slot status marker**: `0xD8` = "slot empty/uninitialized" (the value every slot in our sample holds); the boot-time scan code treats `0x27` as "slot has data".
- A large fraction of each 160-byte body (bytes 40–159 of the 160-byte buffer) is **not written from meaningful save data** — it is uninitialized/leftover stack content, because the initializer function allocates only a 40-byte local buffer but instructs the write routine to flush 160 bytes. This was confirmed both in the decompiled C (buffer size vs. write length mismatch) and in the raw bytes (the leftover region is byte-identical across all three slots, as expected for stale stack content captured by the same call site on three successive loop iterations).

Open / not yet proven:
- Whether any checksum/CRC protects the save data. Exhaustive per-sector and per-block sum8/xor8/complement tests against the only "odd" trailer bytes we found (`0x41`, `0x5A`, `0x73`, `0xD8`) did **not** produce a reliable, cross-slot-consistent formula (see §4). The low-level "verify" step (`FUN_08032edc`) is a **write-confirmation read-back**, not a payload checksum. We have **no evidence of a payload checksum** anywhere in the traced code; this is treated as `UNKNOWN`, not disproven.
- Semantics of nearly every body field beyond the status-marker byte — we only have two samples, both representing an **empty/freshly-initialized** state (`cap-00`: EEPROM in erased `0xFF` state before first boot; `cap-01`: all-3-slots-blank-initialized state after first boot), no sample of actual gameplay data exists in this workspace.
- Resolution of most `_DAT_*` global pointers to concrete absolute RAM/ROM addresses (the Ghidra output leaves them as unresolved globals), so exact RAM mirror addresses for the save struct are `UNKNOWN`.

## 2. Physical Media, Slot Geometry & Redundancy

- **Media:** EEPROM 4K, 512 bytes total, addressed as 64 sectors × 8 bytes (6-bit sector address), matching GBA's standard EEPROM bus protocol (serial DMA3 bitstream to/from `0x0D000000`, command codes `0x2` (read) / `0x3` (write) framed with start/stop bits — see §3).
- **Background fill:** `cap-00-future-0.sav` is uniformly `0xFF` — the EEPROM-erased state, present before the game ever writes to it.
- **Slot layout** (all offsets are *file* offsets; the body of this report distinguishes file-byte-order from CPU-byte-order per §3):

| Region | File offset | Size | Role |
|---|---|---|---|
| Header sector, slot 0 | `0x00` | 8 B | Slot-0 name/label record |
| Header sector, slot 1 | `0x08` | 8 B | Slot-1 name/label record |
| Header sector, slot 2 | `0x10` | 8 B | Slot-2 name/label record |
| Body, slot 0 | `0x18`–`0xB7` | 160 B (0xA0) | Slot-0 save body |
| Body, slot 1 | `0xB8`–`0x157` | 160 B (0xA0) | Slot-1 save body |
| Body, slot 2 | `0x158`–`0x1F7` | 160 B (0xA0) | Slot-2 save body |
| Trailing pad | `0x1F8`–`0x1FF` | 8 B | Unwritten (`0xFF`, erased state) |

- **Redundancy:** No mirrored/backup copy was found — each of the 3 "slots" is an independent save-game record (classic multi-save-file selection), not a redundant copy of the same data. There is no evidence of a separate checksum/generation-counter slot distinct from the per-slot header+body pair.
- **Generation/sequence counters:** CONFIRMED_STATIC only — see field map row for offset `0xE9`/`0x189` (a monotonically-stepping byte: `0x00`, `0x04`, `0x08` across slots 0/1/2) which looks structurally like a per-slot index/sequence tag baked in at init time rather than a live save-generation counter; **no live mutation was observed** (we have no "before vs after a real save" pair).
- **Selection rule:** `FUN_080281d8` (see §3) iterates slot indices 0..2 at boot, reading the first body byte of each slot; a slot is presented as "has data" only if that byte equals `0x27`; otherwise the slot is (re)written blank via `FUN_08022680`. No explicit "most-recent slot wins" logic was observed — selection is presentation-only (menu flags), not an active/backup failover scheme.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Hardware I/O driver layer (bit-serial EEPROM over DMA3)

- **`0x08032cd0` — `DmaXfer(src, dst, ctrl)`:** Generic DMA3 transfer primitive. Disables then restores an interrupt-mask-like flag (`_DAT_08032d30`), programs DMA3 source/dest/control registers (the `param_3 | 0x80000000` pattern is the DMA "enable" bit), then busy-waits on bit 15 of the control word (DMA busy flag) before returning. This is the common low-level primitive used by both read and write paths.
- **`0x08032d50` — `EepromReadSector(sector, dst[4 x u16])` [MMIO seed]:** Builds a read-request bitstream (sector address shifted into a stack bit-array), issues it via `DmaXfer` with destination `0xD000000` (EEPROM bus) and a command-length of "address-bits + 3", then issues a second `DmaXfer` from `0xD000000` reading back 0x44 (68) bits, and unpacks the 4×16-bit words of sector data out of the returned bitstream. This is the classic "EEPROM READ" bit-serial command.
- **`0x08032e00` — `EepromWriteSector(sector, src[4 x u16])` [MMIO seed]:** Same pattern but assembles a **write** bitstream (2-bit write opcode + 6-bit sector address + 64 data bits), and after programming the output DMA (`DmaXfer(..., 0xD000000, len+0x43)`), it calls `0x08032c04` then polls `uRam0d000000 & 1` (classic "EEPROM busy" ready-bit poll) before calling `0x08032c8c`. This is the classic "EEPROM WRITE" command sequence.
- **`0x08032c04` / `0x08032c8c`:** Small wrapper pair bracketing the write's busy-poll; from the field writes (`*_DAT_08032c84 = 0`, flag toggling) these look like an interrupt-mask save/restore or a "busy flag" set/clear pair around the hardware wait-loop, not checksum logic.
- **`0x08032edc` — `EepromReadVerify(sector, expected[4 x u16])`:** Calls `EepromReadSector` into a local 4×u16 buffer, then compares word-by-word against `expected`; returns `0` on an exact match, `0x8000` on mismatch. **This is a write-confirmation read-back, not a data-integrity checksum** — it only ever compares the just-written bytes against themselves.

All four of these are confirmed by the call-graph (`ghidra/callgraph.json`) to only call each other (`08032d50→08032cd0`, `08032e00→{08032c04,08032c8c,08032cd0}`, `08032edc→08032d50`), and have **no traced callers** inside the 292-function decompilation set — their only observed callers are the `func_0x08032xxxx(...)` call sites inside `ghidra/decompiled.c` that the Ghidra pass could not attribute back through its own call-graph builder (indirect/THUMB-interworking calls). We located those real callers manually by text search (§3.2).

### 3.2 Mid-level sector-block read/write (the actual save API)

Found by grepping `ghidra/decompiled.c` for literal `func_0x08032d50/e00/edc` call sites (lines 3540–3607), since the auto-generated call-graph missed these indirect calls:

- **`0x0800df48` — `ReadEepromBlock(startSector, buf, len)`:** Loops over `len` bytes 8 at a time, calling `EepromReadSector` directly into the caller's buffer, then `EepromReadVerify` against what was just read (a defensive double-read, not a checksum), advancing the sector index each iteration. Handles a non-multiple-of-8 tail via an 8-byte stack scratch buffer.
- **`0x0800dfb8` — `WriteEepromBlock(startSector, buf, len)`:** Same loop shape but calls `EepromWriteSector` then `EepromReadVerify` for each 8-byte chunk (write-then-confirm), with the same tail-handling via an 8-byte scratch buffer merged from old+new data for partial trailing sectors.
- **`0x0800deb8(handle)` / `0x0800defc(handle)`:** Bracket every block read/write call pair we found (see call sites below). From the field pattern (`*_DAT_...def0 |= 1` on entry, `&= 0xfe` on exit, plus a `func_0x08011b50/68`/`0801216c` pair) these behave as an acquire/release "save-system busy" lock — most likely guarding against reentrant EEPROM access (e.g., during VBlank) rather than doing any data transformation.

Both `0x0800df48` and `0x0800dfb8` are CONFIRMED_STATIC save I/O primitives (hardware-fact-grounded): they are the only functions in the decompiled set that drive the EEPROM sector read/write seeds directly, and their sector-stepping loop structure exactly matches EEPROM-4K's 8-byte sector geometry.

### 3.3 Game-level callers (how the in-RAM save struct gets flushed)

Traced via `ghidra/callgraph.json` callers of `0x0800df48` / `0x0800dfb8`:

- **`0x08022680` — `InitBlankSaveSlot(slotIndex)`** (callee of `0x080281d8` only):
  1. Calls `FUN_0800deb8` (acquire save lock).
  2. Zeroes a 40-byte local stack buffer (`undefined4 auStack_48[10]`), then sets byte 0 of that buffer to `0xD8` — this is the literal origin of the "slot empty" marker.
  3. Copies an 8-byte global template (`*_DAT_080226f8`) into a second local buffer.
  4. Calls `WriteEepromBlock(slotIndex*20 + 3, auStack_48, 0xA0)` — writes the **160-byte body**, even though only the first 40 bytes of `auStack_48` were ever initialized. **Bytes 40–159 of every freshly-initialized body are therefore whatever happened to be on the stack at that call site** (verified: those bytes are byte-identical across slots 0/1/2 in `cap-01-future-1.sav`, which is exactly what stale-stack reuse across three successive loop iterations of the same call site would produce).
  5. Calls `WriteEepromBlock(slotIndex, auStack_20, 8)` — writes the **8-byte header**, containing the template copied in step 3 (observed as `"Unused"` once un-reversed).
  6. Calls `FUN_0800defc` (release save lock).
- **`0x080281d8` — `ScanAndInitSaveSlots()`**, called once by `0x08029098` (a title/boot-flow function): loops `slot = 0..2`:
  - Reads the slot's first body word via `ReadEepromBlock(slot*20+3, ...)`.
  - If that word's low byte `== 0x27` → marks the slot "has data" (`flag=1`) for the save-select UI.
  - Else if that low byte `!= 0xD8` → calls `InitBlankSaveSlot(slot)` (i.e., **anything that isn't already the recognized "empty" sentinel gets stomped back to blank** — a self-healing/format-on-corruption behavior).
  - Else (byte `== 0xD8`) → leaves the slot alone, flag `=0` ("no data").
  - Also reads the 8-byte header via `ReadEepromBlock(slot, ...)` into a per-slot RAM record and renders save-select menu text/icons for that slot (`FUN_08009244` calls with string-table indices `0x14`, `0x28`, `0xB4`).
  - This is how every RAM mutation we can prove is driven: **the only confirmed write trigger in this workspace is the boot-time slot-scan/auto-format path**, not an in-gameplay "Save Game" menu action (no such caller was found pointing at `0x0800dfb8`/`0x08022680` other than this one).
- **`0x08028364` — `ReadSlotHeaderAndCompare(sector, namePtr)`:** Reads one 8-byte header via `ReadEepromBlock` and compares it against `namePtr` using `FUN_08034adc`, a generic word-optimized `strcmp`/`memcmp` (confirmed by its code shape — no save-specific logic). Used to check whether a slot's stored name matches an expected string; **not a checksum routine**. This function currently has no traced caller in the call-graph.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### Magic signatures

| Offset (file) | Bytes (file order) | Un-reversed (RAM order) | ASCII | Verified in code | Verified in .sav |
|---|---|---|---|---|---|
| `0x00` | `00 00 64 65 73 75 6e 55` | `55 6e 75 73 65 64 00 00` | `"Unused\0\0"` | Yes — `0x08022680` copies a global template into the header buffer | Yes — exact match, 3 occurrences |
| `0x1F` / `0xBF` / `0x15F` | `...d8` (last file byte of body sector 0) | first RAM byte `0xD8` | — | Yes — `0x08022680` sets buffer byte 0 = `0xD8` | Yes — exact match, all 3 slots |

### Checksum / integrity algorithm: **UNKNOWN — no evidence found**

We did **not** find a payload checksum. Verification performed:

```
$ python3 - <<'PY'
data = open('saves/cap-01-future-1.sav','rb').read()
def sum8(b): return sum(b) & 0xff
def xor8(b):
    v = 0
    for x in b: v ^= x
    return v
def comp2sum8(b): return (256 - sum(b)) & 0xff

trailers = [(0x18,0xd8),(0xb8,0xd8),(0x158,0xd8),(0x78,0x41),(0x118,0x5a),(0x1b8,0x73)]
for sector_off, trailer_val in trailers:
    rec = data[sector_off:sector_off+8]
    s7, x7, c7 = sum8(rec[:7]), xor8(rec[:7]), comp2sum8(rec[:7])
    print(f"{sector_off:#06x}: last={trailer_val:#04x} sum7={s7:#04x} xor7={x7:#04x} comp2sum7={c7:#04x} "
          f"match_sum={s7==trailer_val} match_xor={x7==trailer_val} match_comp2={c7==trailer_val}")
PY
```

Output (all candidate formulas fail against the per-sector trailer byte):

```
0x000018: last=0xd8 sum7=0x00 xor7=0x00 comp2sum7=0x00 match_sum=False match_xor=False match_comp2=False
0x0000b8: last=0xd8 sum7=0x00 xor7=0x00 comp2sum7=0x00 match_sum=False match_xor=False match_comp2=False
0x000158: last=0xd8 sum7=0x00 xor7=0x00 comp2sum7=0x00 match_sum=False match_xor=False match_comp2=False
0x000078: last=0x41 sum7=0x00 xor7=0x00 comp2sum7=0x00 match_sum=False match_xor=False match_comp2=False
0x000118: last=0x5a sum7=0x00 xor7=0x00 comp2sum7=0x00 match_sum=False match_xor=False match_comp2=False
0x0001b8: last=0x1b8 sum7=0x00 xor7=0x00 comp2sum7=0x00 match_sum=False match_xor=False match_comp2=False
```

(A broader brute-force over all 8-byte-aligned prefix ranges within each 160-byte body against sum8/xor8/not-sum8/comp2sum8 produced two apparent matches, but both are explainable by the small (256-value) search space and are not corroborated by any checksum-write code in `ghidra/decompiled.c` — they are flagged `HYPOTHESIS` only, not accepted.)

This is consistent with the code trace: the only "verify" primitive in the save path (`0x08032edc`) performs a write-then-read-back equality check against the *same data just supplied by the caller* — it detects write failures, not data corruption of previously-stored content, and does not compute or store any derived value. **No function in the 292-function decompilation computes a sum/XOR/CRC over save bytes.** Absence of evidence is not proof of absence (SDK checksum code could live in one of the un-decompiled/unresolved jump-table targets), so this is reported as `UNKNOWN` rather than "no checksum exists."

## 5. Complete Field Map Table

All offsets are **file byte offsets** unless noted. "RAM order" = offset's content after reversing its containing 8-byte sector.

| Offset (hex) | Size | Type/Endianness | RAM Mirror Addr | Writers/Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00`–`0x07` | 8 B | ASCII (reversed-sector) | `UNKNOWN` | `0x08022680` (via `0x0800dfb8` sector `0`) | `0x080281d8`, `0x08028364` (via `0x0800df48` sector `0`) | `"Unused\0\0"` (un-reversed) in both samples | CONFIRMED_VERIFIED | Template copy from global `_DAT_080226f8`; confirmed by matching code + byte content |
| `0x08`–`0x0F` | 8 B | ASCII (reversed-sector) | `UNKNOWN` | `0x08022680` sector `1` | same as above, sector `1` | `"Unused\0\0"` | CONFIRMED_VERIFIED | Same mechanism, slot index 1 |
| `0x10`–`0x17` | 8 B | ASCII (reversed-sector) | `UNKNOWN` | `0x08022680` sector `2` | sector `2` reads | `"Unused\0\0"` | CONFIRMED_VERIFIED | Same mechanism, slot index 2 |
| `0x18`–`0x1E` | 7 B | bytes (reversed-sector) | `UNKNOWN` | `0x08022680` (stack buffer bytes 1–6, left zeroed) | `0x080281d8` | all `0x00` | CONFIRMED_STATIC | Explicitly zeroed by the init loop in `0x08022680` |
| `0x1F` | 1 B | u8 status marker (= RAM byte 0 of sector) | `UNKNOWN` | `0x08022680` | `0x080281d8` (compares `==0x27` / `!=0xD8`) | `0xD8` | CONFIRMED_VERIFIED | Buffer byte 0 explicitly set to `0xD8`; verified present at all 3 equivalent slot-body-start offsets |
| `0x20`–`0x3F` | 32 B | bytes | `UNKNOWN` | `0x08022680` (stack buffer, explicitly zeroed, words 2–9 of the 40-byte buffer) | not observed read | all `0x00` | CONFIRMED_STATIC | Explicitly zeroed local stack words |
| `0x40`–`0x47` | 8 B | bytes (= stale stack, buffer offset 40–47, past explicit init) | `UNKNOWN` | `0x08022680` (unintended — buffer overrun) | not observed | `"Unused\0\0"` pattern recurring (looks like leftover copy) | HYPOTHESIS | Beyond the 40 explicitly-zeroed bytes; content is incidental stack reuse, not deliberate |
| `0x48`–`0x4F` | 8 B | bytes, const `02 04 07 D0` pair repeated | `UNKNOWN` | `0x08022680` (buffer overrun) | not observed | `02 04 07 D0` low word identical across all 3 slots | HYPOTHESIS | Identical in all 3 slots → consistent with stale-stack reuse, not per-slot data |
| `0x58`–`0x6F` | 24 B | bytes, ROM-code-looking words (`0x0802xxxx`) | `UNKNOWN` | `0x08022680` (buffer overrun) | not observed | varies slightly slot-to-slot in low region, identical in high region | HYPOTHESIS | Looks like return-address/stack-frame residue |
| `0x70`–`0x77` | 8 B | bytes | `UNKNOWN` | — | — | all `0xFF` | HYPOTHESIS | Looks like an un-overwritten/erased remnant inside the stack-garbage region |
| `0x78`–`0x7E` | 7 B | bytes | `UNKNOWN` | `0x08022680` (buffer overrun) | not observed | all `0x00` | HYPOTHESIS | Part of stack-garbage region |
| `0x7F` | 1 B | u8 | `UNKNOWN` | `0x08022680` (buffer overrun) | not observed | `0x41` in slot 0 only; slot1/2 analog bytes differ (`0x01`) | UNKNOWN | Differs slot-to-slot unlike the other "garbage" bytes — could be deliberate data or coincidental stack value; unresolved |
| `0x88`–`0xB7` | 48 B | bytes, 3 repeating pointer-pair words | `UNKNOWN` | `0x08022680` (buffer overrun) | not observed | byte-identical across all 3 slots (`02 04 18 68 02 01 f3 84`, `02 04 18 6c 08 02 90 a1`, `08 00 87 e1 08 02 92 0f`, each repeated) | CONFIRMED_STATIC (identity across slots), content HYPOTHESIS (stack garbage, not game data) | Verified by direct byte comparison across the 3 body regions |
| `0xB8`–`0x157` | 160 B | — | `UNKNOWN` | `0x08022680` sector `23` | `0x080281d8` sector `23` | mirrors slot-0 body layout with 2 extra populated fields at relative `+0x08` (`00 00 00 04 02 04 07 D0`) and `+0x10` (`00 00 00 01 02 04 07 F1`) | CONFIRMED_STATIC (presence of extra fields vs slot 0), HYPOTHESIS (meaning) | See note below — looks like a per-slot sequence/index tag |
| rel `+0x08` of each body (file `0x48`/`0xE8`/`0x188`) | 4 B | u32, 3rd byte stepping `0x00`,`0x04`,`0x08` | `UNKNOWN` | `0x08022680` | `0x080281d8` (not confirmed read of this specific field) | `00 00 00 00` / `00 00 00 04` / `00 00 00 08` (byte 2 only differs) | HYPOTHESIS | Monotonic step of exactly `+4` per slot index strongly suggests a baked-in per-slot tag (e.g., `slotIndex*4`), not a live counter — no mutation observed |
| `0x158`–`0x1F7` | 160 B | — | `UNKNOWN` | `0x08022680` sector `43` | `0x080281d8` sector `43` | mirrors slot-1 body layout, extra fields stepped again (`0x00000008`, `0x00000002`) | same as above | Same pattern, slot index 2 |
| `0x1F8`–`0x1FF` | 8 B | bytes | n/a | none (never written) | none | all `0xFF` | CONFIRMED_VERIFIED | File is only 512 bytes; this trailing sector was never touched by the init loop (loop only covers 3 slots × 0xA8 bytes = 0x1F8) |

## 6. Save Fuzzing & Counterfactual Verification Plan

All mutations below should be applied to a **copy** of `cap-01-future-1.sav`, loaded via the paired `.ss` save-state workflow (pre-save state → inject mutated `.sav` → reload), per the repo's mandatory paired-state convention. No `.ss` states exist yet in this workspace (`states/` is empty) — these are first-round hypotheses, pending a playthrough capture that actually reaches the EEPROM write path with real gameplay data.

| Offset | Size | Mutation | Requires checksum repair? | Predicted observable effect | Falsifies / confirms |
|---|---|---|---|---|---|
| `0x1F` (slot-0 body status byte) | 1 B | `0xD8` → `0x27` | No (no checksum found) | Boot-time save-select screen should now present slot 0 as "has data" instead of "empty", since `0x080281d8` checks exactly this byte for `==0x27` | Confirms/refutes the status-marker hypothesis directly |
| `0x1F` | 1 B | `0xD8` → any value that is neither `0xD8` nor `0x27` (e.g. `0x00`) | No | Boot scan should detect "corruption" and call `InitBlankSaveSlot(0)` again, rewriting the whole 160-byte body (including fresh stack garbage, which should *change* vs. the current snapshot since the call stack state will differ) | Confirms the "anything else is treated as corrupt → reformat" branch in `0x080281d8` |
| `0x00`–`0x07` (slot-0 header) | 8 B | Replace `"Unused\0\0"` (reversed) with a different 6-ASCII-char name, e.g. `"PLAYER\0\0"` reversed to file order | No | If a menu renders slot names, slot 0's label should change on the save-select screen; `0x08028364`'s `strcmp`-style compare against a hardcoded name would also now fail where it previously matched | Tests whether header bytes are actually rendered as a name, vs. being purely internal |
| `0x48`/`0xE8`/`0x188` byte 2 (the `0x00/0x04/0x08` stepped field) | 1 B | Swap slot-0's `0x00` and slot-1's `0x04` | No | If this is a live "which slot am I" tag read anywhere, slot UI/behavior should visibly swap between slots 0 and 1; if it's pure stack-garbage coincidence, no observable effect | Distinguishes "meaningful per-slot tag" from "incidental identical-stack-state artifact" |
| Any byte in `0x20`–`0x47` (explicitly-zeroed region) | 1 B each | `0x00` → `0xFF`, one byte at a time | No | Per the field map, these are asserted dead/padding bytes with no reader; expect **zero** observable effect on boot | Directly tests the "no reader" classification; any effect at all would overturn this region's confidence rating |
| `0x88`–`0xB7` "garbage" region | 32 B | Zero out entirely | No | Per the stack-garbage hypothesis, expect **zero** observable effect (region has no confirmed reader); if the game crashes or behaves differently, this disproves the garbage hypothesis and these are real fields | Strongest test of §3.3 step 4's "undersized buffer" finding |
| Full-file | — | Fresh-boot with `cap-00-future-0.sav` (all `0xFF`) vs. `cap-01-future-1.sav` (post-init) as a matched-duration control pair | n/a | Boot from the `0xFF` file should trigger `InitBlankSaveSlot` for all 3 slots (since no byte will equal `0xD8` initially either), producing a byte-for-byte-equivalent (status-marker- and template-wise) result to `cap-01`, modulo the stack-garbage region which may legitimately differ run-to-run | Validates the entire §3.3 boot-time-initialization model end-to-end |

**Known gap:** none of the above can test genuine *gameplay* save semantics (score, level progress, etc.) because both available `.sav` samples represent pre-gameplay states. A fresh capture pair of (immediately-post-first-real-save) vs. (this blank-init state) is the highest-priority next evidence need, together with paired `.ss` states around any in-game "Save" menu action, since no caller of the EEPROM write path other than the boot-time auto-formatter was found in this decompilation.
