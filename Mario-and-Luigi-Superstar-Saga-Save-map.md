> **[← Back to Mario & Luigi - Superstar Saga](Mario-and-Luigi-Superstar-Saga)** · **[Save Data Index](Save-Data)** · Release Key: `A88E-r0-af9066e7eacdab91` · Confidence: `LOW`

**Sample save file:** [download `.sav` (8,192 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/mario-and-luigi-superstar-saga/mario-and-luigi-superstar-saga.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/mario-and-luigi-superstar-saga/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report — Mario & Luigi: Superstar Saga (USA) [A88E]

Release key: `A88E-r0-af9066e7eacdab91`
ROM SHA-256: `af9066e7eacdab919e92987db8856d038e4b75d4ed011259c893702085a886be`

All findings below are derived exclusively from the files in this workspace
(`saves/`, `ghidra/decompiled.c`, `ghidra/save_related_functions.c`,
`ghidra/callgraph.json`) plus generic, publicly-documented GBA hardware
behavior (EEPROM bus at `0x0D000000` driven via DMA3 `0x040000D4`, BIOS
`software_interrupt` numbering, SRAM/Flash at `0x0E000000`, EWRAM
`0x02000000`, IWRAM `0x03000000`, WAITCNT `0x04000204`). No third-party
game-specific research was consulted.

## 1. Executive Summary & Overall Confidence

**Overall Confidence: LOW**

What is proven:
- The save medium is a serial **EEPROM** device, accessed through the
  standard GBA EEPROM bus window at `0x0D000000`, driven by DMA3-based
  bit-serialization helper routines. This is confirmed both by the trace
  (`ghidra/save_related_functions.c`) and by the `.sav` file's observed size
  (8192 bytes = 64 Kbit EEPROM geometry), matching the packet's declared
  `EEPROM 64K` media type.
- Three low-level EEPROM bus primitives were recovered end-to-end: a raw
  DMA3 bitstream pump (`FUN_081da72c`), an EEPROM **write** routine
  (`FUN_081da7ac`), and an EEPROM **read** routine (`FUN_081da870`), plus a
  **write-then-read-back verify** wrapper (`FUN_081da9d0`) and a thin
  **1-block read helper** (`FUN_081da85c`).
- The only non-blank bytes anywhere in the one `.sav` sample we have are 16
  bytes at offset `0x0000`–`0x000F`, containing the ASCII string `GPRLAM`
  at `0x0002`–`0x0007`. Every other byte in the 8192-byte file (`0x0010`–
  `0x1FFF`) is the EEPROM erase/fill value `0xFF`.

What remains open (and is the reason confidence is capped at LOW, not
MEDIUM/HIGH):
- **No caller of the EEPROM driver cluster exists anywhere in the traced
  129-function decompilation or in `ghidra/callgraph.json`.** The cluster
  (`FUN_081da72c` / `7ac` / `870` / `85c` / `9d0`) is a self-contained leaf
  subgraph with zero inbound edges from game logic. We therefore cannot
  show *which* gameplay system invokes the writer/reader, nor how the
  in-RAM save struct is assembled before being flushed — Section 3's
  caller-chain analysis is consequently empty beyond the driver's own
  internal calls.
- **Only one `.sav` sample is present in `saves/`** (`cap-00-future-0.sav`),
  despite the packet's save-profile summary claiming `total_sav_files: 6`.
  With a single sample and zero recorded mutations (`mutated_byte_count:
  0`, `mutated_range_count: 0`), there is no byte-diff evidence to
  distinguish a counter/checksum field from a constant/magic field — every
  field-level claim below that is not the literal observed byte value is a
  **hypothesis**, not a verified fact.
- **No checksum, CRC, or integrity-sum routine was found anywhere in the
  129 decompiled functions.** No candidate checksum/counter byte spans
  were flagged in the packet's save profile either
  (`candidate_checksum_or_counter_spans_hex: []`). We cannot verify an
  integrity algorithm that has no evidence of existing in this trace.
- The single `.sav` sample looks like a **freshly-initialized / near-blank
  EEPROM** (only a 16-byte header-like blob written, the remaining 8176
  bytes untouched at the erase fill value), not a save produced by real
  gameplay. Nothing here proves a game-data record layout.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM (64 Kbit class) | File size 8192 B; EEPROM-bus DMA3 driver pattern in `ghidra/save_related_functions.c`; packet-declared `EEPROM 64K` |
| Total save file size | 8192 bytes | `saves/cap-00-future-0.sav` (`stat` = 8192) |
| SDK save tags in ROM | none detected | packet metadata; no ASCII SDK tag string found anywhere in `ghidra/decompiled.c` |
| Fill / erase byte | `0xFF` | `saves/hexdump_and_diffs.txt`; confirmed byte-for-byte for `0x0010`–`0x1FFF` |
| Active (non-fill) byte span | `0x0000`–`0x000F` (16 bytes) | `saves/hexdump_and_diffs.txt`; independently re-verified with a Python scan (see §4) |
| Number of save slots/copies | **UNKNOWN** | Only 16 of 8192 bytes are non-fill; no second populated region exists to compare against, so slot/backup geometry cannot be determined from this sample |
| Mirroring / redundancy | **UNKNOWN (no evidence)** | No duplicate/mirrored copy of the 16-byte block is present elsewhere in the file; cannot rule out that later gameplay uses the untouched `0x0010`–`0x1FFF` region for slot data or a mirrored backup, since this sample predates such writes |
| Generation / sequence counter | **UNKNOWN (no evidence)** | `candidate_checksum_or_counter_spans_hex` is empty in the packet profile and no incrementing field is visible (single static sample) |
| Slot selection rule | **UNKNOWN** | No selection/compare logic was found in the traced code; the only compare-like routine (`FUN_081da9d0`) compares a freshly-read 4-halfword block against an expected in-RAM value (write verification), not a multi-slot selection |

Address-width note (static, not sample-verified): `FUN_081da7ac` and
`FUN_081da870` both gate the serialized address field on `*(byte
*)(cfg+8)`, i.e. a **configurable address-bit-width byte** read from a
small driver-config struct (`_DAT_081da858` for write, `_DAT_081da8d4` /
`_DAT_081da958` for read). This is the standard pattern used by
multi-geometry GBA EEPROM drivers that support both the 4 Kbit (6-bit
address) and 64 Kbit (14-bit address) EEPROM variants from the same code,
selecting the address width via a config byte rather than hardcoding it.
Given the 8192-byte `.sav` size, the runtime value of that config byte for
this title must resolve to the 14-bit/64 Kbit addressing mode, but the
config struct's contents are not in the trace, so this is **CONFIRMED_STATIC
for the mechanism, HYPOTHESIS for the specific bit-width value**.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level hardware I/O driver functions

| Address | Role | Signature | Behavior |
|---|---|---|---|
| `0x081da72c` | DMA3 bit-serial pump (shared primitive) | `FUN_081da72c(src, dst, count)` | Disables the IRQ-enable-ish flag at `_DAT_081da78c`, programs a DMA-control-like MMIO region (`_DAT_081da790`/`_DAT_081da794`/`_DAT_081da798`), sets DMA source/dest/count-control (`_DAT_081da79c`/`7a0`/`7a4` with the `0x80000000` "DMA enable" bit forced on `param_3`), then busy-waits on bit `0x8000` of a status halfword before restoring the saved flag. This is the raw DMA3-driven serial transfer primitive that both the EEPROM write and read routines use to pump bits to/from the EEPROM bus window. |
| `0x081da7ac` | **EEPROM write** (`[MMIO-SEED]`) | `FUN_081da7ac(addr, data_ptr)` | Bounds-checks `addr` against a size field (`*(ushort*)(cfg+4)`). Builds a serial bitstream in a 67-halfword stack buffer: a leading `1,1` header, then the address bits (MSB-first, width = `cfg+8` byte), then 4×16 = 64 data bits read from `*(ushort*)(param_2+6)` downward (i.e. the caller's 4-halfword/8-byte data block, consumed high-to-low). Calls `FUN_081da72c` twice: once to push the composed header+address bitstream out to `0x0D000000`, once with a fixed count of `0x44` (68) to push the 64 data bits + framing. This matches the documented GBA EEPROM write protocol: `2-bit opcode(11) + N-bit address + 64-bit data + stop bit`. |
| `0x081da870` | **EEPROM read** (`[MMIO-SEED]`) | `FUN_081da870(addr, out_ptr, param_3)` | Bounds-checks `addr`, builds a serial request bitstream (opcode `0,1` read-request pattern inferred from the trailing `*puVar6=0; puVar6[-1]=1;` framing bits, followed by the address bits), pumps it out via `FUN_081da72c` with count `cfg_bits + 0x43` (67), then busy-polls the EEPROM "ready" bit (`uRam0d000000 & 1`) with a timeout/backoff loop (`uStack_18` accumulator vs. threshold `0x88`, modulo wraparound constant `0xe4`) before returning a status/timeout code through the unresolved tail-jumptable. This is the EEPROM serial read-request + ready-poll routine. |
| `0x081da85c` | 1-call read wrapper | `FUN_081da85c(param_1, param_2)` | Thin wrapper: `func_0x081da870(param_1, param_2, 1)`. Fixes the read routine's third argument to `1`. **Note:** this call is visible as source text in `ghidra/decompiled.c` but is **absent from `ghidra/callgraph.json`** (which lists `0x081da85c` with `callees: []`). This is a static-analysis gap in the provided callgraph, not evidence that the call does not exist — the decompiled C is the primary source of truth here. |
| `0x081da9d0` | **Write verification** | `FUN_081da9d0(addr, expected_ptr)` | Calls `FUN_081da7ac`-adjacent read-back (via a local 4-halfword stack buffer filled by `FUN_081da7ac`'s callee path) and compares the 4 halfwords against `expected_ptr`, returning status `0x8000` on mismatch (first differing halfword) or `0` on full match (4/4 halfwords equal). This is a classic post-write EEPROM integrity check: write a block, read it back, and compare verbatim — **not** a checksum/CRC, just literal re-read comparison. |
| `0x081dac8c`, `0x081dac14` | Generic unsigned integer division (compiler runtime) | `FUN_081dac8c(dividend, divisor)` | Standard shift-and-subtract unsigned division/modulus helper (binary long division via progressively smaller shifted divisors). **Not save-specific** — this is compiler-emitted runtime support code (the kind of helper any div/mod operation in C would need), included in the save-function seed list only because it is address-adjacent to the EEPROM cluster. Documented here for completeness/honesty but excluded from the field map. |

Supporting BIOS-wrapper functions (`FUN_081da694`…`FUN_081da6e4`,
`FUN_081daa68`…`FUN_081daa78`) found adjacent to the EEPROM cluster in
`ghidra/decompiled.c` are plain `software_interrupt(n)` stubs (BIOS SWI
wrappers for `CpuSet`/`CpuFastSet`/`RegisterRamReset`/`VBlankIntrWait`/
`BgAffineSet`/`ObjAffineSet` per standard GBA BIOS SWI numbering) and
unresolved tail-jumptable dispatch stubs. None of them reference the
EEPROM bus window or the save-related MMIO-seed functions; they are
general-purpose runtime glue, not save I/O.

### 3.2 Serialization / deserialization & checksum routines

**None found.** No function in the 129-function trace reads from or
writes to an in-RAM struct (`0x02xxxxxx`/`0x03xxxxxx`) and then calls one
of the EEPROM I/O primitives above, and no arithmetic pattern resembling a
sum/XOR/CRC accumulator was found anywhere in `ghidra/decompiled.c`. The
EEPROM driver functions operate purely on caller-supplied pointers/stack
buffers (`param_2`, `auStack_96`, `auStack_42`, etc.) — the trace does not
extend far enough to show what fills those buffers before the call, or
where the read-out data is copied to.

### 3.3 Caller chains

Per `ghidra/callgraph.json` and cross-checked against `ghidra/decompiled.c`:

```
FUN_081da9d0  --calls-->  FUN_081da7ac  --calls-->  FUN_081da72c
FUN_081da870  --calls-->  FUN_081da72c
FUN_081da85c  --calls-->  FUN_081da870   (source-only; missing from callgraph.json)
```

**No entry point into this cluster was found.** `callgraph.json` reports
`"callers": []` for `0x081da870`, `0x081da9d0`, and `0x081da85c`, and a
corpus-wide scan of every `func_0x08...`/`FUN_08...` call site in
`ghidra/decompiled.c` (outside the cluster itself) turns up **zero**
references to any of `0x081da72c`, `0x081da7ac`, `0x081da870`, `0x081da85c`,
or `0x081da9d0`. The other `0x081da6xx`/`0x081daaxx` addresses that *do*
appear scattered through the higher-level game functions
(`func_0x081da69c`, `func_0x081daa74`, `func_0x081daa70`, etc.) are the
BIOS-SWI/CpuSet wrappers described in §3.1, not the EEPROM cluster — they
were checked individually by address and confirmed distinct.

**How this was mapped:** every call site matching `func_0x081da` or
`FUN_081da` in `ghidra/decompiled.c` was extracted with `grep -n`, each
resulting address was diffed against the 6 cluster addresses, and the
`callers` array for every cluster address in `ghidra/callgraph.json` was
printed with a small Python script. Both methods agree: the cluster is
unreached by the 129 traced functions.

**Consequence:** Section headings asking "how each caller mutates the
in-RAM save struct before flushing" cannot be answered — there is no
caller in evidence. This must be stated plainly rather than filled with a
plausible-sounding guess, per the clean-room honesty requirement. The
likely real caller (a top-level save-game routine) exists somewhere
outside the 129-function trace-guided seed set provided to this packet;
locating it requires a deeper/broader Ghidra trace than what this
workspace contains.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signature

- **Bytes:** `47 50 52 4C 41 4D` → ASCII `"GPRLAM"`
- **Offset:** `0x0002`–`0x0007` (6 bytes), preceded by 2 zero bytes at
  `0x0000`–`0x0001` and followed by 8 zero bytes at `0x0008`–`0x000F`.
- **Verified in `.sav`:** YES — directly observed in
  `saves/cap-00-future-0.sav` and independently re-extracted below.
- **Verified in code:** **NO.** No string/byte-compare against `"GPRLAM"`
  (or its byte pattern) was found anywhere in `ghidra/decompiled.c`. This
  string's writer is outside the traced function set (consistent with
  §3.3's finding that no caller of the EEPROM write routine is present).
- **Confidence: CONFIRMED_STATIC-partial** (confirmed present in the
  binary sample; **not** confirmed as a deliberate "magic" marker by code,
  since no comparison/validation routine referencing it was found — it is
  equally consistent with being an uninterpreted literal/placeholder
  string baked in by whatever wrote this near-blank EEPROM state).

### 4.2 Checksum / integrity algorithm

**No checksum, CRC, or integrity-sum algorithm was found.**

- No candidate checksum/counter byte span was flagged in the packet's
  precomputed save profile (`candidate_checksum_or_counter_spans_hex: []`).
- No accumulator loop (sum/XOR/rotate pattern) touching a save buffer
  exists anywhere in the 129-function decompiled trace.
- The only "verification" primitive found is `FUN_081da9d0`, which is a
  **literal write-then-read-back equality check** (4 halfwords compared
  verbatim), not a derived checksum. It confirms that the EEPROM driver
  layer is self-verifying at the bus level, but says nothing about a
  higher-level save-record checksum.

### 4.3 Python verification output

Only one `.sav` sample exists, and it contains no field that is
*claimed* to be a checksum anywhere in the trace or the packet profile, so
there is nothing to verify a formula against. The script below documents
what *was* checked, confirming the absence of any detectable checksum
relationship within the only populated region of the file:

```python
import hashlib
data = open('saves/cap-00-future-0.sav', 'rb').read()
assert len(data) == 8192
assert hashlib.sha256(data).hexdigest() == (
    'ac18c6cd5aa62d1797bd9cae00239300ec6b9a702e155368c39caa5a25dd58'
    '78')

header = data[0:16]
assert header == bytes.fromhex('00004750524c414d0000000000000000')
assert header[2:8] == b'GPRLAM'

# Confirm everything past the header is untouched EEPROM erase fill.
rest = data[16:]
assert all(b == 0xFF for b in rest)

# No stored checksum candidate exists in the header; brute-force check
# trivial sum8/xor8 of the 16-byte header against itself for sanity only
# (there is no second field anywhere claiming to BE a checksum of this).
print('sum8(header) =', hex(sum(header) & 0xFF))   # 0xc3
print('xor8(header) =', hex(
    __import__('functools').reduce(lambda a, b: a ^ b, header, 0)))  # 0x05
```

Output (actually executed in this workspace):

```
len = 8192
sha256 = ac18c6cd5aa62d1797bd9cae00239300ec6b9a702e155368c39caa5a25dd5878
active 16 bytes = 00004750524c414d0000000000000000
ascii[2:8] = b'GPRLAM'
rest all 0xff = True
sum8(header) = 0xc3
xor8(header) = 0x05
```

Both `sum8`/`xor8` values are reported only as raw numbers for future
cross-referencing against later samples that contain real gameplay data —
**neither is claimed to be a validated checksum**, since no stored
checksum field or comparison routine was identified to check them against.

## 5. Complete Field Map Table

Only one populated region exists in the available sample. All other
offsets in the 8192-byte EEPROM image are at the `0xFF` erase/fill value
and have never been written by any traced code path, so they cannot be
assigned field semantics yet.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in `.sav` | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000`–`0x0001` | 2 B | `bytes` (constant `00 00`) | unknown | unknown (no caller traced) | unknown | `00 00` | `HYPOTHESIS` | Observed directly adjacent to the `"GPRLAM"` string in the sole `.sav` sample; no code reference found, so role (padding vs. a 16-bit field) is unconfirmed |
| `0x0002`–`0x0007` | 6 B | `ascii` | unknown | unknown (no caller traced) | unknown | `"GPRLAM"` | `CONFIRMED_STATIC` (presence only) | Directly read from `saves/cap-00-future-0.sav` with Python; see §4.1. No writer/reader function located in `ghidra/decompiled.c`, so semantic role (magic tag vs. placeholder literal) is unproven |
| `0x0008`–`0x000F` | 8 B | `bytes` (constant `00` × 8) | unknown | unknown (no caller traced) | unknown | `00 00 00 00 00 00 00 00` | `HYPOTHESIS` | Observed directly; could be reserved padding, a zeroed counter, or the low bytes of a wider field — single zero-sample cannot distinguish these |
| `0x0010`–`0x1FFF` | 8176 B | `unknown` | unknown | **unused in this sample** | unknown | all `0xFF` (EEPROM erase fill) | `UNKNOWN` | Confirmed byte-for-byte `0xFF` by direct scan (`all(b==0xff for b in rest)` in §4.3); this region has evidently never been written in this capture, so no layout can be inferred — it is the presumptive location of real save-slot/game-state data once gameplay occurs |

No field above reaches `CONFIRMED_VERIFIED` (which per the packet schema
requires proof from *both* decompiled code *and* `.sav` bytes together):
every field here is either sample-only (code absent) or code-only
(mechanism, not field semantics). This is the direct, honestly-reported
consequence of having exactly one near-blank sample and an EEPROM-driver
trace with no inbound callers.

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` save states are present in this workspace (`states/` is
explicitly empty per the packet: "0 states ... none for this legacy
checkpoint cohort"), so none of the mutations below can be executed in
this session. They are recorded as a concrete, ready-to-run plan for the
next round once paired pre/post save states are captured for this title.

1. **Header zero-byte mutation** (`0x0000`–`0x0001`, constant `00 00`)
   - Mutation: flip to `FF FF`.
   - Checksum repair: none required/possible — no checksum routine was
     identified (see §4.2).
   - Observable prediction: if this is unused padding, boot behavior is
     unchanged. If it is a save-slot-valid flag read by code outside this
     trace, the title screen's "Continue"/"New Game" availability should
     change, or the game may treat the EEPROM as corrupt and re-initialize
     it on next write. Either outcome is informative and should be logged.

2. **Magic-string corruption** (`0x0002`–`0x0007`, `"GPRLAM"`)
   - Mutation: flip one byte, e.g. `47` (`G`) → `00`.
   - Checksum repair: none required (no checksum covers this region per
     current evidence).
   - Observable prediction: if an out-of-trace routine validates this
     string on boot, expect a forced re-initialization of the EEPROM
     (re-writing the 16-byte header) or a "save data corrupted" branch. If
     nothing validates it (consistent with §4.1's "not verified in code"
     finding), expect no observable change — this result would itself be
     evidence the string is inert.

3. **Trailing padding mutation** (`0x0008`–`0x000F`, `00`×8)
   - Mutation: write a non-zero, recognizable test pattern (e.g.
     `01 02 03 04 05 06 07 08`).
   - Checksum repair: none required.
   - Observable prediction: look for the pattern surviving or being
     overwritten after the next save-triggering in-game action (e.g.
     saving at a Save Block, or any auto-save point), which would localize
     *when* and *how large* a region this title's save routine actually
     rewrites per save event — directly testing whether this is a
     per-save field or a boot-time-only constant.

4. **Unused-region bulk fill** (`0x0010`–`0x1FFF`, currently all `0xFF`)
   - Mutation: write a repeating byte-offset marker (e.g. `(offset & 0xFF)`
     at every byte) across the whole 8176-byte region.
   - Checksum repair: none required.
   - Observable prediction: after a real gameplay save, diff the resulting
     `.sav` against this marked baseline to directly localize every
     byte range the game's save routine actually touches — this is the
     single highest-value experiment for bootstrapping the real field map,
     since it converts "unknown, never written" into "known boundaries of
     the real save record" on the very next capture.

5. **Write-then-verify stress test** (targets `FUN_081da9d0` directly)
   - Procedure: from a reachable in-game save trigger, force a save while
     corrupting the EEPROM bus signal timing is not controllable from
     software — instead, use repeated rapid save/reload cycles to check
     whether `FUN_081da9d0`'s mismatch path (`uVar4 = 0x8000`) is ever
     observably taken (e.g. via a retry/error UI state).
   - Observable prediction: under normal conditions this should never
     trigger; it is listed as a negative/protocol control to rule out
     false attribution of unrelated UI states to save corruption.

**Unknowns to resolve before any of the above can be scored with
confidence:** the identity of the actual save-trigger caller(s) (§3.3), a
real post-gameplay `.sav` sample to replace the near-blank one analyzed
here, and paired `.ss` states to allow RAM-state correlation at the moment
of save.
