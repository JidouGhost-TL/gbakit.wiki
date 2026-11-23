> **[← Back to WarioWare, Inc. - Minigame Mania](WarioWare-Inc-Minigame-Mania)** · **[Save Data Index](Save-Data)** · Release Key: `AZWP-r0-c298d2b040ad4f2c` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/warioware-inc-minigame-mania/warioware-inc-minigame-mania.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/warioware-inc-minigame-mania/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format Report — WarioWare, Inc. - Minigame Mania (Europe) (En,Fr,De,Es,It) (`AZWP`)

Release key: `AZWP-r0-c298d2b040ad4f2c` · ROM SHA-256: `c298d2b040ad4f2c42b926f998214604472db4eb3bc2da6a1723670092e35f6d` · Game code: `AZWP`

Clean-room basis: only `saves/*.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` (269 functions), `ghidra/callgraph.json`, `ghidra/save_related_functions.c`, and standard GBA hardware addresses. No third-party game-specific source was used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM** (header, geometry, checksum, boot selection/repair logic, and default-score table are `CONFIRMED_VERIFIED`; most payload semantics are static-only or unknown).

Proven by both decompiled code and `.sav` bytes:

- The cartridge save is a 32,768-byte SRAM image containing up to two byte-identical 1,028-byte (`0x404`) save blocks at file offsets `0x0000` and `0x4000`.
- Each block starts with magic `MIW\0` (`4D 49 57 00`), a `u32_le` length field `0x404`, and a `u32_le` additive checksum at `+0x08` over all 257 `u32_le` words of the block with the checksum word zeroed. The checksum verifies on every valid block in both samples (Section 4).
- Boot code validates block 0, falls back to block 1, repairs block 0 from block 1 when only block 1 is valid, creates defaults when both are invalid, and rewrites block 1 on every boot (Section 3). This exactly predicts the sample progression: `cap-00` has only the `0x4000` copy, `cap-01` has both copies.
- A default-initialisation routine seeds eight 8-byte score records (indices 15–22) with values 50000, 10000, 100, 10000, 10000, 50, 30, 40, and those exact values appear at the predicted offsets in both samples.

Static-only / open:

- The exact EWRAM/IWRAM address of the in-RAM mirror cannot be recovered from this export: Ghidra renders every literal-pool pointer as an unresolved `_DAT_080xxxxx` symbol with no value. All RAM addresses below are therefore `null`/unknown, not guessed.
- The per-record type table used by the score updater, the meaning of header word `+0x0C`, the byte at `+0x1FF`, and all fields that are zero in the two (gameplay-free, default-only) samples remain unknown.
- No gameplay caller of the save writer or score updater is present in the 269-function trace-guided corpus (see Section 3.4); only the boot-time caller chain was traced.

A note on the pre-extracted seed: `ghidra/save_related_functions.c` contains a single seed, `FUN_080f5098`, which is a software division/modulo helper (shift/subtract long division, calling a divide-by-zero trap `func_0x080f4a8c`). It has no callers, touches no SRAM/MMIO save address, and is a false positive from MMIO-pattern seeding. It plays no part in saving. The real save subsystem was found instead by following the `0x404`-sized DMA fill, the u32-summing routine `FUN_080004f4`, and the boot function `FUN_080001d4`.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | SRAM (`sram`) | PACKET media `SRAM 256K`; byte-wise CPU copy drivers (Section 3.1), no Flash `0x5555/0x2AAA` command sequence and no EEPROM DMA3 serial bitstream anywhere in `decompiled.c` |
| Total size | 32,768 bytes (`0x8000`) | Both `.sav` files are 32,768 bytes; PACKET `save_bytes: 32768` |
| SDK save tag | None | PACKET: `SDK Save Tags in ROM: none detected`; no ASCII magic strings in the image (`ascii_magic_strings: []`) |
| Fill / erased byte | `0xFF` | Untouched regions are `0xFF` in both files (e.g. `cap-00` offset `0x0000–0x3FFF`) |
| Block size | 1,028 bytes (`0x404`) | `u32_le` length field at block `+0x04` = `0x404`; active ranges `0x0–0x403` / `0x4000–0x4403` |
| Copies | 2, at file offsets `0x0000` and `0x4000` (SRAM `0x0E000000` and `0x0E004000`) | Both copies byte-identical in `cap-01`; only `0x4000` copy present in `cap-00` |
| Used fraction | 2 × 1,028 of 32,768 bytes; all other bytes `0xFF` | Hexdump/diff file and Python scan |
| Generation / sequence counter | **None found** (`UNKNOWN`) | No differing header field between copies; both headers are byte-identical, so there is no observable counter to order copies by age |
| Selection rule | Validate copy 0 first; if invalid, validate copy 1; if copy 1 valid, load it and rewrite copy 0; if both invalid, build defaults; copy 1 is then rewritten unconditionally at boot | `FUN_080001d4` control flow (Section 3.3) |

Redundancy model: this is a primary/backup pair with **boot-time repair**, not ping-pong/alternating writes and not newest-wins by counter. Copy 0 is the primary (validated first, and the repair target). Copy 1 is the backup (validated second) and is refreshed from RAM on every boot, which is why a first boot from blank SRAM produces exactly the `cap-00` state (only copy 1 written, because the repair write to copy 0 is skipped when defaults were just created — see the chain in Section 3.3), and a second boot produces `cap-01` (copy 0 repaired from the now-valid copy 1, then copy 1 rewritten with identical bytes).

Checksum weakness relevant to redundancy: because the checksum is a plain additive sum (Section 4), it detects accidental corruption but cannot distinguish copies by content age.

## 3. Save Writer, Reader & Caller-Chain Architecture

All addresses are ROM addresses (`0x08xxxxxx`). The Ghidra export names two kinds of callees: `FUN_080xxxxx` (a body is present in `decompiled.c` and in `callgraph.json`) and `func_0x080xxxxx` (called but with its body inlined/absent from the corpus as a separate node — the wrapper functions below are reached this way). Caller mapping method: (a) `callgraph.json` `callers`/`callees` edges where present, (b) textual `func_0x…` / `FUN_…` call sites in `decompiled.c`, and (c) agreement of passed constants (size `0x404`, offsets, default values) with `.sav` bytes. Where the export's call graph omits an edge for a `func_0x…` call, that is stated explicitly.

### 3.1 Low-level hardware I/O drivers (SRAM at `0x0E000000`)

**Write driver — `FUN_080eeeb0(src_ram, dst_sram, len)` (`0x080eeeb0`)**

```c
*_DAT_080eeee8 = *_DAT_080eeee8 & (ushort)_DAT_080eeeec | 3;   // WAITCNT (0x04000204): set SRAM wait bits
while (param_3 = param_3 + -1, param_3 != -1) {
  *param_2 = *param_1;  param_1 = param_1 + 1;  param_2 = param_2 + 1;  // byte-by-byte copy
}
```

A byte-at-a-time CPU copy is the canonical SRAM write (SRAM is byte-wide; 16/32-bit writes are unsafe), and the `| 3` OR into a masked halfword register is consistent with configuring `WAITCNT` (`0x04000204`) SRAM wait states before access. Role: **write**. Sole traced caller: `FUN_08000648`. `callgraph.json` lists no callers for it because `FUN_08000648` reaches it as `func_0x080eeeb0`.

**Read driver — `FUN_080eee4c(src_sram, dst_ram, len)` (`0x080eee4c`)**

```c
*_DAT_080eee78 = *_DAT_080eee78 & (ushort)_DAT_080eee7c | 3;   // WAITCNT setup, as above
// copies a small code stub from ROM (_DAT_080eee80.._DAT_080eee84) onto the stack (uStack_90)
func_0x080f49c8(param_1, param_2, param_3, (int)&uStack_90 + 1);
```

Role: **read** (SRAM → RAM). It stages a copy routine on the stack — consistent with executing the actual byte-copy from RAM, a common SRAM-read idiom — and delegates to the external helper `func_0x080f49c8(src, dst, len, stub)`, whose body is not in the corpus (`HYPOTHESIS` on the stack-stub mechanism; the SRAM→RAM direction is `CONFIRMED_STATIC` from the validator's usage). Sole traced caller: `FUN_080005d4`. No Flash command writes (`0xAA/0x55` to `0x5555/0x2AAA`) and no EEPROM/DMA3 (`0x040000D4`) save path exist anywhere in `decompiled.c`; the DMA helpers `FUN_08001050` (DMA copy) and `FUN_080010c4` (DMA fill) are used for graphics/RAM work and, in the case of `FUN_080010c4`, for zeroing the RAM mirror (Section 3.2), never with an SRAM destination in any traced call.

### 3.2 Serialisation, deserialisation, checksum, and default construction

**Checksum — `FUN_080004f4(buf, len)` (`0x080004f4`)**: sums `len >> 2` consecutive `u32` words (`iVar3 += *param_1++`), returns the 32-bit sum. Callers (both in `callgraph.json` and in text): validator `FUN_080005d4`, writer `FUN_08000648`. Full algorithm and verification in Section 4.

**Validator / deserialiser — `FUN_080005d4(slot_sram_addr)` (`0x080005d4`)** returns `0` = valid, `1` = bad magic, `2` = bad checksum:

```c
func_0x080eee4c(param_1, *_DAT_080005f4, _DAT_080005f8);        // SRAM -> RAM mirror, len = 0x404
iVar2 = func_0x08007c2c(*piVar1, _DAT_080005fc, 4);             // 4-byte compare vs "MIW\0"
if (iVar2 == 0) {
  iVar2 = FUN_080004f4(*piVar1, uVar3);                          // sum over full block (checksum word included)
  if (iVar2 + *(int *)(*piVar1 + 8) * -2 == 0) uVar3 = 0;        // valid iff total == 2 * stored
  else uVar3 = 2;
} else uVar3 = 1;
```

`FUN_08007c2c` (`0x08007c2c`) is the byte-compare helper (returns `0`/`1`/`-1` like `memcmp`/`strcmp`). The wrappers `FUN_08000620` (`0x08000620`) and `FUN_08000634` (`0x08000634`) each call `FUN_080005d4` with one fixed slot address (`*_DAT_08000630` / `*_DAT_08000644` — unresolved literal-pool pointers to `0x0E000000` / `0x0E004000`; the assignment of wrapper→offset is inferred from boot behaviour and sample order, Section 3.3).

**Writer / serialiser — `FUN_08000648(slot_sram_addr)` (`0x08000648`)**:

```c
*(undefined4 *)(iVar3 + 8) = 0;                                  // zero checksum word
uVar4 = FUN_080004f4(iVar3, _DAT_08000674);                      // sum over 0x404 bytes
*(undefined4 *)(iVar3 + 8) = uVar4;                              // store checksum at +0x08
func_0x080eeeb0(iVar3, param_1, uVar2);                          // RAM -> SRAM byte copy
```

Wrappers `FUN_08000678` (`0x08000678`) and `FUN_0800068c` (`0x0800068c`) supply the two slot addresses. So every flush recomputes and embeds the checksum before the byte copy; there is no separate "erase" step (SRAM needs none) and no verify-after-write in traced code.

**Default-save constructor — `FUN_08000528` (`0x08000528`)**, called only from boot when both copies are invalid:

```c
func_0x080010c4(0, iVar2, _DAT_080005bc, 0x20, 0x100);   // DMA-fill RAM mirror with 0 (0x404 bytes)
func_0x080f68b8(iVar2, _DAT_080005c0);                    // strcpy magic "MIW\0" to +0x00 (FUN_080f68b8 is strcpy)
*(undefined4 *)(iVar2 + 4) = uVar1;                      // +0x04 = 0x404 length
*(undefined4 *)(iVar2 + 8) = 0;                          // +0x08 checksum (recomputed later by writer)
*(undefined4 *)(iVar2 + 0xc) = _DAT_080005c4;            // +0x0C constant 00 00 1F 31 (bytes in .sav order)
*(byte *)(iVar2 + 0x20) |= 2;                            // byte at +0x20 gets bit 1 set (value 0x02 in .sav)
func_0x08008aa8(0xf, _DAT_080005c8);                     // record 15 <- 50000 (inferred constant, matches .sav)
func_0x08008aa8(0x10, _DAT_080005cc);                    // record 16 <- 10000
func_0x08008aa8(0x11, 100);                              // record 17 <- 100
func_0x08008aa8(0x12, uVar1 /*=_DAT_080005cc*/);         // record 18 <- 10000
func_0x08008aa8(0x13, uVar1);                            // record 19 <- 10000
func_0x08008aa8(0x14, 0x32);                             // record 20 <- 50
func_0x08008aa8(0x15, 0x1e);                             // record 21 <- 30
func_0x08008aa8(0x16, 0x28);                             // record 22 <- 40
func_0x08010bb4();                                       // clears a 6-byte global (context unknown)
*(undefined1 *)(iVar2 + _DAT_080005d0) = 1;              // byte at +0x1FF = 1 (offset inferred from .sav)
```

The two inferred constants (`_DAT_080005c8` = 50000, `_DAT_080005cc` = 10000) are `CONFIRMED_VERIFIED` by the `.sav` bytes at the predicted record slots; the `+0x1FF` offset of the final store is `CONFIRMED_VERIFIED` the same way (it is the only non-zero byte in `0x100–0x3FF`). `FUN_080f68b8` (`0x080f68b8`) is a textbook `strcpy`, so the magic is stored as a C string at `+0x00`.

**Score updater — `FUN_08008aa8(index, value)` (`0x08008aa8`)**: the only traced mutator of payload fields besides the constructor. For `index < 0x1C` (28) it addresses an 8-byte record at `ram_mirror + index*8 + 0x20`, reads a per-index type from a ROM table (`*(int *)(index*4 + _DAT_08008aec) + 2`), and:

- type `1`: maintains a descending top-3 `u16_le` list at record `+2/+4/+6` — if `value` beats a slot, higher entries shift down and `value` is inserted at record `+2` (as `(ushort)param_2`);
- type `2`: stores a `u32_le` at record `+2` if it exceeds the current value (with clamping to `_DAT_08008b68`);
- `index == 99`: a separate single-`u16` high-score path at `ram_mirror + 0x200 + idx*2` driven by a different index source.

In the default samples only the first slot of each seeded record is populated because the constructor inserts exactly one value per record into a zeroed table. How each record is updated in gameplay: a caller passes `(record_index, new_value)` and this function inserts it into the RAM mirror only; persistence happens whenever a later `FUN_08000648` flush runs. No gameplay caller of `FUN_08008aa8` is in the traced corpus — its only textual call sites are the eight constructor calls — so gameplay trigger contexts are `UNKNOWN`.

### 3.3 Boot caller chain (the fully traced chain)

`FUN_080001d4` (`0x080001d4`, boot/init) executes, in order:

```c
func_0x08000514();                 // *_DAT_08000520 = *_DAT_08000524  (pointer/context setup, HYPOTHESIS: installs RAM mirror pointer)
iVar3 = func_0x08000620();         // validate copy 0 (SRAM 0x0E000000) -> RAM mirror
if (iVar3 != 0) {
  iVar3 = func_0x08000634();       // validate copy 1 (SRAM 0x0E004000) -> RAM mirror
  if (iVar3 == 0) func_0x08000678();   // copy 1 valid: rewrite/repair copy 0 from RAM
  else func_0x08000528();              // both invalid: build defaults in RAM
}
func_0x0800068c();                 // unconditionally rewrite copy 1 from RAM
```

Mapping of wrappers to file offsets (inference, `CONFIRMED_STATIC` for the logic, `HYPOTHESIS` for which unresolved `_DAT_` holds which absolute address — the behaviour + samples pin it down): the validator tried first and the repair target are the same copy, and the unconditional write is the other copy. `cap-00` (blank → one boot) contains only the `0x4000` copy, so the unconditional writer `FUN_0800068c` targets file offset `0x4000`; the repair writer `FUN_08000678` therefore targets `0x0000`, and correspondingly `FUN_08000620` validates `0x0000` first and `FUN_08000634` validates `0x4000`. The second sample (another boot with no gameplay change) then adds the identical `0x0000` copy via the repair path and rewrites `0x4000` with identical bytes — exactly the observed `cap-00 → cap-01` diff (1,028 bytes, all at `0x0000–0x0403`).

Each validator call **overwrites the whole RAM mirror** with the SRAM image before checking it, so after boot the RAM mirror holds: copy 0 if it was valid, else copy 1 if valid (then copied back to copy 0), else fresh defaults. Every later field mutation happens in that RAM mirror; nothing in traced code writes SRAM except `FUN_08000648`'s byte copy.

### 3.4 Caller inventory and its limits

| Function | Role | Traced callers | How mapped |
|---|---|---|---|
| `FUN_080004f4` (`0x080004f4`) | checksum (u32 sum) | `FUN_080005d4`, `FUN_08000648` | `callgraph.json` edges + text; formula verified on `.sav` |
| `FUN_080005d4` (`0x080005d4`) | validate/deserialise | `FUN_08000620`, `FUN_08000634` | `callgraph.json` edges + text |
| `FUN_08000620` (`0x08000620`) | validate copy 0 | `FUN_080001d4` (as `func_0x…`) | text call site in boot; offset assignment per Section 3.3 |
| `FUN_08000634` (`0x08000634`) | validate copy 1 | `FUN_080001d4` (as `func_0x…`) | text call site in boot |
| `FUN_08000648` (`0x08000648`) | serialise/write | `FUN_08000678`, `FUN_0800068c` | `callgraph.json` edges + text |
| `FUN_08000678` (`0x08000678`) | write copy 0 (repair) | `FUN_080001d4` | text call site in boot |
| `FUN_0800068c` (`0x0800068c`) | write copy 1 (every boot) | `FUN_080001d4` | text call site in boot; `cap-00` has only this copy |
| `FUN_08000528` (`0x08000528`) | build defaults | `FUN_080001d4` | text call site in boot; default values verified in `.sav` |
| `FUN_08008aa8` (`0x08008aa8`) | update score record in RAM | `FUN_08000528` only (traced) | text call sites; record offsets verified in `.sav` |
| `FUN_080eee4c` (`0x080eee4c`) | SRAM read driver | `FUN_080005d4` (as `func_0x…`) | text call site; argument order |
| `FUN_080eeeb0` (`0x080eeeb0`) | SRAM write driver | `FUN_08000648` (as `func_0x…`) | text call site; byte-copy body + WAITCNT setup |
| `FUN_08007c2c` (`0x08007c2c`) | byte compare | `FUN_080005d4` (as `func_0x…`) | body + 4-byte call |
| `FUN_080f68b8` (`0x080f68b8`) | `strcpy` (writes magic) | `FUN_08000528` (as `func_0x…`) | body is `strcpy`; result `MIW\0` in `.sav` |
| `FUN_080f5098` (`0x080f5098`) | **not save-related** (division helper) | none | body inspection; seed false positive |

Honest limit: `callgraph.json` has no caller edges into `FUN_080eee4c`, `FUN_080eeeb0`, `FUN_08008aa8`, or the six `0x080005xx/0x080006xx` wrappers except those listed, and a text search of all 269 bodies finds no other call sites. Gameplay code that submits scores or requests a flush (e.g. after a minigame) must call `FUN_08008aa8` / `FUN_08000678` / `FUN_0800068c` from functions outside this trace-guided corpus (or via the unrecovered jumptables that terminate most bodies). Those chains are therefore reported as open questions, not invented.

## 4. Magic Signatures & Checksum / Integrity Algorithm

**Magic**: bytes `4D 49 57 00` = ASCII `MIW\0` at block offset `0x00`. Verified in code twice: written by `strcpy` (`FUN_080f68b8`) in `FUN_08000528`, compared over exactly 4 bytes by `FUN_08007c2c(buf, magic_const, 4)` in `FUN_080005d4` (return `1` → reject). Verified in `.sav`: present at `0x0000` and `0x4000` in `cap-01`, at `0x4000` in `cap-00`; absent (all `0xFF`) where no copy exists. The header word at `+0x0C` (bytes `00 00 1F 31`, `u32_le 0x311F0000`) is a constant written by the constructor (`_DAT_080005c4`) but is **never compared** in traced code — it is not a second magic (`CONFIRMED_STATIC` that it is written; `UNKNOWN` semantics). The apparent ASCII `SM` at `+0x08` is not a signature: it is the low half of the checksum value `0x6BD24D53` and changes with content.

**Checksum algorithm** (`CONFIRMED_VERIFIED`):

- Routine: `FUN_080004f4(buf, 0x404)` — `sum = Σ u32_le words`, 257 words, arithmetic modulo 2³², little-endian, no seed, no complement, no final XOR.
- Stored: `u32_le` at block offset `0x08`, size 4.
- Covered range: the entire block `0x00–0x403`, with the stored word itself zeroed during computation (writer zeroes `+0x08`, sums, stores; reader sums the block as read and accepts iff `total − 2·stored == 0`, i.e. `total == 2·stored`).
- There is no per-copy or secondary checksum, and no counter protected separately.

**Python verification output** (run in this workspace against the real files):

```text
cap-00-future-0.sav 32768 ab069c01b54a67b18cc8b67153270c09af2972283694983dde06d71c8457da4b
  @0x0: blank (0xff)
  @0x4000: magic=b'MIW\x00' len_field=0x404 stored=0x6bd24d53 computed(zeroed@8)=0x6bd24d53 match=True
cap-01-future-1.sav 32768 8aae33bd42792a848345325dd0a2cbdd2916f1fddc54291a106727d227c75783
  @0x0: magic=b'MIW\x00' len_field=0x404 stored=0x6bd24d53 computed(zeroed@8)=0x6bd24d53 match=True
  @0x4000: magic=b'MIW\x00' len_field=0x404 stored=0x6bd24d53 computed(zeroed@8)=0x6bd24d53 match=True
```

All three valid blocks match. Because both samples contain only default data, this verifies the algorithm on one distinct payload; any single-block mutation test (Section 6) would further confirm the covered range, but the writer/reader code already fixes the range unambiguously.

## 5. Complete Field Map Table

Offsets are within one 1,028-byte block; add `0x0000` (copy 0) or `0x4000` (copy 1) for file offsets. RAM mirror address is unknown for every field (unresolved `_DAT_` literal pools, Section 1). "Observed" values are identical in all valid blocks of both samples unless noted.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` | 4 | ascii (`MIW\0`) | unknown | `FUN_08000528` via `strcpy FUN_080f68b8` | `FUN_080005d4` via `FUN_08007c2c(...,4)` | `4D 49 57 00` | CONFIRMED_VERIFIED | Constructor `strcpy`; validator 4-byte compare; present in every valid block |
| `0x04` | 4 | u32_le | unknown | `FUN_08000528` (`+4 = _DAT_080005bc`) | none traced (fixed `0x404` length used instead) | `0x404` (1028) | CONFIRMED_VERIFIED | Constructor store; equals block size and active range length |
| `0x08` | 4 | u32_le (checksum) | unknown | `FUN_08000648` (zero, sum, store) | `FUN_080005d4` (`total == 2·stored`) | `0x6BD24D53` | CONFIRMED_VERIFIED | Section 4; Python computed == stored on all blocks |
| `0x0C` | 4 | bytes / u32_le | unknown | `FUN_08000528` (`+0xC = _DAT_080005c4`) | none traced | `00 00 1F 31` (`0x311F0000`) | CONFIRMED_STATIC | Constant store in constructor; semantics unknown — version/id candidate only |
| `0x10` | 16 | bytes (reserved) | unknown | zeroed by `FUN_08000528` DMA fill | validator only as checksum input | all `0x00` | CONFIRMED_STATIC | Zero in defaults; no traced non-zero writer; purpose unknown |
| `0x20` | 4 | u32_le / bitflags (overlap: record 0 word 0) | unknown | `FUN_08000528` (`byte +0x20 \|= 2` on zeroed block) | none traced distinctly | `0x00000002` | HYPOTHESIS | Constructor sets bit 1 of byte `0x20`; same address as record-table entry 0's first word, so it may be record 0's flag/count word rather than a standalone field |
| `0x20` | 224 | bytes (record table, 28 × 8-byte records) | unknown | `FUN_08008aa8` (per-record insert), `FUN_08000528` (seeds 15–22) | `FUN_08008aa8` (read-compare-insert); no other traced reader | only records 15–22 non-zero (below) | CONFIRMED_STATIC | Addressed as `mirror + idx*8 + 0x20`, `idx < 0x1C`, in `FUN_08008aa8`; table extent `0x20–0xFF` inferred from 28×8 |
| `0x9A` (rec 15, +2) | 2 | u16_le (top-score slot 1 of 3 at +2/+4/+6) | unknown | `FUN_08000528` → `FUN_08008aa8(0xF, 50000)` | `FUN_08008aa8` | 50000 (`0xC350`) | CONFIRMED_VERIFIED | Constructor call constant inferred; exact value/offset in `.sav`; record base `0x20+15*8=0x98`, value at +2 |
| `0xA2` (rec 16, +2) | 2 | u16_le | unknown | `FUN_08000528` → `FUN_08008aa8(0x10, 10000)` | `FUN_08008aa8` | 10000 (`0x2710`) | CONFIRMED_VERIFIED | Same mapping; record base `0xA0` |
| `0xAA` (rec 17, +2) | 2 | u16_le | unknown | `FUN_08000528` → `FUN_08008aa8(0x11, 100)` | `FUN_08008aa8` | 100 (`0x0064`) | CONFIRMED_VERIFIED | Explicit literal `100` in constructor; record base `0xA8` |
| `0xB2` (rec 18, +2) | 2 | u16_le | unknown | `FUN_08000528` → `FUN_08008aa8(0x12, 10000)` | `FUN_08008aa8` | 10000 | CONFIRMED_VERIFIED | Reuses `_DAT_080005cc` constant; record base `0xB0` |
| `0xBA` (rec 19, +2) | 2 | u16_le | unknown | `FUN_08000528` → `FUN_08008aa8(0x13, 10000)` | `FUN_08008aa8` | 10000 | CONFIRMED_VERIFIED | Same constant; record base `0xB8` |
| `0xC2` (rec 20, +2) | 2 | u16_le | unknown | `FUN_08000528` → `FUN_08008aa8(0x14, 50)` | `FUN_08008aa8` | 50 (`0x0032`) | CONFIRMED_VERIFIED | Explicit literal `0x32`; record base `0xC0` |
| `0xCA` (rec 21, +2) | 2 | u16_le | unknown | `FUN_08000528` → `FUN_08008aa8(0x15, 30)` | `FUN_08008aa8` | 30 (`0x001E`) | CONFIRMED_VERIFIED | Explicit literal `0x1E`; record base `0xC8` |
| `0xD2` (rec 22, +2) | 2 | u16_le | unknown | `FUN_08000528` → `FUN_08008aa8(0x16, 40)` | `FUN_08008aa8` | 40 (`0x0028`) | CONFIRMED_VERIFIED | Explicit literal `0x28`; record base `0xD0` |
| `0x22` (rec 0..14, 23..27 and all records' +0/+4/+6 slots) | 216 | bytes / u16_le slots | unknown | zeroed by `FUN_08000528`; `FUN_08008aa8` on gameplay submission (untraced callers) | `FUN_08008aa8` | all `0x00` | UNKNOWN | Records exist structurally (28 entries) but no sample exercises them; per-index type (top-3 u16 vs single u32 at +2) comes from an unread ROM table in `FUN_08008aa8` |
| `0x100` | 255 | bytes (unknown region) | unknown | zeroed by `FUN_08000528` | validator only as checksum input | all `0x00` | UNKNOWN | No traced accessor at these offsets; likely progress/unlock storage, unprovable from default-only samples |
| `0x1FF` | 1 | u8 (flag) | unknown | `FUN_08000528` (`*(mirror + 0x1FF) = 1`, offset inferred) | none traced | `0x01` | CONFIRMED_VERIFIED | Sole non-zero byte in `0x100–0x3FF`; matches constructor's final byte store with unresolved offset constant; semantics unknown |
| `0x200` | 516 | bytes (unknown region) | unknown | zeroed by `FUN_08000528` | validator only as checksum input | all `0x00` | UNKNOWN | No traced accessor; note `FUN_08008aa8`'s `index==99` path writes a u16 at `mirror+0x200+idx*2` on a *different* base pointer, so this region cannot be claimed as that table without the RAM address |
| `0x400` | 4 | u32_le | unknown | zeroed by `FUN_08000528` (inside `0x404` fill) | validator only as checksum input | `0x00000000` | UNKNOWN | Tail word of the block; written because block length is `0x404`, no distinct field evidence |

No other byte in either file is ever non-`0xFF`/non-zero: outside the two blocks the image is entirely `0xFF`, and inside the blocks only the rows above are non-zero.

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` save states were provided for this cohort (`states/` is empty), so every test below is: patch a copy of a `.sav`, boot the ROM with that SRAM image, and observe (a) accepted/rejected/defaulted save, (b) on-screen scores/progress, and (c) whether boot rewrites either copy (diff the SRAM image after boot — the boot chain in Section 3.3 makes the *file itself* an observable). Checksum repair for any payload mutation: zero `u32_le` at block `+0x08`, sum all 257 `u32_le` words of the `0x404` block, store the sum at `+0x08` (Python: `struct.pack_into('<I', blk, 8, sum(struct.unpack('<257I', blk_zeroed)) & 0xFFFFFFFF)`), and apply the same patch to both copies unless the test targets copy selection.

| # | Mutation (block-relative) | Checksum repair? | Predicted observable |
|---|---|---|---|
| 1 | Flip one byte at `0x40` in copy 0 only, no repair | No | Copy 0 rejected (return `2`); boot loads copy 1 and **repairs copy 0** — post-boot SRAM shows copy 0 restored byte-identical to copy 1. Confirms covered range includes `0x40` and the repair path |
| 2 | Same flip at `0x40` in copy 0, with repair | Yes | Save accepted; difference persists after boot (copy 1 rewritten from RAM will also carry it). If instead defaults appear, `0x40` is validated by an unnoticed check |
| 3 | Corrupt magic byte `0x00` (`0x4D→0x00`) in copy 0 only | No (magic checked first) | Copy 0 rejected with return `1` before checksum; copy 1 loaded and copy 0 repaired — same file-level outcome as #1, distinguishing magic vs checksum requires watching the validator return/RAM, not just the file |
| 4 | Corrupt magic in **both** copies | No | Both invalid → defaults rebuilt (`FUN_08000528`): scores return to 50000/10000/100/…, byte `0x1FF=1`, then copy 1 rewritten; copy 0 stays corrupt/`0xFF` until the *next* boot repairs it |
| 5 | Change length field `+0x04` to `0x400`, with repair | Yes | Predicted: **no effect** (traced reader/writer use a fixed `0x404` length and never read `+0x04`). Rejection or truncated copy would prove an untraced use of the field |
| 6 | Change header word `+0x0C` (`00 00 1F 31` → `00 00 00 00`), with repair | Yes | Predicted: accepted silently (never compared in traced code). Any reset/defaulting proves an untraced consumer and promotes `+0x0C` to a real signature/version field |
| 7 | Set record 15 slot 1 at `0x9A` to `60000`, with repair, both copies | Yes | If record 15's screen shows 60000 as top score, the record→display mapping and u16 top-3 layout are confirmed; then set slot 2 (`0x9C`) > slot 1 to test whether display sorts or trusts stored order |
| 8 | Insert via gameplay a new score for a seeded record, then inspect SRAM | (game does it) | `FUN_08008aa8` should shift the old value from `+2` to `+4` (and `+4` to `+6`) for type-1 records, or replace the `u32` at `+2` for type-2 records — identifies each seeded record's type and the gameplay caller chain if RAM is watched |
| 9 | Set byte `0x1FF` to `0x00`, with repair, both copies | Yes | Predicted: accepted (no traced reader). Any behavioural change (e.g. re-initialisation, tutorial/new-game flag) identifies the flag's meaning |
| 10 | Zero the entire `0x100–0x1FE` and `0x200–0x403` regions (already zero) vs. set a single byte at `0x150`, with repair | Yes | Baseline for the unknown regions: acceptance is predicted; then random-byte fuzzing (one byte at a time, repaired) over `0x100–0x403` while watching menus/progress maps which offsets are live progress fields vs. padding |
| 11 | Truncate/blank copy 1 only (fill `0x4000–0x4403` with `0xFF`) | No | Boot validates copy 0, skips repair, and rewrites copy 1 from RAM — post-boot copy 1 reappears identical. Confirms copy 1 is refreshed every boot even when copy 0 is healthy |
| 12 | Make copies differ deliberately (valid checksums, record 15 = 11111 in copy 0, 22222 in copy 1) | Yes, per copy | Boot must surface copy 0's 11111 (copy 0 wins; no counter comparison). If 22222 appears, the selection rule in Section 2 is wrong and a hidden ordering field exists — re-inspect headers for it |
| 13 | Overflow probe: set a type-1 record's slots to `0xFFFF` at `0x9A`, with repair | Yes | Accepted as data (sum handles it); submitting any in-game score afterwards should fail to displace it, confirming `(ushort)` truncation in `FUN_08008aa8` and no saturation logic |

Safety note: additive-sum repair makes any single-copy forgery trivially valid, so predictions #2/#5/#6/#9 are strong discriminators — if the game rejects a correctly re-summed block, an untraced integrity mechanism exists and Sections 4–5 must be revised.

---

*Deliverable B (`save-format.json`) contains the same findings in `gbakit-save-research/1` form. Offsets there are decimal per the schema.*
