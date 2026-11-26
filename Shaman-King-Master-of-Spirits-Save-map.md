> **[← Back to Shaman King - Master of Spirits](Shaman-King-Master-of-Spirits)** · **[Save Data Index](Save-Data)** · Release Key: `BSOP-r0-3a54c26a185ed113` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/shaman-king-master-of-spirits/shaman-king-master-of-spirits.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/shaman-king-master-of-spirits/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format — Clean-Room Reverse-Engineering Report

**Title:** Shaman King - Master of Spirits (Europe) (En,Fr,De) · **Game code:** `BSOP` / header family `BSO`
**Release key:** `BSOP-r0-3a54c26a185ed113` · **ROM SHA-256:** `3a54c26a185ed11324fc29e70a7cc811591cd11d79cf1009f2c6cde8dac7175b` · **Community:** `comm-014`

All findings derive only from the workspace corpus: `saves/*.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (93 functions), `ghidra/save_related_functions.c` (5 functions), `ghidra/callgraph.json`, and standard GBA hardware addresses. No third-party game-specific source was used.

---

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM** (structure and integrity: **HIGH**; per-field gameplay semantics: **LOW**).

**Proven by both decompiled code AND `.sav` bytes (verified):**

- Media is byte-addressed **SRAM at `0x0E000000`**, 32 KiB (`SRAM 256K`) image. No SDK save tag string was detected in the ROM (`PACKET.md` §1), and none is present in the save data.
- Save geometry: **3 slots × 4 redundant copies × 1440-byte (`0x5A0`) blocks**. Slot stride `0x1680`, copy stride `0x5A0`. Used range `0x0000–0x437F`; `0x4380–0x7FFF` is never touched by traced code and is `0xFF` in both samples.
- Magic: single byte `0x2A` (`'*'`) at block offset `0x00`; slot index byte at `0x01`.
- Checksum: **stored `u16_le` at block offset `0x59C` = bitwise NOT of the 16-bit sum of all `u16_le` words in `[0x00, 0x59C)`**. Verified in Python on **12/12 copies** in `cap-01-future-1.sav` (Section 4).
- Writer `FUN_080090f0` (`0x080090f0`), reader `FUN_0800917c` (`0x0800917c`), default-init `FUN_08008fe8` (`0x08008fe8`), save-all coordinator `FUN_0803411c` (`0x0803411c`), and its sole traced caller `FUN_08034d58` (`0x08034d58`) form the complete save chain in the corpus.

**Static-only (code seen, bytes consistent but not independently proving semantics):** the default-init constant writes of `FUN_08008fe8` and the mask/record writes of `FUN_08008e98` / `FUN_08008ee8` / `FUN_08008f44` match nonzero bytes in the save, but what those fields *mean* in gameplay is not established.

**Open / unknown:** the exact RAM mirror base address; the meaning of nearly every payload field; why all 3 slots carry (near-)identical payload in the only non-blank sample. The corpus contains exactly one non-blank save, and it is a near-default state — only initialisation constants are nonzero — so progression-dependent fields cannot be named honestly. `cap-00-future-0.sav` is a blank, fully `0xFF`-erased image (SHA-256 `2d864c0b789a43214eee8524d3182075125e5ca2cd527f3582ec87ffd94076bc`); `cap-01-future-1.sav` (SHA-256 `ebc25d65a826a3392c3130d71682ea612dc90b50b4a3ac0fc5751f1a6e23166b`) differs from it in 17,256 bytes, which is exactly the `0xFF → 0x00` zeroing of the used range plus the default constants below. There are no paired `.ss` save states (`states/` is empty), so no load-behaviour prediction in Section 6 has been executed; the `PACKET.md` cold-reload probe only confirms a non-blank save is retained and recognised on boot.

---

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | SRAM, byte-wide, at `0x0E000000` | `FUN_080090f0`/`FUN_0800917c`: `param_1 * 0x1680 + 0xE000000`; `FUN_0805e93c` byte-copy `*dst++ = *src++` after WAITCNT-style register mask `\| 3` |
| Total image size | 32,768 bytes (256 Kbit) | Both `.sav` files are 32,768 bytes; `PACKET.md` "SRAM 256K" |
| SDK tag | none detected | `PACKET.md` §1; no ASCII magic strings in profile |
| Erased / fill byte | `0xFF` | `cap-00` is 32,768 × `0xFF`; unused tail of `cap-01` is `0xFF`. Note: `media.fill_byte` in the JSON is `0xff` for the erased medium — the *dominant* byte inside a written block is `0x00` because init zero-fills RAM before flushing |
| Block size | `0x5A0` (1,440) bytes | Length argument `0x5A0` to `FUN_0805e8d8`/`FUN_0805e93c`/`FUN_0805e9ac` and to the init clear `FUN_080007d0(..., 0x5A0)` |
| Copies per slot | 4, at block offsets `+0x000, +0x5A0, +0xB40, +0x10E0` | Writer/reader loops `while (count < 4) { ...; addr += 0x5A0; }` |
| Slot stride | `0x1680` (5,760) = 4 × `0x5A0` | `param_1 * 0x1680 + 0xE000000` in both writer and reader |
| Slot count | 3 (`FUN_0803411c` loops `iVar2 < 3`; reader requires slot byte `< 3`) | `FUN_0803411c`, `FUN_0800917c` |
| Used range | `0x0000–0x437F` (3 × `0x1680`) | Computed max offset; verified: `0x4380+` is all `0xFF` in both files |
| Unused tail | `0x4380–0x7FFF` (15,488 bytes), always `0xFF` | Python check, Section 4 |

**Redundancy & selection rule.** Each slot stores four byte-identical copies of the same 1,440-byte block (verified: all 4 copies byte-identical within each slot in `cap-01`). The reader `FUN_0800917c(slot)` walks copies in order `+0x000 → +0x10E0`, reads each into the RAM buffer (`FUN_0805e8d8`), and accepts the **first** copy satisfying all of: byte `0x00 == '*'` (`0x2A`), stored checksum at `+0x59C` equals `~sum16` over `[0, 0x59C)`, and byte `0x01 < 3`. There is **no generation/sequence counter** anywhere in the block (the only cross-slot differences in `cap-01` are byte `0x01` and the checksum high byte), so "newest copy wins" does not exist: it is purely **first-valid wins**, and copies are written in the same order they are read, so a torn write of copy 0 leaves copies 1–3 as fallbacks. If all four copies fail, `FUN_0800917c` calls `FUN_08008fe8()` to reinitialise RAM defaults; the caller `FUN_0803411c` then immediately rewrites the slot from that (repaired or defaulted) RAM buffer, so corruption is silently healed to defaults on the next save-all rather than reported.

**Slot independence caveat.** `FUN_0803411c` rewrites **all three slots from the same RAM buffer** on every invocation (load/repair each slot, store one clamped byte, flush each slot). In `cap-01` the three slots are byte-identical except byte `0x01` (slot index, written by the writer from its `param_1`) and the resulting checksum. Either this capture saved the same state three times, or the "slots" are not independent player profiles in the way the geometry suggests. This is an open question (Section 6, and `open_questions` in the JSON).

---

## 3. Save Writer, Reader & Caller-Chain Architecture

All addresses are ROM `0x08xxxxxx` (Thumb). "How mapped" states the evidence used: direct call in `ghidra/decompiled.c`, edge in `ghidra/callgraph.json`, or byte-pattern match against `saves/cap-01-future-1.sav`.

### 3.1 Low-level hardware I/O drivers

| Addr | Role | Callers (callgraph) | Notes |
|---|---|---|---|
| `0x0805e93c` | SRAM **write** | `0x080090f0` (as `func_0x0805e93c`) | Sets a WAITCNT-class register (`*DAT & mask \| 3`, i.e. SRAM wait-state bits) then byte-copies `*param_2++ = *param_1++` for the full length. Byte-wide copy is the SRAM (8-bit bus) signature; no Flash `0x5555/0x2AAA` command sequence and no EEPROM DMA3 (`0x040000D4`) serial bitstream exists anywhere in the save path. |
| `0x0805e8d8` | SRAM **read** | `0x0800917c` | Copies a code trampoline onto the stack, sets the same `\| 3` register bits, then calls `func_0x0805ea54(src, dst, len, trampoline+1)` — the classic run-from-RAM SRAM access pattern. Body of `0x0805ea54` itself is unrecovered (jumptable stub). |
| `0x0805e9ac` | SRAM **verify** | `0x080090f0` | Same trampoline pattern as the reader. The writer treats return `0` as "copy verified" and sets its success flag if **any** of the 4 copies verifies; the flag is passed to the unrecovered jumptable exit (presumed returned to caller). |
| `0x080007d0` | RAM zero-fill | `0x08008fe8`, `0x08000bc4` | DMA/CpuSet-style fill: a zero word on the stack is the source, DMA control `0x85000000`/`0x81000000` is programmed in `FUN_080007d0`. Used to clear the RAM save buffers (lengths `0x5A0` and `0xB0`), **not** to erase SRAM — there is no SRAM erase routine, consistent with SRAM needing none. |

There is no Flash erase/write and no EEPROM driver in this chain; any "erase" notion is just overwriting all 4 copies, which `FUN_080090f0` always does.

### 3.2 Serialisation, deserialisation & checksum routines

**Writer — `FUN_080090f0(int slot)`** (`ghidra/decompiled.c`, also in `save_related_functions.c`):

```c
psVar5 = RAM_BUFFER;                       // _DAT_08009174 (value unresolved, see below)
iVar6  = slot * 0x1680 + 0xE000000;        // SRAM slot base
*(u8*)RAM_BUFFER = 0x2A;                   // '*'
*(char*)((int)psVar5 + 1) = (char)slot;    // slot index byte
uVar2 = 0;
for (psVar3 = base + CHECKSUM_OFF; psVar5 < psVar3; psVar5++) uVar2 += *psVar5;  // short* sum
*(ushort*)((int)RAM_BUFFER + CHECKSUM_OFF) = ~uVar2;
for (count = 0; count < 4; count++) {      // write + verify each copy
    func_0x0805e93c(RAM_BUFFER, iVar6, 0x5A0);
    if (func_0x0805e9ac(RAM_BUFFER, iVar6, 0x5A0) == 0) success = 1;
    iVar6 += 0x5A0;
}
```

**Reader — `FUN_0800917c(int slot)`:**

```c
iVar6 = slot * 0x1680 + 0xE000000;
for (count = 0; count < 4; count++) {
    func_0x0805e8d8(iVar6, RAM_BUFFER, 0x5A0);          // read copy into RAM
    if ((char)*RAM_BUFFER == '*') {
        uVar3 = sum of ushorts over [base, base + CHECKSUM_OFF);
        if (*(ushort*)(base + CHECKSUM_OFF) == (ushort)~uVar3 &&
            *base == '*' && *(byte*)(base + 1) < 3) break;   // accept
    }
    iVar6 += 0x5A0;
}
if (count == 4) FUN_08008fe8();              // total failure -> factory defaults
// exit via jumptable with (count != 4), i.e. "loaded OK"
```

The checksum offset (`_DAT_08009178` / `_DAT_080091ec`) is a literal-pool value Ghidra did not resolve in the text; it is recovered as **`0x59C`** from the `.sav` bytes (Section 4), which also pins the covered range to `[0x00, 0x59C)` and leaves `0x59E–0x59F` as uncovered trailing pad inside the flushed `0x5A0` block.

**Default init — `FUN_08008fe8(void)`** (sole caller: `FUN_0800917c` on total copy failure):

- Zero-clears the full block: `FUN_080007d0(iVar3, 0x5A0)` and a second buffer `FUN_080007d0(puVar1, 0xB0)`. The `0xB0` clear plus the constant pattern below place `puVar1` at **save offset `0x4EC`** (`0x4EC + 0xB0 = 0x59C`, exactly the checksum offset) — this is an inference from the bytes, marked `CONFIRMED_STATIC`, because the pointer literals themselves are unresolved.
- Clamps a byte (`if (4 < bVar2) bVar2 = 0;`) and writes defaults, including `puVar1[0x2F]=2, [0x30]=2, [0x31]=1, [0x32]=1, [0x39]=1`, `puVar1[0..2]=0x78 (120)`, `puVar1[3..4]=0x50 (80)`, a `u32` value `1000` at `puVar1+0x2C` (u16-indexed, byte `+0x58`), `0xFF` sentinel bytes, bit-OR writes (`|= 8` at block `+0x12`/`+0x1C`, `|= 2` at two tail offsets), and a second `1000` via an unresolved DAT offset. Every one of these constants that can be offset-mapped appears verbatim in `cap-01` (Section 5).
- Finishes by calling `FUN_08008f44(0x12)`, `FUN_08008e98(0)`, `FUN_08008ee8(1, 1)`, each of which mutates one RAM field and then calls the derived-state recompute `FUN_08008b08`.

**Derived-state recompute — `FUN_08008b08(void)`** (callers: `FUN_08008e98`, `FUN_08008ee8`, `FUN_08008f44`; callee `FUN_0800898c`): reads a 5-byte-record array at RAM block `+0x7E` indexed by byte `+0x92`, calls `FUN_0800898c(record, byte+0x4F, byte+0x9F, &u16[5], &u16[6], tmp)` (table lookups with `0xFF` = empty), clamps a derived `u16` at `+0x02` to `0xF0`, zeroes cached `u16`s at `+0x20..+0x2C` (indices `0x10–0x16`), sets bitfields from the 5 record bytes, and conditionally copies fields to a second struct (`+0x6A`, `+0x6D`, `+0xA8` of a pointer at `+0x4E8`). This is gameplay-state derivation over the RAM mirror, **not** an SRAM routine; in `cap-01` all its inputs and outputs are zero, so its exact save-offset footprint beyond the setters below is `HYPOTHESIS`.

**Field setters** (each stores one value, then calls `FUN_08008b08`):

- `FUN_08008e98(param)`: stores `param` at `*(base + DAT)` (unresolved), masks byte at block `+0x540` with `& 0xF3 | 2`, and if bit 29 of the `u32` at `+0x510` is clear, zeroes bytes `+0x97`, `+0x98`. The `+0x540` write is why save byte `0x540` is `0x02`.
- `FUN_08008ee8(idx, val)`: writes `val` into the 5-byte record at `+0x7E + byte[0x92]*5 + idx`, masks byte `+0x54` with `& 0xF3 | 2`, conditionally zeroes two bytes at an unresolved offset (guarded by bit 29 of `u32` at `+0x24`).
- `FUN_08008f44(param)`: stores `param - 0x12` (or `-1` if `param == 0`) at `*(base + DAT)` (unresolved). Init passes `0x12`, storing `0`.

### 3.3 All callers traced, and how each mutates the RAM struct before flushing

**Caller chain 1 (the only save entry point): `FUN_08034d58` → `FUN_0803411c` → {`FUN_0800917c`, `FUN_080090f0`}.**

- `FUN_0803411c(int param)` (caller: `FUN_08034d58` only, per `callgraph.json`): clamps `param` to `[0, 4]`, then for `slot = 0..2`: calls `FUN_0800917c(slot)` (load/repair into RAM), stores the clamped byte to a single RAM byte `*_DAT_0803414c` (exact offset unresolved — it is stored once per slot with the *same* value, so in `cap-01` it cannot be isolated; candidates are any byte that is equal across slots), then calls `FUN_080090f0(slot)` to flush. Net effect: **every save-all rewrites all 3 slots (12 copies) from the current RAM buffer**, refreshing magic, slot byte, and checksum each time. It does not itself mutate gameplay fields beyond that one byte.
- `FUN_08034d58(void)` (no callers in `callgraph.json`; a top-level/state handler exiting through an unrecovered jumptable): most of its body is non-save work (palette/OAM-style writes via `FUN_0800b080`/`FUN_0800b1a8`, a `u16` interpolation). The save-relevant branch, mapped by reading its decompilation directly: if a status byte has bit `0x20`, it increments a counter byte and selects value `0`; else if bit `0x10`, it decrements and selects `1` (calling `func_0x0805d618(0)` — likely a sound/UI call — in both cases); the selected byte is clamped (`> 0x80 → 2`, `> 2 → 0`). Then, **only if bit `0x01` of a second status byte is set**, it calls `func_0x0805d618(1)`, `FUN_0803411c(clamped_byte)`, writes the same byte to `*(DAT + 0x74)`, and calls `FUN_080098f0(...)`. If bit `0x01` is clear but bit `0x02` is set and a byte at `+0x51` is nonzero, it instead calls `func_0x0805d618(2)` and `FUN_080098f0(other_arg)` **without** saving. So `FUN_08034d58` is the user-facing trigger (a settings/profile-style screen handler, statically inferred from the +/- adjust + confirm-to-save structure); the byte it adjusts in `[0, 2]` is the value `FUN_0803411c` stores per slot. Its semantic identity (difficulty? language? profile?) is **unknown** — in `cap-01` all slots carry identical payload, so its save offset could not be isolated.
- `FUN_080098f0(int param)` (caller: `FUN_08034d58` only): after the save, writes `param` into a `0x14`-byte-stride RAM table entry (`*entry = param; *(entry+8) = 0xFFFFFFFF`) if the entry is nonzero. This is downstream bookkeeping in RAM, not SRAM; its exact role is unresolved and it does not touch the `.sav` image directly.

**Caller chain 2 (repair path): `FUN_0800917c` → `FUN_08008fe8` → {`FUN_080007d0`, `FUN_08008f44`, `FUN_08008e98`, `FUN_08008ee8`} → `FUN_08008b08` → `FUN_0800898c`.** Mapped from `callgraph.json` edges (`0x0800917c → 0x08008fe8`; `0x08008fe8 → 0x080007d0/0x08008e98/0x08008ee8/0x08008f44`; each setter `→ 0x08008b08 → 0x0800898c`) and confirmed in the decompiled bodies. This chain mutates the RAM struct by **total reinitialisation** (Section 3.2), and only runs when a slot has no valid copy.

**Caller chain 3 (normal load path): `FUN_0800917c` → `FUN_0805e8d8`.** On success the RAM buffer simply *becomes* the stored block (the read is directly into the buffer the writer later flushes); no field-by-field deserialisation exists — the on-SRAM block **is** the RAM struct image, byte for byte. That is why every field offset in Section 5 is simultaneously a save offset and (base-relative) RAM offset.

**Unresolved pointer caveat (applies to all of §3).** Ghidra left every literal-pool pointer as `_DAT_08009xxx` with no resolved value in `decompiled.c`, so the RAM mirror's absolute base (`0x02xxxxxx` EWRAM vs `0x03xxxxxx` IWRAM) **cannot be stated from this corpus** and is `null` in the JSON. Relative offsets within the `0x5A0` block are proven by the writer/reader loops and the `.sav` bytes; the tail sub-struct base `+0x4EC` is proven to `CONFIRMED_STATIC` by five independent constant matches (Section 5), not by a resolved pointer.

---

## 4. Magic Signatures & Checksum / Integrity Algorithm

**Magic.** One byte: offset `0x00`, value `0x2A`, ASCII `'*'`. Verified in code (`FUN_080090f0` stores `0x2A`; `FUN_0800917c` compares `(char)*ptr == '*'`) and in bytes (all 12 copies in `cap-01`; absent in blank `cap-00`). There is no multi-byte or ASCII-string signature, and no SDK tag.

**Checksum — exact formula.**

```
covered range : block bytes [0x000, 0x59C)   (716 u16_le words)
stored at     : block offset 0x59C, u16_le, 2 bytes (inside the 0x5A0 block; 0x59E-0x59F are uncovered pad)
algorithm     : sum16_le with bitwise complement ("~sum")
formula       : stored = (~( Σ u16_le[i]  for i in [0,0x59C) )) & 0xFFFF
equivalently  : (Σ + stored) & 0xFFFF == 0xFFFF
```

Decompiled proof (`FUN_080090f0`, identical loop in `FUN_0800917c`): accumulate `uVar2 = uVar2 + *psVar5` over `short*` from buffer base to `base + _DAT_08009178`, then store `~uVar2` at that offset. (Signed vs unsigned accumulation is irrelevant modulo `2^16`.) The unresolved `_DAT` value `0x59C` was recovered by testing every even length against the real bytes — the unique length where `stored == ~sum` holds for all three slots is `0x59C` (the trivial `0x59E` "match" is just `sum + stored == 0xFFFF` restated and is not the loop bound, since the writer stores the checksum *at* the loop bound).

**Additional validity gate (not part of the checksum):** reader also requires byte `0x01 < 3`. The writer sets byte `0x01` to the slot number, so this doubles as a slot-sanity check.

**Python verification output** (script run in this workspace against the real files; full script logic: for each slot/copy, sum `u16_le` over `[0, 0x59C)`, compare `~sum` to the stored `u16_le` at `0x59C`):

```
== saves/cap-00-future-0.sav size=32768 sha256=2d864c0b789a43214eee8524d3182075125e5ca2cd527f3582ec87ffd94076bc
   all_ff=True nonff=0 nonzero=32768
   slot0 copy0 @0x0: no magic byte0=0xff   (… all 12 copies identical: no magic …)
   checksum matches 0/12
   unused 0x4380..0x8000 all 0xff=True

== saves/cap-01-future-1.sav size=32768 sha256=ebc25d65a826a3392c3130d71682ea612dc90b50b4a3ac0fc5751f1a6e23166b
   slot0 copy0 @0x0000 magic=0x2a slotbyte=0 stored=0xf1c8 computed(~sum16[0:0x59c])=0xf1c8 raw_sum=0x0e37 match=True tail_59e=0000
   slot0 copy1 @0x05a0 … stored=0xf1c8 computed=0xf1c8 match=True
   slot0 copy2 @0x0b40 … stored=0xf1c8 computed=0xf1c8 match=True
   slot0 copy3 @0x10e0 … stored=0xf1c8 computed=0xf1c8 match=True
   slot1 copy0 @0x1680 magic=0x2a slotbyte=1 stored=0xf0c8 computed=0xf0c8 raw_sum=0x0f37 match=True
   slot1 copies 1-3 @0x1c20/0x21c0/0x2760 … match=True
   slot2 copy0 @0x2d00 magic=0x2a slotbyte=2 stored=0xefc8 computed=0xefc8 raw_sum=0x1037 match=True
   slot2 copies 1-3 @0x32a0/0x3840/0x3de0 … match=True
   checksum matches 12/12
   slot0 4 copies byte-identical=True; slot1: True; slot2: True
   unused 0x4380..0x8000 all 0xff=True
   slot0 vs slot1 diff_offsets=['0x1', '0x59d']; slot1 vs slot2 diff_offsets=['0x1', '0x59d']
```

Note the cross-slot sums differ by exactly `0x100` per slot (`0x0E37 → 0x0F37 → 0x1037`): the slot byte contributes its value as the low byte of the first `u16` word (`0x2A00 + slot`), which is an independent consistency check on both the formula and the slot-byte placement. Reproduction: `python3` with `struct.unpack_from('<H', blk, i)` summed over `range(0, 0x59C, 2)` — no other parameters.

**Checksum repair recipe** (needed by Section 6): after any mutation inside `[0, 0x59C)`, recompute `stored = (~sum) & 0xFFFF` and write it `u16_le` at `0x59C`, in **every copy you want accepted** (repairing only copy 0 is sufficient for loading, since the reader stops at the first valid copy, but the next save-all rewrites all copies from RAM anyway).

---

## 5. Complete Field Map Table

Offsets are within one `0x5A0` block (add slot base `slot * 0x1680` and copy base `copy * 0x5A0` for absolute `.sav` offsets). `RAM Mirror Addr` is `null` throughout: the mirror base pointer literal is unresolved in `decompiled.c` (Section 3.3), so only base-relative offsets — which are the save offsets, since the block is flushed verbatim — are claimed. Writers list the flushing writer `0x080090f0` implicitly for all fields; the *originating* writer is listed instead. Observed values are from `cap-01-future-1.sav` (identical in all slots/copies except where noted); `cap-00` is uniformly `0xFF`.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x000` | 1 | u8 | null (base+0x00) | `0x080090f0` | `0x0800917c`, `0x08008b08` | `0x2A` (`'*'`) ×12 copies | CONFIRMED_VERIFIED | Writer stores `0x2A`; reader requires `'*'`; verified in bytes |
| `0x001` | 1 | u8 | null | `0x080090f0` | `0x0800917c` | `0, 1, 2` = slot ordinal | CONFIRMED_VERIFIED | Writer stores `(char)slot`; reader requires `< 3`; bytes match slot |
| `0x002–0x011` | 16 | bytes | null | `0x08008fe8` (zero-clear) | `0x0800917c` | all `0x00` | HYPOTHESIS | Zeroed on init; `FUN_08008b08` writes derived u16s at `+0x00..` in RAM (all zero here) |
| `0x012` | 1 | bitflags | null | `0x08008fe8` | `0x08008b08` | `0x08` | CONFIRMED_STATIC | Init `*(iVar3+0x12) \|= 8`; byte is `0x08` |
| `0x013–0x01B` | 9 | bytes | null | `0x08008fe8` | `0x0800917c` | all `0x00` | HYPOTHESIS | Stride-`0x0A` gap between flag bytes |
| `0x01C` | 1 | bitflags | null | `0x08008fe8` | `0x08008b08` | `0x08` | CONFIRMED_STATIC | Init `*(iVar3+0x1C) \|= 8` |
| `0x01D–0x025` | 9 | bytes | null | `0x08008fe8` | `0x0800917c` | all `0x00` | HYPOTHESIS | As `0x013` |
| `0x026` | 1 | bitflags | null | not isolated | `0x08008b08` | `0x08` | HYPOTHESIS | 3rd byte of stride-`0x0A`, value-`0x08` pattern (`0x12,0x1C,0x26,0x30` ⇒ 4-entry × 10-byte array, unproven) |
| `0x027–0x02F` | 9 | bytes | null | `0x08008fe8` | `0x0800917c` | all `0x00` | HYPOTHESIS | As `0x013` |
| `0x030` | 1 | bitflags | null | not isolated | `0x08008b08` | `0x08` | HYPOTHESIS | 4th pattern byte, as `0x026` |
| `0x031–0x071` | 0x41 | bytes | null | `0x08008fe8` | `0x08008b08` | all `0x00` | HYPOTHESIS | Zeroed; `FUN_08008b08` zeroes cached u16 indices `0x10–0x16` (bytes `0x20–0x2D`) in RAM |
| `0x072` | 2 | u16_le | null | `0x08008fe8` | `0x08008b08` | `1000` (`E8 03`) | CONFIRMED_STATIC | A `1000` constant is written by init via unresolved DAT; `1000` appears at `0x72` and `0x544` |
| `0x074` | 1 | u8 | null | `0x08008fe8` | — | `0x00` | UNKNOWN | — |
| `0x075` | 1 | u8 | null | `0x08008fe8` | — | `0xFF` | CONFIRMED_STATIC | Init writes `0xFF` bytes via DAT offsets; `0xFF` sentinels at `0x75`, `0x58B` amid zeros |
| `0x076–0x4EB` | 0x476 | bytes | null | `0x08008fe8` | `0x08008b08` | all `0x00` (1,142 bytes) | UNKNOWN | Bulk payload; all-zero in the only non-blank sample. Statically, `FUN_08008b08`'s 5-byte records at `+0x7E` (index byte `+0x92`) and bitfields at `+0x20..` fall in this span |
| `0x4EC` | 2 | u16_le | null (sub-struct +0x00) | `0x08008fe8` | `0x0800917c` | `120` (`0x78`) | CONFIRMED_STATIC | Init `puVar1[0]=0x78`; tail sub-struct inferred at `0x4EC` (`+0xB0` ends at checksum `0x59C`) |
| `0x4EE` | 2 | u16_le | null (+0x02) | `0x08008fe8` | `0x0800917c` | `120` | CONFIRMED_STATIC | Init `puVar1[1]=0x78` |
| `0x4F0` | 2 | u16_le | null (+0x04) | `0x08008fe8` | `0x0800917c` | `120` | CONFIRMED_STATIC | Init `puVar1[2]=0x78` |
| `0x4F2` | 2 | u16_le | null (+0x06) | `0x08008fe8` | `0x0800917c` | `80` (`0x50`) | CONFIRMED_STATIC | Init `puVar1[3]=0x50` |
| `0x4F4` | 2 | u16_le | null (+0x08) | `0x08008fe8` | `0x0800917c` | `80` | CONFIRMED_STATIC | Init `puVar1[4]=0x50` |
| `0x4F6` | 2 | u16_le | null (+0x0A) | not isolated | `0x0800917c` | `10` (`0x0A`) | HYPOTHESIS | Nonzero in bytes only |
| `0x4F8–0x4F9` | 2 | bytes | null | `0x08008fe8` | — | `0x00` | HYPOTHESIS | Zero gap |
| `0x4FA` | 2 | u16_le (byte `0x4FB` set) | null (+0x0E) | not isolated | `0x0800917c` | `0x0100` (byte `0x4FB=0x01`) | HYPOTHESIS | Nonzero byte in bytes only |
| `0x4FC–0x50B` | 16 | bytes | null | `0x08008fe8` | — | all `0x00` | HYPOTHESIS | Zero gap |
| `0x50C` | 2 | u16_le | null (+0x20) | not isolated | `0x0800917c` | `2` | HYPOTHESIS | Nonzero in bytes only |
| `0x50E–0x53F` | 0x32 | bytes | null | `0x08008fe8` | `0x08008e98` (adjacent `+0x540` mask) | all `0x00` | HYPOTHESIS | Zero gap |
| `0x540` | 2 | u16_le (low byte used) | null (+0x54 from sub-struct; block `+0x540`) | `0x08008e98` | `0x08008b08` | `2` | CONFIRMED_STATIC | `FUN_08008e98`: byte `+0x540` '&= 0xF3; · = 2`, called from init; byte is `0x02' |
| `0x542–0x543` | 2 | bytes | null | `0x08008fe8` | — | `0x00` | HYPOTHESIS | Zero gap |
| `0x544` | 4 | u32_le | null (+0x58) | `0x08008fe8` | `0x0800917c` | `1000` | CONFIRMED_STATIC | Init `*(u32*)(puVar1+0x2C /*u16-indexed*/)=1000` ⇒ `0x4EC+0x58=0x544` |
| `0x548–0x549` | 2 | bytes | null | `0x08008fe8` | — | `0x00` | HYPOTHESIS | Zero gap |
| `0x54A` | 2 | u16_le | null (+0x5E) | `0x08008fe8` | `0x0800917c` | `2` | CONFIRMED_STATIC | Init `puVar1[0x2F]=2` |
| `0x54C` | 2 | u16_le | null (+0x60) | `0x08008fe8` | `0x0800917c` | `2` | CONFIRMED_STATIC | Init `puVar1[0x30]=2` |
| `0x54E` | 2 | u16_le | null (+0x62) | `0x08008fe8` | `0x0800917c` | `1` | CONFIRMED_STATIC | Init `puVar1[0x31]=1` |
| `0x550` | 2 | u16_le | null (+0x64) | `0x08008fe8` | `0x0800917c` | `1` | CONFIRMED_STATIC | Init `puVar1[0x32]=1` |
| `0x552–0x55D` | 12 | bytes | null | `0x08008fe8` | — | all `0x00` | HYPOTHESIS | Zero gap |
| `0x55E` | 2 | u16_le | null (+0x72) | `0x08008fe8` | `0x0800917c` | `1` | CONFIRMED_STATIC | Init `puVar1[0x39]=1` ⇒ `0x4EC+0x72=0x55E` |
| `0x560–0x569` | 10 | bytes | null | `0x08008fe8` | — | all `0x00` | HYPOTHESIS | Zero gap |
| `0x56A` | 2 | u16_le (byte `0x56B` set) | null (+0x7E) | not isolated | `0x0800917c` | `0x0100` (byte `0x56B=0x01`) | HYPOTHESIS | Nonzero byte in bytes only |
| `0x56C–0x589` | 30 | bytes | null | `0x08008fe8` | — | all `0x00` | HYPOTHESIS | Init has ' · = 2` writes at tail DAT offsets `+0xA3/+0xAD`; final bytes here are `0', so those writes target other offsets or were later cleared — discrepancy noted in §6/open questions |
| `0x58A` | 1 | u8 | null (+0x9E) | `0x08008fe8` (claimed) | — | `0x00` | HYPOTHESIS | Init `*(u8*)(puVar1+0x4F /*u16-indexed*/)=0xFF` would land here but byte is `0x00` — discrepancy, see above |
| `0x58B` | 1 | u8 | null (+0x9F) | `0x08008fe8` | — | `0xFF` | CONFIRMED_STATIC | Init `*(u8*)((int)puVar1+0x9F)=0xFF` ⇒ `0x4EC+0x9F=0x58B` |
| `0x58C–0x58D` | 2 | bytes | null | `0x08008fe8` | — | `0x00` | HYPOTHESIS | Zero gap |
| `0x58E` | 2 | u16_le (byte `0x58F` set) | null (+0xA2) | not isolated | `0x0800917c` | `0x0200` (byte `0x58F=0x02`) | HYPOTHESIS | Nonzero in bytes only |
| `0x590–0x597` | 8 | bytes | null | `0x08008fe8` | — | all `0x00` | HYPOTHESIS | Zero gap |
| `0x598` | 2 | u16_le (byte `0x599` set) | null (+0xAC) | not isolated | `0x0800917c` | `0x0200` (byte `0x599=0x02`) | HYPOTHESIS | Nonzero in bytes only |
| `0x59A–0x59B` | 2 | bytes | null | `0x08008fe8` | `0x0800917c` | `0x00` | HYPOTHESIS | Last covered bytes before checksum |
| `0x59C` | 2 | u16_le | null | `0x080090f0` | `0x0800917c` | slot0 `0xF1C8`, slot1 `0xF0C8`, slot2 `0xEFC8` | CONFIRMED_VERIFIED | `~sum16` over `[0,0x59C)`; Python 12/12 match (Section 4) |
| `0x59E–0x59F` | 2 | bytes (pad) | null | `0x08008fe8` (zero-clear) | `0x080090f0` (flushed, not checked) | `0x00 0x00` | CONFIRMED_STATIC | Outside covered range; flushed as part of the `0x5A0` block |

Two honest discrepancies: (1) init's `0xFF` write at inferred offset `0x58A` and `FUN_08008ee8(1,1)`'s record-byte write at inferred offset `0x7F` do **not** appear in `cap-01` (both bytes are `0x00`). Either those two writes use a different base than the inferred `+0x4EC` sub-struct, or later code cleared them before the flush that produced `cap-01`. They are therefore not claimed as verified.

---

## 6. Save Fuzzing & Counterfactual Verification Plan

**Method for every target:** mutate a copy of `cap-01-future-1.sav`, repair the checksum where stated (`stored = (~Σ u16_le[0,0x59C)) & 0xFFFF`, `u16_le` at `0x59C`, applied per mutated copy — repairing copy 0 alone suffices to load, since the reader stops at the first valid copy; repairing all 4 prevents the fallback copies from masking the mutation), reload cold (per the `PACKET.md` probe protocol), and observe gameplay/UI plus, where possible, the RAM mirror. No `.ss` states were provided, so predictions are stated against cold reload. Each target lists the counterfactual it distinguishes.

| # | Offset (block) | Mutation | Checksum repair? | Predicted observable effect & what it proves |
|---|---|---|---|---|
| 1 | `0x000` copy 0 only | `0x2A → 0x2B` | No | Loads identically from copy 1. Proves first-valid-copy fallback; no visible change expected. |
| 2 | `0x000` all 4 copies, slot 0 | `0x2A → 0x2B` | No | Slot 0 rejected wholesale → `FUN_08008fe8` defaults in RAM → next save-all rewrites defaults. Proves total-failure path; visible as slot reset. |
| 3 | `0x001` all copies, slot 0 | slot byte `→ 3`, repair | Yes | Rejected despite valid checksum (`byte1 < 3` gate) → defaults. Proves byte 1 is a validity gate, not a label. |
| 4 | `0x001` slot 1 | `1 → 0`, repair | Yes | Statically accepted. If the game then treats slot 1 as slot 0 (or mislabels it), byte 1 is used downstream of the reader; if nothing changes, it is purely a sanity byte. |
| 5 | `0x59C` copy 0 only | flip one checksum byte | No | Copy 0 rejected, copy 1 loads silently. Negative control for copy-level integrity; no visible change. |
| 6 | `0x072` | `1000 → 999`, repair, all copies | Yes | If a counter/resource/stat drops by 1 in UI/gameplay, identifies the field; no change ⇒ it is a cached default constant. Repeat at `0x544` (`u32 1000 → 999`) to separate the two `1000`s. |
| 7 | `0x012` (then `0x1C`, `0x26`, `0x30` individually) | clear bit 3 (`0x08 → 0x00`), repair, all copies | Yes | One entry of the putative 4×10-byte array loses its flag. Per-entry UI/gameplay differences identify the array and the flag's meaning. |
| 8 | `0x4EC–0x4F5` | first `120 → 121` (vary each of `120,120,120,80,80`), repair, all copies | Yes | Tests whether the tail sub-struct holds caps/stats/timers: observe the corresponding limit/stat in UI. No change ⇒ decorative defaults. |
| 9 | `0x540` | low bits `2 → 1` (`0x02 → 0x01`), repair | Yes | `FUN_08008e98`'s masked field (`& 0xF3 \| 2`) is a mode/enum candidate; a visible mode change identifies it. Also try `2 → 0` and `2 → 3` (bits 2–3 are masked off by the setter, so values `0x06` etc. test whether anything else reads them). |
| 10 | `0x200` (mid zero payload) | `0x00 → 0x01`, **no** repair, all copies | No (deliberately) | All copies fail checksum → defaults. Negative control proving the checksum covers the mid-block (and that there is no second, weaker integrity path). |
| 11 | `0x59E–0x59F` | `0x0000 → 0xFFFF`, all copies | No (none needed) | **Predicted: no effect at all.** If load instead fails, the covered range is really `0x5A0` and the formula in Section 4 must be revised — this is the falsification test for the checksum boundary. |
| 12 | `0x4380` (unused tail) | `0xFF → 0x00` | No | **Predicted: no effect.** Any effect would prove the tail is read by code outside the traced corpus. |
| 13 | Whole slot 1 copies 1–3 | corrupt copies 1–3 (magic), keep copy 0 valid, repair none | No | Loads from copy 0; then trigger a save and inspect the file: all copies should be rewritten identical. Proves save-all refreshes redundancy rather than rotating generations (no sequence counter exists to rotate). |
| 14 | `0x075` / `0x58B` | `0xFF → 0x00`, repair, all copies | Yes | Tests the `0xFF`-sentinel hypothesis: if a list/UI element disappears or a "empty" marker changes, these are empty-slot sentinels; no change ⇒ padding written by init. |
| 15 | Cross-slot transplant | copy slot 0 block over slot 1 (fix byte `0x01 → 1`, repair checksum) | Yes | If slot 1 then shows slot 0's state, slots are pure data (no hidden per-slot keying outside the block); if rejected, an out-of-block check exists. In this corpus the payloads are already identical, so this target becomes informative only with a more-progressed save. |

**General predictions to check on any reload:** (a) a save with exactly one valid copy loads that copy with no error surfaced; (b) a save with zero valid copies in a slot boots to defaults for that slot without a corruption message (the code path has no error branch other than the jumptable success flag); (c) after any successful load followed by a save trigger, the file's 12 copies are again byte-identical within each slot — if a reloaded-and-resaved file instead shows differentiated copies, a generation mechanism exists outside the traced functions and Sections 2–3 must be revised.

---

*Companion machine-readable deliverable: `save-format.json` (`gbakit-save-research/1`), generated from the same analysis; checksum `verified_on_samples`, all 47 field entries, caller chains, and fuzzing targets there mirror Sections 4–6 above.*
