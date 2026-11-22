> **[← Back to Snap Kid's](Snap-Kids)** · **[Save Data Index](Save-Data)** · Release Key: `AEAJ-r0-2147033af285ca33` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/snap-kids/snap-kids.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/snap-kids/save-format.json) (`gbakit-save-research/1`).

# Snap Kid's (Japan) — Clean-Room GBA Save Format Report

- Release key: `AEAJ-r0-2147033af285ca33`
- Game code / header family: `AEAJ` / `AEA`
- ROM SHA-256: `2147033af285ca332d9ab96d0fe577565240f1997b0a25b8c7231e3cda61baeb`
- Corpus: `saves/cap-00-future-0.sav`, `saves/cap-01-future-1.sav`, `ghidra/decompiled.c` (152 functions), `ghidra/save_related_functions.c` (4 MMIO seeds, 9 functions), `ghidra/callgraph.json` (152 nodes)
- Method: only workspace files and standard GBA hardware addresses were used. No third-party game-specific source was used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven (code + bytes, or code with an unambiguous hardware constant):

- The save medium is byte-wide SRAM at `0x0E000000`, written and read as one 32,768-byte (`0x8000`) image. This is literal in `FUN_08000f54` and `FUN_08000e90` in `decompiled.c`.
- The only low-level SRAM write primitive in the traced corpus is `FUN_080e30f8(src, dst, len)`, a byte copy that first touches a WAITCNT-style register. The only traced SRAM writer is `FUN_08000f54`; the only traced SRAM reader/validator is `FUN_08000e90`.
- The integrity algorithm in code is an 8-bit additive sum (`FUN_08000c4c`), recomputed/stored by `FUN_08000c64`, read back by `FUN_08000c38`, and checked in `FUN_08000e90`. No CRC, XOR-fold, complement, Flash `0x5555/0x2AAA` command sequence, or EEPROM/DMA3 serial protocol exists in the traced save path.
- `cap-00-future-0.sav` is an erased image: all 32,768 bytes are `0xFF` (SHA-256 `2d864c0b789a43214eee8524d3182075125e5ca2cd527f3582ec87ffd94076bc`). `cap-01-future-1.sav` is the sole populated image (SHA-256 `0e85437812fc7acf3dc0fbf31278ca0ba0682a3ee6fb7cc0fb7f718bb64630ab`).

Static-only:

- Exact RAM mirror base, exact covered length, exact stored-checksum offset, and exact magic offset/value, because Ghidra rendered every literal-pool load as an unresolved `_DAT_08000xxx` / `iRam…` / `puRam…` symbol. The decompilation gives the *address of the literal in ROM*, not the value stored there. No ROM binary is in the workspace, so those values cannot be recovered from the provided text.
- The internal backup-copy and dword-magic check inside `FUN_08000e90`: the operations are visible, their offsets operands are not.

Hypotheses / unknowns (single populated sample):

- A candidate checksum storage byte at file offset `0x7D58`: `sum8(cap-01[0:0x3DA4]) == 0x69 == cap-01[0x7D58]`, and `0x69` occurs nowhere else in that file. This is a real single-sample match, not a proof. Any covered end in `[0x3DA4, 0x7D50)` gives the same sum because the intervening bytes are all zero.
- A candidate magic/version dword at `0x7D50`: little-endian `0x01111702` (`02 17 11 01`). Code proves a dword equality check exists on load; it does not prove this dword is that check.
- Most semantic field names. Structural boundaries (notably `200 × 60 = 0x2EE0`) are mapped; what a record *means* in gameplay is not.

What remains open is listed in section 6 and in `save-format.json:open_questions`. With only one non-blank sample, no field that requires a value change between two valid saves can be confirmed.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | SRAM 256K (`sram`) | Packet metadata `SRAM 256K`; writer copies to `0x0E000000` with length `0x8000` |
| Total size | 32,768 bytes | Both `.sav` files are 32,768 bytes; `FUN_08000f54` length literal `0x8000` |
| SDK save tag | none | Packet: `SDK Save Tags in ROM: none detected`; no tag string in save path |
| Erased / fill byte | `0xFF` | `cap-00` is uniformly `0xFF` |
| Dominant populated byte | `0x00` | `cap-01`: 30,983 zero bytes, 651 `0xFF` bytes, 1,134 other bytes |
| Slots / copies proven in SRAM | 1 image at offset `0`, size `0x8000` | Writer always writes offset `0x0E000000`, length `0x8000`; no second base, bank switch, or slot offset in traced code |
| Mirroring in `.sav` | none observed | Populated data occur once; large zero gaps are not a second copy (differs from a mirrored pair) |
| Generation / sequence counter | none proven | No incrementing counter was traced in the save path; no candidate counter can be validated with one populated sample |
| Selection rule | single-image: load, validate sum + dword; on failure use defaults | `FUN_0801da54` branches on `FUN_08000e90(1) < 0` |

Active spans in `cap-01-future-1.sav` (non-zero, merged; precomputed in `saves/hexdump_and_diffs.txt` and re-derived in Python):

```text
0x0000-0x04B0  (1200 B)   dense records
0x2EE0-0x2EEA  (10 B)
0x2FAA-0x3141  (407 B, includes the 0xFF run starting near 0x2FE4)
0x39C4         (1 B, value 0x06)
0x3A44-0x3A50  (sparse)
0x3A78-0x3A7A  (u16 0x05DC = 1500)
0x3BB2-0x3BCE  (28 B sparse)
0x3C14-0x3DA4  (400 B, all 0xFF)
0x7D50-0x7D59  (9 B: 02 17 11 01 00 00 00 00 69)
all other bytes 0x00; cap-00 is all 0xFF
```

Redundancy, precisely: `FUN_08000e90`, after a successful sum check and dword check, and only when its argument is `1`, copies `uRam08000f4c` halfwords from `(RAM base + iRam08000f50)` to `RAM base`, then calls `FUN_08000c64` to recompute the RAM checksum. That is an in-RAM restore-from-a-second-region operation (source region, word count, and base are all unresolved literals). It cannot be mapped to a second SRAM slot: the SRAM read that precedes it copies the whole image once, and the `.sav` contains no duplicated populated payload. Therefore no backup slot, mirror, or A/B selection rule is claimed. Treating the zero gaps as a backup copy would be fabrication.

There is also no erase driver for SRAM (SRAM needs none). `FUN_08000c04` erases only the *RAM* mirror: it stores a base pointer, calls `FUN_080e3184`, zeroes `_DAT_08000c34` halfwords at `_DAT_08000c30`, then tail-calls `FUN_08000fb0` (defaults). It writes nothing to `0x0E000000`.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.0 How callers were mapped

Two sources were cross-checked for every edge:

1. `ghidra/callgraph.json`: direct `FUN_` edges. Example (verified in Python): `0x08000c4c: callers [0x08000c64, 0x08000e90]`; `0x08000f54: callers [0x08029ac8]`; `0x08000e90: callers [0x0801da54]`; `0x08000fb0: callers [0x0801da54, 0x08029ac8]`.
2. Textual `func_0x…` calls in `ghidra/decompiled.c`. Ghidra could not recover most indirect jump tables (`UNRECOVERED_JUMPTABLE`), so calls emitted as `func_0x08000c04()`, `func_0x0801da54(0)`, `func_0x080e3268(...)`, etc. are *absent* from `callgraph.json` callees. Every chain below states which source proves each edge. This distinction matters: `FUN_08000628` (boot) has graph callees only `[0x080005a8, 0x080005f4]`, yet its body textually calls `func_0x08000c04()` and `func_0x0801da54(0)`.

The 152-function trace is trace-guided; a function never executed during tracing may be missing entirely. "Only writer/reader" therefore means "only in this corpus", not "only in the ROM".

### 3.1 Low-level hardware I/O

#### `FUN_080e30f8` at `0x080E30F8` — SRAM byte-copy write primitive

```c
void FUN_080e30f8(undefined1 *param_1, undefined1 *param_2, int param_3) {
  *_DAT_080e3130 = *_DAT_080e3130 & (ushort)_DAT_080e3134 | 3;   // WAITCNT-style setup
  while (param_3 = param_3 + -1, param_3 != -1) {
    *param_2 = *param_1; param_1++; param_2++;
  }
}
```

Byte-at-a-time copy, as SRAM requires. In the writer it is invoked as `FUN_080e30f8(RAM_image, 0x0E000000, 0x8000)`. No Flash unlock writes to `0x5555`/`0x2AAA`, no EEPROM address `0x0D000000`, and no DMA3 registers (`0x040000D4`) appear anywhere in the save path; those media are excluded by the code, not just by the packet label.

#### `FUN_080e3268` at `0x080E3268` — unresolved transfer/verify helper

Body is a single unrecovered jump table, so its implementation is **unknown**. Its two call sites fix its contract only partially:

- Reader: `func_0x080e3268(0x0E000000, RAM_dst, len_uVar2, *_DAT_08000ef0)` — SRAM → RAM.
- Writer: `iVar2 = func_0x080e3268(RAM_src, 0x0E000000, 0x8000, *_DAT_08000fa4)` — after the write copy; return `0` breaks the retry loop, i.e. a verify/compare-style result.

Honest reading: a copy/verify routine whose direction follows argument order and whose 4th argument (a dereferenced literal) may be a mode/wait parameter. It is *not* claimed to be DMA, memcpy, or a checksum. Graph: no callers/callees recorded (all uses are `func_` indirect calls).

### 3.2 Serialization, defaults, checksum

#### `FUN_08000c4c` at `0x08000C4C` — checksum core

```c
char FUN_08000c4c(char *param_1, char *param_2) {
  char cVar1 = '\0';
  for (; param_1 < param_2; param_1++) cVar1 = *param_1 + cVar1;
  return cVar1;
}
```

8-bit wrapping sum over `[param_1, param_2)`. Callers: `0x08000c64`, `0x08000e90` (graph-verified).

#### `FUN_08000c38` at `0x08000C38` — stored-checksum read

```c
undefined1 FUN_08000c38(void) { return *(undefined1 *)(_DAT_08000c44 + _DAT_08000c48); }
```

Returns one byte at `(base + offset)`, both operands unresolved literals. Sole caller: `0x08000e90`.

#### `FUN_08000c64` at `0x08000C64` — checksum recompute + store

```c
iVar1 = _DAT_08000c80;
uVar2 = FUN_08000c4c(_DAT_08000c80, _DAT_08000c80 + _DAT_08000c84);
*(undefined1 *)(iVar1 + _DAT_08000c88) = uVar2;
```

Computes `sum8(base .. base+length)` and stores it at `base+store_offset` in RAM. Callers: `0x08000e90` (after its in-RAM restore copy), `0x08000f54` (before every flush). Note it mutates RAM only; SRAM changes only when `FUN_08000f54` subsequently copies the image out.

#### `FUN_08000fb0` at `0x08000FB0` — default ("new save") RAM initializer

Callers (graph): `0x0801da54` (load-failure path), `0x08029ac8` (new-game path). It does **not** touch SRAM. What it does to the RAM save struct, in order:

1. Zeroes `_DAT_08001058` dwords at `_DAT_0800105c` (the struct clear; count unresolved).
2. Writes a dword constant `*(u32 *)(base + _DAT_08001068) = _DAT_0800106c` — candidate magic/version write; offset and value unresolved — plus zero u16s at `+_DAT_08001070`, `+_DAT_08001074`, and a zero byte at `+_DAT_08001078`.
3. On a second pointer (`*piVar3 = _DAT_08001060` target): sets a u16 to `100` at `+_DAT_0800107c`, copies 10 bytes (`FUN_080e3538(..., 10)`, a memcpy) to `+_DAT_08001080`.
4. Calls sub-initializers `FUN_08001314`, `FUN_08001344`, `FUN_08001370`, `FUN_080013f8` (see 3.4).
5. Iterates 30 (`0x1E`) ROM-table u16s: for entries without bit 15, copies a `0x3C`-byte ROM record (`FUN_080e3538(..., 0x3C)`), sets bit 0 of its first byte, records its sequential index in a u16 array at `base+_DAT_080012a8`; for entries with bit 15, stores the low byte in a byte array at `base+_DAT_08001088` and `index|0x8000` in a u16 array at `base+_DAT_0800108c`. This is the strongest static evidence for the 30-entry list observed in the `.sav` near `0x2FA8` (values `0..19`, then `0x8000..0x8009`, then `0xFFFF` fill).
6. Calls `FUN_080277b4` (which scans entries via `FUN_08001668`/`FUN_080254e4` and sets/clears bits `0x20` in byte `+0x2F` of entries), copies an 11-byte header from `_DAT_080012b4` to `(*piVar3 + _DAT_080012b0)`, calls `FUN_08030a00`.
7. Per-index writes using a byte at `base+_DAT_080012b8` as an index: zeroes a dword at `base + _DAT_080012bc + index*0x14`, sets byte `+0x3140` (literal) relative to `index*0x14` to `1`, clears bytes at `+_DAT_080012c0` and literal `+0x3142`. The literal `0x3140` is noteworthy: file offset `0x3140` in `cap-01` holds u32 `1`, exactly where this code writes a `1` for index 0. This is a code↔byte correspondence, but the base-pointer identity is still unresolved, so it is graded static/hypothesis, not verified.
8. Clears low 2 bits of 96 (`0x60`) bytes at stride `0x10` from `base+_DAT_080012c4`; calls `FUN_080016bc` three times; stores a computed byte `FUN_080e3330(FUN_08001c44(), 5)` (signed divide/mod helper family at `0x080E3330`) at `base+_DAT_080012cc`; zeroes/sets several dwords near `+_DAT_080012d4..0x12e8`, sets bit `0x80`, clears/sets bits `0xFE/0x02/0x04` on a byte; masks a sub-object from `FUN_080013e4`.
9. Zeroes two interleaved byte arrays of 35 (`0x23`) entries at `+_DAT_080012f4` / `+_DAT_080012f8`, a byte at `+_DAT_080012fc`, 4 bytes ending at `+_DAT_080012fc`, and a dword at `+_DAT_08001300`.

`FUN_08000fb0` is therefore the *serialization/defaults* routine: the RAM struct it builds is what `FUN_08000f54` later flushes verbatim. There is no separate packing/encoding layer in the writer.

#### `FUN_08001314 / 0x08001344 / 0x08001370→0x0800138C / 0x080013F8→0x080013E4` — sub-initializers called by `FUN_08000fb0`

- `FUN_08001314`: for 200 entries, `*(byte *)(*base + i*0x3C) &= 0xFE` (clear bit 0 of each 60-byte record's first byte).
- `FUN_08001344`: zeroes 200 bytes at `*base + _DAT_0800136c`.
- `FUN_08001370`: calls `FUN_0800138c(0..4)`; `FUN_0800138c(g)`: ORs a mask into 30 u16s covering one `0x3C` block at `*base + _DAT_080013d8 + g*0x3C`, and writes a u16 at `*base + _DAT_080013e0 + g*0x12` (5-entry, stride-18 array — cf. the five paired bytes at file `0x2EE0` and the 18-byte records near `0x30D4`; correspondence is hypothesised, not proven).
- `FUN_080013f8`: ORs a mask into 200 u16s at `FUN_080013e4() + 0x10`, where `FUN_080013e4` returns `*_DAT_080013f0 + _DAT_080013f4` (base+offset). Cf. the 200-entry u16 `0xFFFF` array at file `0x3C14..0x3DA4` (400 bytes): an OR-default over an FF-filled array is consistent with what is observed, but the array's identity is not proven.

All four operate through a dereferenced global pointer (`*piVar1`). That pointer is plausibly the save-struct base also used elsewhere, but the literal that would prove it is unresolved. How mapped: by caller (only `FUN_08000fb0`), by element counts/strides matching observed `.sav` boundaries (`200×0x3C = 0x2EE0`, `200×2 = 400` at `0x3C14`, `30` u16 entries, `5×0x12`), not by resolved addresses.

### 3.3 Reader and writer (top level)

#### `FUN_08000e90` at `0x08000E90` — load + validate (reader)

Sole graph caller: `0x0801da54`. Logic:

```c
int FUN_08000e90(int param_1) {            // returns 0, -1, or -2 via jumptable
  iVar9 = -1; uVar8 = 0;
  do {
    if (uVar8 > 1) { /* fall through to result handling */ }
    func_0x080e3268(0x0E000000, iVar1 /*RAM dst*/, uVar2 /*len*/, *_DAT_08000ef0);
    iVar3 = FUN_08000c4c(iVar1, iVar1 + _DAT_08000ef4);   // computed sum8
    iVar4 = FUN_08000c38();                               // stored byte
    if ((iVar3 - iVar4) truncated to byte == 0) { iVar9 = 0; goto LAB; }
    uVar8++;
  } while (1);
LAB:
  if (iVar9 == 0) {
    if (*(int *)((int)puRam08000f0c + iRam08000f10) == iRam08000f14) {  // dword magic/version check
      if (param_1 == 1) {
        copy uRam08000f4c halfwords from (base + iRam08000f50) to base; // in-RAM restore
        FUN_08000c64();                                                // re-checksum RAM
      }
      iVar9 = 0;
    } else iVar9 = -2;
  }
  return iVar9;
}
```

Return contract (inferred from the sole caller, which tests `< 0`): `0` = valid; `-1` = sum never matched in 2 attempts; `-2` = sum matched but dword check failed. Retry count is exactly 2 attempts (`uVar8` 0,1; `>1` exits). The read length `uVar2` for the SRAM→RAM copy is an unresolved literal, so whether the reader copies `0x8000` or a sub-length cannot be stated. The checksum-covered length `_DAT_08000ef4` is likewise unresolved and need not equal the copy length.

How the reader mutates RAM before any later flush: (a) the whole SRAM→RAM copy overwrites the mirror; (b) on `param_1==1` success, the internal restore copy overwrites the start of the struct with the second region and the checksum byte is recomputed in RAM. SRAM itself is unchanged by loading.

#### `FUN_08000f54` at `0x08000F54` — flush (writer)

Sole graph caller: `0x08029ac8` (new-game branch only, see 3.5).

```c
void FUN_08000f54(void) {
  FUN_08000c64();                                   // update RAM checksum
  for (uVar3 = 0; uVar3 < 2; uVar3++) {
    func_0x080e30f8(uVar1 /*RAM src*/, 0x0E000000, 0x8000);
    iVar2 = func_0x080e3268(uVar1, 0x0E000000, 0x8000, *_DAT_08000fa4);
    if (iVar2 == 0) break;
  }
  return iVar2;                                     // via jumptable
}
```

One full-image write, up to 2 attempts, success = helper returns 0. There is no partial save, no per-slot write, and no other traced call to `FUN_080e30f8` with an SRAM destination.

### 3.4 Caller chains

#### Chain A — boot → load (textual edges; graph-invisible)

`FUN_08000628` (entry; graph callers `[]`) → `func_0x08000c04()` → `FUN_08000fb0` (defaults, via its tail jump) and, later in boot, `func_0x0801da54(0)`. Boot first zeroes display/OAM/palette RAM (`FUN_080005a8`, `FUN_08000580`), calls `func_0x08000c04()` (clear RAM mirror + defaults), sets `*_DAT_080006dc = 0x100`, calls `FUN_080005f4` (subsystem init, which itself calls `func_0x08000bf8()` etc.), sets `*_DAT_080006e0 = 0x1740`, then `func_0x0801da54(0)`. Note the apparent double-initialisation: the RAM mirror is defaulted by `FUN_08000c04/FUN_08000fb0` *before* `FUN_0801da54` attempts the SRAM load, and `FUN_0801da54` defaults it *again* if the load fails. The `0` argument in the textual call vs. the `void` Ghidra signature is a jumptable-call artefact; the load call inside `FUN_0801da54` passes literal `1`.

RAM fields updated on this chain: entire mirror (defaults, then SRAM image if valid, then the restore copy + recomputed checksum inside `FUN_08000e90(1)`), plus the flag bits in Chain B. Nothing is written to SRAM on boot unless Chain C runs in the same session.

#### Chain B — title/load caller `FUN_0801da54` at `0x0801DA54`

Graph callers: `[]` (entry via boot jumptable). Graph callees: `0x08000e90, 0x08000fb0, 0x080019e8, 0x08001e4c, 0x08003a2c`.

```c
iVar4 = FUN_08000e90(1);
puVar3[0x1a] = iVar4;                    // scene object field +0x68, NOT a save field
if (iVar4 < 0) FUN_08000fb0();           // defaults in RAM; no flush here
else {
  *(byte *)(*base + off) |= 2; *(byte *)(*base + off) |= 4;   // same byte, bits 1 and 2
  if (*(short *)(base2 + off2) == 0) scene_flag = 1; else { scene_flag = 0; puVar3[0x12] = 1; }
  if (*(char *)(base2 + off3) == 1) puVar3 byte +0x65 = 0;
  if (func_0x08001694(0x1E4) == 1) scene byte +0x66 = 0;
}
```

How mapped: `FUN_08000e90` is a direct `FUN_` call (graph + text agree). `puVar3` is a heap scene object from `FUN_080019e8(name,0,4)` (an object constructor also used by `FUN_08029ac8`); its fields (`+0x65`, `+0x66`, indices `0x0E..0x1A`) are **not** save-struct fields and are excluded from the field map. The RAM save struct is mutated only through `( *pointer + unresolved offset )` writes: bits `|2` and `|4` on one byte, and reads of a u16 and a byte that select scene state. Those save-byte offsets cannot be given numerically. Crucially, this caller never calls `FUN_08000f54`, so load-time mutations are RAM-only until an untraced or later flush.

#### Chain C — new-game/save caller `FUN_08029ac8` at `0x08029AC8`

Graph callers: `[]`. Graph callees: `0x0800056c, 0x08000f54, 0x08000fb0, 0x080019e8, 0x08001e4c, 0x0801a76c`. Signature `FUN_08029ac8(uint param_1, undefined4 param_2)`; it stores `param_1/param_2` into scene-object fields `puVar3[0x0D]/[0x0E]`.

```c
if (puVar3[0x0D] == 0) {
  FUN_08000fb0();        // build default save struct in RAM
  FUN_08000f54();        // <-- the ONLY traced SRAM flush
  puVar3[10] = base + offset;  *(byte *)(puVar3 + 0x0B) = 5;
  for (i = 4; i < 5; i++) { bytes at puVar3[10]+i*2 = 0x81, 0x96; }  // one pair, loop bound is byte value 5
  terminator bytes 0x2F, 0x00; scene byte +0x2E = 4;
} else {
  // build a name/string from param_2 * 0x12 records; no FUN_08000fb0, no FUN_08000f54
}
```

How mapped: both save calls are direct `FUN_` calls inside the `param_1==0` branch (text + graph agree). Before flushing, this caller mutates **no** save-struct field directly; all pre-flush save mutations are those of `FUN_08000fb0` (3.2) plus the checksum store in `FUN_08000c64` at the head of `FUN_08000f54`. The `0x81 0x96` pairs and `0x2F` terminator are written into the *scene object's* string buffer (`puVar3[10]`), not proven to be save bytes — although the same byte pair `81 96`-style data is not claimed as a save field. This is the only traced path that persists anything, and it persists a freshly defaulted struct, i.e. "create new save", not "save progress". Any progress-saving flush either uses an untraced indirect call or is outside the 152-function corpus; that is an explicit open question, not a licence to invent another writer.

#### Chain D — defaults sub-chains

`FUN_08000fb0` → `FUN_08001314`, `FUN_08001344`, `FUN_08001370` → `FUN_0800138c(0..4)`, `FUN_080013f8` → `FUN_080013e4`, `FUN_080277b4` → `FUN_08001668`, `FUN_080254e4`, and `FUN_08030a00`. RAM mutations: as enumerated in 3.2/3.4. `FUN_08000c04` → `FUN_080e3184` (display/RAM setup), `FUN_08000fb0`. `FUN_0800056c(param)` (called first by `FUN_08029ac8`) writes a u16 to a register-mapped global (`uRam04000000`) — display control, not save I/O.

Functions explicitly **not** save I/O despite proximity: `FUN_08000998` (computes `~sum` of ten u16s into a link-style header via SWI `0x0B` copy `FUN_080e3098`), `FUN_08003c34` (character-case conversion jump table; a seed only because of address adjacency), `FUN_080e3268/080e3298/080e3330/080e3400` (division helpers), `FUN_080e3538` (memcpy), `FUN_080e3738` (strlen). Including them as save routines would be an error.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Algorithm (proven in code)

```text
sum8(p, end):  c = 0 (char); for (p < end) c = (c + *p) & 0xFF; return c
store:         *(u8 *)(base + store_off) = sum8(base, base + length)     [FUN_08000c64]
read stored:   *(u8 *)(base' + off')                                       [FUN_08000c38]
validate:      (sum8(RAM, RAM + len2) - stored) & 0xFF == 0, up to 2 tries [FUN_08000e90]
then:          *(s32 *)(obj + magic_off) == magic_const, else return -2
```

- Formula: plain unsigned 8-bit additive sum, no seed, no final complement/XOR, no endianness (byte stream). Signedness of `char` is irrelevant modulo 256.
- Covered range: `[base, base+length)` in **RAM mirror order**. `length`, `store_off`, `base`, `base'`, `off'`, `magic_off`, `magic_const` are all unresolved literal-pool values. The packet's required "exact covered byte range / stored offset" therefore **cannot be honestly supplied from code alone**. What follows is the byte-side test.
- No other checksum exists in the save path. In particular, the `~sum16` in `FUN_08000998` is not called by any save function (graph: no save caller) and is excluded.

### 4.2 Python verification against the real `.sav` files (executed)

Script (`/tmp/verify.py`, run in this workspace):

```python
import hashlib, struct
def sum8_c4c(data):
    c = 0
    for b in data: c = (c + b) & 0xff
    return c
for f in ["saves/cap-00-future-0.sav", "saves/cap-01-future-1.sav"]:
    d = open(f, 'rb').read()
    print(f, len(d), hashlib.sha256(d).hexdigest())
    print(" sum8[0,0x8000)=", hex(sum(d) & 0xff),
          " sum8[0,0x3da4)=", hex(sum(d[:0x3da4]) & 0xff),
          " sum8[0,0x7d50)=", hex(sum(d[:0x7d50]) & 0xff),
          " byte@0x7d58=", hex(d[0x7d58]),
          " u32@0x7d50=", hex(struct.unpack_from('<I', d, 0x7d50)[0]))
    print(" c4c[0,0x3da4)=", hex(sum8_c4c(d[:0x3da4])),
          "match@0x7d58:", sum8_c4c(d[:0x3da4]) == d[0x7d58])
```

Observed output:

```text
saves/cap-00-future-0.sav 32768 2d864c0b789a43214eee8524d3182075125e5ca2cd527f3582ec87ffd94076bc
 sum8[0,0x8000)= 0x0  sum8[0,0x3da4)= 0x5c  sum8[0,0x7d50)= 0xb0  byte@0x7d58= 0xff  u32@0x7d50= 0xffffffff
 c4c[0,0x3da4)= 0x5c match@0x7d58: False
saves/cap-01-future-1.sav 32768 0e85437812fc7acf3dc0fbf31278ca0ba0682a3ee6fb7cc0fb7f718bb64630ab
 sum8[0,0x8000)= 0xfd  sum8[0,0x3da4)= 0x69  sum8[0,0x7d50)= 0x69  byte@0x7d58= 0x69  u32@0x7d50= 0x1111702
 c4c[0,0x3da4)= 0x69 match@0x7d58: True
```

Interpretation, without overclaiming:

1. **Full-image interpretation is falsified for the naive stored-at-end reading.** `sum8[0,0x8000) = 0xFD` in `cap-01`; the last byte is `0x00`. A stored-at-`0x7FFF` full-image checksum does not match. Likewise the prefix search `sum8[0:L) == d[L]` yields only `L ∈ {535, 872, 1047, 12472, 15630}` — five hits at the ~`32768/256 ≈ 128`-hit random background scaled by the mostly-zero tail; none is a structural boundary. These are reported as non-matches, not as candidate offsets.
2. **Candidate (hypothesis):** `sum8[0:0x3DA4] = 0x69` equals the byte at `0x7D58`, and a Python scan shows `0x69` occurs at **no other offset** in `cap-01`. `0x3DA4` is the end of the last populated main-struct array (`0x3C14 + 200×2`). However every covered end in `[0x3DA4, 0x7D50)` gives the identical sum (zero gap), and `sum8[0:0x7D50)` is also `0x69`, so the exact covered end is *not* distinguished by this sample. Confidence: `HYPOTHESIS`, single sample.
3. `cap-00` is erased media (`0xFF`), not a valid image: its bytes fail every interpretation (stored `0xFF` vs. computed `0x5C` for the candidate range; `u32@0x7D50 = 0xFFFFFFFF`). It is evidence for the fill byte and for "blank is rejected", not a checksum counterexample. On real hardware this image would fail `FUN_08000e90` (sum over FF-filled RAM cannot be assumed to equal the stored FF byte in general) and fall back to `FUN_08000fb0` defaults — consistent with Chain B.
4. Candidate magic: `u32_le @0x7D50 = 0x01111702` in `cap-01`, `0xFFFFFFFF` in erased `cap-00`. Code proves a dword compare gates load success (`-2` path) and defaults write a dword constant (`FUN_08000fb0` step 2), but neither value nor offset is in the decompilation text. `verified_in_code: false`, `verified_in_sav: true` (present in the sole populated file) in the JSON. The ASCII strings from the packet profile (`8!BV`, `73SU`) occur inside dense record data, have no corresponding code constant, and are **not** claimed as magic.

Checksum summary for tooling: treat `sum8` + candidate store `0x7D58` + candidate covered `[0, 0x3DA4)` as the best current model, and re-derive on any second valid sample before relying on it (see section 6, step 0).

## 5. Complete Field Map Table

Conventions: offsets are `.sav` file offsets (= SRAM offsets; the writer copies the RAM image linearly from SRAM offset 0, so RAM offset within the image equals file offset *if* the RAM bases of the checksum/defaults structs and the flush buffer coincide — that coincidence is itself unresolved, hence `RAM Mirror Addr` is `unknown (unresolved literal)` throughout rather than a fabricated `0x02…` address). `Observed Values` are from `cap-01` unless noted; `cap-00` is `0xFF` everywhere. Writers/readers use `0x08…` addresses from the corpus.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000` | 12000 (`200×60`) | `bytes` (records, stride `0x3C`) | unknown (unresolved literal) | `0x08000fb0` via `0x08001314` (clear bit0 ×200), `0x0800138c` (OR mask, 5 groups); flushed by `0x08000f54` | `0x08000e90` (image copy + sum) | records 0–19 populated (≈52/60 nonzero bytes each), records 20–199 all zero; record 0 starts `05 00 42 22 03 00 14 AE…`; col 5 always `00`, cols 33/39 always `3C`, col 46 always `80` in records 0–19 | HYPOTHESIS | Code gives count 200 × stride `0x3C` on the defaults struct; `200×0x3C = 0x2EE0` ends exactly at the next populated span. Base-pointer identity unresolved, semantics unknown. Updated wholesale by defaults, then by untraced gameplay writes; persisted only by full-image flush |
| `0x2EE0` | 10 | `bytes` (5 pairs) | unknown | `0x0800138c` (candidate; writes u16 at `base+off+g*0x12` ×5) | `0x08000e90` | `2B 2B 26 26 0E 0E 22 22 35 35` | HYPOTHESIS | Fivefold pattern immediately after the 200×60 array; the only 5-iteration, stride-`0x12` writer in defaults. Byte-pair repetition may indicate byte (not u16) semantics |
| `0x2EEA` | 190 | `bytes` (zero) | unknown | `0x08000fb0` (struct clear); candidate `0x08001344` (200 zero bytes at unresolved offset) | `0x08000e90` | all `0x00` | UNKNOWN | Zero gap between mapped arrays; no nonzero evidence |
| `0x2FA8` | 300 (`150× u16`) | `u16_le` array | unknown | `0x08000fb0` step 5 (candidate: 30-entry index/`0x8000`-flag arrays at unresolved offsets) | `0x08000e90` | entries 0–19: `0..19`; 20–29: `0x8000..0x8009`; 30–149: `0xFFFF` | HYPOTHESIS | Observed sequence matches the defaults loop shape (sequential indices, then `index\|0x8000`, then an unpopulated fill) but at 150 entries, not 30; may be two adjacent arrays (`0x2FA8` indices + a following array) — boundary inside the `0xFFFF` run is invisible |
| `0x30D4` | 108 (`6×18`) | `bytes` records (stride `0x12`), incl. Shift-JIS text | unknown | `0x08000fb0` (candidate, via 5-group/stride-`0x12` writers) | `0x08000e90` | record 0 text at `0x30D4`: `83 58 83 5E 81 5B 83 5E 81 5B` = "スターター"; records 1–4: `FF FF` + zeros; record 5 text near `0x312F`: `83 56 83 85 83 45 83 67 2F` = "シュウト/" (trailing byte uncertain) | HYPOTHESIS | `6×18 = 108` ends exactly at the next field (`0x3140`). Text is data, not a magic signature. Names/labels for entries; updated by gameplay, flushed wholesale |
| `0x3140` | 4 | `u32_le` | unknown | `0x08000fb0` step 7 (candidate: literal `+0x3140` byte set to `1` for index 0, neighbouring dword zeroed) | `0x08000e90` | `01 00 00 00` (=1) | HYPOTHESIS | Only literal large offset in the defaults code (`0x3140`) coincides with a `1` at the same file offset. Could equally be a count/flag written elsewhere |
| `0x3144` | 2176 | `bytes` (zero) | unknown | `0x08000fb0` (struct clear) | `0x08000e90` | all `0x00` | UNKNOWN | Zero gap; may contain the 96×`0x10`-stride and 35-entry arrays of `FUN_08000fb0` steps 8–9 at unresolved offsets (all zero in this sample) |
| `0x39C4` | 1 | `u8` | unknown | unknown (no resolved writer) | `0x08000e90` | `0x06` | UNKNOWN | Isolated nonzero byte in a zero region; no code offset can be tied to it |
| `0x39C5` | 127 | `bytes` (zero) | unknown | `0x08000fb0` (struct clear) | `0x08000e90` | all `0x00` | UNKNOWN | Gap |
| `0x3A44` | 12 | `bytes` | unknown | unknown | `0x08000e90` | `20 00 84 00 00 00 00 00 00 00 00 40` (nonzero at `+0`, `+2`, `+0xB`) | UNKNOWN | Sparse cluster; possibly several small fields, boundaries unresolvable from one sample |
| `0x3A50` | 40 | `bytes` (zero) | unknown | `0x08000fb0` (struct clear) | `0x08000e90` | all `0x00` | UNKNOWN | Gap |
| `0x3A78` | 2 | `u16_le` | unknown | unknown | `0x08000e90` | `DC 05` = 1500 | HYPOTHESIS | Aligned, round decimal value in isolation; counter/score-like. No writer offset resolvable; do not treat as a generation counter |
| `0x3A7A` | 312 | `bytes` (zero) | unknown | `0x08000fb0` (struct clear) | `0x08000e90` | all `0x00` | UNKNOWN | Gap |
| `0x3BB2` | 28 | `bytes` | unknown | unknown | `0x08000e90` | `04 00 64 00 … 08 C0 89 00 … 01 01` at sparse offsets within the span | UNKNOWN | Sparse cluster, likely multiple small fields/settings |
| `0x3BCE` | 70 | `bytes` (zero) | unknown | `0x08000fb0` (struct clear) | `0x08000e90` | all `0x00` | UNKNOWN | Gap |
| `0x3C14` | 400 (`200× u16`) | `u16_le` array, fill `0xFFFF` | unknown | `0x080013f8` (candidate: OR mask into 200 u16s at `base+off+0x10`); `0x08000fb0` | `0x08000e90` | all `FF FF` ×200 | HYPOTHESIS | `200×2 = 400` ends exactly at end of populated main region (`0x3DA4`). An all-`FFFF` array is an "empty entries" table; OR-default in code is consistent with remaining `FFFF` |
| `0x3DA4` | 16300 | `bytes` (zero) | unknown | `0x08000fb0` (struct clear) | `0x08000e90` | all `0x00` | UNKNOWN | Reserved/zero. This zero run is why the checksum covered-end is ambiguous between `0x3DA4` and `0x7D50` |
| `0x7D50` | 4 | `u32_le` (candidate magic/version) | unknown | `0x08000fb0` step 2 (candidate dword-constant write) | `0x08000e90` (dword equality check, candidate) | `02 17 11 01` = `0x01111702`; `0xFFFFFFFF` in erased `cap-00` | HYPOTHESIS | Code proves *a* dword check/write pair exists; this is the only isolated non-data dword near the candidate checksum byte. Could be version/date instead of magic |
| `0x7D54` | 4 | `bytes` (zero) | unknown | `0x08000fb0` step 2 (candidate zero u16s) | `0x08000e90` | `00 00 00 00` | HYPOTHESIS | Adjacent to candidate magic/checksum; matches defaults writing zero u16s next to the dword |
| `0x7D58` | 1 | `u8` (candidate checksum) | unknown | `0x08000c64` (candidate store), called by `0x08000f54`, `0x08000e90` | `0x08000c38` via `0x08000e90` (candidate) | `0x69`; equals `sum8[0:0x3DA4]` and `sum8[0:0x7D50]`; unique occurrence of `0x69` in file | HYPOTHESIS | Single-sample match (section 4.2). Algorithm is code-proven (`CONFIRMED_STATIC`); this storage offset is not |
| `0x7D59` | 679 | `bytes` (zero) | unknown | `0x08000fb0` (struct clear) | `0x08000e90` | all `0x00` | UNKNOWN | Tail padding of the 32 KiB image |

No field is graded `CONFIRMED_VERIFIED`: that grade requires the same field proven by both code and bytes, and the unresolved literal pool breaks the code side of every offset. The media, size, driver addresses, and sum8 algorithm are verified at the *mechanism* level (sections 2–4), which is not the same claim as a verified field offset.

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` save states exist in this workspace (`states/` is empty), so every test below is: mutate `cap-01-future-1.sav` copy → boot in an emulator with that `.sav` → observe load success/failure (title continues vs. defaults/new-save behaviour, per Chain B), plus RAM-mirror inspection if a debugger is available. **Step 0 is mandatory before all others.**

0. **Acquire a second valid sample first.** Play briefly from the `cap-01` state and trigger any flush; if no in-game action ever rewrites the `.sav`, that itself falsifies "progress is persisted by an untraced writer" and supports "only new-game writes". With two valid samples, re-run: `sum8` over candidate ranges, diff all bytes (real fields change; magic/checksum-covered boundaries reveal themselves), and check whether byte `0x7D58` tracks `sum8[0:0x3DA4]`. Do not fuzz "predicted gameplay effects" beyond load-accept/reject until this exists.
1. **Checksum candidate falsification.** Flip one byte at `0x0000` (`05→06`) *without* repair. Prediction (hypothesis): `FUN_08000e90` returns `-1` after 2 tries → `FUN_08000fb0` defaults → new-save/title-default behaviour, *if* `0x0000` is inside the covered range. Then repair: recompute `s = sum(d[0:0x3DA4]) & 0xFF`, write `s` at `0x7D58`, repeat. Prediction: load is accepted again **iff** covered range/store hypothesis is right. If unrepaired load is still accepted, `0x0000` is outside the covered range (falsifies covered-start 0); if repaired load is rejected, store `0x7D58` or range is wrong. Also flip a byte at `0x3DA3` and at `0x5000` (zero gap) separately: the gap flip changes the full-image sum but not the candidate sum — acceptance after the gap flip (no repair) supports candidate range ending ≤ `0x3DA4`-ish; rejection supports a longer covered range.
2. **Candidate magic.** Zero the dword at `0x7D50` (with checksum repaired per step 1, to isolate variables — note `0x7D50` is outside candidate covered range `[0,0x3DA4)`, so no repair should be needed; needing one would refute the range). Prediction: load rejected via the `-2` path (defaults), while a control mutation of a zero byte at `0x7D54` (repaired if needed) is accepted. If zeroing `0x7D50` is accepted, it is not the checked dword.
3. **Record array.** In record 0, flip byte `0x0006` (`14→15`), repair checksum, reload. Prediction: accepted load; exactly one collection/entry-like UI element or stat differs (identify by screenshot diff). Corrupt record 20's first byte (`0x04B0`, currently the first zero record) to `0x01` + repair: prediction: a 21st entry appears or nothing changes (padding) — distinguishes "20 of 200 used" from fixed 20.
4. **`0xFFFF` entry table.** Write `0x0000` at `0x3C14` (first u16 entry), repair, reload. Prediction: if this is an empty-slot table, one previously-empty slot/entry becomes present (or load crashes — record it); no change implies display-only padding.
5. **u16 index/flag array.** Change entry 20 at `0x2FD0` from `0x8000` to `0x0014`, repair, reload. Prediction per `FUN_08000fb0` step 5 semantics: the entry moves between the "indexed" and "`0x8000`-flagged" classes — observable as list ordering/availability change.
6. **Name records.** Replace the text at `0x30D4` with same-length different Shift-JIS (`83 58…` → another valid pair sequence), keeping the `FF FF` record markers, repair, reload. Prediction: the corresponding label/name in UI changes verbatim, proving text (not graphics) semantics.
7. **Candidate counter.** Change u16 at `0x3A78` from `1500` to `1501`, repair, reload. Prediction: exactly one numeric display (score/money/count) increments; if instead load is rejected, `0x3A78` is inside a differently-covered region — informative failure.
8. **Flag at `0x3140`.** Change u32 at `0x3140` from `1` to `0`, repair, reload. Prediction (per `FUN_08000fb0` literal-offset write): a single boolean-like unlock/first-time flag toggles.
9. **Sparse tail clusters.** Mutate `0x39C4` (`06→07`), `0x3A44`, and `0x3BB2` one at a time, each repaired. Prediction: small settings/UI changes; a rejection on any of them (despite repair) indicates the candidate checksum range is wrong and must be re-derived from step 0 data.
10. **Blank-image control.** Boot with `cap-00` (all `FF`). Prediction from Chain B: load fails, defaults are built in RAM, game behaves as no-save. If it instead loads as valid, the entire reader model is wrong — stop and re-derive.

Checksum repair recipe (candidate model, to be used above): `d[0x7D58] = sum(d[0:0x3DA4]) & 0xFF` in Python, leaving all other bytes untouched; keep an unmutated copy for byte-diffing the emulator's post-boot `.sav` (a post-load flush, if any occurs, will reveal exactly which RAM mutations Chains A/B persist).

---

*Deliverable B (`save-format.json`) contains the same findings in `gbakit-save-research/1` form. Confidence vocabulary there is restricted to the schema enum; this report's prose governs where the two appear to differ in strength.*
