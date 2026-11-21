> **[← Back to Save Formats Index](Save-Formats-Index)** | Release Key: `ABRE-r0-5d9a18f14392d823` | Community: `comm-010` | Confidence: `MEDIUM`

# Blender Bros. (USA) — Clean-Room GBA Save Format Report

- Release key: `ABRE-r0-5d9a18f14392d823`
- Game code / header family: `ABRE` / `ABR`
- ROM SHA-256: `5d9a18f14392d823c88de21a73ce7cd57baa5a4fac47c6ab0bad0956d6eb34b4`
- Engine/SDK community: `comm-010`
- Corpus: `saves/sav-00-f1162.sav` (32,768 B, SHA-256 `629a377c17dbc30605a1190fcf6fcc38f376faa604734e67f903c56d94247099`), `ghidra/decompiled.c` (370 functions), `ghidra/callgraph.json`, `ghidra/save_related_functions.c`, paired states `sav-00-pre.ss` (frame 1128), `sav-00-post.ss` (frame 1162, same frame as the `.sav`), `gameplay.ss` (1060), `final.ss` (1574).

> Clean-room note: every claim below is derived only from the workspace `.sav` bytes, the trace-guided Ghidra C, the callgraph, and standard GBA hardware addresses. No game-specific external source was used. `BLEN0911` in this report is the 8-byte save magic found in the `.sav` and compared by the game code; it is not a Blender file header and no Blender tooling is relevant to this analysis.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven by both code and `.sav` bytes (verified):

- Media is byte-wide SRAM at `0x0E000000`, total dumped size 32 KiB (256 Kbit), fill byte `0xFF`.
- Three slot geometries carved out of SRAM: slot 0 at `0x0000` size `0x100`, slot 1 at `0x0400` size `0x100`, slot 2 at `0x0800` size `0x300` (`FUN_08005970` offset table + `FUN_08005958` size table in [decompiled.c](ghidra/decompiled.c:4082)).
- An 8-byte magic `BLEN0911` at slot offset `0x00`, compared byte-by-byte by `FUN_080059c8` against a ROM-resident string (`_DAT_080059e0`) in [decompiled.c](ghidra/decompiled.c:4158).
- A 16-bit additive byte checksum: stored little-endian at slot offset `0x08`, covering bytes `[0x10, slot_size)`, computed by `FUN_08005990` and read back by `FUN_080059c0` (`*(u16*)(buf+8)`) in [decompiled.c](ghidra/decompiled.c:4119). Recomputed in Python against the real `.sav`: slot 0 stored `0x70a1` == computed `0x70a1` (see §4 for full output). Alternative covered ranges (`[0,0x100)`, `[0,8)`, `[8,0x100)`) were falsified.
- Reader/validator `FUN_08005b64` returns status `0` = valid & populated, `1` = empty (`*(u32*)(buf+0x10)==0`), `2` = invalid (magic mismatch, `buf[0x0A]==0`, or checksum mismatch). Only slot 0 in the sample is populated; slots 1 and 2 are fully erased (`0xFF`).

Static-only (code present, no second sample to confirm on bytes):

- The dispatcher `FUN_08005bc8(op, slot)` in [decompiled.c](ghidra/decompiled.c:4238): `op=3` → validated read (`FUN_08005b64`), `op=1` → `func_0x08005a64(slot, 0)`, `op=4` → `func_0x08005a64(slot, 1)`, `op=2` → `func_0x08005af8(slot)`. The `op=1/4` pair (flag `0`/`1`) and `op=2` are almost certainly write and erase/init, but their bodies were **not recovered** — `0x08005a64` and `0x08005af8` lie in the un-decompiled gap between `FUN_08005a14` (`0x08005a14`) and `FUN_08005b64` (`0x08005b64`), appear only as `func_0x…` call targets, and have no entry in `ghidra/callgraph.json`. Their exact roles are therefore labelled `HYPOTHESIS`, never verified.
- The only recovered caller of the dispatcher is the boot/init routine `FUN_0803d6bc`, and it only ever calls `op=3` (read/validate). No recovered caller invokes a write/erase op; write callers most likely reach the dispatcher through the many `UNRECOVERED_JUMPTABLE` indirect calls, so the write-side caller chain cannot be closed from this corpus.

Unknown / open:

- Semantics of the payload bytes at slot offsets `0x10–0xFF` beyond the first dword. Only one populated sample exists, with most payload bytes `0x00`/`0xFF`, so no field inside the payload can be named responsibly.
- Absolute RAM mirror addresses. The reader copies SRAM into a freshly heap-allocated buffer (`FUN_080050d8` → allocator `FUN_08005038`, freed by `FUN_08005174` → `FUN_080050fc`); there is no fixed `0x02xxxxxx`/`0x03000000` save struct recoverable from the decompilation, because every `_DAT_0803d7xx`/`_DAT_080050xx` global is an unresolved literal-pool pointer. All `ram_addr` values are therefore `null` in `save-format.json`.
- Whether slot 2 (`0x300` B) is a third game file, a larger profile, or a different record type. Its size alone distinguishes it; nothing else in the corpus does.
- Generation/sequence counters: none exist. There is no counter, timestamp, or backup copy anywhere in the code path or the bytes (see §2).

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | SRAM (byte-wide, `0x0E000000`) | `FUN_08005a14` computes `FUN_08005970(slot) + 0x0E000000` as the copy source in [decompiled.c](ghidra/decompiled.c:4184). No Flash `0x5555/0x2AAA` command sequence and no EEPROM DMA3 (`0x040000D4`) bitstream exists anywhere in `decompiled.c` (searched). |
| Total size | 32,768 B (256 Kbit) | `saves/sav-00-f1162.sav` is exactly 32,768 B; PACKET.md reports `SRAM 256K`. |
| SDK tag | `SRAM_V112` | PACKET.md §1 (`SRAM_V112@409428` in ROM). Not independently re-derivable from the workspace files (no ROM binary is present); recorded as reported. |
| Fill / erased byte | `0xFF` | 32,625 of 32,768 bytes in the sample are `0xFF`; slots 1/2 and all inter-slot gaps are uniformly `0xFF`. |
| Active spans | `0x0000–0x0020`, `0x0090–0x0100` | `saves/hexdump_and_diffs.txt`; confirmed by direct Python scan of the `.sav`. |

Slot geometry (both functions take the slot index as `param_1`; Ghidra dropped the argument at several call sites, but the bodies are unambiguous):

```c
// FUN_08005958(slot) -> size          // FUN_08005970(slot) -> SRAM offset
if (slot == 2) return 0x300;         if (slot == 1) return 0x400;
return 0x100;                        if (slot == 2) return 0x800;
                                     return 0;
```

(The decompiled conditionals are garbled — e.g. `if (((param_1 == 1) || (param_1 < 2)) || (param_1 != 2))` — but they evaluate exactly to the tables above for slots 0, 1, 2, and to the `0x100`/offset-0 defaults for any other value.)

| Slot | SRAM offset | Size | State in sample |
|---|---|---|---|
| slot 0 | `0x0000` | `0x100` (256 B) | Populated, valid (magic + checksum verified) |
| slot 1 | `0x0400` | `0x100` (256 B) | Erased (`0xFF` throughout) |
| slot 2 | `0x0800` | `0x300` (768 B) | Erased (`0xFF` throughout) |

Redundancy & selection:

- **No mirroring, no backup copy, no generation counter.** Each slot occurs exactly once. The gaps `0x0100–0x0400`, `0x0500–0x0800`, and `0x0B00–0x8000` are erased padding, not copies — the reader never touches them (its copy length is exactly the slot size).
- **Selection rule:** slots are independent records addressed directly by index. At boot, `FUN_0803d6bc` validates all three in order (`FUN_08005bc8(3,0)`, `(3,1)`, `(3,2)`) and records the outcomes in globals; it does not pick a "newest" copy, because there is no sequence field to compare. Validation status per slot: `0` valid/populated, `1` empty, `2` invalid/erased — an erased slot fails the magic test first and therefore reports `2`, not `1`, a distinction that matters for fuzzing (§6).
- Slot 2 being 3× larger is the only structural asymmetry. With all three slots probed identically at boot, the most economical reading is three save files where the third holds a larger record, but that is a `HYPOTHESIS`; the corpus contains no second populated slot to test it against.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Function inventory

| Addr | Role | Evidence |
|---|---|---|
| `0x08005940` | Low-level SRAM copy trampoline. Takes `(SRAM_addr, RAM_buf, size)` (args dropped by Ghidra) and forwards to `FUN_0805e6a4`. | Called only by `0x08005a14` with `0x0E000000`-based source. |
| `0x0805e6a4` | Copy engine used by `0x08005940`. Copies a small routine to the stack (`uStack_90`) and tail-calls `func_0x08061968(src, dst, len, stack_routine)` — the classic pattern for executing a byte-copy loop from RAM while accessing 8-bit SRAM. Body of `0x08061968` itself is an unrecovered jumptable. | [decompiled.c](ghidra/decompiled.c:8527) |
| `0x08005958` | Slot size table: `0x300` iff slot==2 else `0x100`. | §2 |
| `0x08005970` | Slot offset table: slot1→`0x400`, slot2→`0x800`, else `0`. | §2 |
| `0x08005990` | Checksum compute: 16-bit sum of bytes `buf[0x10 .. size)`. | §4 |
| `0x080059c0` | Checksum load: `return *(u16*)(buf+8);` | [decompiled.c](ghidra/decompiled.c:4147) |
| `0x080059c8` | Magic compare: 8 bytes at `buf[0..8)` vs ROM string at `_DAT_080059e0`; returns 0 on match, 1 on mismatch. | [decompiled.c](ghidra/decompiled.c:4158) |
| `0x08005a14` | SRAM read: `FUN_08005940(FUN_08005970(slot)+0x0E000000, ram_buf, FUN_08005958(slot))`. Despite the seed file labelling the cluster "save-bus", this direction is provably SRAM→RAM: the `0x0E000000` address is the first (source) argument of the copy. | [decompiled.c](ghidra/decompiled.c:4184) |
| `0x08005a64` | **Unrecovered.** Dispatcher targets for `op=1` (flag 0) and `op=4` (flag 1). Hypothesised writer (see §3.3). | Call sites only, [decompiled.c](ghidra/decompiled.c:4238) |
| `0x08005af8` | **Unrecovered.** Dispatcher target for `op=2`. Hypothesised erase/init. | Call sites only |
| `0x08005b64` | Validated load: allocate → `0x08005a14` read → magic/flag/checksum/empty checks → free → return status 0/1/2. | [decompiled.c](ghidra/decompiled.c:4203) |
| `0x08005bc8` | Dispatcher: `op` 1→`0x08005a64(slot,0)`, 2→`0x08005af8(slot)`, 3→`0x08005b64(slot)`, 4→`0x08005a64(slot,1)`, else 0. | [decompiled.c](ghidra/decompiled.c:4238) |
| `0x080050d8` | Heap alloc wrapper (`FUN_08005038` best-fit allocator over a linked free list, 16-byte aligned, 16-byte block header). Used by the reader to obtain the slot-sized bounce buffer. | [decompiled.c](ghidra/decompiled.c:3831) |
| `0x08005174` | Heap free wrapper (`FUN_080050fc`). Called by the reader before returning. | [decompiled.c](ghidra/decompiled.c:3899) |
| `0x0803d6bc` | Boot/init prober: the only recovered caller of the dispatcher. | §3.2 |
| `0x0803d864` | Thin thunk: `FUN_0803d6bc()` then indirect jump. Sole caller of `0x0803d6bc`; itself has no recovered callers (entry via jumptable). | [decompiled.c](ghidra/decompiled.c:5922) |
| `0x08061ea8` | **Not save-related.** Listed as an MMIO seed in `save_related_functions.c`, but the body is a signed software divide/remainder helper (shift-and-subtract loop). It has no callers and touches no save address. Recorded here so it is not mistaken for an EEPROM routine. | [save_related_functions.c](ghidra/save_related_functions.c:147) |

There is no Flash driver (no `0x5555/0x2AAA` unlock writes anywhere) and no EEPROM driver (no DMA3-to-`0x0D000000` serial stream anywhere). Exactly one address in the whole decompilation references the save bus: `0x0E000000` in `FUN_08005a14`.

### 3.2 The recovered caller chain (read path)

```
0x0803d864 ──► 0x0803d6bc ──► 0x08005bc8(3, slot) ──► 0x08005b64(slot)
                                                        ├─► 0x080050d8(size)        (alloc bounce buffer)
                                                        ├─► 0x08005a14(slot, buf)   (SRAM read)
                                                        │     └─► 0x08005940(0x0E000000+off, buf, size) ─► 0x0805e6a4 ─► 0x08061968
                                                        ├─► 0x080059c8(slot, buf)   (magic)
                                                        ├─► 0x080059c0(slot, buf)   (stored checksum)
                                                        ├─► 0x08005990(slot, buf)   (computed checksum)
                                                        └─► 0x08005174(buf)         (free)
```

How this chain was mapped: `ghidra/callgraph.json` gives `0x08005bc8.callers == [0x0803d6bc]`, `0x0803d6bc.callers == [0x0803d864]`, `0x0803d864.callers == []`, and the callee sets quoted above; each edge was then confirmed by reading the corresponding body in `decompiled.c` (call sites at lines 5877–5880 for the three probes). Note the callgraph records only `0x08005b64` as a callee of the dispatcher — the `op=1/2/4` targets are `func_0x…` references with no callgraph node, which is itself evidence they were never recovered as functions.

What `FUN_0803d6bc` does around the probes (all writes are through unresolved `_DAT_0803d7xx` literal-pool pointers, so absolute RAM addresses cannot be stated):

- Before probing: zeroes several globals (`*_DAT_0803d76c`, `*_DAT_0803d774`, `*_DAT_0803d780`, `*_DAT_0803d788`–`*_DAT_0803d79c`), stores `0x100` to `*_DAT_0803d778` and `0x10` to `*_DAT_0803d784` (plausibly "slot size"/"count" defaults for the menu that follows), copies `FUN_0800b368()` into `*_DAT_0803d770`, and calls the init helpers `FUN_080029f0`, `FUN_08002adc`, `FUN_0803c5c4(10)`, `FUN_0803c614`, `FUN_0803d234`.
- Probes: `iVar5 = load(0)`, `iVar6 = load(1)`, `iVar7 = load(2)`; then `*_DAT_0803d7a0 = (iVar7 == 0)` and `if (iVar5==0 || iVar6==0 || iVar7==0) *_DAT_0803d790 = 1;` — i.e. a global "some slot is valid" flag plus a per-slot-2 valid flag for the title/file-select flow. It does **not** mutate any save struct or flush anything; it only reads.
- After probing: branches on `FUN_08002888()` (`==8` / `==9`) into `FUN_08001020(1,0)` + `func_0x0803d0ec`/`func_0x0803ce60`, then runs the remaining boot helpers (`FUN_0803c808`, `FUN_0803cbfc`, `FUN_0803ce78`, `FUN_0803d104`, `FUN_0803ca40`, audio/display setup `FUN_0800b3f4/b400/b424/b43c`, `FUN_0800bc2c`, `FUN_0800c130`).

No caller in the recovered graph mutates an in-RAM save struct before flushing, because no flush caller was recovered at all. Any statement about which gameplay routine increments a counter and then saves would be invention; the honest mapping is: **write-side callers are missing from this corpus** (almost certainly hidden behind `UNRECOVERED_JUMPTABLE` indirect calls, which terminate nearly every function in this decompilation).

### 3.3 The unrecovered write side

`FUN_08005bc8` proves a writer exists: `op=1` and `op=4` call the same target `0x08005a64` with a distinguishing flag (`0`/`1`), and `op=2` calls `0x08005af8`. By symmetry with the reader (which is `op=3`, sitting between them), the natural reading is:

- `0x08005a64(slot, flag)` — write/serialize: build the slot image in a bounce buffer (magic, `buf[0x0A]=1`-style valid byte, payload), compute `FUN_08005990`-equivalent sum into `+8`, copy RAM→SRAM. The `flag` likely selects full write vs. header-only/checksum-refresh. **Hypothesis only** — the body is absent.
- `0x08005af8(slot)` — erase/init a slot (fill with `0xFF` or write an empty header). **Hypothesis only.**

Supporting circumstantial evidence from the bytes: in slot 0, offsets `0x20–0x8F` are still `0xFF` while `0x00–0x1F` and `0x90–0xFF` are written, and the checksum covers the `0xFF` region too. That pattern is consistent with a writer that assembles the image in a RAM buffer that was not fully initialised (or writes the slot in two pieces) and then checksums whatever the buffer held. It is not consistent with a writer that zeroes the whole slot first. This observation is recorded as evidence, not as a proven mechanism.

The SRAM copy primitive itself (`0x08005940` → `0x0805e6a4` → `0x08061968`) is direction-agnostic (src, dst, len); the same primitive would serve the write direction with arguments swapped. Only the read instantiation survives in the recovered code.

### 3.4 Reader status semantics (`FUN_08005b64`)

```c
buf = alloc(size(slot));
read_sram(slot, buf);                       // 0x08005a14
status = magic_ok ? 0 : 2;                  // via (int)(-m|m)>>31 & 2 on 0x080059c8 result
if (buf[0x0A] == 0) status = 2;
if (stored_u16(buf+8) != computed_sum(buf)) status = 2;   // compared as (stored-computed)<<16 != 0
if (*(u32*)(buf+0x10) == 0) status = 1;     // empty overrides invalid
free(buf);
return status;
```

Order matters: an erased slot (`0xFF…`) fails magic → `2`; a slot with a valid header but zeroed payload dword reports `1` even if its checksum also fails, because the empty test runs last.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### Magic

- Bytes (slot offset `0x00`, 8 bytes): `42 4C 45 4E 30 39 31 31` = ASCII `BLEN0911`.
- Code proof: `FUN_080059c8` loops `iVar2` from 0 to 7 comparing `*(char*)(buf+iVar2)` against `*(char*)(iVar2 + _DAT_080059e0)`, returning 1 at the first mismatch and 0 after all 8 match ([decompiled.c](ghidra/decompiled.c:4158)). The literal value of `_DAT_080059e0` (a ROM string pointer) cannot be read from the decompilation alone; identifying it as `BLEN0911` rests on the `.sav`, whose slot 0 the reader-side logic accepts and whose checksum verifies (below). The `0911` suffix is plausibly a format version, but with a single sample that reading is a hypothesis.
- Byte proof: slot 0 of `sav-00-f1162.sav` begins `42 4c 45 4e 30 39 31 31` (`saves/hexdump_and_diffs.txt` and direct scan).

### Checksum

- Algorithm: 16-bit additive sum of unsigned bytes. Accumulator is a `short` (`sVar1 = sVar1 + (ushort)*pbVar3`), i.e. arithmetic modulo 65536. No XOR, CRC, complement, seed, or final negation.
- Covered range: slot-relative bytes `[0x10, size)` — from `pbVar3 = (byte*)(param_2 + 0x10)` with count `FUN_08005958(slot) - 0x10` ([decompiled.c](ghidra/decompiled.c:4119)). The header (`0x00–0x0F`) is excluded, so the magic and the stored checksum itself never feed back into the sum.
- Stored location: slot offset `0x08`, `u16_le`, read by `FUN_080059c0` as `*(undefined2*)(param_2 + 8)` on the little-endian ARM target.
- Formula: `stored == (Σ buf[i] for i in [0x10, size)) & 0xFFFF`.

### Python verification (executed in this workspace)

Script: `/tmp/verify_save.py` (re-runnable: `python3 /tmp/verify_save.py`). Output:

```
file=saves/sav-00-f1162.sav len=32768 sha256=629a377c17dbc30605a1190fcf6fcc38f376faa604734e67f903c56d94247099
slot0 off=0x0000 size=0x100 magic=b'BLEN0911' stored@8=0x70a1 computed_sum16(buf[0x10:0x100])=0x70a1 match=True byte@0x0A=1 u32@0x10=1
slot1 off=0x0400 size=0x100 magic=b'\xff\xff\xff\xff\xff\xff\xff\xff' stored@8=0xffff computed_sum16(buf[0x10:0x100])=0xef10 match=False byte@0x0A=255 u32@0x10=4294967295
slot2 off=0x0800 size=0x300 magic=b'\xff\xff\xff\xff\xff\xff\xff\xff' stored@8=0xffff computed_sum16(buf[0x10:0x300])=0xed10 match=False byte@0x0A=255 u32@0x10=4294967295
 alt sum[0x00:0x100]=0x739f (stored 0x70a1)
 alt sum[0x08:0x100]=0x71b3 (stored 0x70a1)
 alt sum[0x00:0x08]=0x01ec (stored 0x70a1)
```

Interpretation: slot 0 verifies exactly; slots 1/2 "fail" only because they are erased (their stored `0xFFFF` is the erased byte pattern, not a checksum), and the reader rejects them earlier at the magic test anyway. The three falsified alternative ranges confirm the covered range is precisely `[0x10, size)`, not the whole slot or the header.

## 5. Complete Field Map Table

All offsets are absolute file offsets (= SRAM offsets) unless marked "slot-rel.". `RAM Mirror Addr` is `—` throughout: the reader uses a transient heap bounce buffer (alloc `0x080050d8` / free `0x08005174`), and no fixed RAM struct address is recoverable (§1). Writers/readers cite the dispatcher ops where the body is unrecovered.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000` (slot0 +0x00) | 8 | ascii | — | `0x08005a64` via `FUN_08005bc8` op1/4 (hypothesised) | `FUN_080059c8` via `FUN_08005b64` via `FUN_08005bc8(3,0)` via `FUN_0803d6bc` | `BLEN0911` | CONFIRMED_VERIFIED | Byte-compare loop over 8 bytes vs ROM string `_DAT_080059e0`; present and accepted in sample. Written once per save by the (unrecovered) writer. |
| `0x0008` (slot0 +0x08) | 2 | u16_le | — | `0x08005a64` via op1/4 (hypothesised) | `FUN_080059c0` (`*(u16*)(buf+8)`) vs `FUN_08005990`, in `FUN_08005b64` | `0x70a1` | CONFIRMED_VERIFIED | Stored checksum; recomputed sum of `[0x10,0x100)` matches exactly (Python, §4). Writer must store the same sum after assembling payload. |
| `0x000A` (slot0 +0x0A) | 2 | u16_le | — | `0x08005a64` via op1/4 (hypothesised) | `FUN_08005b64` tests low byte: `*(char*)(buf+10)==0` → invalid | `0x0001` | CONFIRMED_STATIC | Code proves byte `+0x0A` must be non-zero for a valid slot; the sample holds `01 00`. Semantics (version? valid flag?) unknown — only the non-zero requirement is proven. High byte never tested by recovered code. |
| `0x000C` (slot0 +0x0C) | 4 | bytes | — | `0x08005a64` via op1/4 (hypothesised) | none recovered | `00 00 00 00` | UNKNOWN | Inside header, outside checksum cover, never read by recovered code. Reserved/padding on current evidence. |
| `0x0010` (slot0 +0x10) | 4 | u32_le | — | `0x08005a64` via op1/4 (hypothesised) | `FUN_08005b64` tests `*(int*)(buf+0x10)==0` → status 1 (empty) | `0x00000001` | CONFIRMED_STATIC | First payload dword doubles as the populated marker: zero means "empty slot" even with a valid header. Any non-zero value passes; whether the exact value `1` carries meaning is unknown. Updated by the writer as part of the payload; covered by the checksum. |
| `0x0014` (slot0 +0x14) | 12 | bytes | — | `0x08005a64` via op1/4 (hypothesised) | none recovered (payload is opaque to the reader beyond +0x10) | all `0x00` | UNKNOWN | Payload body. No recovered reader interprets it; naming any sub-field from one near-empty sample would be guessing. Covered by checksum. |
| `0x0020` (slot0 +0x20) | 112 | bytes | — | `0x08005a64` via op1/4 (hypothesised) | none recovered | all `0xFF` | UNKNOWN | Still-erased region inside the checksummed payload — strong hint the writer does not zero the whole image before writing (§3.3). Covered by checksum, so these `0xFF`s are load-bearing for `0x70a1`. |
| `0x0090` (slot0 +0x90) | 35 | bytes | — | `0x08005a64` via op1/4 (hypothesised) | none recovered | all `0x00` | UNKNOWN | Second written region (after the `0xFF` gap). Zero-filled payload tail; structure unknown. Covered by checksum. |
| `0x00B3` (slot0 +0xB3) | 6 | bytes | — | `0x08005a64` via op1/4 (hypothesised) | none recovered | `03 03 00 03 FF 08` | HYPOTHESIS | Only non-trivial payload values in the sample (surrounding bytes: `0xB0–0xB2=00`, `0xB9–0xFF=00`). Plausibly settings/progress bytes, but a single sample cannot assign meaning, width, or signedness. Fuzzing target T6 (§6). Covered by checksum. |
| `0x00B9` (slot0 +0xB9) | 71 | bytes | — | `0x08005a64` via op1/4 (hypothesised) | none recovered | all `0x00` | UNKNOWN | Payload tail. Covered by checksum. |
| `0x0100` | 768 | bytes | — | none | none | all `0xFF` | CONFIRMED_VERIFIED | Inter-slot erased padding (`0x0100–0x03FF`); never addressed by offset/size tables. Verified erased in sample. |
| `0x0400` (slot1 +0x00) | `0x100` | bytes (whole slot) | — | `0x08005a64`/`0x08005af8` via dispatcher (hypothesised) | `FUN_08005b64` via `FUN_08005bc8(3,1)` via `FUN_0803d6bc` | all `0xFF` (erased) | CONFIRMED_STATIC | Geometry proven by `FUN_08005970/08005958`; contents prove only "never written". Reader reports it invalid (magic fail → status 2). If written, its layout must mirror slot 0's header scheme (same reader validates all slots) — that inference is CONFIRMED_STATIC, its payload layout is UNKNOWN. |
| `0x0500` | 768 | bytes | — | none | none | all `0xFF` | CONFIRMED_VERIFIED | Inter-slot erased padding (`0x0500–0x07FF`). |
| `0x0800` (slot2 +0x00) | `0x300` | bytes (whole slot) | — | `0x08005a64`/`0x08005af8` via dispatcher (hypothesised) | `FUN_08005b64` via `FUN_08005bc8(3,2)` via `FUN_0803d6bc`; result stored as `*_DAT_0803d7a0 = (status==0)` | all `0xFF` (erased) | CONFIRMED_STATIC | Geometry proven (offset `0x800`, size `0x300`). Same header/checksum validation as slots 0/1 (shared code path), payload 3× larger. Purpose of the extra space UNKNOWN. |
| `0x0B00` | 29,696 | bytes | — | none | none | all `0xFF` | CONFIRMED_VERIFIED | Unused SRAM tail (`0x0B00–0x7FFF`); part of the 32 KiB dump but never addressed. |

Checksum-repair recipe used by every fuzzing target below: after mutating any byte in `[slot+0x10, slot+size)`, recompute `(Σ bytes) & 0xFFFF` over that range and store it little-endian at `slot+0x08`. Header mutations (`+0x00..+0x0F`) never need repair, because the header is outside the covered range.

## 6. Save Fuzzing & Counterfactual Verification Plan

Method: take `saves/sav-00-f1162.sav`, apply exactly one mutation per experiment, repair the checksum where stated, boot from the paired `sav-00-pre.ss` (frame 1128, immediately before the save snapshot) or reload with the mutated `.sav` in place of the SRAM image, and compare against (a) the unmutated reload and (b) `final.ss`/`gameplay.ss` behaviour. Predictions follow strictly from `FUN_08005b64`'s status logic and `FUN_0803d6bc`'s use of it; any deviation falsifies the stated mapping. All offsets are absolute file offsets in slot 0 unless noted.

| # | Offset | Mutation | Checksum repair? | Predicted effect (observable) |
|---|---|---|---|---|
| T1 | `0x0000` | Change `B`→`X` in `BLEN0911` | No (header uncovered) | Slot 0 rejected at boot: `FUN_080059c8` mismatch → status 2. File-select/title flow behaves as if slot 0 does not exist; the `*_DAT_0803d790` "any valid" flag can only be set by another slot (all erased → stays 0). If the game instead loads slot 0, the magic mapping is wrong. |
| T2 | `0x0008` | Increment stored checksum `0x70a1`→`0x70a2`, payload untouched | No — this is the fault injection | Checksum mismatch → status 2, slot 0 treated as corrupt/absent. Distinguishes "checksum enforced" from "checksum advisory": an ignored checksum would still load. |
| T3 | `0x0010` | Set payload dword `01 00 00 00`→`00 00 00 00` | Yes (recompute `[0x10,0x100)` sum → `+0x08`) | Status 1 (empty) despite perfect magic+checksum: slot shown as empty/new-game rather than corrupt. If it shows corrupt, the empty-test ordering in §3.4 is wrong. |
| T4 | `0x000A` | Set valid byte `01`→`00` (keep `+0x0B` as-is) | No (header uncovered) | Status 2 (invalid), observably different from T3's "empty". Confirms byte `+0x0A` is an independent validity gate, not part of the checksum or payload. |
| T5 | `0x0014` | Flip one payload byte `0x00`→`0x01` **without** repair | No | Status 2 via checksum mismatch. Control proving payload bytes are integrity-protected even though no recovered reader interprets them. |
| T6 | `0x00B3` | Cycle the 6 bytes `03 03 00 03 FF 08` one at a time (e.g. `+1` each), one experiment per byte | Yes, after each | Slot must still load (status 0). Watch for any title/file-select/gameplay delta vs unmutated reload (icons, counters, options). Any visible change begins mapping this `HYPOTHESIS` field; no change across all six suggests dead/settings data not shown on the boot path — then repeat while entering gameplay from `gameplay.ss`. |
| T7 | `0x0400` (slot 1) | Transplant: copy slot 0's full `0x100` bytes to `0x0400` verbatim | Already consistent (copy carries its checksum) | Boot probe of slot 1 must now return status 0, and `FUN_0803d6bc` sets the any-valid flag from slot 1 even if slot 0 is simultaneously invalidated (combine with T1). Proves slots share one format and are selected by index, not by content. |
| T8 | `0x0800` (slot 2) | Write slot-0-style header into slot 2: magic at `+0x00`, `01` at `+0x0A`, `01` dword at `+0x10`, zeroes elsewhere, checksum over `[+0x10,+0x300)` at `+0x08` | Yes (over the full `0x300`) | Slot 2 probe returns status 0 and `*_DAT_0803d7a0` becomes 1. Proves slot 2 uses the identical header/checksum scheme at 3× size. If it still fails, slot 2 has an additional unmapped check — the most informative possible negative result. |
| T9 | `0x0020` | Zero 16 bytes inside the `0xFF` region (`0x20–0x2F`) | Yes | Must still load (status 0). Proves the `0xFF` gap is checksummed payload filler, not a second magic or signature. Failure would mean the region is separately validated — currently no code suggests that. |
| T10 | `0x0008` + payload | Truncation counterfactual: recompute the checksum over the wrong range `[0x00,0x100)` and store it, payload untouched | Deliberately wrong repair | Must be rejected (status 2). If accepted, the covered range proven in §4 is wrong despite the exact `0x70a1` match — a necessary falsification guard. |
| T11 | `0x0100` | Fill the inter-slot padding `0x0100–0x03FF` with `0x00` | No | No observable change at all. Proves the padding is never read. Any change implies a hidden scan (e.g. "find first non-FF block") that the recovered code does not contain. |
| T12 | whole file | Erase slot 0 only: fill `0x0000–0x00FF` with `0xFF`, leave the rest | No | All three probes report non-valid (slot 0 now erased like 1/2); boot reaches the no-save flow. Baseline for T1–T4: if T1/T2/T4 differ observably from T12, the game distinguishes "corrupt" from "absent" despite both flowing from status 2 — worth recording either way. |

Sequencing advice: run T12 (baseline), T1, T2, T3, T4 first — they verify the reader's four gates independently with zero ambiguity. T7/T8 then verify slot symmetry, and T6/T9 map payload semantics last, where expectations are weakest.

## 7. Open Questions

1. Bodies of `0x08005a64` (write, flag 0/1) and `0x08005af8` (op 2): what exactly do the flag and op 2 select — full write vs. header refresh, and erase vs. initialise-empty-header?
2. Which gameplay routines call `FUN_08005bc8` with ops 1/2/4, and what RAM state do they serialise? Unrecoverable from this corpus (indirect jumptable calls); needs a runtime call trace or a fuller decompilation.
3. Absolute RAM addresses behind `_DAT_0803d76c`–`_DAT_0803d850` and the allocator globals: resolvable only with the ROM literal pool, which is not in the workspace.
4. Meaning of payload bytes — especially slot+`0xB3..0xB8` (`03 03 00 03 FF 08`) and the purpose of the `0xFF` payload gap at slot+`0x20..0x8F`. Needs either more populated samples at different game progress or the T6 fuzzing campaign.
5. Purpose of slot 2's triple size (`0x300`): third file, different record type, or shared/global data? The boot code probes it identically and caches `(status==0)` separately (`*_DAT_0803d7a0`), hinting at a distinct role.
6. Is `0911` in the magic a version that other builds check differently, and is byte `+0x0B` (currently `0x00`, never tested) a sub-version? Single-sample corpus cannot answer either.
7. Exact behaviour of the copy engine `FUN_0805e6a4`/`0x08061968` (WAITCNT handling for SRAM reads): inferred as a RAM-executed byte copy from structure, not from a recovered loop body.

---

*Deliverable B (`save-format.json`) contains the same findings in machine-readable `gbakit-save-research/1` form. Verification script: `/tmp/verify_save.py` (re-run with `python3 /tmp/verify_save.py` from the workspace root).*
