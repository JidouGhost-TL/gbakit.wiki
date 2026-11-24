> **[← Back to Sonic Pinball Party](Sonic-Pinball-Party-A3VE)** · **[Save Data Index](Save-Data)** · Release Key: `A3VE-r0-5690eb0a58ac2461` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (65,536 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/sonic-pinball-party-a3ve/sonic-pinball-party-a3ve.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/sonic-pinball-party-a3ve/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report — Sonic Pinball Party (USA) (En,Ja,Fr,De,Es,It)

- **Release Key:** `A3VE-r0-5690eb0a58ac2461`
- **Game Code / Header Family:** `A3VE` / `A3V`
- **ROM SHA-256:** `5690eb0a58ac24616fd6747a8aedddc7777f28d6f3579cb4428ea8fa5d30208b`
- **SDK Save Tag:** `FLASH512_V131@2922592` (standard AGB SDK flash-size autodetect string, generic across many Flash-512K titles)
- **Methodology:** All findings below were derived strictly from `saves/cap-00-future-0.sav`, `saves/cap-01-future-1.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (129 functions), `ghidra/save_related_functions.c` (7 pre-extracted MMIO-adjacent functions), `ghidra/callgraph.json`, and standard documented GBA hardware behavior (SRAM/Flash bus at `0x0E000000`, Flash command protocol, EWRAM/IWRAM address ranges). No third-party game-specific research was consulted.

## 1. Executive Summary & Overall Confidence

**Overall Confidence: MEDIUM**

What was **proven** (code + `.sav` bytes together, or `.sav` bytes alone with no code claim attached):
- The save media is GBA **Flash 512K** (64 KiB), addressed through the `0x0E000000` flash bus window, with a 16×4096-byte sector layout. This is proven both by the hardware `FUN_080605b0` sector-erase routine (which only accepts sector indices `0..15`, i.e. `0x1000`-byte sectors across a 64 KiB device) and by the `.sav` files themselves, which are exactly `65536` bytes and whose only non-blank (`0xFF`-fill) data sits exactly on `0x1000`-aligned sector boundaries.
- The save uses a **two-sector, sequence-counted, ping-pong ("A/B") redundancy scheme**: sector 0 (`0x0000-0x0FFF`) and sector 1 (`0x1000-0x1FFF`) each hold an independent, byte-identical copy of the save record except for one 4-byte field at record offset `0x08`, which is a **monotonically-incrementing generation/sequence counter** (`1` in the sector-0 copy, `2` in the sector-1 copy in the two-snapshot sample we have). This is proven directly by diffing `cap-00` against `cap-01`: `cap-01`'s sector-1 body is byte-for-byte identical to its sector-0 body except for that single counter byte.
- The record begins with an 8-byte ASCII magic signature `"SONIC_PB"`, confirmed identically in both sectors of both capture files.
- A 20-entry × 16-byte default high-score table (named entries, descending scores) is present and repeats 3-4 times within the record, almost certainly once per pinball table/board. This is a structural, byte-level finding; the semantic claim ("one table per pinball board") is a **hypothesis**, not proven.

What remains **open / unresolved**:
- **No caller of the flash write/erase driver was found anywhere in the 129-function decompiled corpus.** `ghidra/callgraph.json` shows `FUN_08060420` (driver init) and `FUN_080605b0` (sector erase+program) have **zero** recorded callers. This means the actual game-logic function that assembles the in-RAM save struct, decides which sector to write, bumps the sequence counter, and invokes the flash driver is **not present in this workspace** and cannot be clean-room traced beyond what the raw `.sav` bytes themselves reveal.
- **No checksum or CRC was found.** Every standard algorithm tried (sum8, sum16-LE, XOR8, XOR16, CRC32, two's-complement) was checked against the only candidate trailer bytes (the final 2 bytes of each 4096-byte sector, offset `0x0FFE-0x0FFF`) and none matched; moreover those trailer bytes are **identical** in the gen-1 and gen-2 copies even though the body changed, which actively disproves the hypothesis that they are a checksum over the sector body. The save format appears to rely on the two-sector redundancy scheme alone (always keep one older, previously-committed-good copy) rather than on payload integrity verification.
- The precise meaning of most header fields (bytes `0x0C-0x23`) and of the score-table "slot 4" anomaly (see §5) are unmapped and marked `HYPOTHESIS`/`UNKNOWN`.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media type | Flash 512K (64 KiB), mapped at `0x0E000000` | SDK tag `FLASH512_V131`; `.sav` file size = 65536 bytes; `FUN_080605b0` rejects sector indices `>= 0x10` (16 sectors × 4096B = 65536B) |
| Erase granularity | 4096 bytes (1 flash sector) | `FUN_080605b0` issues the sector-erase command sequence once per call, parameterized only by a sector index `0..15`; observed active/mutated ranges in `.sav` are exactly `0x1000`-aligned |
| Active/used region | Only sectors 0 and 1 (`0x0000-0x1FFF` of the 64 KiB device) are ever non-blank in the sample | `saves/hexdump_and_diffs.txt`; confirmed in this analysis |
| Number of logical copies | 2 (ping-pong "A/B") | `cap-00` has data only in sector 0; `cap-01` has data in sector 0 **and** sector 1, with the two copies identical except the sequence counter |
| Redundancy / selection rule | Sector holding the **higher** value at record offset `0x08` (sequence counter) is the authoritative/newest copy; the other sector is the previous-generation backup, left un-erased until the next write cycle reuses it | Direct byte diff: sector 0 counter=`1`, sector 1 counter=`2` in `cap-01`; sector 0 in `cap-00` also has counter=`1` and is byte-identical to sector 0 in `cap-01` (no backup had been created yet at that point) |
| Generation/sequence counter | 4-byte LE field at record offset `0x08` (absolute flash offsets `0x0008`/`0x1008`) | Verified via Python byte-diff (see §4) |
| Wear-leveling beyond 2 sectors | **Not observed; cannot be confirmed or ruled out.** Only 2 capture snapshots exist, both using sectors 0/1 only. A full 16-sector round-robin scheme is plausible (would reduce flash wear) but unproven | Hypothesis — only 2 samples available |

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level hardware I/O driver (traced, `ghidra/save_related_functions.c` + `ghidra/decompiled.c`)

All addresses below are from the 7 functions pre-extracted as save-bus/MMIO seeds, cross-checked against their full decompilation in `ghidra/decompiled.c`.

| Addr | Role | Decompiled evidence | Confidence |
|---|---|---|---|
| `0x0805ff44` | **Flash chip-ID probe.** Issues the standard JEDEC-style "software ID entry" command sequence (writes `0xAA` then `0x55` then `0x90` to the flash command ports), busy-waits, reads two ID bytes via `func_0x080608a4(...)` from the flash bank at `0x0E000000`, then issues the ID-exit command (`0xF0` written twice), and finally jumps through an unresolved jump table keyed by `(manufacturer_id<<8)|device_id`. | `ghidra/decompiled.c:4608-4644` | CONFIRMED_STATIC (command bytes are literal in the decompilation; jump target table itself is not recovered) |
| `0x08060420` | **Flash driver dispatcher/init.** Calls `FUN_0805ff44` to get the chip ID, then linearly scans a driver-descriptor array (`*piVar2`) comparing a 16-bit chip-ID field at struct offset `0x28` against the probed ID, and on match copies 5 function-pointer fields (offsets `0x00,0x04,0x08,0x0C,0x10`) out of the matched descriptor into fixed globals before tail-jumping into the matched driver's init entry point. This is a classic "flash vendor quirk table" pattern (different flash chips — e.g. Macronix vs. Sanyo/Panasonic — need slightly different command timings/erase-suspend behavior). | `ghidra/decompiled.c:4834-4873` | CONFIRMED_STATIC |
| `0x08060134` | Small helper: copies a 16-bit-word buffer of parametric length from a source pointer into a caller-supplied stack buffer, then tail-jumps through an unresolved table. Used by `FUN_080605b0` to snapshot/restore state (likely sector-erase verify buffer or chip-ID backup) around a destructive flash operation. | `ghidra/decompiled.c:4730-4760` | CONFIRMED_STATIC |
| `0x080605b0` | **Sector erase + program entry.** For sector index `<0x10`: writes the flash **sector-erase command sequence** `0xAA, 0x55, 0x80, 0xAA, 0x55, 0x30` to the standard flash command addresses, computes the target sector's base address as `(sector_index << shift) + 0x0E000000` (where `shift` is read out of the matched driver descriptor, cf. `0x08060420`), calls `FUN_08060134` to snapshot a verify buffer, then calls `func_0x0806089c(2, sector_base, 0xFF, ...)` — a program/verify trampoline — before tail-jumping to a jump table. | `ghidra/decompiled.c:4873-4915` (= `ghidra/save_related_functions.c` lines 183-227) | CONFIRMED_STATIC |
| `0x08060198` | **Bank-aware flash write wrapper.** For sector/bank values `>0xF` on devices with a bank-select register (flash 128K/1M-style), calls the out-of-corpus function `func_0x0805ff20(bank)` to switch banks before computing the final flash address and calling `func_0x0806089c(...)`. On this title's actual 512K chip this bank-switch branch is dead code (512K flash has only 1 bank), but the SDK driver is shared/generic across Flash512/1M titles. | `ghidra/decompiled.c:4760-4797` (= seeds lines 70-105) | CONFIRMED_STATIC |
| `0x080602fc` | **Bank-aware flash read wrapper.** Mirror image of `0x08060198` for reads; same bank-select pattern, same caveat that the bank-switch path is unreachable on a 512K chip. | `ghidra/decompiled.c:4797-4834` (= seeds lines 107-142) | CONFIRMED_STATIC |
| `0x080612a0` | Generic unsigned 32-bit division/remainder routine (standard compiler-runtime shift-subtract division). **Not save-specific** — included in the seed set only because it matched an MMIO-adjacent heuristic; no flash/EEPROM/SRAM address appears anywhere in its body. | `ghidra/decompiled.c:5333-5423` | CONFIRMED_STATIC (false-positive seed match, documented for completeness) |

Supporting trampolines referenced by the above but **not recovered** by Ghidra (register-indirect jump tables that could not be resolved to static targets): `0x0806089c` (the actual byte-program-and-verify loop), `0x080608a4` (ID-byte read), `0x08060890`, `0x08060894`, `0x08060898`, `0x080608cc` (further polymorphic driver entry points). These are almost certainly per-vendor flash driver implementations selected by `0x08060420`'s dispatch table, but their bodies are opaque in this corpus. `func_0x0805ff20` (bank-select helper invoked by `0x08060198`/`0x080602fc`) is referenced but has **no definition anywhere in `ghidra/decompiled.c`** — it is outside the 129-function trace window.

### 3.2 Serialization / deserialization & checksum routines

**None were found.** No function in `ghidra/decompiled.c` or `ghidra/save_related_functions.c` builds, walks, or validates the `"SONIC_PB"`-prefixed record structure, and no checksum/CRC computation touching flash-bus addresses was located. See §4 for the negative checksum-verification result.

### 3.3 Callers — what was actually traceable

Per `ghidra/callgraph.json`, **every one of the 7 flash-driver functions above has either zero recorded callers, or callers that are themselves other flash-driver functions** (`0x0805ff44 ← 0x08060420`; `0x08060134 ← 0x080605b0`). `0x08060420`, `0x080605b0`, `0x08060198`, `0x080602fc`, and `0x080612a0` all show `"callers": []`.

**How this was mapped:** we queried `ghidra/callgraph.json` for the `callers` array of each of the 7 seed addresses, then cross-referenced every other function body in `ghidra/decompiled.c` (all 129) via `grep` for literal references to these 7 addresses (as `FUN_<addr>` call sites or `func_0x<addr>` symbol references) — none were found outside the seed set itself. We also scanned the higher-level game-logic functions reachable from the only two "root-like" functions in the graph with no callers of their own (`0x08006ef4`, a large boot/init routine, and `0x08029018`/`0x080298a8`, which turned out to be VRAM/BG-tile decompression routines writing to `0x06000000` — graphics, not save-data) and found **no path from them to the flash driver**.

**Conclusion:** the complete game-logic caller chain that decides *when* to save, assembles the in-RAM struct, and invokes `0x08060420`/`0x080605b0` is **not present in the traced 129-function window**. This is a genuine, honestly-reported gap — not an oversight in this analysis. Any claim about "how a caller mutates the in-RAM save struct before flushing" (as the packet's §3 requests) is `UNKNOWN` for this corpus; the only mutation evidence we have is the *result* visible in the two `.sav` snapshots (the sequence counter increment at offset `0x08`), not the code that produced it.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signature

- **Bytes:** `53 4F 4E 49 43 5F 50 42` = ASCII `"SONIC_PB"`
- **Offset:** `0x0000` of each sector (absolute `0x0000` and `0x1000`)
- **Verified in code:** No — no function was found that writes or compares this literal string (it is presumably written by game logic not present in this trace, or burned once at save-file creation).
- **Verified in `.sav`:** Yes — present, identical, at the start of every active sector in both capture files.
- **Confidence:** CONFIRMED_VERIFIED (bytes only; writer function UNKNOWN)

### 4.2 Checksum/integrity algorithm — **NEGATIVE RESULT (no algorithm identified)**

The only candidate integrity-looking field is the final 2 bytes of each 4096-byte sector (`0x0FFE-0x0FFF` / `0x1FFE-0x1FFF`), which are non-zero (`0x01, 0x39`) in an otherwise all-zero tail region. Python verification against the actual `.sav` bytes:

```
$ python3 - <<'EOF'
import struct, zlib
data0 = open("saves/cap-00-future-0.sav","rb").read()
data1 = open("saves/cap-01-future-1.sav","rb").read()
for label, s in [("cap00 sector0 (gen=1)", data0[0:0x1000]),
                 ("cap01 sector0 (gen=1, unchanged)", data1[0:0x1000]),
                 ("cap01 sector1 (gen=2, new)", data1[0x1000:0x2000])]:
    body = s[:0xffe]
    tail = struct.unpack_from('<H', s, 0xffe)[0]
    sum8 = sum(body) & 0xff
    sum16 = sum(struct.unpack_from('<%dH' % (len(body)//2), body)) & 0xffff
    xor8 = 0
    for b in body: xor8 ^= b
    crc32 = zlib.crc32(body) & 0xffffffff
    print(f"{label}: stored_tail16_LE=0x{tail:04x} sum8=0x{sum8:02x} sum16=0x{sum16:04x} xor8=0x{xor8:02x} crc32=0x{crc32:08x}")
EOF

cap00 sector0 (gen=1): stored_tail16_LE=0x3901 sum8=0xc8 sum16=0x69e2 xor8=0x58 crc32=0xe9c164f6
cap01 sector0 (gen=1, unchanged): stored_tail16_LE=0x3901 sum8=0xc8 sum16=0x69e2 xor8=0x58 crc32=0xe9c164f6
cap01 sector1 (gen=2, new): stored_tail16_LE=0x3901 sum8=0xc9 sum16=0x69e3 xor8=0x5b crc32=0xd8c6b887
```

**Finding:** none of sum8 (low byte), sum16-LE, XOR8, or CRC32 (full or truncated) of the sector body matches the stored trailer value `0x3901` (LE) / `0x0139` (BE) in either generation. Critically, **the trailer bytes are identical across both generations even though the body's only other difference (the sequence counter) did change the body's sum/XOR/CRC** — this is direct, reproducible evidence from the actual bytes that the trailer is **not** a checksum of the sector body under any of the tested formulas. It is most plausibly either (a) a checksum over a narrower, not-yet-identified sub-range that happens to exclude the counter byte, (b) an unrelated small counter/flag field coincidentally sitting at the sector's last 2 bytes, or (c) leftover non-game data. This is reported as `UNKNOWN`, not asserted as a solved checksum.

**Covered byte range:** N/A (no algorithm confirmed). **Stored offset:** `0x0FFE` (2 bytes, candidate only). **Confidence: UNKNOWN.**

## 5. Complete Field Map Table

All offsets are relative to the start of each 4096-byte sector (sector 0 = absolute `0x0000`, sector 1 = absolute `0x1000`). Evidence is drawn from `saves/cap-00-future-0.sav`, `saves/cap-01-future-1.sav`, and `saves/hexdump_and_diffs.txt`, cross-checked with Python.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in `.sav` | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` | 8 | ASCII | Unknown (likely `0x02xxxxxx`/`0x03xxxxxx` staging buffer, not identified) | UNKNOWN (no code found) | UNKNOWN | `"SONIC_PB"` in all 4 observed copies | CONFIRMED_VERIFIED (bytes) / UNKNOWN (code) | Direct hexdump of both `.sav` files; identical magic in every active sector |
| `0x08` | 4 | `u32_le` (generation/sequence counter) | Unknown | UNKNOWN (no code found); **inferred role: incremented by the save-commit routine that is absent from this trace** | UNKNOWN | `0x00000001` (cap-00 sector0; cap-01 sector0) and `0x00000002` (cap-01 sector1) | CONFIRMED_VERIFIED (bytes; value and role inferred from byte-diff) | Byte-diffed `cap-00` sector0 vs `cap-01` sector0 (identical) and `cap-01` sector0 vs sector1 (only this field differs, +1) |
| `0x0C-0x13` | 8 | bytes, mostly zero | Unknown | UNKNOWN | UNKNOWN | all `0x00` in sample | HYPOTHESIS (reserved/padding) | Observed constant-zero in both samples; no mutation observed, so role cannot be inferred from available data |
| `0x14` | 4 | `u32_le` | Unknown | UNKNOWN | UNKNOWN | `0x00000064` (= 100 decimal) in all samples | HYPOTHESIS (possibly a default percentage, max-value, or count field) | Constant across both samples; value `100` is suggestive but unconfirmed |
| `0x18` | 2+2 | two `u16_le` | Unknown | UNKNOWN | UNKNOWN | `0x0008`, `0x0001` | HYPOTHESIS | Constant across both samples |
| `0x1C` | 2+2 | two `u16_le` | Unknown | UNKNOWN | UNKNOWN | `0x0020`, `0x0001` | HYPOTHESIS | Constant across both samples |
| `0x20` | 2+2 | two `u16_le` | Unknown | UNKNOWN | UNKNOWN | `0x0200`, `0x0102` | HYPOTHESIS | Constant across both samples |
| `0x24-0x2B` | 8 | bytes, zero | Unknown | UNKNOWN | UNKNOWN | all `0x00` | HYPOTHESIS (padding) | Constant-zero |
| `0x2C` | 1+1+1+1 | 4 flag/byte values | Unknown | UNKNOWN | UNKNOWN | `0x01, 0x01, 0x00, 0x01` | HYPOTHESIS (boolean/option flags — options menu, given the multi-language ROM `(En,Ja,Fr,De,Es,It)`) | Constant across both samples |
| `0x30-0xBF` | 144 | bytes, all zero | Unknown | UNKNOWN | UNKNOWN | all `0x00` | HYPOTHESIS (unused/reserved) | Constant-zero across both samples |
| `0xCC` | 1+1+1 | 3 byte/u16 values | Unknown | UNKNOWN | UNKNOWN | `0x01, 0x01, 0x01` | HYPOTHESIS (option flags, mirrors `0x2C` cluster) | Constant across both samples |
| `0xD0-0x21F` | — | bytes, all zero | Unknown | UNKNOWN | UNKNOWN | all `0x00` | HYPOTHESIS (unused/reserved) | Constant-zero |
| `0x224-0x22F` | 12 | bytes, zero | Unknown | UNKNOWN | UNKNOWN | all `0x00` | HYPOTHESIS | Padding before score table |
| `0x230-0x36F` | 320 (20 × 16B records) | repeating record: `u32_le` zero, 3-char ASCII name + NUL, `u32_le` zero, `u32_le` score | Unknown | UNKNOWN | UNKNOWN | Default/factory high-score table: `SEG`=1,000,000,000 down to `ROU`=50,000,000 in steps of exactly -50,000,000, 20 entries, names `SON,TAI,KNU,AMY,CLA,ELL,NIG,AMI,BIN,BON,CHU,REA,WIS,CHA,PIA,EGG,RIO,SHA,ROU,SEG` (in that scan order; note the table is listed starting mid-sequence — `SEG` appears at both the table's first visible record AND cyclically as its own highest score) | CONFIRMED_VERIFIED (bytes; structure, exact arithmetic progression, and byte layout proven by direct Python parse) | Parsed every 16-byte record with `struct.unpack_from('<I', data, off+12)` for score and `data[off+4:off+7]` for name; confirmed arithmetic progression (constant -50,000,000 step) across all 19 transitions |
| `0x370-0x4AF` | 320 | **Exact byte-for-byte duplicate** of `0x230-0x36F` | Unknown | UNKNOWN | UNKNOWN | identical table, same 20 entries/scores | CONFIRMED_VERIFIED (bytes) | Direct byte-range equality check (`data[0x230:0x370] == data[0x370:0x4B0]`) |
| `0x4B0-0x5EF` | 320 | **Exact byte-for-byte duplicate** of `0x230-0x36F` | Unknown | UNKNOWN | UNKNOWN | identical table, same 20 entries/scores | CONFIRMED_VERIFIED (bytes) | Same equality check extended to third block |
| `0x5F0-0x72F` | 320 | **Near-duplicate** of `0x230-0x36F`: identical for the first 19 entries, but the 20th entry's score field differs (`0x00000001` instead of `0x3B9ACA00` / 1,000,000,000) | Unknown | UNKNOWN | UNKNOWN | 19 entries identical to the other 3 tables; final `"SEG"` entry's score = `1` | CONFIRMED_VERIFIED (bytes) / HYPOTHESIS (semantic meaning of the divergent last entry — possibly a "plays counter" reusing the same struct slot rather than a 4th genuine high-score table) | Byte-range diff against the canonical 320-byte block isolates the single differing field |
| `0x730-0x0FFD` | ~2254 | bytes, all zero | Unknown | UNKNOWN | UNKNOWN | all `0x00` | HYPOTHESIS (unused/reserved — likely space budgeted for additional pinball tables, options, or statistics not yet exercised by this capture) | Exhaustive zero-scan of the remaining sector body |
| `0x0FFE-0x0FFF` | 2 | `bytes` (candidate `u16`) | Unknown | UNKNOWN | UNKNOWN | `0x01, 0x39` constant in all 4 observed sector copies, including across the sequence-counter increment | UNKNOWN (checksum hypothesis actively disproven, see §4.2) | Python checksum verification against all 4 sector copies; no formula matched, and the value's invariance despite body mutation rules out a whole-body checksum |

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` emulator save states were provided in this packet (`states/` is empty for this legacy checkpoint cohort), so the following plan is written to be executed once such states exist (per the standing instruction that every `.sav` capture must have paired pre/post `.ss` states going forward), and is deliberately scoped to falsifiable, single-variable mutations.

1. **Confirm the sequence-counter semantics (highest confidence target).**
   - Mutation: load `cap-01-future-1.sav` (sector0 counter=1, sector1 counter=2), then set sector0's counter field (`0x0008`, 4 bytes LE) to `0x00000003`.
   - Checksum repair: none required (no checksum identified).
   - Prediction: if our model is correct, the game should treat **sector 0** (now counter=3) as the authoritative copy on next boot, since it is the numerically higher sequence value, even though it is physically the "older" sector slot. If the game instead keeps using sector 1, the "highest counter wins" hypothesis is falsified in favor of a simpler "last-written-physical-slot" rule.

2. **Confirm magic-signature gating.**
   - Mutation: corrupt the first byte of `"SONIC_PB"` at offset `0x0000` in **both** sectors (e.g., change `0x53` → `0x00`).
   - Prediction: if the magic is checked on boot, the game should treat the save as absent/corrupt and fall back to a factory-default boot (matching the `reverted_to_blank_boot` flag semantics referenced in the packet's cold-reload probe). If the game loads anyway, the magic is cosmetic/unused for validation.

3. **Confirm the high-score table boundaries (one table per board vs. shared defaults).**
   - Mutation: change a single score value inside the `0x230-0x36F` block (e.g., set the `"SEG"` entry's score from `1,000,000,000` to `1`) and leave the `0x370-0x4AF` and `0x4B0-0x5EF` duplicate blocks untouched.
   - Prediction: if each 320-byte block is an independent per-board table, only one board's leaderboard UI should reflect the change; the other two (and the 4th, divergent block) should remain at `1,000,000,000`. If all four boards show the change, the blocks are actually read through a single shared pointer/alias rather than four independent structures.

4. **Probe the "4th table" anomaly.**
   - Mutation: toggle the divergent field at `0x0728-0x072B` (currently `0x00000001`) between `0`, `1`, and a large value.
   - Prediction: if this is a "games played" or "credits" counter rather than a genuine high-score entry, UI elements showing play-count/credits should change proportionally, while no high-score board changes. If a high-score board *does* reflect it, our "4 boards" hypothesis for the triple-duplicated block is wrong and this is actually a real 4th leaderboard whose top entry has simply never been beaten.

5. **Probe the `0x0FFE-0x0FFF` trailer field.**
   - Mutation: flip each bit of the 2-byte trailer independently (16 single-bit-flip variants) on a sector that is otherwise untouched.
   - Prediction: given §4.2's negative checksum result, we predict **no observable effect** on gameplay/UI in most variants (supporting "unused/leftover data"). Any observed effect (refusal to load, visual glitch, etc.) would be a significant, surprising finding warranting a full re-investigation of this field as a disguised validation value.

6. **Protocol negative — confirm absence of EEPROM/SRAM behavior.**
   - Control: attempt to read/write the save region through the EEPROM DMA3 bitstream protocol (`0x0D000000` + `0x040000D4`) instead of the Flash byte-bus protocol (`0x0E000000`).
   - Prediction: this should fail/produce no effect, since all seed evidence (`FUN_0805ff44`, `FUN_080605b0`, etc.) points exclusively at the Flash command protocol at `0x0E000000`. This is a matched-duration negative control validating that media-type identification (`Flash 512K`) is correct and not a misclassified EEPROM device.

All fuzzing targets above require **no checksum repair step**, since no checksum/CRC algorithm was confirmed to exist in this save format (§4.2).
