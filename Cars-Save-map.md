> **[← Back to Cars](Cars)** · **[Save Data Index](Save-Data)** · Release Key: `BCAE-r0-e8fc4f34695f05b2` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/cars/cars.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/cars/save-format.json) (`gbakit-save-research/1`).

# Save Format Report — Cars (USA, Europe) [BCAE-r0-e8fc4f34695f05b2]

Clean-room derivation strictly from `saves/`, `ghidra/decompiled.c`, `ghidra/callgraph.json`,
`ghidra/save_related_functions.c`, and generic GBA hardware specs (EEPROM bus at `0x0D000000`
via DMA3, EWRAM `0x02000000`, IWRAM `0x03000000`). No third-party game-specific research was
consulted.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven (`CONFIRMED_STATIC`, backed by decompiled code and/or exact byte matches against the
real `.sav`):

- The save medium is GBA **EEPROM, 512 bytes** (4Kbit), accessed through the standard
  DMA3 serial bitstream protocol at `0x0D000000`.
- A complete, 4-layer I/O stack was traced end-to-end: low-level DMA3 bit transceiver →
  low-level EEPROM sector read/write → verify-after-write helper → mid-level
  multi-sector `EepromRead`/`EepromWrite` → slot-level load/save entry points.
- A 200-byte payload region (offsets `0x00`-`0xC7`) is checksummed with a simple unsigned
  byte-sum, and that payload ends in a 4-byte ASCII magic trailer, **`CARS`**, at offset
  `0xC4`-`0xC7` — this magic is byte-for-byte present in the real `.sav`.
- A 148-byte block (offsets `0x00`-`0x93`, 37 little-endian dwords) consists entirely of
  `0`/`1` values, consistent with a boolean unlock/progress flag array.

Open / not fully reconciled (`HYPOTHESIS`):

- The exact on-disk **storage offset** of the 2-byte checksum. The traced write call site
  computes a target EEPROM sector of `slot*0x1b + 0x1a` (byte offset `0xD0`-`0xD1` for
  slot 0), but a byte-sum of the first 200 bytes (`0x0150`) matches, big-endian, bytes
  found at offset `0xD6`-`0xD7` in the real sample instead. The algorithm is proven; its
  persisted location is only a verified numeric coincidence pending a second sample.
- The semantics of a 12-dword structured block at offsets `0x94`-`0xC3` (candidate
  time/score records) — no code in the traced function set individually writes these
  sub-fields.
- Whether a second save slot and/or a global-config tail region genuinely exist in the
  remaining 296 bytes of the 512-byte EEPROM (only slot 0 is non-blank in the single
  available sample).
- The function that actually assembles the in-RAM 200-byte payload (including writing the
  literal `CARS` bytes) is **not** among the 321 functions captured in
  `ghidra/decompiled.c` — only its downstream write (`FUN_08016198` → `FUN_0802ad98` →
  EEPROM) was traced.

Only one `.sav` file (`cap-00-future-0.sav`, 512 bytes) was available in `saves/`, and it
has only one non-blank region. All cross-sample claims are therefore necessarily limited;
this is called out per-field in Section 5.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Basis |
|---|---|---|
| Media | EEPROM 4Kbit (512 bytes) | Packet metadata `EEPROM 4K`; file size 512 bytes; SDK tag `EEPROM_V124@6962676` |
| EEPROM sector size | 8 bytes (4× 16-bit words) | `FUN_08037998`/`FUN_08037a5c` transfer exactly 4 words per sector call |
| Total sectors | 64 (512 / 8) | Derived from total size |
| Slot stride | 27 sectors = 216 bytes | `sector_base = (slot_index & 0xff) * 0x1b` in `FUN_08016198` (line ~576) and `FUN_080160b4` (line ~480) |
| Observed populated region | Bytes `0x00`-`0xD7` (216 bytes) = exactly 1 slot stride | `saves/hexdump_and_diffs.txt` active range `0x0000..0x00d8` |
| Slot 1 (hypothesis) | Bytes `0x00D8`-`0x01AF` | Implied by stride arithmetic only; entirely `0xFF` in the sample; no `slot_index != 0` call site observed in the trace |
| Tail region (hypothesis) | Bytes `0x01B0`-`0x01FF` (80 bytes) | Remainder after 2× 216-byte slots; entirely `0xFF`; no code in the traced set references it |
| Redundancy / mirroring | None observed | Only one populated region exists; no second copy of the payload appears anywhere in the 512 bytes |
| Generation/sequence counter | None found | No incrementing counter field identified; only a RAM-side "already cached" marker comparison (`*(int*)(cache+0xc0) == _DAT_08016234`), which is a boot-session cache-validity flag, not an on-disk generation counter |
| Selection rule | Caller-supplied `slot_index` parameter (0-255, masked `& 0xff`) selects the sector base; only `slot_index = 0` is exercised by any traced call site | `FUN_08016198(param_1)`, `FUN_080160b4(param_1)` — both take the slot index as their sole parameter |

## 3. Save Writer, Reader & Caller-Chain Architecture

All addresses are GBA ROM addresses (`0x08xxxxxx`), consistent with the packet's game code
`BCAE`.

### 3.1 Low-level hardware I/O driver (EEPROM serial DMA3 bitstream)

- **`FUN_08037918`** (`ghidra/save_related_functions.c:9`) — shared DMA3 bit-serial
  transceiver. Saves/restores an interrupt-related register (`*_DAT_08037978`), programs
  DMA source/dest/control (`*_DAT_08037988`, `*_DAT_0803798c`, `*_DAT_08037990` with the
  enable bit `0x80000000` set), then busy-waits on the DMA "busy" status bit
  (`uVar2 & 0x8000`) until the transfer completes. This is the generic primitive used by
  both the sector reader and the sector writer; direction is determined purely by the
  caller's buffer/bit-count arguments, not by anything internal to this function.
  **Callers:** `0x08037998` (reader), `0x08037a5c` (writer) — confirmed via
  `ghidra/callgraph.json`.

- **`FUN_08037998`** (EEPROM sector **READ**, `ghidra/save_related_functions.c:40`) —
  encodes a read command (`1,1` leading bits) + sector address bits into a local stack
  buffer, transmits it via `FUN_08037918`, then issues a second `FUN_08037918` call
  requesting `0x44` = 68 bits back (4 lead/dummy bits + 64 data bits), and decodes 4×
  16-bit big-endian-ordered words from the received bitstream into the destination buffer
  (`param_2`). One call transfers exactly one 8-byte sector.
  **Callers:** `0x08037bbc`, `0x0802ae48` (both confirmed via `ghidra/callgraph.json` and
  direct call-site grep of `ghidra/decompiled.c`).

- **`FUN_08037a5c`** (EEPROM sector **WRITE**, `ghidra/save_related_functions.c:98`) —
  encodes a write command + sector address + the 64 data bits taken from the source buffer
  (`param_2`) into a stack bit-buffer, transmits it in a single `FUN_08037918` call, then
  busy-waits on a value read through `_DAT_08037b48` (almost certainly `REG_VCOUNT`,
  `0x04000006`, given the ~136-scanline delta threshold `0x88` used as the wait condition —
  this matches the well-known ~10 ms EEPROM internal write-commit latency) before
  returning. `param_3` selects "retry forever" vs. "wait once."
  **Callers:** `0x08037a48` only.

- **`FUN_08037a48`** — thin wrapper: `FUN_08037a5c(param_1, param_2, 1)`, forcing the
  retry-forever wait variant. **Callers:** `0x0802ad98`.

- **`FUN_08037bbc`** (write-verification helper) — re-reads the sector just written via
  `FUN_08037998` into a local 8-byte buffer and compares it word-by-word against the
  caller-supplied buffer, returning `0` on match or `0x8000` on mismatch.
  **Callers:** `0x0802ad98`, `0x0802ae48`.

- **`FUN_08037ea4`** (flagged as an MMIO seed by the extraction tool, `ghidra/save_related_functions.c:226`)
  — on inspection this is a **generic unsigned 32-bit division/remainder compiler
  runtime routine** (classic shift-and-subtract long division with a `param_2==0` →
  divide-by-zero trap). It has no EEPROM/DMA I/O and no callers in the 321-function trace
  except a single arithmetic use at `ghidra/decompiled.c:9030`. **This is a false-positive
  seed, not part of the save I/O chain**, and is excluded from the rest of this report.

### 3.2 Mid-level sector-sequence I/O (serialization boundary)

- **`FUN_0802ad98`** (`EepromWrite(sector, src_buf, byte_count)`,
  `ghidra/decompiled.c:4693`) — for every full 8-byte chunk of `byte_count`, writes
  directly via `FUN_08037a48` then verifies via `FUN_08037bbc`; for a trailing partial
  chunk, performs **read-modify-write**: reads the existing sector with `FUN_08037998`,
  overwrites only the first *N* remaining bytes with new data, writes the merged sector
  back via `FUN_08037a48`+`FUN_08037bbc`. This preserves any bytes in the tail sector that
  are not part of the requested write — directly explaining why a 2-byte write to a sector
  does not necessarily overwrite the other 6 bytes of that sector.
  **Callers:** `0x08016198` only.

- **`FUN_0802ae48`** (`EepromRead(sector, dest_buf, byte_count)`,
  `ghidra/decompiled.c:4756`) — mirror of `FUN_0802ad98` for reads (direct full-sector
  reads via `FUN_08037998`+`FUN_08037bbc` verify; partial tail read into a temp buffer with
  the needed leading bytes copied to `dest_buf`). **Callers:** `0x080160b4` only.

### 3.3 Slot-level load/save entry points & caller chains

- **`FUN_080160b4`** (**slot LOAD**, `ghidra/decompiled.c:462`) — computes
  `sector_base = (slot & 0xff) * 0x1b`, reads 200 bytes into a RAM buffer
  (`_DAT_08016144`) and a 2-byte trailer into a second RAM buffer (`_DAT_08016148`), both
  via `FUN_0802ae48` at `sector_base` and `sector_base + 0x1a` respectively. If either read
  fails or its internal verify (`FUN_08037bbc`, embedded inside `FUN_0802ae48`) fails, it
  falls back to calling **`FUN_08016198(slot)`** to rebuild/repair the slot. This function
  has **no caller** anywhere in the 321 traced functions — it is the top of the traced
  save call graph; the actual gameplay/menu event that triggers a load was not captured by
  this trace.

- **`FUN_08016198`** (**slot WRITE / validate**, `ghidra/decompiled.c:525`) — has two
  branches:
  1. **RAM-cache-valid branch:** if a cache-validity marker matches
     (`*(int*)(cache_base+0xc0) == _DAT_08016234`), it recomputes the 200-byte checksum
     straight from the already-resident RAM buffer, cross-checks it against a cached
     expected value (`*piRam080162ac`) **and** a structural sanity scan over 16 twelve-byte
     records (small-value range checks on bytes within each record), all with **no EEPROM
     I/O** — this is a fast re-validation path for data already loaded this session.
  2. **Cold/uncached branch:** rebuilds the slot payload in RAM then writes it to EEPROM:
     200 bytes via `FUN_0802ad98(sector_base, buf, 200)`, and, if that succeeds, a 2-byte
     trailer via `FUN_0802ad98(sector_base + 0x1a, &checksum, 2)`.
  **Callers:** `FUN_080160b4` (line 495), invoked specifically when the load+verify in the
  cold branch of `FUN_080160b4` fails — i.e., this is the corruption-repair / first-boot
  format path, not a routine "save game" trigger reachable from this trace.

**How each caller mutates the in-RAM struct:** Only the *shape* of the mutation is provable
from this trace — `FUN_08016198`'s cold branch populates the 200-byte RAM buffer
(`_DAT_08016230`/`_DAT_08016144`) and the checksum variable (`*piRam080162ac`) before any
EEPROM write, but the function(s) that set individual bits/fields inside that 200-byte
buffer (e.g., which code sets an unlock flag to `1`, or writes the literal `CARS` bytes)
are **not present** among the 321 functions in `ghidra/decompiled.c`. This is reported as
an explicit evidentiary gap rather than guessed at.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signature

| Offset | Bytes | ASCII | Verified in code | Verified in `.sav` |
|---|---|---|---|---|
| `0xC4` | `43 41 52 53` | `CARS` | No (writer not in traced set) | **Yes** |

### 4.2 Checksum algorithm

**Algorithm:** unsigned byte-wise sum (`sum16`, no masking beyond natural 16-bit wrap),
covering bytes `0x00`-`0xC7` (200 bytes) — proven directly in `FUN_08016198`
(`ghidra/decompiled.c:548-551`):

```c
uVar8 = 0;
do {
  iStack_20 = iStack_20 + (uint)*(byte *)(_DAT_08016230 + uVar8);
  uVar8 = uVar8 + 1;
} while (uVar8 < 200);
```

**Covered range:** `0x00`-`0xC7` inclusive (200 bytes), which includes the `CARS` magic
trailer at its tail (`0xC4`-`0xC7`).

**Stored offset (as implied by the traced EEPROM-write call site in `FUN_08016198`):**
`sector_base + 0x1a` = sector 26 for slot 0 = **byte offset `0xD0`-`0xD1`** (2 bytes).

**Python verification against `saves/cap-00-future-0.sav`:**

```
>>> data = open('saves/cap-00-future-0.sav','rb').read()
>>> seg = data[0x00:0xc8]                      # 200 bytes
>>> computed = sum(seg) & 0xffff
>>> hex(computed)
'0x150'
>>> data[0xd0:0xd2].hex()                       # offset implied by the traced write call site
'ffff'                                           # NOT a match — this region is blank in the sample
>>> data[0xd6:0xd8].hex()                        # offset where a non-blank value actually exists
'0150'
>>> int.from_bytes(data[0xd6:0xd8], 'big') == computed
True
```

**Interpretation (honest confidence call):** the **algorithm** (byte-sum of the first 200
bytes) is `CONFIRMED_STATIC` — it is directly decompiled and matches an exact big-endian
16-bit value found elsewhere in the real save file. The **storage offset** is not
reconciled: the traced write call site addresses `0xD0`-`0xD1`, which is blank/`0xFF` in
the sample, while the exact numeric match sits at `0xD6`-`0xD7` instead. With only one
non-blank sample available, this discrepancy cannot be resolved from static analysis alone
— it is reported as `HYPOTHESIS` in `save-format.json`, not `CONFIRMED_VERIFIED`. A second
sample (ideally with a deliberately mutated unlock flag, paired with pre/post `.ss` states)
would let us confirm whether the checksum moves with the data at `0xD6`-`0xD7`, or whether
this is a coincidental match and the true checksum/trailer field lives at `0xD0`-`0xD1` but
was never populated in this particular capture.

## 5. Complete Field Map Table

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in `.sav` | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00`-`0x93` | 148 B | 37× `u32_le` | `_DAT_08016230`/`_DAT_08016144` (cache buffer; exact EWRAM address not resolved) | `0x08016198` (cold branch, via `0x0802ad98`) | `0x080160b4`, `0x08016198` | All 37 dwords are exactly `0` or `1` (verified by Python `struct.unpack` over the full range) | `CONFIRMED_STATIC` | Falls inside the checksummed 200-byte region; confirmed boolean-only values byte-for-byte in the sample, but per-flag writer logic is outside the 321 traced functions |
| `0x94`-`0xC3` | 48 B | bytes (12× 4-byte groups) | same cache buffer | `0x08016198` (cold branch) | `0x080160b4`, `0x08016198` | e.g. `0x94`=`00 03 01 00`, `0x98`=`00 04 01 00`, `0xA4`=`01 00 00 00`, `0xA8`=`01 00 00 00`, `0xAC`=`05 02 01 00`, `0xB0`=`05 02 01 00`, `0xBC`=`01 00 00 00`, `0xC0`=`00 01 00 00` | `HYPOTHESIS` | Small-value byte groups, some exactly duplicated in pairs (`0x94`≈`0x98`? actually distinct; `0xAC`==`0xB0`); no semantics assignable without more samples or RAM-watch tracing; also inside `FUN_08016198`'s 16×12-byte structural sanity scan range (byte[5]<5, byte[0]/[2]/[1]/[3]<10, byte[6]>=0) |
| `0xC4` | 4 B | `ascii` | same cache buffer | `0x08016198` (cold branch) | `0x080160b4`, `0x08016198` | `43 41 52 53` = `"CARS"` | `CONFIRMED_STATIC` | Exact byte match in `.sav`; falls at the tail of the checksummed 200-byte region; the specific instruction writing this literal is not in the traced function set |
| `0xC8`-`0xD5` | 14 B | bytes | n/a | none traced | none traced | all `0xFF` | `UNKNOWN` | Blank/fill bytes within EEPROM sectors 25-26, outside the checksummed 200-byte payload and not addressed by any traced write call |
| `0xD6`-`0xD7` | 2 B | `u16` (candidate, BE) | `*piRam080162ac` (cached expected checksum) | `0x08016198` (algorithm only; storage-offset writer unresolved) | `0x08016198` | `01 50` — matches `sum16(0x00..0xC7)` big-endian exactly | `HYPOTHESIS` | See Section 4.2 — algorithm proven, exact storage offset not reconciled with the traced write call site (`0xD0`-`0xD1`) |
| `0xD8`-`0x1FF` | 296 B | bytes | n/a | none observed (slot 1 / tail region, hypothesis) | none observed | all `0xFF` | `UNKNOWN` | Blank in the sole sample; consistent with either an unused second slot (per the `0x1b`-sector stride) or an unrelated global-config tail — not distinguishable from one sample |

## 6. Save Fuzzing & Counterfactual Verification Plan

All mutations below should be performed on a copy of `saves/cap-00-future-0.sav`, loaded
into the emulator from a paired pre-mutation `.ss` state at the save/load-slot screen, with
a post-mutation `.ss` state captured immediately after the game attempts to read the slot.

1. **Magic corruption probe** (falsifies magic's role in validation)
   - Mutation: flip offset `0xC4`-`0xC7` (`"CARS"` → e.g. `"XARS"`).
   - Requires checksum repair: yes (if `0xD6`-`0xD7` is the real checksum location, it must
     be recomputed to reflect the new byte sum to isolate the magic's own effect).
   - Predicted effect: game treats the slot as invalid and falls back to
     `FUN_08016198`'s default-write/repair path (observable as a reset/blank save or "new
     game" prompt rather than resumed progress).

2. **Checksum-location probe** (resolves the Section 4.2 open question directly)
   - Mutation A: flip `0xD6`-`0xD7` only, leave `0x00`-`0xC7` untouched.
   - Mutation B (separate test): flip `0xD0`-`0xD1` only (currently `0xFF 0xFF`), leave
     everything else untouched.
   - Requires checksum repair: no (that is the point of this probe).
   - Predicted effect: whichever mutation causes the game to detect corruption and run the
     repair path identifies the true checksum-storage offset; if neither triggers any
     observable change, the checksum validation for this title may only run from the
     RAM-cache path during the session and never re-validate against this on-disk trailer
     after a fresh cold load.

3. **Boolean flag toggling** (maps individual unlock/progress bits)
   - Mutation: flip one `u32` dword at a time across `0x00`-`0x93` (0↔1), with full
     checksum repair at `0xD6`-`0xD7` (and/or `0xD0`-`0xD1`, per probe 2's outcome) after
     each flip.
   - Predicted effect: each flip should toggle exactly one discrete unlock/progress
     indicator in-game (car/track/mode availability) with no other visible change; a flip
     that crashes or corrupts unrelated UI would indicate the dword is not a simple
     boolean despite only ever observing `0`/`1` in this sample.

4. **Structured-record zeroing** (tests `0x94`-`0xC3` hypothesis)
   - Mutation: zero all 48 bytes at `0x94`-`0xC3`, with checksum repair.
   - Predicted effect: if these are time/score-style records, expect a reset-to-default
     display (e.g., blank best times) rather than a crash; a crash or garbled display
     would indicate the block encodes indices/pointers rather than flat counters.

5. **Tail-region write probe** (tests whether `0xD8`-`0x1FF` is truly unused)
   - Mutation: write non-`0xFF` bytes into `0xD8`-`0x1FF` with no other changes, no
     checksum repair (that region is outside the proven 200-byte checksum coverage).
   - Predicted effect: if genuinely unused by the game's code, no behavior change should
     be observed on load; any crash, UI corruption, or appearance of a "second slot" would
     indicate an untraced consumer of that region exists and should be captured in a future
     trace-guided decompilation pass.

6. **Fresh vs. restore repeat** (matched-duration control, per standing experiment
   guidance)
   - Run A: boot from a blank/erased EEPROM and capture the slot at the moment
     `FUN_08016198`'s cold branch first writes it.
   - Run B: boot from the existing `cap-00-future-0.sav` and let the RAM-cache-valid branch
     run instead.
   - Predicted effect: Run A should show the checksum/trailer bytes being written for the
     first time (directly confirming the true storage offset via a RAM/EEPROM write trace
     rather than static inference); Run B should show no EEPROM writes at all unless a
     flag is deliberately changed in-game, isolating when writes actually occur.
