> **[← Back to Hamtaro - Ham-Ham Heartbreak](Hamtaro-Ham-Ham-Heartbreak-AH3P)** · **[Save Data Index](Save-Data)** · Release Key: `AH3P-r0-401968322b324538` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/hamtaro-ham-ham-heartbreak-ah3p/hamtaro-ham-ham-heartbreak-ah3p.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/hamtaro-ham-ham-heartbreak-ah3p/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report: Hamtaro - Ham-Ham Heartbreak (Europe) (En,Fr,De,Es,It) [AH3P]

Release key: `AH3P-r0-401968322b324538`
ROM SHA-256: `401968322b3245381da64dab35bdaacb3f82a404425c584867f00c45e469ffd8`

All findings below are derived exclusively from `ghidra/decompiled.c`, `ghidra/callgraph.json`,
`ghidra/save_related_functions.c`, the two real `.sav` files in `saves/`, and standard public GBA
hardware facts (SRAM/Flash at `0x0E000000`, EEPROM via DMA3 `0x040000D4`, EWRAM `0x02000000`,
IWRAM `0x03000000`). No third-party game-specific documentation was used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM-HIGH.**

What was **proven** (code + byte-level cross-check, `CONFIRMED_VERIFIED`):

- The save medium is plain **SRAM**, not Flash or EEPROM: the decompiled code never emits the
  Flash `0x5555`/`0x2AAA` command-byte sequence and never touches the EEPROM DMA3 control
  register (`0x040000D4`); the only save-space literal present is the raw SRAM base `0xE000000`
  (`ghidra/decompiled.c:249,284`). This matches the packet's declared `SRAM 256K` media.
- The 32768-byte `.sav` file is a **byte-exact duplication of two 16384-byte (`0x4000`) halves**:
  `data[0:0x4000] == data[0x4000:0x8000]` holds for both sample files (verified in Python, see
  §2). This matches the dual-write loop in `FUN_0800078c` (`ghidra/decompiled.c:235-241`,
  `256-263`), which writes every byte to both `addr` and `addr+0x4000` in the same iteration.
- A **51-entry, 220-byte-stride (`0xDC`) record table** occupies `0x142C..0x3FFF` (exactly ending
  at the mirror boundary). Each record is an 8-byte header (`u32` payload length, `u8` table id,
  `u8` index, `u16` checksum) followed by a 128-byte payload. The checksum of **all 51 records in
  both sample `.sav` files** was independently recomputed in Python using the exact algorithm of
  `FUN_0800044c` and **matched the stored value in all 102 cases (51 records × 2 files)** — see
  §4 for the full verification run.
- The literal ASCII header `"HAMUTARO3\0\0\0AH3P"` followed by a build-timestamp string
  (`"Apr 16 200319:20:08"`) is present at offset `0x0000` in both sample files.

What remains **open / unresolved** (`CONFIRMED_STATIC` or `HYPOTHESIS`):

- The exact RAM/SRAM addresses behind most `_DAT_*` globals in `ghidra/decompiled.c` are not
  resolved to numeric literals (Ghidra emitted them as unnamed data symbols with no accompanying
  symbol/map file in this workspace). This means several caller chains (table ids 1–3 written via
  the *same* checksum writer as table id 4, and the separate `FUN_080011b4` writer) are proven
  structurally in code but their **destination offsets inside the real `.sav` could not be
  independently located/verified** against the sample bytes.
  - The "ten-plus" small isolated byte/word regions outside the verified roster table
    (`0xEE-0xF6`, `0x3E6-0x3E7`, `0x6B8-0x6C0`, `0xB84`, `0xD98-0xDA4`, `0xDC2-0xDCA`) look like
    plain gameplay counters/stats. None of them match the header shape (`len|tableid|idx|chk`)
    of the verified record format, and they are **not** demonstrably checksum-protected — this is
    consistent with the packet's own cold-reload probe, which mutated offset `0x6BE` and recorded
    `"reverted_to_blank_on_mutation": false"` / `"integrity_check_confirmed": false"`.
  - A ROM-resident "blank/default save" template, and a corruption-recovery path that stamps an
    ASCII `"Clr"` tag into a staging buffer, are visible in `FUN_0800078c` but were **never
    exercised** in either sample file (both samples already contain a valid primary save), so this
    path is `CONFIRMED_STATIC` only — not observed in practice.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Confidence |
|---|---|---|
| Media | SRAM, 256 Kbit (32768 bytes / `0x8000`) | `CONFIRMED_VERIFIED` (file size + absence of Flash/EEPROM code) |
| SDK save tag in ROM | none detected | `CONFIRMED_STATIC` |
| Logical window size | `0x4000` (16384 bytes) | `CONFIRMED_VERIFIED` |
| Redundancy | Two byte-identical 16KB halves: `[0x0000-0x3FFF]` and `[0x4000-0x7FFF]` | `CONFIRMED_VERIFIED` |
| Generation/sequence counter | none found distinguishing the two halves | `CONFIRMED_STATIC` |
| Selection rule | None needed — the two halves are kept byte-identical by construction (every store in `FUN_0800078c`'s copy loops writes to `addr` and `addr+0x4000` in the same step); the game only ever *addresses* the low `0x0000-0x3FFF` window | `CONFIRMED_VERIFIED`/`CONFIRMED_STATIC` |

Verification (Python, run against both sample files):

```python
data = open('saves/cap-00-future-0.sav','rb').read()
assert data[0:0x4000] == data[0x4000:0x8000]   # True for both cap-00 and cap-01
assert len(data) == 0x8000
```//
Both assertions hold for `saves/cap-00-future-0.sav` and `saves/cap-01-future-1.sav`.

This mirrors the structure of `FUN_0800078c` (`ghidra/decompiled.c:234-316`, also extracted in
`ghidra/save_related_functions.c:9-121`):

```c
iVar12 = iRam08000814 + 0x4000;
iVar9 = 0;
do {
  *(undefined1 *)(iVar10 + iVar9) = *(undefined1 *)(iVar9 + iVar7);
  *(undefined1 *)(iVar12 + iVar9) = *(undefined1 *)(iVar9 + iVar7);   // same byte, +0x4000
  iVar9 = iVar9 + 1;
} while (iVar9 < 0x10);
```

and again in the "format blank save" branch (`iVar6 = _DAT_0800095c + 0x4000`, same dual-store
pattern, then flushed to SRAM `0x0E000000` via `func_0x080ec26c(iVar7, 0xe000000, 0x8000)`).
The 51-record table independently confirms the `0x4000` boundary: `0x142C + 51*0xDC == 0x4000`
exactly, i.e. the record table fills the live half right up to the mirror split.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level hardware I/O

No Flash command bytes (`0x5555`/`0x2AAA`) or EEPROM DMA3 bitstream code were found anywhere in
`ghidra/decompiled.c`. All save I/O is raw 8-bit SRAM byte load/store, consistent with the
packet's declared `SRAM 256K` media. The two primitives used throughout:

- **`FUN_080ec144`** (`0x080ec144`, `ghidra/decompiled.c:4892-4906`) — raw interrupt-masked byte
  copy:
  ```c
  void FUN_080ec144(undefined1 *param_1,undefined1 *param_2,int param_3)
  {
    *_DAT_080ec17c = *_DAT_080ec17c & (ushort)_DAT_080ec180 | 3;  // disable IRQs (IME/IE-style)
    while (param_3 = param_3 + -1, param_3 != -1) {
      *param_2 = *param_1;
      param_1 = param_1 + 1;
      param_2 = param_2 + 1;
    }
  }
  ```
  This is the actual SRAM **write** primitive: single-byte stores, exactly matching the GBA SRAM
  hardware requirement (8-bit bus only, no 16/32-bit or DMA access). It is only called from
  `FUN_0800078c` after a mismatch is detected (see 3.2), confirming it is the real "commit to
  SRAM" step, not a general-purpose memcpy used elsewhere in gameplay code.
  Role: **write**. Caller: `0x0800078c` (via `0x080ec26c`, see callgraph edge
  `080ec144 -> callers: [080ec26c]`, `ghidra/callgraph.json`).

- **`func_0x080ec26c`** / **`func_0x080ec2b8`** — not present among the 126 decompiled bodies
  (external/BIOS-adjacent runtime helpers); both are used exclusively as **equality tests**
  (callers test `== 0` for "match") over fixed byte ranges (`0x10`, `0xDC+8`, `0x8000` bytes),
  matching the classic `memcmp`-style signature `(dst, src, len[, extra])`. `func_0x080ec26c` is
  additionally used as the **write-verify retry gate**: `FUN_0800078c`'s blank-format loop stages
  a full buffer, calls `func_0x080ec26c(iVar7, 0xe000000, 0x8000)` against the real SRAM base, and
  **loops again if the comparison fails** (`} while (iVar7 != 0);`) — i.e. "stage → commit via
  byte-copy loop → verify by comparing against `0xE000000` → retry until equal". Role: **read**
  (verification compare), `CONFIRMED_STATIC`.

### 3.2 Serialization / checksum routine

**`FUN_0800044c`** (`0x0800044c`, `ghidra/decompiled.c:87-106`):

```c
void FUN_0800044c(ushort *param_1,uint param_2)
{
  uint uVar1 = 0;
  for (; 1 < param_2; param_2 = param_2 - 2) {
    uVar1 = uVar1 + *param_1;
    param_1 = param_1 + 1;
  }
  if (param_2 != 0) {
    uVar1 = uVar1 + (byte)*param_1;
  }
  uVar1 = (uVar1 & _DAT_08000488) + (uVar1 >> 0x10);
  /* tail-call via jump table */
  return ~((uVar1 & _DAT_08000488) + (uVar1 >> 0x10)) & 0xffff;
}
```

This is a classic **Internet-checksum-style, one's-complement 16-bit sum**: sum the buffer as
little-endian 16-bit words, fold any trailing odd byte in as a plain byte add, fold the 32-bit
accumulator's carry into the low 16 bits (twice), then return the bitwise complement masked to 16
bits. `_DAT_08000488` is `0xFFFF` in effect (standard carry-fold mask). Role: **checksum**,
`CONFIRMED_VERIFIED` (byte-for-byte match against real `.sav` data, see §4).

### 3.3 Record writer & full caller chain (table id 4 — "roster", `CONFIRMED_VERIFIED`)

**`FUN_08000ff4`** (`0x08000ff4`, `ghidra/decompiled.c:692-722`):

```c
void FUN_08000ff4(int param_1,int param_2)
{
  iVar5 = param_1 * 4;
  uVar2 = *(undefined4 *)(iVar5 + _DAT_0800107c);          // source length table
  piVar3 = (int *)func_0x0800ae6c();                        // acquire record-build scratch buffer
  iVar4 = func_0x080ec2b4(piVar3 + 2, param_2, ...);         // copy 128B payload into record+8
  *piVar3 = iVar4;                                           // record+0 : payload length
  *(char *)(piVar3 + 1) = (char)param_1;                     // record+4 : table id
  *(char *)((int)piVar3 + 5) = (char)param_2;                // record+5 : record index
  *(undefined2 *)((int)piVar3 + 6) = 0;                      // record+6 : zero checksum field
  uVar1 = FUN_0800044c(piVar3, uVar2);                       // compute checksum over whole record
  *(undefined2 *)((int)piVar3 + 6) = uVar1;                  // record+6 : store checksum
  func_0x080ec26c(piVar3, dest_primary + param_2*0xdc, iVar4+8);   // mirror copy 1
  func_0x080ec26c(piVar3, dest_backup  + param_2*0xdc, iVar4+8);   // mirror copy 2
  func_0x0800af70(piVar3);                                   // release scratch buffer
}
```
(full body: `ghidra/decompiled.c:697-721`)

Full traced chain, **every hop confirmed via `ghidra/callgraph.json` and manual read of
`ghidra/decompiled.c`**:

```
0x08000984 (save-subsystem entry, gated by SWI-flag test FUN_08001458(5))
  -> 0x0800060c  (FUN_0800060c: clears/reinitializes a block of control-structure globals)
  -> 0x0800078c  (FUN_0800078c: top-level save flush / format-recovery)
       -> 0x08000ff4(1,0)   // singleton record, table id 1
       -> 0x08000ff4(2,0)   // singleton record, table id 2
       -> 0x08000ff4(3,0)   // singleton record, table id 3
       -> loop uVar11=0..0x32: 0x08000ff4(4, uVar11)   // 51 roster records, table id 4
            -> 0x0800044c   // checksum
            -> 0x080ec26c   // mirrored write (x2 destinations)
       -> 0x080ec26c(fully-staged buffer, 0xe000000, 0x8000)  // verify against real SRAM
            -> (loop retries whole stage/verify step while mismatched)
```

**How each caller mutates the in-RAM struct before flushing:** `FUN_08000ff4` is the only
function observed to populate the 8-byte record header + 128-byte payload (`piVar3`, a scratch
buffer obtained from `func_0x0800ae6c`) before the checksum is computed and the record is copied
out. The three `table id 1/2/3` singleton invocations execute the *same* code path with
`param_2=0` fixed, so they are structurally proven writers but their destination tables
(`_DAT_08001084`/`_DAT_08001088`-equivalent for those ids) are unresolved symbols in this
workspace — their exact byte offsets in the real `.sav` were **not** independently located, so
they remain `CONFIRMED_STATIC` rather than `CONFIRMED_VERIFIED`.

A second, structurally similar writer, **`FUN_080011b4`** (`0x080011b4`,
`ghidra/decompiled.c:731-800`), is called from `0x08000744` for parameters `2` and `3`. It also
compares two backup candidates via `func_0x080ec2b8`/`FUN_0800044c` and copies the winner with
`func_0x080ec2b4` (a plain, non-interrupt-masked copy, distinct from `FUN_080ec144`). Because it
never references the literal SRAM base `0xE000000` internally, whether it participates in the
`.sav` file at all (versus writing into an IWRAM/EWRAM-only shadow structure) is an
**open question** — see §6.

### 3.4 Format-recovery ("Clr" tag) path — `CONFIRMED_STATIC`, not observed in samples

The `else` branch of `FUN_0800078c` (triggered only when neither existing candidate backup
compares equal — i.e. first boot or corrupted save) stages a fresh buffer and stamps the ASCII
bytes `0x43,0x6c,0x72` (`"Clr"`) at buffer offset `+9` (and the mirrored `+0x4009`):

```c
*(undefined1 *)(iVar7 + 9) = 0x43;    // 'C'
*(undefined1 *)(iVar7 + 0xa) = 0x6c;  // 'l'
*(undefined1 *)(iVar7 + 0xb) = 0x72;  // 'r'
```

In both real sample files, bytes `0x0009-0x000B` are `00 00 00` (the three null bytes padding
`"HAMUTARO3"` before `"AH3P"` begins at `0x0C`). This confirms the `"Clr"`-stamping path was
**not** exercised when either sample `.sav` was produced — both already carried a previously
initialized, valid save, so the game took the "compare existing candidates, pick a winner" branch
instead of the "format blank" branch. This is a correctly `CONFIRMED_STATIC` (code-proven) finding
that is explicitly **not** corroborated by sample bytes, and should not be over-claimed.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic / version string (`CONFIRMED_VERIFIED`)

Offset `0x0000`, both sample files, identical bytes:

```
000000: 48 41 4d 55 54 41 52 4f 33 00 00 00 41 48 33 50  HAMUTARO3...AH3P
000010: 41 70 72 20 31 36 20 32 30 30 33 31 39 3a 32 30  Apr 16 200319:20
000020: 3a 30 38 00 00 00 00 00 00 00 00 00 00 00 00 00  :08.............
```

`"HAMUTARO3"` (9 bytes, NUL-padded to 12) is the internal title/series tag; `"AH3P"` (4 bytes) is
the GBA header game code baked into the save as a cross-check; `"Apr 16 200319:20:08"` is a
build/link timestamp string, almost certainly compiled into the ROM's default/blank save template
and copied verbatim the first time the save is initialized (the template source itself was not
located among the 126 decompiled functions — Ghidra shows it only as an opaque `_DAT_*` pointer,
consistent with it being `.rodata`, not disassembled code).

No code in `ghidra/decompiled.c` was found to construct this string byte-by-byte; it is therefore
`CONFIRMED_VERIFIED` as a static, invariant signature (proven identical across both samples) but
its *writer function* is `HYPOTHESIS` (inferred to be a `memcpy` of a ROM-resident template,
never isolated in the extracted function set).

### 4.2 Checksum algorithm — `CONFIRMED_VERIFIED`

Algorithm: one's-complement 16-bit checksum (see §3.2, `FUN_0800044c`).
Covered range: the full record (8-byte header with the 2-byte checksum field temporarily
zeroed, + 128-byte payload = 136 bytes), per record.
Stored at: header offset `+6` (2 bytes, little-endian), inside each of the 51 roster records.

**Python verification output**, run against both real `.sav` files in `saves/`:

```python
import struct

def chk(buf):
    u, n, i = 0, len(buf), 0
    while n > 1:
        u += struct.unpack_from('<H', buf, i)[0]
        i += 2; n -= 2
    if n != 0:
        u += buf[i]
    u = (u & 0xffff) + (u >> 16)
    u = (u & 0xffff) + (u >> 16)
    return (~u) & 0xffff

base, stride = 0x142C, 0xDC
for fname in ['saves/cap-00-future-0.sav', 'saves/cap-01-future-1.sav']:
    data = open(fname, 'rb').read()
    matches = 0
    for idx in range(51):
        off = base + idx * stride
        rec = bytearray(data[off:off + 136])
        stored = struct.unpack_from('<H', rec, 6)[0]
        rec[6] = rec[7] = 0
        matches += (chk(bytes(rec)) == stored)
    print(fname, 'matches:', matches, '/ 51')
```

**Actual output:**

```
saves/cap-00-future-0.sav matches: 51 / 51
saves/cap-01-future-1.sav matches: 51 / 51
```

Sample values (identical in both files, since none of these particular records mutated between
captures):

| Record idx | Offset | Stored checksum | Computed checksum | Match |
|---|---|---|---|---|
| 0 | `0x142C` | `0x6DCA` | `0x6DCA` | yes |
| 1 | `0x1508` | `0xF575` | `0xF575` | yes |
| 49 | `0x3E48` | `0xC275` | `0xC275` | yes |
| 50 | `0x3F24` | `0xCD7A` | `0xCD7A` | yes |

All 51 records × 2 files = **102/102 verified matches**, with zero false positives/negatives.

## 5. Complete Field Map Table

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in `.sav` | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x0000` | 9 | ASCII | unresolved (`_DAT_*`, likely ROM template) | inferred `memcpy` of boot template, invoked from `0x0800078c`'s blank-format path | boot-time validity compare (`0x080ec2b8`/`0x080ec26c`) | `"HAMUTARO3"` (both files) | `CONFIRMED_VERIFIED` (value) / `HYPOTHESIS` (writer) | Identical bytes in both real `.sav`; no byte-level writer isolated in decompiled set |
| `0x0009-0x000B` | 3 | padding / recovery tag | same template | only written as `"Clr"` (`0x43,0x6c,0x72`) on the *blank-format* path of `0x0800078c` | — | `00 00 00` in both samples | `CONFIRMED_STATIC` | Code-proven tag write, not exercised in either sample (both already have valid saves) |
| `0x000C` | 4 | ASCII | same template | same as above | header validity check at boot | `"AH3P"` | `CONFIRMED_VERIFIED` (value) / `HYPOTHESIS` (writer) | Identical in both files; matches ROM header game code |
| `0x0010-0x0023` | 20 | ASCII | same template | same as above | — | `"Apr 16 200319:20:08"` | `CONFIRMED_VERIFIED` (value) / `HYPOTHESIS` (writer) | Build/link timestamp string, identical both files |
| `0x00EE-0x00EF` | 2 | `u16_le` | unresolved | unresolved | unresolved | `0x0395` (917) both files | `HYPOTHESIS` | Active, non-zero, stable across both captures; no checksum-record header shape nearby |
| `0x00F2` | 1 | `u8` | unresolved | unresolved | unresolved | `0x01` both files | `HYPOTHESIS` | Stable flag/counter candidate |
| `0x00F4-0x00F5` | 2 | `u16_le` | unresolved | unresolved | unresolved | `0xFC61` both files | `HYPOTHESIS` | Stable value, no evident checksum coverage |
| `0x03E6-0x03E7` | 2 | `u16_le` | unresolved | unresolved | unresolved | `0x0008` (8) both files | `HYPOTHESIS` | Small stable counter (e.g. progress/day count); unverified semantics |
| `0x040E-0x042D` | 32 | `bytes` (fill `0xFF`) | unresolved | unresolved | unresolved | all `0xFF` both files | `HYPOTHESIS` | `0xFF`-filled span inside an otherwise `0x00`-filled file — likely an "empty slots" sentinel array, not yet correlated to any writer |
| `0x06B8-0x06B9` | 2 | `u16_le` | unresolved | unresolved | unresolved | `0x06EA` (1770) both files | `HYPOTHESIS` | Stable counter, e.g. elapsed frames/steps |
| `0x06BC-0x06BD` | 2 | `u16_le` | unresolved | unresolved | unresolved | `0x0002` both files | `HYPOTHESIS` | Stable small counter |
| `0x06BE` | 1 | `u8` | unresolved | unresolved | unresolved | `0xF7` (cap-00) -> `0xF6` (cap-01), delta -1 | `HYPOTHESIS` | Only byte (besides `0xB84`) that mutated between the two real-world captures; not checksum-protected per packet's own mutation probe (no revert-to-blank observed) |
| `0x0B84` | 1 | `u8` | unresolved | unresolved | unresolved | `0x00` (cap-00) -> `0x01` (cap-01), delta +1 | `HYPOTHESIS` | Only other byte that mutated; plausible day/step counter companion to `0x06BE` |
| `0x0D98-0x0DA3` | 12 | `bytes`/mixed | unresolved | unresolved | unresolved | includes ASCII-looking `63 6a 2e 2f` (`"cj./"`) | `HYPOTHESIS` | Likely obfuscated/packed data (not valid ASCII text), not further decoded |
| `0x0DC2-0x0DC9` | 8 | `u16_le` x4 | unresolved | unresolved | unresolved | `0x00FB`, `0x0003`, `0x027F` plausible stat/currency fields | `HYPOTHESIS` | Plain counters, no header shape, not checksum-covered |
| `0x0DEB-0x0EC5` | 218 | `bytes` (bitflags array, mostly `0xFF`-filled with scattered small u32 values `0x07/0x0F/0x1F/0x3F/0x7F`) | unresolved | unresolved | unresolved | see §raw dump | `HYPOTHESIS` | Shape (power-of-two-minus-one small values, `0xFF` elsewhere) suggests an item/event bitmask table; does not match the 8-byte checksummed-record header pattern |
| **`0x142C-0x3FFF`** | **51 x 220 (0xDC)** | **struct array** | unresolved (RAM scratch via `func_0x0800ae6c`) | **`0x08000ff4`**, called from **`0x0800078c`** loop `uVar11=0..0x32` with `param_1=4` | boot-time integrity re-check path (not isolated) | see sub-rows below | `CONFIRMED_VERIFIED` | Stride and checksum independently re-derived and verified against both real files (§4.2) |
| &nbsp;&nbsp;`+0x00` | 4 | `u32_le` | — | `0x08000ff4` | — | `128` (constant, all 51 records, both files) | `CONFIRMED_VERIFIED` | Payload length field; constant because every roster record copies a fixed 128-byte struct |
| &nbsp;&nbsp;`+0x04` | 1 | `u8` | — | `0x08000ff4` (`param_1`) | — | `4` (constant) | `CONFIRMED_VERIFIED` | Table/category id, matches the `FUN_08000ff4(4, idx)` call site |
| &nbsp;&nbsp;`+0x05` | 1 | `u8` | — | `0x08000ff4` (`param_2`) | — | `0..50`, matches record index exactly | `CONFIRMED_VERIFIED` | Index within the 51-slot array, verified to equal `(offset - 0x142C) / 0xDC` for every record |
| &nbsp;&nbsp;`+0x06` | 2 | `u16_le` | — | `0x0800044c` (checksum) | boot-time compare | varies per record, matches computed value in all 51/51 records x 2 files | `CONFIRMED_VERIFIED` | §4.2 |
| &nbsp;&nbsp;`+0x08..+0x87` | 128 | `bytes` (per-"Ham-Ham" record payload, unmapped sub-fields) | — | `func_0x080ec2b4` copy inside `0x08000ff4` | — | varies; byte `+0x08` is always `0x80`, byte `+0x0D` carries a small incrementing-by-slot value in some records | `HYPOTHESIS` | Payload internal layout (presumably per-character stats/flags) not further decoded in this pass; only the record *envelope* is proven |

## 6. Save Fuzzing & Counterfactual Verification Plan

All mutations below should be applied to a copy of a paired `.ss`-backed `.sav` (none are
currently present in `states/` for this legacy checkpoint cohort — this plan assumes future
captures will include paired pre/post save states), then reloaded and observed in mGBA.

1. **Checksum-protected roster record tamper (predicts rejection/repair).**
   - Mutate one byte inside a roster record payload, e.g. `0x142C + 0x08` (record 0, payload byte
     0), leaving the stored checksum at `0x142C+0x06` unchanged.
   - **Prediction:** if the game actually validates this checksum at load (not yet observed —
     only inferred from the write-side code), the record should either be treated as corrupt
     (reset to a default "Ham-Ham" state) or silently ignored; if the game does *not* validate on
     load, the tampered byte should persist and manifest as a visibly wrong hamster
     stat/name/location in-game.
   - **Required checksum repair (counterfactual control):** recompute via the exact `FUN_0800044c`
     algorithm (§4.2) over the 136-byte record with the checksum field zeroed, write the result
     at `+0x06`, and verify the *same* mutated payload byte is now accepted without any
     fallback/reset behavior — isolating "checksum enforced" from "byte simply unused".
   - Repeat identically on the mirrored copy at `offset + 0x4000` to rule out the mirror being
     used as the authoritative copy during a mismatch.

2. **Mirror-desync fuzz (tests redundancy/selection logic).**
   - Flip one bit at `0x142C+0x08` but leave `0x542C+0x08` (the `+0x4000` mirror) untouched,
     producing a deliberately desynchronized pair.
   - **Prediction:** per §2, no generation counter was found, so the expected outcome is that the
     game either (a) silently uses the primary `0x0000`-based window and never notices the
     mismatch until the next save-and-mirror cycle overwrites it again, or (b) a comparison path
     we have not yet located detects the mismatch and triggers the `0x0800078c` "format blank"
     branch. Observing which outcome occurs will resolve the current open question in §3.1/3.4.

3. **Non-record counter tamper (`0x06BE`, `0x0B84`).**
   - Decrement/increment `0x06BE` and `0x0B84` independently (not in the observed lockstep of
     -1/+1) and reload.
   - **Prediction:** since the packet's own cold-reload probe already found
     `"reverted_to_blank_on_mutation": false"` for `0x06BE`, no corruption-recovery behavior is
     expected; the counterfactual to test is whether the *visible* game state (e.g. an on-screen
     day counter, hunger/step meter) changes proportionally — this would confirm the field's
     semantic meaning, which is currently only `HYPOTHESIS`.

4. **Blank-format path trigger (tests the never-observed `"Clr"` tag, §3.4).**
   - Corrupt both mirror halves identically (so the primary/backup equality compare in
     `FUN_0800078c` fails for all three candidate sources) by, e.g., zeroing bytes `0x0000-0x0023`
     in both the `0x0000` and `0x4000` copies.
   - **Prediction:** this should force the game down the previously-unexercised blank-format
     branch, and the resulting fresh save should show the `"Clr"` tag at offset `0x0009-0x000B`
     and a freshly-rebuilt header/roster table — directly confirming or refuting §3.4's
     `CONFIRMED_STATIC` hypothesis with real bytes for the first time.

5. **Fresh-vs-restore matched-duration control.**
   - Run two otherwise-identical sessions of equal frame length, one starting from a fresh/blank
     save and one restoring the existing `cap-00`/`cap-01` save, mutating nothing. Diff the
     resulting `.sav` files byte-for-byte against each other and against the two provided samples.
   - **Prediction:** only the already-identified mutating bytes (`0x06BE`, `0x0B84`, and their
     `+0x4000` mirrors) and any newly-identified time/step counters should differ; any additional
     byte-level divergence is a signal of an unmapped field worth a follow-up targeted mutation
     test.
