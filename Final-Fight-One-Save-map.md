> **[← Back to Final Fight One](Final-Fight-One)** · **[Save Data Index](Save-Data)** · Release Key: `AFFE-r0-c952ccc0bd0f6599` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/final-fight-one/final-fight-one.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/final-fight-one/save-format.json) (`gbakit-save-research/1`).

# Final Fight One (USA) — Clean-Room GBA Save Format Report

- Release key: `AFFE-r0-c952ccc0bd0f6599`, Game code: `AFFE` / `AFF`
- ROM SHA-256: `c952ccc0bd0f65990db2c6ad0f309484d790691fcbdbae23d2cb29af4aa27989`
- Corpus: `sav-00-f1157.sav` (512 B), `decompiled.c` (172 functions), `callgraph.json`, `save_related_functions.c`
- Method: only workspace files plus standard GBA hardware addresses from the packet were used. No third-party game-specific source was used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Verified by both decompiled code and `.sav` bytes (`CONFIRMED_VERIFIED`):

- Media is EEPROM, 512 B total in the file, read in 8-byte blocks via DMA3 to `0x0D000000`.
- There are two 256-byte slots. Slot 0 at file offset `0x000` is populated; slot 1 at `0x100` is all `0xFF` in this sample and therefore fails validation.
- Each slot is validated by a magic word plus a 16-bit additive checksum. The checksum was recomputed in Python and matches exactly (Section 4).
- Only the first `0x74` (116) bytes of a validated slot are copied into the live RAM struct. The rest of the slot is `0xE5` padding except the trailer at logical `0xFC..0xFF`.
- Five 6-byte ASCII names (`CODY  `, `HAGGAR`, `GUY   `, `A-CODY`, `A-GUY `) are recovered only after reversing each 8-byte EEPROM block, exactly as the EEPROM reader reconstructs words.

Static-only (`CONFIRMED_STATIC`):

- The full reader/validator/selector call chain at `0x08045958`, `0x0804599c`, `0x08045a58`, `0x08045820` (Section 3).
- The selector rule comparing the first `u16` of the two candidate buffers with a `< 0x40` window.

Open / not proven:

- **No EEPROM write function exists in the 172 traced functions.** The writer was not executed during the trace that produced `decompiled.c`. One unresolved external, `func_0x0804576c`, is called from `FUN_08045820` after a flag byte is set to `0xFF` and is the only in-corpus candidate for a flush/save routine; its body is absent, so it is a hypothesis, not a finding.
- Absolute EWRAM/IWRAM addresses of the staging and live buffers are not recoverable from the text: Ghidra left every pointer as an unresolved `_DAT_080xxxxx` literal-pool entry. All RAM references below are therefore given as **offsets from the slot/staging buffer base**, with `ram_addr: null` in `save-format.json`.
- Semantics of most numeric fields (scores vs. stage/character IDs vs. options) are hypotheses. Byte values, offsets, and ASCII are verified; meanings are not.
- Only one `.sav` sample exists, so cross-save variation, the generation-counter behaviour, and slot-1-as-primary behaviour cannot be observed directly.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM (serial, via DMA3 at `0x0D000000`) | `FUN_0806b280` DMAs a bitstream to/from `0xd000000`; packet media tag `EEPROM 4K` |
| File / device size | 512 bytes | `sav-00-f1157.sav` is 512 B; reader addresses 64 blocks of 8 B |
| SDK save tag | none detected | Packet §1 |
| Fill bytes | `0xFF` = erased/never-written (whole slot 1); `0xE5` = intra-slot padding fill in RAM image | File `0x100..0x1FF` all `0xFF`; logical `0x74..0xFB` all `0xE5` |
| Slot size | 256 bytes = 32 EEPROM blocks × 8 B | `FUN_08045958` loops `iVar3 = 0..0x1F`, calling `func_0x0806b280(addr, base + iVar3*8)` |
| Number of slots | 2 | `FUN_08045a58` calls `FUN_08045958(0)` then `FUN_08045958(1)` |
| Slot 0 | file `0x000..0x0FF`, EEPROM block addresses 0–31 | populated sample |
| Slot 1 | file `0x100..0x1FF`, EEPROM block addresses 32–63 | all `0xFF` in sample; address computed as `slot*32 + block` (see below) |
| Live struct size | `0x74` (116) bytes | both `memcpy` calls in `FUN_08045a58` and `FUN_0800db5c` use length `0x74` (`FUN_0806b7d8` = `memcpy`) |
| Redundancy | dual-slot primary/backup with validation fallback | selector logic in `FUN_08045a58` |
| Generation / sequence | first `u16` of each candidate compared, window `< 0x40` (hypothesis: sequence counter) | `if ((ushort)(*psRam08045abc - *psRam08045ab8) < 0x40)` in `FUN_08045a58` |

Address derivation in `FUN_08045958(int slot)`: `uVar2 = slot << 0x15`; each iteration passes `uVar2 >> 0x10` (= `slot*32 + block_index`) to `func_0x0806b280` and adds `0x10000`. So the EEPROM address unit is one 8-byte block, slot 0 occupies units 0–31 and slot 1 units 32–63, i.e. 64 units × 8 B = 512 B, consistent with a 4-Kbit EEPROM and a 6-bit block address (the address-bit count itself is read from an unresolved config byte at `*_DAT_0806b334 + 8` in `FUN_0806b280`, so the exact bit count is static-unresolved).

Byte-order transform (critical): the `.sav` file stores each 8-byte block reversed relative to the game's RAM image. Reversing every 8-byte block of file slot 0 yields the logical/RAM image used everywhere below ("logical offset"). This is proven two independent ways in Section 4: (a) the RAM-image `u16LE` sum is `0x00420000`, low 16 bits zero, as `FUN_0804599c` requires; (b) readable names `CODY`, `HAGGAR`, `GUY` appear only in the reversed image. The equivalent raw-file statement is `sum(u16BE over file[0:256]) & 0xFFFF == 0`. Conversion: `logical_offset = (sav_offset & ~7) + (7 - (sav_offset & 7))` within a slot, and vice versa.

Selection rule (`FUN_08045a58`, paraphrased):

```c
ok0 = (FUN_08045958(0)==0 && FUN_0804599c()==0);
if (ok0) { memcpy(live, staging, 0x74); have = true; }
ok1 = (FUN_08045958(1)==0 && FUN_0804599c()==0);
if (ok1) {
  if (!have || (ushort)(*staging_first_u16 - *live_first_u16) < 0x40)
      memcpy(live, staging, 0x74);   // slot 1 wins
  have = true;
}
if (have) FUN_080457a8();  // apply live struct
return have ? 0 : -1;
```

So a valid slot 1 replaces slot 0 unless slot 0 was valid and the first-`u16` difference is `>= 0x40`, in which case slot 0 (already in `live`) is kept. If neither slot validates, the function returns `0xFFFFFFFF` and no copy occurs. In this sample only slot 0 validates, so slot 0 is the active copy and slot 1 is an erased backup.

There is no separate global-config copy: the `0x74`-byte live struct (records plus the config tail at logical `0x54..0x73`) is the single payload shared by both slots.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 How callers were mapped

Two sources were cross-checked. `callgraph.json` only records edges Ghidra resolved as `FUN_080xxxxx`; calls emitted as `func_0x080xxxxx` (unresolved/thunk targets) are missing from it. Example: the callgraph lists `FUN_08045820` callees as only `0x0800a880, 0x0804568c`, but the decompiled text shows it also calls `func_0x08045a58()` and `func_0x0804576c()`. Every `func_0x…` reference in `decompiled.c` was therefore extracted with Python and merged with the callgraph before drawing any chain. Conversely the callgraph confirms `FUN_0806b200`'s only caller is `FUN_0806b280`, and `FUN_08045958`'s only resolved caller is `FUN_08045a58`.

### 3.2 Low-level hardware I/O driver

`FUN_0806b200(src, dst, count)` at `0x0806b200` — DMA3 driver (in `save_related_functions.c` and `decompiled.c`):

```c
saved = *_DAT_0806b260; *_DAT_0806b260 = 0;                       // suspend DMA3
*_DAT_0806b264 = *(ushort*)(*_DAT_0806b26c+6) | *_DAT_0806b264 & mask;
*_DAT_0806b270 = src; *_DAT_0806b274 = dst;                      // DMA3 SAD/DAD (0x040000D4 block)
*_DAT_0806b278 = (count & 0xFFFF) | 0x80000000;                  // CNT: enable
while (*(ushort*)(cnt+2) & 0x8000) {}                             // poll busy
*_DAT_0806b260 = saved;                                          // restore
```

The exact register addresses are unresolved `_DAT_` literals; assignment to the `0x040000D4` DMA3 block follows the packet's hardware spec and the src/dst/count ordering. Only caller: `FUN_0806b280`.

`FUN_0806b280(eeprom_block_addr, ram_dst)` at `0x0806b280` — EEPROM **read** of one 8-byte block:

1. Rejects `addr >= *(ushort*)(cfg+4)` (device block limit), returning non-zero.
2. Builds a bitstream on the stack: two leading `1` bits, then the address bits MSB-first (count from `*(byte*)(cfg+8)`).
3. `FUN_0806b200(bitstream, 0x0D000000, addr_bits+3)` — DMA the command/address bits to the EEPROM window.
4. `FUN_0806b200(0x0D000000, bitstream, 0x44)` — DMA back 68 halfwords (4 dummy bits + 64 data bits), each halfword carrying one bit in bit 0.
5. Reconstructs four `u16`s MSB-first (`uVar4 = uVar4<<1 | *puVar5 & 1`, 16 bits each) and stores them descending at `ram_dst+6, +4, +2, +0`. This descending store plus MSB-first packing is exactly why each 8-byte file block is reversed in the RAM image.

There is **no EEPROM write counterpart in the corpus**: no function sends a write opcode (the two leading bits here are both `1`, the read command), sends 64 data bits to `0x0D000000`, or polls an EEPROM busy bit. `FUN_0806b588` / `FUN_0806b4f0` in the seed file are signed divide/modulo helpers, and `FUN_08000270` is a 32-byte-block `memcpy`; none touches EEPROM. This is consistent with a trace-guided decompilation (172 functions actually executed around boot/load at frames 1106–1157 per states); a save triggered later in gameplay would not be captured.

### 3.3 Serialization, deserialization & checksum routines

- Deserialization (EEPROM → RAM): `FUN_08045958(slot)` at `0x08045958`. Brackets the transfer with `FUN_0800a868()` / `FUN_0800a874()`, which call `func_0x0806a2c0` / `func_0x0806a33c` (sound/DMA pause–resume wrappers, via `FUN_0806b0ac` = SWI `0x0B` helper) — EEPROM DMA3 is suspended from audio DMA while reading. Loops 32 blocks into the staging buffer at `base + block*8`; returns 0 on success, `0xFFFFFFFF` if any block read fails.
- Validation: `FUN_0804599c()` at `0x0804599c` (Section 4).
- Selection + commit to live struct: `FUN_08045a58()` at `0x08045a58` (Section 2), using `FUN_0806b7d8(dst, src, 0x74)` (`memcpy`, at `0x0806b7d8`) and then `FUN_080457a8()`.
- Apply: `FUN_080457a8()` at `0x080457a8` calls `FUN_0800b9ac(ptr)`, which writes four `u16`s from a table indexed by four bytes at `ptr` — i.e. it consumes the freshly loaded struct (plausibly palette/ranking-graphics setup). It does not write EEPROM.
- Serialization (RAM → EEPROM): **absent** (see §3.2). The checksum *writer* side is likewise absent; only the validator proves the formula.

### 3.4 All traced callers and how each mutates the in-RAM save struct

Chain A — boot/load (the only proven save chain):

```
(entry via unrecovered jumptable, no traced caller)
FUN_08045820 @0x08045820
 ├─ FUN_0800a880          sound-stop wrapper (func_0x08069e2c)
 ├─ func_0x08045a58       load + validate + select (below)
 │    ├─ FUN_08045958(0)  EEPROM-read slot 0 → staging
 │    │    ├─ FUN_0800a868 / FUN_0800a874   audio DMA pause/resume
 │    │    └─ func_0x0806b280 → FUN_0806b200 (DMA3, 0x0D000000)
 │    ├─ FUN_0804599c     magic + checksum validator
 │    ├─ FUN_08045958(1) + FUN_0804599c     slot 1
 │    ├─ FUN_0806b7d8(live, staging, 0x74)  memcpy (twice, conditional)
 │    └─ FUN_080457a8 → FUN_0800b9ac        apply live struct
 ├─ *live_first_u16 += 1                  (only if load returned 0)
 ├─ if (live[0x6B] != 0xFF) { FUN_0804568c(a,0); FUN_0804568c(b,0); ... }
 └─ live[0x6B] = 0xFF; func_0x0804576c()   (only on second FUN_0804568c failure)
```

How `FUN_08045820` mutates the struct before any flush: it increments the first `u16` of the buffer pointed to by `psRam08045858` (hypothesis: the live struct's sequence/boot counter, matching the selector's first-`u16` comparison) and, on the failure path, writes `0xFF` to byte offset `0x6B` of the same buffer before calling the unresolved `func_0x0804576c()`. Because `func_0x0804576c` (at `0x0804576c`, between `FUN_08045758` and `FUN_080457a8` in the save cluster) has no body in the corpus, the claim "it flushes the struct to EEPROM" is a **hypothesis**; what is verified is only the mutation and the call order. `FUN_0804568c` (called with two different first arguments) is a large game-init routine (it calls `FUN_08000270` block copies, `FUN_08043794`, `FUN_080437e0`, input polling `FUN_0800bed0`); it also has a second wrapper caller `FUN_08045758 @0x08045758`. Neither `FUN_0804568c` nor `FUN_08045758` touches EEPROM and they are listed here only to prevent misattribution.

Chain B — struct overwrite + apply (no traced caller):

```
FUN_0800db5c @0x0800db5c
 ├─ copy 8×u32 from *_DAT_0800db88 → *_DAT_0800db84
 ├─ func_0x0806b7d8(_DAT_0800db8c, _DAT_0800db90, 0x74)   memcpy 116 B
 └─ func_0x080457a8 → FUN_0800b9ac                        apply
```

`FUN_0800db5c` overwrites a 116-byte struct (same `0x74` length as the save payload, plus a separate 32-byte copy) from another buffer and applies it. Whether the source is ROM defaults (factory reset), a backup, or the staging buffer cannot be decided — all three pointers are unresolved `_DAT_` literals. It does not call any EEPROM function, so it is at most a RAM-side initializer, not a proven save writer.

Chain C — EEPROM driver chain (complete): `FUN_08045a58 → FUN_08045958 → func_0x0806b280 → FUN_0806b200`. The callgraph additionally (and correctly) shows `FUN_0806b200` has no other caller.

Non-save lookalikes excluded: `FUN_0806b838` is `memset`, `FUN_0806b7d8` is `memcpy`, `FUN_08000270` is a block copy, `FUN_0806b4f0`/`FUN_0806b588` are divide/modulo, `FUN_08045cd0` is a graphics decompressor (uses `FUN_08045c90`/`FUN_08045ca8` byte accessors). None is a save routine despite sitting near the save cluster or in the seed file.

## 4. Magic Signatures & Checksum / Integrity Algorithm

Validator `FUN_0804599c` at `0x0804599c`, decompiled proof:

```c
undefined4 FUN_0804599c(void) {
  if (*_DAT_080459ac == _DAT_080459b0) {          // (a) magic gate
    uVar3 = 0;
    puVar4 = _DAT_080459ac - 0x7E;               // ushort* : -126 words
    iVar2 = 0x7F;
    do { uVar3 += *puVar4; puVar4++; iVar2--; } while (-1 < iVar2);  // 128 words
    uVar1 = 0;
    if ((uVar3 & uRam080459d4) != 0) uVar1 = 0xFFFFFFFF;             // (b) sum gate
  } else uVar1 = 0xFFFFFFFF;
  return uVar1;
}
```

Pointer arithmetic fixes the layout uniquely: starting 126 words before the gated word and summing 128 words must cover a 256-byte slot exactly, so the gated word is word 126 at logical offset `0xFC`, the sum covers words 0–127 (logical `0x00..0xFF`), and word 127 at `0xFE` is free to be the checksum word. The mask literal `uRam080459d4` is unresolved in the text; the only natural value consistent with the sample is `0x0000FFFF` (the accumulated sum is `0x00420000`, so a mask containing bit 17 or bit 22 would fail — see below).

Exact algorithm:

- Magic: `u16LE` at logical `0xFC` must equal `0x55A6` (RAM bytes `A6 55`; `.sav` file bytes `55 A6` at file offset `0xFA` within slot 0's last block). No ASCII magic exists anywhere in the slot; the names in §5 are payload, not signatures. `verified_in_code` rests on the gate structure (the constant itself is an unresolved literal), `verified_in_sav` on the observed word — hence `CONFIRMED_STATIC` for the constant, with the value itself observed in the sample.
- Checksum: `stored_u16LE @ logical 0xFE == (-(sum of u16LE words 0..126)) & 0xFFFF`, equivalently `sum of all 128 u16LE words & 0xFFFF == 0`. Covered range: logical `0x000..0x0FF` (the whole 256-byte slot, including padding and trailer). Endianness: little-endian words in the RAM image; on the raw file this is exactly a big-endian word sum. There is no seed, complement beyond the two's-complement negation, CRC, or XOR — it is a plain additive `sum16`.

Python verification against the actual sample (script also kept at `/tmp/verify_save.py` in this session):

```
file=512B sha256=b777e5a804b36a96f8d64084fdef50b6e661b3575bfc94d770cdc022e2c5635f
RAM-logical u16LE sum[0:128] = 4325376 (0x00420000)  &0xFFFF = 0x0000
magic word126 @logical 0xFC = 0x55a6 (bytes a655, sav file bytes @0xFA..0xFB = 55a6)
checksum word127 @logical 0xFE: stored=0xda6f computed (-sum words0..126)&0xFFFF=0xda6f match=True
raw-file equivalent: sum u16BE file[0:256] &0xFFFF = 0x0000
slot1 file[256:512] all 0xFF: True; slot0 padding logical 0x74..0xFB all 0xE5: True
 name @logical 0xc: b'CODY  '
 name @logical 0x1c: b'HAGGAR'
 name @logical 0x2c: b'GUY   '
 name @logical 0x3c: b'A-CODY'
 name @logical 0x4c: b'A-GUY '
header logical 0x00..0x03=00000000 byte@0x07=5 config tail 0x54..0x73=02 02 06 00 00 00 01 02 03 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 03 00 06 00 00 00 00 00
```

Stored vs. computed: stored `0xDA6F`, computed `0xDA6F` — **match**. Repair formula for fuzzing: after editing any logical bytes, set word 127 to `(-sum(words 0..126)) & 0xFFFF` (little-endian at logical `0xFE`, i.e. file bytes at slot offset `0xF8..0xF9` in big-endian order `DA 6F`-style), keeping the magic word at `0x55A6`.

## 5. Complete Field Map Table

Offsets are **logical (RAM-image) offsets within one 256-byte slot**; file offsets are obtained by reversing each 8-byte block (§2). `RAM Mirror Addr` is `staging/live base + offset` for every field — the absolute base is unresolved in the corpus (§1), so no `0x02xxxxxx`/`0x03xxxxxx` address is claimed. Writers = functions proven to write that field in RAM; "— (writer absent)" means no traced function writes it and the EEPROM writer is missing from the corpus.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` | 4 | bytes (zero header) | staging/live +`0x00` | — (writer absent) | `FUN_0804599c` (in sum), `FUN_08045a58` (first-`u16` compare, at `+0x00`) | `00 00 00 00` | CONFIRMED_VERIFIED | Zero in sample; first `u16` is the selector's compared word and the word `FUN_08045820` increments after a successful load — generation-counter hypothesis rests on those two uses |
| `0x04` | 16 | record 0: `u32BE`-shaped bytes `00 00 00 05`, `u32LE 0`, name, `u16LE 2` (see sub-rows) | staging/live +`0x04` | — (writer absent) | `FUN_0804599c`, apply path `FUN_080457a8` (unproven per-field) | see sub-rows | HYPOTHESIS (record framing) | Five 16-byte strides are forced by the five name starts at `+8` within each stride, after a 4-byte header; semantics unproven |
| `0x04` | 4 | bytes / possible `u32BE` | staging/live +`0x04` | — | `FUN_0804599c` | `00 00 00 05` (rec0), `00 00 00 03` (rec1), `00 00 00 01` (rec2), `00 00 00 00` (rec3/4) | HYPOTHESIS | Decreasing 5/3/1/0/0 in the last byte only; could be a `u8` at `+3` (score tier/stage) — no code in corpus reads it individually |
| `0x08` | 4 | `u32LE` | staging/live +`0x08` | — | `FUN_0804599c` | `0` (rec0–2), `8` (rec3), `6` (rec4) | HYPOTHESIS | Non-zero only for the two `A-` records; correlates with the `+14` field of the same record |
| `0x0C` | 6 | ASCII | staging/live +`0x0C` | — (writer absent) | `FUN_0804599c`; display code outside corpus | `CODY␣␣` (rec0), `HAGGAR` (`0x1C`), `GUY␣␣␣` (`0x2C`), `A-CODY` (`0x3C`), `A-GUY␣` (`0x4C`) | CONFIRMED_VERIFIED (bytes), HYPOTHESIS (meaning) | Readable only after the §2 block reversal, matching the reader's descending-`u16` store; ranking/name-entry meaning inferred from character-name strings, not from code |
| `0x12` | 2 | `u16LE` | staging/live +`0x12` | — | `FUN_0804599c` | `2` (rec0), `4` (rec1 at `0x22`), `0` (rec2 at `0x32`), `8` (rec3 at `0x42`), `6` (rec4 at `0x52`) | HYPOTHESIS | Record `+14` field; for rec3/rec4 equals the record `+4` `u32LE` value (8/6) |
| `0x14` | 16 | record 1 (same layout as `0x04`) | staging/live +`0x14` | — | `FUN_0804599c` | name `HAGGAR`, numerics `3 / 0 / 4` | HYPOTHESIS | Stride arithmetic as above |
| `0x24` | 16 | record 2 (same layout) | staging/live +`0x24` | — | `FUN_0804599c` | name `GUY␣␣␣`, numerics `1 / 0 / 0` | HYPOTHESIS | Stride arithmetic as above |
| `0x34` | 16 | record 3 (same layout) | staging/live +`0x34` | — | `FUN_0804599c` | name `A-CODY`, numerics `0 / 8 / 8` | HYPOTHESIS | `A-` prefix distinguishes these two records in observed bytes only |
| `0x44` | 16 | record 4 (same layout) | staging/live +`0x44` | — | `FUN_0804599c` | name `A-GUY␣`, numerics `0 / 6 / 6` | HYPOTHESIS | Last record; ends at `0x53` |
| `0x54` | 2 | 2× `u8` | staging/live +`0x54` | — (writer absent); possibly `FUN_0800db5c` via its `0x74` copy | `FUN_0804599c` | `02 02` | UNKNOWN | Config tail start; no traced code reads these bytes individually |
| `0x56` | 1 | `u8` | staging/live +`0x56` | — | `FUN_0804599c` | `06` | UNKNOWN | — |
| `0x57` | 3 | bytes (zero) | staging/live +`0x57` | — | `FUN_0804599c` | `00 00 00` | UNKNOWN | Reserved/zero in sample |
| `0x5A` | 3 | 3× `u8` sequence | staging/live +`0x5A` | — | `FUN_0804599c` | `01 02 03` | HYPOTHESIS | Consecutive 1,2,3 suggests an ordering/option list; unproven |
| `0x5D` | 15 | bytes (zero) | staging/live +`0x5D` | — | `FUN_0804599c` | all `00` | UNKNOWN | Zero gap inside the live struct |
| `0x6B` | 1 | `u8` flag | live +`0x6B` (same buffer `FUN_08045820` dereferences) | `FUN_08045820` writes `0xFF` here on its failure path | `FUN_08045820` tests `!= 0xFF` (i.e. `!= -1` as `char`) before calling `FUN_0804568c` | `00` | CONFIRMED_STATIC | Only field with a proven individual writer/reader pair in the corpus; set to `0xFF` immediately before the unresolved `func_0x0804576c()` call |
| `0x6C` | 2 | `u16LE` at `0x6C` = `3`, byte at `0x6E` = `6` (as `u8`s: `03 00 06 00`) | staging/live +`0x6C` | — | `FUN_0804599c` | `03 00 06 00` | UNKNOWN | Tail of the `0x74`-byte live struct |
| `0x70` | 4 | bytes (zero) | staging/live +`0x70` | — | `FUN_0804599c` | `00 00 00 00` | UNKNOWN | End of live struct (`0x74` total) |
| `0x74` | `0x88` (136) | padding fill `0xE5` | staging +`0x74` (not copied to live) | EEPROM writer (absent) presumably fills; `FUN_08045a58` copies only `0x74` B so this never reaches the live struct | `FUN_0804599c` (in sum), `FUN_08045958` (transfers it) | all `0xE5` from `0x74` to `0xFB` | CONFIRMED_VERIFIED | Constant fill proven in sample and covered by the checksum; changing it without checksum repair invalidates the slot |
| `0xFC` | 2 | `u16LE` magic `0x55A6` | staging +`0xFC` | EEPROM writer (absent) | `FUN_0804599c` gate `*_DAT_080459ac == const` | `A6 55` (logical); file bytes `55 A6` at slot offset `0xFA` | CONFIRMED_STATIC | Word 126, fixed by the validator's `-0x7E`-word start plus 128-word sum (§4); constant value itself is an unresolved literal, observed in sample |
| `0xFE` | 2 | `u16LE` checksum | staging +`0xFE` | EEPROM writer (absent) must store `(-sum(words 0..126)) & 0xFFFF` | `FUN_0804599c` sum gate | stored `0xDA6F`, computed `0xDA6F` | CONFIRMED_VERIFIED | §4 Python proof; file bytes at slot offset `0xF8` are `DA 6F` (block reversal) |
| `0x100` (file) | 256 | slot 1, whole | staging (when slot=1) | EEPROM writer (absent) | `FUN_08045958(1)`, `FUN_0804599c`, `FUN_08045a58` | all `0xFF` (erased) | CONFIRMED_VERIFIED | Fails magic and checksum in this sample, so the selector keeps slot 0 |

Slot-level summary: payload `0x00..0x73` is the only part ever copied to the live struct; `0x74..0xFF` exists solely for integrity (fill + trailer) and EEPROM page geometry.

## 6. Save Fuzzing & Counterfactual Verification Plan

General repair rule for every mutation below: edit the **logical** image, recompute word 127 as `(-sum(u16LE words 0..126)) & 0xFFFF`, store it little-endian at logical `0xFE`, keep word 126 = `0x55A6`, then map back to the file by reversing each 8-byte block (equivalently, edit file bytes and check `sum(u16BE file slot) & 0xFFFF == 0`). Reload by cold-booting from the paired states: use `sav-00-pre.ss` (frame 1106, before the save appears) versus `sav-00-post.ss` / gameplay state (frame 1157) as the unmutated control; the packet's cold-reload probe (`save_preserved: true`) is the baseline expectation.

| # | Mutation (logical offset) | Checksum repair? | Predicted observable effect if the mapping is right |
|---|---|---|---|
| 1 | Name rec0 `0x0C..0x11`: `CODY␣␣` → `AAAAAA` | Yes | Ranking/name display shows `AAAAAA` in place of `CODY`; no other record changes. If the name is unchanged on screen, the record framing (not the bytes) is wrong |
| 2 | Rec0 byte `0x07`: `5` → `9` (and separately → `0`) | Yes | The numeric column tied to record 0 (score tier/stage) changes monotonically; a crash or no change falsifies the `+3`-byte field hypothesis |
| 3 | Rec3 `u32LE @0x38`: `8` → `99` | Yes | Only the `A-CODY` row's associated value changes; distinguishes the `+4` field from the `+14` field (mutate `0x42` separately with the same prediction) |
| 4 | Config `0x5A..0x5C`: `01 02 03` → `03 02 01` | Yes | An options/ordering menu reorders or an option value changes on boot; no visible change keeps it UNKNOWN |
| 5 | Flag `0x6B`: `00` → `FF` | Yes | Boot path prediction from `FUN_08045820`: with `0xFF`, the `FUN_0804568c` pair is skipped on load — observe a different boot/title flow versus control. This is the sharpest test of the `FUN_08045820` reading |
| 6 | First `u16 @0x00`: `0` → `1` in slot 0 only; then also write a fully valid slot 1 (copy of slot 0) with first `u16` = `2`, then = `0x50`, then = `0xFFFF` | Yes (both slots) | Selector prediction: slot 1 wins for differences `1` and (wrapped) cases under `0x40`, slot 0 is kept at difference `0x50`. Directly tests the generation/selection rule and which buffer is "newer" |
| 7 | Magic `0xFC`: `0x55A6` → `0x55A7` | No (deliberately invalid) | Slot rejected; game behaves as if no save exists (defaults/first-boot flow). Restoring the magic restores the save |
| 8 | One padding byte `0x80`: `0xE5` → `0xE6`, first without repair, then with repair | Both variants | Without repair: slot rejected (proves padding is checksum-covered, not ignored). With repair: save loads identically (proves padding carries no payload) |
| 9 | Checksum `0xFE`: flip one bit, no other change | No | Slot rejected and selector falls back (to slot 1/erased → no-save behaviour), proving the stored word is the validator's sum word and not, e.g., a CRC |
| 10 | Slot 1 only: copy valid slot 0 into file `0x100..0x1FF`, erase slot 0 to `0xFF` | Already valid | Game loads the same data from slot 1, proving slot geometry/addressing (`slot*32` blocks). Then corrupt slot 1's magic: total no-save behaviour |
| 11 | Live-struct boundary: mutate logical `0x73` (last copied byte) vs. `0x74` (first non-copied byte), each with repair | Yes | `0x73` mutation may show a (config) effect after load; `0x74` mutation must show none, testing the `0x74` `memcpy` length in `FUN_08045a58` |
| 12 | Counterfactual writer hunt: set flag `0x6B = 0xFF` in the *live* path is already test 5; separately, during gameplay from the frame-1157 state, change an option/record in RAM and watch for EEPROM writes to `0x0D000000` with a write opcode | n/a | Any observed write identifies the missing writer (candidate `0x0804576c`); its address-bit count and data-bit order must match `FUN_0806b280`'s read protocol. Absence of writes on option changes would mean saving is triggered elsewhere (e.g. game-over/ranking entry) |

Negative controls: mutating any byte without checksum repair (tests 7–9) must always invalidate the slot; if a mutated-but-unrepaired slot still loads, the validator model in §4 is wrong and the `FUN_0804599c` reading must be revisited. All predictions are stated before looking at gameplay outcomes, per the clean-room rules.
