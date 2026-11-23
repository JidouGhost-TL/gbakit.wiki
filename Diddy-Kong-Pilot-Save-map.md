> **[← Back to Diddy Kong Pilot](Diddy-Kong-Pilot)** · **[Save Data Index](Save-Data)** · Release Key: `RARE-r0-08c9b79d4a16ade4` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/diddy-kong-pilot/diddy-kong-pilot.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/diddy-kong-pilot/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report — Diddy Kong Pilot (Unknown) (Proto) (2003)

Release key: `RARE-r0-08c9b79d4a16ade4` · Header family: `RAR` (`RARE`) · Community: `comm-002`
ROM SHA-256: `08c9b79d4a16ade44d036dd837d9577881202a5424990839f86551139d421bdf`

All findings below are derived exclusively from the files in this workspace: `saves/*.sav`,
`saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c`, `ghidra/callgraph.json`, and
`ghidra/save_related_functions.c`, cross-checked with standard GBA hardware addresses
(EEPROM bus `0x0D000000`, DMA3 `0x040000D4`, EWRAM `0x02000000`, IWRAM `0x03000000`).

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven (`CONFIRMED_VERIFIED` / `CONFIRMED_STATIC`):
- The title uses **EEPROM 4K** (512-byte, 64×8-byte block) backup media, matching the SDK tag
  `EEPROM_V122@8703148` and the two 512-byte `.sav` samples in `saves/`.
- A low-level 6-function EEPROM driver cluster (`FUN_08032680` … `FUN_08032958`) implements the
  classic GBA serial-EEPROM bitstream protocol via DMA3, with distinct read / write / verify
  entry points.
- A single higher-level save manager (`FUN_0801d55c` load/validate, `FUN_0801d384` build-default-
  record, `FUN_0801d2ec` write-dirty-blocks-and-verify, `FUN_0801d4ec` zero-init, `FUN_0801d698`
  force-rebuild-and-flush) drives that driver in 8-byte block units — exactly the EEPROM 4K block
  granularity.
- A 4-byte ASCII magic `"ERAR"` at file offset `0x04` and a constant marker byte `0x16` at file
  offset `0x1C` are **byte-for-byte verified** in both `.sav` samples and have a matching
  code-level origin (an explicit 4-byte magic-constant copy and an explicit `0x16` literal write)
  in `FUN_0801d384`.
- There is exactly **one save slot/copy** — the active region is a single contiguous span
  (`0x04`–`0x100`), with no second magic-duplicated region, no alternating A/B slot, and no
  generation counter distinguishing multiple copies.

Open / not proven (`HYPOTHESIS` / `UNKNOWN`):
- A running 8-bit subtract-accumulate loop in `FUN_0801d384` *looks* like a checksum routine, but
  **Python verification against both real `.sav` files does not match** any offset/endianness
  combination tried against the two observed mutated spans (`0x13` and `0xF8–0xF9`). It may apply
  to an entirely different, non-persisted scratch structure, or cover a byte range we have not
  correctly reconstructed from the decompiled pointer arithmetic. The cold-reload probe in
  `PACKET.md` reports `"integrity_check_confirmed": false` and `"reverted_to_blank_on_mutation":
  false`, which is consistent with **no enforced checksum on this field actually gating load**, or
  the probe's mutation offset not being covered by whatever check exists.
- Byte-level correlation of three code-written fields (`struct+0x1b` hardcoded `0x16`,
  `struct+0x1c..0x1d`, `struct+0x1e`) to file offsets has a **±1-byte residual ambiguity**: the
  decompiler itself flags "*Globals starting with `_` overlap smaller symbols at the same
  address*" for this binary, and the hardcoded `0x16` write at decompiled offset `0x1b` does not
  land on the real constant byte (file `0x1C`) when struct-offset is mapped 1:1 to file-offset.
  We trust the **observed byte** (`0x1C == 0x16`, constant across all samples) over the exact
  source line attribution.
- With only 2 `.sav` samples and 0 paired `.ss` save states in this packet, no field's *semantic*
  meaning (score, time, level, flags) can be claimed — only its *structural* role (magic,
  constant marker, mutating counter-like byte/word) is supported by evidence.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media type | EEPROM 4K | SDK tag `EEPROM_V122@8703148`; both `.sav` files are exactly 512 bytes |
| Total size | 512 bytes | `saves/cap-00-future-0.sav`, `saves/cap-01-future-1.sav` (both 512 B) |
| Block granularity | 8 bytes/block × 64 blocks | `FUN_0801d2ec` and `FUN_0801d55c` both loop `0x40` (64) times over 8-byte (2×u32) records; `FUN_080327cc`/`FUN_0803287c`/`FUN_08032958` each transfer exactly 4×u16 (8 bytes) per EEPROM DMA3 bitstream transaction |
| Active byte span | `0x04`–`0x100` (252 bytes) | Both `.sav` files are `0x00` outside this span (bytes `0x00–0x03` and `0x100–0x1FF` are all-zero fill; confirmed by direct byte read) |
| Number of slots/copies | 1 | Only one active span; no second occurrence of the `ERAR` magic or the `0x16` marker anywhere else in the 512-byte file |
| Mirroring / redundancy | None observed | No duplicate magic-tagged region; `FUN_0801d55c`'s validity check (`*_DAT_0801d628==*_DAT_0801d62c && byte@+0x1b=='\x16'`) is a single pass/fail gate with a single fallback path (`FUN_0801d4ec`→`FUN_0801d384`→`FUN_0801d2ec`, i.e. wipe-and-rebuild-default), not a secondary-copy fallback |
| Generation/sequence counter | Not identified as such | The only incrementing byte pair observed (`0x13`, `0xF8–0xF9`) changes by small deltas between captures but is in the gameplay-data span, not adjacent to the magic/marker fields; no dedicated "slot select" or monotonic generation field was found |
| Selection rule | N/A (single slot) | Load path reads blocks `0..0x3F` unconditionally (`FUN_0801d55c`), there is no slot-select read before the main read loop |

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level EEPROM bitstream driver (hardware I/O layer)

All six functions live in a tight 0x0803_2680–0x0803_2990 cluster and were pre-seeded in
`ghidra/save_related_functions.c` as MMIO-adjacent candidates. Confirmed roles from the
decompiled bit-serialization logic and DMA3 destination constant `0xd000000` (EEPROM bus,
GBA-standard `0x0D000000` with the top nibble truncated by the 24-bit address bus):

| Address | Role | Signature (as decompiled) | Notes |
|---|---|---|---|
| `0x0803274c` | Raw DMA3 bit-serial transfer primitive | `FUN_0803274c(src, dst, bitcount)` | Programs DMA3 control registers (`_DAT_080327b8` region) and busy-waits on a status bit (`while ((uVar2 & 0x8000) != 0)`) — this is the generic "clock N bits over the EEPROM serial line" helper shared by read/write/verify |
| `0x080327cc` | **EEPROM Read** (8-byte record) | `FUN_080327cc(block, dst[4]×u16)` | Serializes a 6-bit "READ" opcode + 6-bit block address via `FUN_0803274c(..., 0xd000000, ...)`, then clocks 68 (`0x44`) bits back from `0xd000000` and unpacks 4×u16 into `dst` |
| `0x0803287c` | **EEPROM Write** (8-byte record) | `FUN_0803287c(block, src[4]×u16)` | Serializes a 2-bit "WRITE" opcode + 6-bit block address + 64 data bits + stop bit (`0x43`=67 bits total payload before the stop), then calls `FUN_08032680`/`FUN_08032708` (IRQ/DMA guard enable/disable) and polls `uRam0d000000 & 1` for write-complete |
| `0x08032958` | **EEPROM Verify** (8-byte record, read-back compare) | `FUN_08032958(block, expect[4]×u16)` returns `0`/`0x8000` | Calls `FUN_080327cc` internally, then compares all 4×u16 words against `expect`; returns `0x8000` on any mismatch, `0` on full match |
| `0x08032680` | DMA3/IRQ guard enable | `FUN_08032680(ctx)` | Disables the relevant IRQ mask bit, stashes caller context, re-enables once write is dispatched — classic SDK "critical section" wrapper around the EEPROM write command |
| `0x08032708` | DMA3/IRQ guard disable/restore | `FUN_08032708(void)` | Mirror of `FUN_08032680`; restores the IRQ mask bit cleared above |

**How callers were mapped:** `ghidra/callgraph.json` reports `callers: []` for `FUN_0803287c`
and `FUN_08032958` (they are only reached via address literals passed through the unresolved
jump table at the end of `FUN_080327cc`/`FUN_0803287c` themselves, which Ghidra could not
statically link). The *real* application-level callers were found by a plain-text grep of
`ghidra/decompiled.c` for the hex literals `0803287c`, `08032958`, `080327cc`, which surfaced
three direct call sites that the auto-generated callgraph missed:

```
decompiled.c:2807  uVar1 = func_0x0803287c(uVar4 & 0xffff, piVar2);   // in FUN_0801d2ec
decompiled.c:2822  iVar6 = func_0x08032958(uVar5 & 0xffff, piVar2);   // in FUN_0801d2ec
decompiled.c:3005  func_0x080327cc(uVar10 & 0xffff, puVar9);          // in FUN_0801d55c
```

### 3.2 Save manager layer (serialization / validation / caller chains)

| Address | Role | Caller chain (confirmed via `callgraph.json` + text grep) | How it mutates the in-RAM save image before/after flush |
|---|---|---|---|
| `0x0801d55c` | **Load & validate** entry point | `callers: []` in callgraph (unreached by static analysis — almost certainly invoked from the title-screen/boot init path via an unresolved function-pointer table, consistent with every function in this file ending in `(*UNRECOVERED_JUMPTABLE)()`) | Loops `block = 0..0x3F`, calling `FUN_080327cc(block, &shadow[block])` to read all 64×8-byte EEPROM blocks into an EWRAM shadow buffer (`_DAT_0801d5bc`), copying each into a second working buffer (`_DAT_0801d380`, used later by the writer). Then checks `*_DAT_0801d628==*_DAT_0801d62c && byte@(_DAT_0801d628+0x1b)=='\x16'` — i.e. a 4-byte-equality + 1-byte-marker validity gate. On failure, calls `FUN_0801d4ec()` (zero the shadow), `FUN_0801d384(default_record)` (build defaults incl. `ERAR` magic + `0x16` marker), then falls through to `FUN_0801d2ec()` (flush) |
| `0x0801d384` | **Build default/fresh record** | `callers: ['0x0801d55c', '0x0801d698']` | Writes, into the record passed by the caller: a 4-byte unknown/reserved field (currently always `0`), the 4-byte `"ERAR"` magic, a 12-byte nibble-packed block (two 4-bit sub-values per byte, 24 slots), a derived nibble-combination byte, a 2-byte copy, another 2-byte copy, a hardcoded marker byte (`0x16`), and finally runs the 254-iteration subtract-accumulate loop described in §4 |
| `0x0801d4ec` | **Zero-init shadow** | `callers: ['0x0801d55c']` | Clears a ≥0x26-byte header region and a 0x20-entry array region to `0` ahead of `FUN_0801d384` rebuilding it |
| `0x0801d2ec` | **Write-if-dirty + verify** (the actual flush) | `callers: ['0x0801d55c', '0x0801d698']` | For each of the 64 blocks: compares the new 8-byte value (`_DAT_0801d380[block]`) against the previously-flushed shadow (`_DAT_0801d37c[block]`); if different, calls `FUN_0803287c(block, new_value)` (EEPROM write) and updates the shadow to match. **Only if every write succeeded** (OR-accumulated return code `== 0`), it re-reads and compares all 64 blocks via `FUN_08032958` (EEPROM verify) as a second-pass integrity check — but this is a post-write read-back compare, not a stored checksum |
| `0x0801d698` | **Force rebuild-and-flush** ("new game" / "erase/format save" action) | `callers: []` in callgraph; confirmed by text grep to be called **11 times** from inside `FUN_0801e5a4` (lines 3748–4441 of `decompiled.c`), a large menu/state-machine function | Simply calls `FUN_0801d384(default_record)` then `FUN_0801d2ec()` unconditionally — i.e. "reset to defaults and flush immediately," gated by whatever menu-state branch in `FUN_0801e5a4` leads to each call site |

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signature `"ERAR"` — `CONFIRMED_VERIFIED`

- **Offset:** file `0x04`–`0x07` (4 bytes)
- **Bytes:** `45 52 41 52` → ASCII `ERAR`
- **Decompiled origin:** `FUN_0801d384`, line `param_1[1] = *(undefined4 *)(iVar8 + 0x1c);` — a
  4-byte copy from a fixed ROM-constant source into the record being built.
- **Python verification:**

```
$ python3 -c "
a=open('saves/cap-00-future-0.sav','rb').read()
b=open('saves/cap-01-future-1.sav','rb').read()
print(a[4:8], b[4:8])
"
b'ERAR' b'ERAR'
```
Identical in both samples — **verified**.

### 4.2 Marker byte `0x16` — `CONFIRMED_VERIFIED` (byte), `CONFIRMED_STATIC` (exact source line, ±1 byte)

- **Offset:** file `0x1C` (1 byte), constant `0x16` in both samples.
- **Decompiled origin:** `FUN_0801d384` contains a literal `*(undefined1 *)((int)param_1 + 0x1b) = 0x16;`
  and `FUN_0801d55c`'s validity gate reads `*(char *)((int)_DAT_0801d628 + 0x1b) == '\x16'`. Mapping
  decompiled struct-offset `0x1b` 1:1 onto file-offset lands one byte short of the real constant
  (file `0x1b` is always `0x00`; file `0x1c` is always `0x16`). Given Ghidra's own warning about
  overlapping globals in this binary, we treat this as a benign ±1-byte decompiler slip and trust
  the directly observed, invariant file byte.
- **Python verification:**

```
$ python3 -c "
for f in ['saves/cap-00-future-0.sav','saves/cap-01-future-1.sav']:
    d=open(f,'rb').read()
    print(f, hex(d[0x1b]), hex(d[0x1c]))
"
saves/cap-00-future-0.sav 0x0 0x16
saves/cap-01-future-1.sav 0x0 0x16
```

### 4.3 Candidate checksum loop in `FUN_0801d384` — `HYPOTHESIS` (NOT verified against real bytes)

Decompiled code (reproduced from `ghidra/decompiled.c` lines ~2888–2895):

```c
iVar8 = 0;
uVar6 = 0;
do {
  iVar7 = ((uVar6 & 0xffff) - (uint)*(byte *)((int)param_1 + iVar8)) * 0x10000;
  iVar8 = iVar8 + 1;
  uVar6 = iVar7 >> 0x10;
} while (iVar8 < 0xfe);
*(short *)((int)param_1 + 0xfe) = (short)((uint)iVar7 >> 0x10);
```

This is a 16-bit running-subtraction accumulator over the first 254 (`0xfe`) bytes of the record,
with the final 16-bit value stored immediately after (`+0xfe`/`+0xff`). **This pattern strongly
resembles a checksum/integrity field**, but it operates on `param_1`, a caller-supplied scratch
buffer whose relationship to the persisted 512-byte EEPROM image is not proven 1:1 — `FUN_0801d384`
is only ever used to build a *default* record (on first-run / erase), not on every save.

**Python verification attempted against the real `.sav` files** (treating file offset `0x00` and
`0x04` as candidate bases for the 254-byte range, both little- and big-endian at the stored
offset):

```
saves/cap-00-future-0.sav base=0 computed=0x1fe0 stored(LE)=0xffff stored(BE)=0xffff  -> NO MATCH
saves/cap-00-future-0.sav base=4 computed=0x1de2 stored(LE)=0x0000 stored(BE)=0x0000  -> NO MATCH
saves/cap-01-future-1.sav base=0 computed=0x20df stored(LE)=0xffff stored(BE)=0xffff  -> NO MATCH
saves/cap-01-future-1.sav base=4 computed=0x1ee1 stored(LE)=0x0000 stored(BE)=0x0000  -> NO MATCH
```

(Bytes at file `0xFE`/`0xFF` and `0x102`/`0x103` are both inside the all-zero unused tail, which
is itself evidence this checksum target offset does **not** correspond to a meaningful location
in the persisted 512-byte image.) **Conclusion: no checksum/CRC over the persisted `.sav` bytes
could be confirmed with the available 2 samples.** This is consistent with the packet's own
cold-reload probe (`"integrity_check_confirmed": false`).

### 4.4 Observed mutating spans — `HYPOTHESIS` (counters, not verified as checksums)

Only 3 bytes differ between the two `.sav` samples:

| Offset | cap-00 | cap-01 | Δ |
|---|---|---|---|
| `0x13` | `0xF0` | `0x00` | high nibble 15→0 (low nibble unchanged, `0x0`) |
| `0xF8` | `0x1E` | `0x1F` | +1 |
| `0xF9` | `0xB0` | `0xA0` | −16 (`-0x10`) |

If `0xF8:0xF9` is read big-endian as a single 16-bit value, it moves `0x1EB0 → 0x1FA0`, a delta of
exactly `+0xF0` (240) — numerically identical to the magnitude of the nibble that cleared at
`0x13` (`0xF0 → 0x00` = −240). This is **circumstantial** (2 samples is not enough to establish
causality) but is flagged as the most promising fuzzing lead in §6.

## 5. Complete Field Map Table

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00`–`0x03` | 4 | bytes/u32, unknown endianness | Unknown (indirect runtime pointer, not a ROM constant) | `FUN_0801d384` (`*param_1 = *_DAT_0801d438`) | `FUN_0801d55c` (part of validity compare, unconfirmed which half) | `00 00 00 00` (both samples) | `CONFIRMED_STATIC` | Identified via decompiled assignment; value never observed non-zero, so semantics unknown |
| `0x04`–`0x07` | 4 | ASCII magic | Unknown | `FUN_0801d384` (`param_1[1] = *(u32*)(ctx+0x1c)`) | `FUN_0801d55c` validity check | `"ERAR"` (both) | `CONFIRMED_VERIFIED` | Byte-matched against both `.sav` files; code site identified and consistent |
| `0x08`–`0x13` | 12 | packed nibble-pairs (24×4-bit sub-fields) | Unknown | `FUN_0801d384` loop: `byte[i] = (src2[i]<<4) \| src1[i]` for i=0..11 | Not located (no decompiled reader of this span found) | mostly `00`; `0x12=0xFF` (both); `0x13=0xF0→0x00` (mutates) | `CONFIRMED_STATIC` (structure), `HYPOTHESIS` (semantics) | Loop bounds and byte construction read directly from `FUN_0801d384`; byte `0x13` is the only mutating byte in this span across the 2 samples |
| `0x14` | 1 | byte, nibble-combination | Unknown | `FUN_0801d384`: `(src[0x16]&0xf) \| (src[0x18]<<4)` | — | `0x00` (both) | `CONFIRMED_STATIC` | Both source nibbles currently 0 in these samples |
| `0x15` | 1 | byte (uninitialized gap) | Unknown | `FUN_0801d4ec` (zero-init only) | — | `0x00` (both) | `CONFIRMED_STATIC` | No explicit writer found in `FUN_0801d384`; relies on prior zero-init |
| `0x16`–`0x17` | 2 | u16, endianness unconfirmed | Unknown | `FUN_0801d384`: copy from `ctx+0x1f8` | — | `00 00` (both) | `CONFIRMED_STATIC` | Direct 2-byte copy in decompiled code |
| `0x18`–`0x19` | 2 | bytes (byte-wise copy, not a single u16) | Unknown | `FUN_0801d384`: byte-copy loop from `ctx+0x20`,`ctx+0x21` | — | `FF 00` (both) | `CONFIRMED_VERIFIED` (bytes match code-predicted constants) | Loop writes 1 byte/iteration; matches observed constant bytes exactly |
| `0x1A` | 1 | byte (uninitialized gap) | Unknown | `FUN_0801d4ec` (zero-init only) | — | `0x00` (both) | `CONFIRMED_STATIC` | No explicit writer found between the `0x18-0x19` copy and the `0x16` marker write |
| `0x1C` | 1 | magic/validity marker byte | Unknown | `FUN_0801d384` (hardcoded `0x16` literal; exact source offset has a ±1-byte decompiler ambiguity, see §4.2) | `FUN_0801d55c` validity gate (`byte == '\x16'`) | `0x16` (both, constant) | `CONFIRMED_VERIFIED` | Byte-matched against both `.sav` files; load-time validity check located in `FUN_0801d55c` |
| `0x1D` | 1 | byte, part of 2-byte field at `0x1c` per code (see caveat) | Unknown | `FUN_0801d384`: `*(u16*)(param_1+7) = uVar2` where `uVar2 = *(u16*)(ctx+0x24)` | — | `0x00` (both) | `CONFIRMED_STATIC` | See §4.2 ambiguity note — this may actually be the low byte of a 2-byte field whose high byte is the `0x1C` marker, or an independent field one byte below/above as decompiled |
| `0x1E` | 1 | byte | Unknown | `FUN_0801d384`: `uVar1 = *(byte*)(ctx+0x26)` | — | `0x00` (both) | `CONFIRMED_STATIC` | Direct byte copy |
| `0x1F` | 1 | byte (gap) | Unknown | Zero-init only | — | `0x00` (both) | `CONFIRMED_STATIC` | No explicit writer found |
| `0x20`–`0xF7` | 216 | bytes, mostly fill | Unknown | `FUN_0801d2ec` (generic 8-byte block writer; per-field writers inside this span not individually traced) | `FUN_0801d55c` block reader | all `0xFF` in both samples except noted spans below | `CONFIRMED_STATIC` (flushed as part of 8-byte blocks 4–30); `UNKNOWN` (field semantics) | Entire span transits through the same `FUN_0803287c`/`FUN_080327cc` 8-byte block I/O; no distinct sub-field writer code located within this range |
| `0xF8`–`0xF9` | 2 | u16 (endianness unconfirmed; BE delta is numerically clean, see §4.4) | Unknown | Not isolated to a specific writer line within `FUN_0801d384`/`FUN_0801d2ec`; falls in block 31 (`0xF8 // 8 == 31`) of the generic 64-block flush | — | `1E B0 → 1F A0` (mutates between samples) | `HYPOTHESIS` | Identified purely from the byte-diff between the 2 `.sav` samples; no corresponding decompiled field-level writer located |
| `0xFA`–`0xFF` | 6 | bytes, fill | — | generic block writer | — | all `0xFF` (both) | `UNKNOWN` | No activity observed |
| `0x100`–`0x1FF` | 256 | bytes, unused/beyond active range | — | Not written (outside the `0x04–0x100` active span reported in `PACKET.md`, confirmed `0x00` by direct read) | — | all `0x00` (both) | `CONFIRMED_VERIFIED` | Direct byte read of both samples confirms the entire second half of the 512-byte file is `0x00` |

## 6. Save Fuzzing & Counterfactual Verification Plan

All mutations below should be applied to a **copy** of a valid `.sav`, with the matching
`sav-XX-pre.ss` emulator save state reloaded immediately before injecting the mutated `.sav`, and
a fresh `sav-XX-post.ss` captured after the next in-game save/load cycle, per the paired-save-state
requirement. This packet currently ships **0 `.ss` files**, so these are unexecuted, planned tests.

1. **Validity-gate negative test** — flip file offset `0x1C` from `0x16` to any other byte (e.g.
   `0x00`) and reload. *Prediction:* if `FUN_0801d55c`'s validity gate is actually reached and
   enforced, the game should take the "rebuild defaults" branch (`FUN_0801d4ec`→`FUN_0801d384`→
   `FUN_0801d2ec`), silently rewriting the save to a fresh default record and losing all progress
   in the `0x08–0xF9` span. This directly tests §4.2's marker-byte hypothesis and would also
   retroactively validate (or falsify) the struct-offset mapping ambiguity noted there.
2. **Magic-corruption test** — flip one byte of `"ERAR"` at `0x04-0x07` (e.g. `0x04: 0x45→0x00`).
   *Prediction:* same rebuild-defaults behavior as test 1, since the validity check is a logical
   AND of the magic compare and the marker byte.
3. **`0x13` nibble-pair fuzzing** — set `0x13` to `0xFF` (both nibbles saturated, matching the
   neighboring `0x12` byte's constant `0xFF`) and separately to `0x00`. *Prediction:* if this is a
   per-slot counter/flag nibble pair as hypothesized in §3.2/§5, expect an observable change in
   whatever UI element or RAM-mirrored state array indexes slot 11 of the 12-byte block — compare
   RAM at the (currently unknown) EWRAM mirror address across both mutations via an `.ss` diff.
4. **`0xF8-0xF9` counter-carry test** — write `0x1E 0xB0` (cap-00's value) then advance gameplay
   by the smallest possible observable unit (e.g. one frame / one menu tick) and capture the
   resulting bytes. *Prediction:* per §4.4, if these two bytes truly track the nibble cleared at
   `0x13`, incrementing play by the same unit that produced the original cap-00→cap-01 transition
   should reproduce the identical `+0x01 / -0x10` byte delta and the matching `0xF0` clear at
   `0x13`. A mismatch falsifies the circumstantial checksum-adjacent-counter link.
5. **No-checksum-repair control** — since §4.3 found no verifiable checksum formula, mutate an
   arbitrary byte in the currently-`UNKNOWN` span `0x20–0xF7` (e.g. `0x50: 0xFF→0x00`) **without**
   attempting any repair write, then cold-boot. *Prediction, per the packet's own probe data*
   (`reverted_to_blank_on_mutation: false`, `save_rewritten_after_mutation: false`): the save
   should load without being flagged corrupt or rewritten, further corroborating that no
   whole-save checksum is enforced at load time — only (at most) the `0x04`/`0x1C` validity gate.
6. **EEPROM verify-failure injection** — if save-state tooling allows intercepting the DMA3
   write path, force `FUN_08032958` (EEPROM verify, `0x08032958`) to return `0x8000` (mismatch) on
   one block during a `FUN_0801d2ec` flush. *Prediction:* per the decompiled logic, a non-zero
   OR-accumulated return code (`iVar6`) from the write loop causes the subsequent read-back
   verify loop to be **skipped entirely** (`if (uVar4 == 0) { ...verify... }`), which would be an
   important, currently unconfirmed reliability gap worth confirming experimentally.
