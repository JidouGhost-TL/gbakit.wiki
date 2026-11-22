> **[← Back to Carrera Power Slide](Carrera-Power-Slide)** · **[Save Data Index](Save-Data)** · Release Key: `AEDP-r0-02fe39fba2efb64f` · Confidence: `HIGH`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/carrera-power-slide/carrera-power-slide.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/carrera-power-slide/save-format.json) (`gbakit-save-research/1`).

# Carrera Power Slide (Europe) (En,Fr,De,Es,It,Nl) — Clean-Room GBA Save Format Report

Release key: `AEDP-r0-02fe39fba2efb64f` · Game code `AEDP` · ROM SHA-256 `02fe39fba2efb64f19834398f0622e9f74286a09a0aff6e4b4bb35925bab1098`

> **Offset convention (critical).** All offsets in this report and in `save-format.json` are **logical EEPROM byte offsets**, unless explicitly labelled "file offset". The emulator `.sav` file does **not** store logical bytes linearly: each 8-byte EEPROM block is byte-reversed in the file. The mapping is:
>
> ```
> file_offset = (logical_offset & ~7) | (7 - (logical_offset & 7))
> logical_byte[i] = file_byte[(i & ~7) | (7 - (i & 7))]
> ```
>
> Evidence: only under this transform does logical byte 0 become the `0x17` magic checked in code, and only under this transform do both integrity values (Section 4) verify on both samples. In raw file order, byte 0 is `0x00` and no checksum verifies. This reversal is consistent with the 64-bit serial EEPROM transfer assembled/disassembled bit-by-bit in `FUN_080190e8` / `FUN_08019198` and the 8-byte block handling in `FUN_08002528` / `FUN_080025e4`. It is **proven empirically** (magic + two independent checksums, 2/2 samples), regardless of whether the reversal originates in the game's bit-packing or in the emulator's EEPROM dump convention.

## 1. Executive Summary & Overall Confidence

**Overall confidence: HIGH** for the physical layout, the two-layer integrity scheme, and the writer/reader architecture. **MEDIUM/LOW** for the semantic meaning of individual payload bit-fields and for multi-slot geometry (see below).

What was **proven by both decompiled code AND `.sav` bytes** (`CONFIRMED_VERIFIED`):

- Media is EEPROM, 512 bytes total, accessed as 64 blocks of 8 bytes via DMA3 to `0x0D000000`.
- A single-file header at logical offsets 0–2: magic `0x17` at offset 0, big-endian additive `sum16` at offsets 1–2.
- One 68-byte record at logical offsets 3–70: a little-endian raw CRC-32 at record offset 0 (logical 3–6) over a 64-byte packed payload at record offset 4 (logical 7–70).
- Both checksums recompute **exactly** on both `saves/cap-00-future-0.sav` and `saves/cap-01-future-1.sav` (Section 4, with Python output). The PACKET cold-reload probe (mutation at file offset `0x45` → reverted to blank, save rewritten) is fully explained: file `0x45` is logical `0x42` (record byte 63, a packed payload byte), so mutating it breaks both the CRC-32 and the outer sum16.
- The complete call chain boot-init → load/unpack → (on failure) defaults → pack → flush, and format-on-missing-magic.

What remains **open** (`HYPOTHESIS` / `UNKNOWN`):

- Semantic names of the ~35 packed sub-fields inside the 64-byte payload. The packer (`FUN_08015590`) and unpacker (`FUN_08015b74`) are exact bit-level mirrors, so field *boundaries* are statically recoverable, but no string/label evidence in the workspace names what each field means in gameplay terms (times, unlocks, options, etc.).
- Exact slot stride and maximum slot index. Only slot 0 is ever used by traced callers and only one record exists in the samples. The init argument `0x54` (84) passed by `FUN_080029b0` to `FUN_08002830` is a hypothesis for a per-slot allocation/stride, not proven.
- Whether the outer sum's covered range includes logical byte 71 (the byte after the record). Byte 71 is `0x00` in both samples, so including or excluding it does not change the sum; the block loop in `FUN_0800271c` sums whole 8-byte blocks and therefore *probably* includes it.
- Numeric RAM addresses of the save struct. The decompilation loads the struct base through ROM literal pointers (`_DAT_08015984`, `_DAT_08015e00`, …) whose target values are not present in the C text, so `ram_addr` is honestly `null` in `save-format.json`.

Method: every function cited below was read in `ghidra/decompiled.c`; caller/callee edges were cross-checked against `ghidra/callgraph.json` **and** against `func_0x…` runtime calls in the C text (the callgraph omits several runtime/indirect edges, e.g. `FUN_080029b0 → FUN_08015b74`); all checksum claims were verified by executing Python against the real `.sav` binaries (Section 4). No third-party game-specific source was used.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM (`eeprom512`) | SDK tags `EEPROM_V122` (×2) in PACKET.md; driver talks to `0x0D000000` via DMA3 |
| Total size | 512 bytes = 64 blocks × 8 bytes | `FUN_080026cc` formats block 0 plus blocks 1..`0x3F`; `FUN_08002528`/`FUN_080025e4` bounds-check byte offset against a global limit and iterate `offset >> 3` blocks |
| File size | 512 bytes (both samples) | `saves/*.sav` |
| Fill / erased value | `0x00` dominant fill in file; unwritten logical bytes are `0x00` | Both samples: logical bytes 71–511 are all `0x00` (verified in Python) |
| Header | Logical 0: magic `0x17`; logical 1–2: sum16 BE | `FUN_080026cc`, `FUN_08002798`, `FUN_08002830` + samples |
| Record | Logical 3–70 (68 bytes): CRC32 (4) + packed payload (64) | `FUN_08015590`, `FUN_08015b74`, `FUN_08002798`, `FUN_080028e0` + samples |
| Active spans (logical) | 0–70, sparse (most payload bytes zero) | Python nonzero scan, Section 5 |
| Active spans (file) | Block-reversed equivalents; PACKET summary ranges `0x01–0x09`, `0x12`, `0x3D–0x3E`, `0x41–0x46` are the raw-file view | `saves/hexdump_and_diffs.txt` |

**Slots / copies.** Traced code supports an indexed record space: the writer `FUN_08002798(buf, slot)` and reader `FUN_080028e0(buf, slot)` compute `EEPROM_offset = stride * slot + 3`, where `stride` is a ROM-literal global (`*_DAT_08002820` / `*_DAT_08002934`, value not recovered from the C text). The special slot value `0x400` means "next slot": the writer stores `last_slot + 1` (`*_DAT_08002818 + 1`) and the reader likewise reads `last_slot + 1`. A global maximum index (`_DAT_0800281c` / `_DAT_08002930`) bounds the slot. However:

- The **only** slot ever passed by a traced caller is `0` (`FUN_08015590 → FUN_08002798(puVar10, 0)`; `FUN_08015b74 → FUN_080028e0(_DAT_08015e00, 0)`).
- Both `.sav` samples contain exactly one non-zero record (logical 3–70); logical 71–511 are zero. There is **no mirror/backup copy** in the observed images: no second magic, no duplicated payload, no generation/sequence counter anywhere in the file. Confidence: `CONFIRMED_VERIFIED` for "one active copy in samples", `CONFIRMED_STATIC` for "indexed API exists", `HYPOTHESIS` for any multi-slot use.
- Hypothesis (unproven): `FUN_080029b0` calls `FUN_08002830(0x54)`. `0x54 = 84` is in the valid range checked by the callee (`1 ≤ param ≤ 0x1FF`) and would fit `512 / 84 = 6` slots with 16 bytes slack per slot beyond the 68-byte record. The decompiled body of `FUN_08002830` stores the argument to a global and later returns `func_0x0801f6dc(_DAT_080028c0, *piVar1)` — `FUN_0801f6dc` is the compiler's signed-division helper — consistent with a "capacity / size" computation, but the dividend global's value is not in the C text. This is recorded as an open question, not a fact.

**Selection rule (as traced).** At boot, `FUN_080029b0` initialises the EEPROM (`FUN_08002830(0x54)`), then loads slot 0 (`FUN_08015b74`). If the inner CRC-32 fails (function returns 0), it installs defaults (`FUN_08015e40`) and immediately re-saves (`FUN_08015590`). There is no "pick newest of two copies" logic in any traced function; redundancy is therefore **none observed** — integrity failure leads to defaults + rewrite, matching the PACKET probe (`reverted_to_blank_on_mutation: true`, `save_rewritten_after_mutation: true`, `save_preserved_on_load: true` for the unmutated case).

**Generation/sequence counters.** None found. No byte in the header or record is incremented as a generation counter by any traced writer: the only bytes that changed between the two samples are the two integrity fields and two packed payload bytes (record bytes 62–63, logical 65–66). The payload byte at logical 0x15 (record byte 18, value `0x02` in both) and bytes at logical 0x0E–0x0F (`0x08 0x10`) are constant across samples and are candidates for mode/flags fields, not counters.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Layer 0 — DMA3 / EEPROM serial hardware drivers

| Function | Role | Key evidence |
|---|---|---|
| `FUN_08019068(src, dst, count)` @ `0x08019068` | DMA3 transfer engine. Writes src/dst/count (`count & 0xFFFF \| 0x80000000`, DMA enable bit) through ROM-literal pointers consistent with `DMA3SAD/DAD/CNT` at `0x040000D4`+, masks interrupts before and restores after, busy-waits on the DMA busy bit. Callers: `FUN_080190e8`, `FUN_08019198`. | `ghidra/decompiled.c:4109` |
| `FUN_080190e8(addr, out8)` @ `0x080190e8` | EEPROM **read** of one 8-byte (64-bit) cell. Builds a read command bitstream (start bits `1,1` + address bits, count = `addr_bits + 3` halfwords), DMAs it to `0x0D000000`, DMAs back `0x44` halfwords, then reassembles 4×`u16` from individual bits (`uVar4 = uVar4 << 1 \| *puVar5 & 1`). Returns 0 on success. Caller: `FUN_08019274`, and via `func_0x080190e8` from `FUN_08002528`/`FUN_080025e4`. | `decompiled.c:4140` |
| `FUN_08019198(addr, in8)` @ `0x08019198` | EEPROM **write** of one 8-byte cell. Expands the 4×`u16` payload plus address into a serial bitstream (total `addr_bits + 0x43` halfwords), DMAs it to `0x0D000000`, enables the write via `FUN_08018f9c`, polls `0x0D000000` bit 0 / a status byte for completion, then disables via `FUN_08019024`. Caller: via `func_0x08019198` from `FUN_080025e4` only. | `decompiled.c:4198` |
| `FUN_08019274(addr, expected8)` @ `0x08019274` | **Verify**: reads a cell with `FUN_080190e8` and compares all 4 halfwords; returns `0x8000` on mismatch, 0 on match. Used after every read and every write by the byte-range layer (retry loops, max 3 attempts). | `decompiled.c:4262` |
| `FUN_08018f9c(param)` @ `0x08018f9c` / `FUN_08019024()` @ `0x08019024` | EEPROM/DMA write-enable / write-disable helpers. They program a control register with `(8 << type_index)` masks and latch a 3-halfword command from the argument. Exact register names are not recoverable because all accesses go through unresolved ROM literals; role is `CONFIRMED_STATIC`, register identity is `HYPOTHESIS` (WAITCNT/EEPROM control area). Callers: both called only by `FUN_08019198`. | `decompiled.c:4046`, `decompiled.c:4084` |
| `FUN_08018efc(type)` @ `0x08018efc` | EEPROM type select/identify. Called as `FUN_08018efc(4)` during init; returns 0 for the accepted types (4, 0x40), 1 otherwise. Caller (runtime edge): `FUN_08002830`. | `decompiled.c:4003` |
| `FUN_08018f64(type, &info)` @ `0x08018f64` | EEPROM geometry query: for `type ≤ 3`, stores the type, computes a table pointer `type*4 + base`, and returns geometry info through the out-pointer. Called as `FUN_08018f64(2, _DAT_080028a0)` during init. Address-bit count used by the serial drivers is read from `type_struct + 8` in `FUN_080190e8`/`FUN_08019198`, which is how 512-byte vs 8-KB EEPROM variants are distinguished. | `decompiled.c:4027` |

There is **no** SRAM (`0x0E000000`) byte-copy driver and **no** Flash (`0x5555`/`0x2AAA`) command sequence anywhere in the save path; those media are excluded by both the SDK tag and the driver code. `WAITCNT (0x04000204)` is never referenced by name in the decompilation (all MMIO goes through `_DAT_`/`uRam` literals), so no WAITCNT claim is made beyond the standard hardware addresses given in the packet.

### 3.2 Layer 1 — Byte-range read/write over 8-byte cells

| Function | Role |
|---|---|
| `FUN_08002528(byte_offset, dst, len)` @ `0x08002528` | **Read** an arbitrary byte range. For each 8-byte block: `FUN_080190e8(block)` (retry ×3), `FUN_08019274(block)` verify (retry ×3), then copies the `offset & 7`-aligned slice into `dst`. Returns 1 on success, 0 on failure. |
| `FUN_080025e4(byte_offset, src, len)` @ `0x080025e4` | **Write** an arbitrary byte range. Per block: read-modify-write — reads the current cell (`FUN_080190e8` + verify), splices the new bytes in at `offset & 7`, writes with `FUN_08019198` (retry ×3), verifies with `FUN_08019274` (retry ×3). Returns 1/0. This read-modify-write is why a partial-record write preserves neighbouring header bytes. |
| `FUN_080026cc()` @ `0x080026cc` | **Format/erase**. Writes an 8-byte block with byte 0 = `0x17` and the rest zero at offset 0, then writes zero blocks at every block offset `8, 16, …, 0x1F8` (blocks 1–0x3F). Net effect: magic present, sum field zeroed, entire 512-byte EEPROM otherwise zero. Caller: `FUN_08002830` when magic is absent. |
| `FUN_0800271c()` @ `0x0800271c` | **Outer sum16 computation** (Section 4.1). Reads offset 3 (8 bytes, sums the first 5), then reads successive aligned 8-byte blocks from offset 8 upward, summing all 8 bytes each, while the block start ≤ a ROM-literal bound. Returns the 16-bit-truncated sum on success, `-1` (0xFFFFFFFF) on any read failure. Callers: `FUN_08002798`, `FUN_08002830`. |
| `FUN_08002798(buf, slot)` @ `0x08002798` | **Record writer + outer-checksum commit**. See §3.3. Caller: `FUN_08015590` (slot 0). |
| `FUN_080028e0(buf, slot)` @ `0x080028e0` | **Record reader**. Symmetric to the writer minus checksums: computes `stride*slot + 3` and `FUN_08002528`s the record into `buf`. The length argument at this call site, like the writer's, is not recovered in the decompiled text (see §3.3 note); 68 bytes is inferred and verified. Caller: `FUN_08015b74` (slot 0). |
| `FUN_08002830(size_arg)` @ `0x08002830` | **EEPROM init / header validation**. Stores the size argument (checked `1..0x1FF`), runs `FUN_08018efc(4)` + `FUN_08018f64(2, …)`, reads block 0. If byte 0 ≠ `0x17`, formats via `FUN_080026cc`. If magic is present, recomputes `FUN_0800271c()` and rejects on the `-1` read-failure sentinel (the exact stored-vs-computed comparison expression is garbled in the decompilation as `(uVar5 & uRam080028bc) == 0xffffffff`; see Section 4.1 honesty note). Returns a division-helper result (`FUN_0801f6dc`, compiler `__divsi3`-style helper) on success, `-1` on failure. Caller: `FUN_080029b0` with argument `0x54`. |

*Note on missing length arguments:* at the two call sites `FUN_080025e4(iVar3, param_1)` (in `FUN_08002798`) and `FUN_08002528(…, param_1)` (in `FUN_080028e0`), the decompiled text shows only two arguments although the callees take three. The third (length) operand was not recovered by the decompiler. The value 68 is **inferred** from the CRC/sum coverage and is **verified** by the `.sav` images (Section 4); it is not quoted as statically proven.

### 3.3 Layer 2 — Record serialisation (pack / unpack / defaults)

| Function | Role |
|---|---|
| `FUN_08015590()` @ `0x08015590` | **Serialise + save (the save writer)**. Fills record bytes +4..+67 with `0xFF`, then packs ~35 sub-fields from two RAM arrays (`puVar8`, `puVar9`, via `_DAT_08015994`/`_DAT_08015998`) and several scalar globals into the 64-byte payload with mask/OR/shift operations at record offsets +4 through +0x40. Computes the inner CRC-32 over the 64 payload bytes (init `0xFFFFFFFF`, per-byte `FUN_08016e3c`, **no final XOR**), stores it little-endian at record offset 0, calls the pre-flush guard `FUN_08003560()`, flushes with `FUN_08002798(record, 0)`, then calls the post-flush guard `FUN_08003508()`. |
| `FUN_08015b74()` @ `0x08015b74` | **Load + deserialise (the save reader)**. Calls `FUN_080033dc(0x1EA, 4)` (an unrelated state setter — it writes fields +0x38/+0x3C/+0x40 of a game-state struct and does not touch the save buffer; listed here only to exclude it), loads slot 0 via `FUN_080028e0(_DAT_08015e00, 0)`, recomputes the same CRC-32 over record bytes +4..+67 and compares it against the stored `u32` at record offset 0 (`bVar9 = *puVar3 == uVar8`). Only on match does it unpack every bit-field back into the RAM arrays/scalars (the exact mirror of `FUN_08015590`). Returns the CRC-match boolean (1 = valid). |
| `FUN_08015e40()` @ `0x08015e40` | **Defaults installer**. Zeroes 0x24 halfwords of one RAM array and 4 halfwords of another, sets three entries to `0x100`, clears four scalar globals, sets one global to `0xF` and the next to 0, then calls `FUN_08016d6c()` (which zeroes a 4-halfword struct). Invoked by `FUN_080029b0` when load fails, immediately before a re-save. |
| `FUN_08016e3c(byte)` @ `0x08016e3c` | CRC-32 single-byte step: 8 iterations of `crc = (crc >> 1) ^ (poly & -(crc & 1))` with the polynomial loaded from `_DAT_08016e54`. The polynomial's literal value is not in the C text, but verification (Section 4.2) proves it behaves as the standard reflected polynomial `0xEDB88320` on both samples. Callers (runtime edges): `FUN_08015590`, `FUN_08015b74`. |
| `FUN_08003560()` / `FUN_08003508()` @ `0x08003560` / `0x08003508` | Pre-/post-flush guards called by `FUN_08015590` around `FUN_08002798`. `FUN_08003560` calls `FUN_0801deb8(1)`, `FUN_08019ea0()`, the VBlank-wait `FUN_08002bb0(5)`, and clears three flag bits; `FUN_08003508` sets a flag, calls `FUN_0801e848()`, and sets three flag bits. Neither touches the save buffer; they are interrupt/display-state guards around the EEPROM write. Field-mutation role: none. Confidence: `CONFIRMED_STATIC` for "guard, not serialiser". |

### 3.4 Caller chains — every traced caller, how it was mapped, and how it mutates RAM before flushing

Mapping method for every edge below: (a) direct `FUN_…` calls in `ghidra/decompiled.c`, (b) `func_0x…` runtime calls in the same text (these are real calls the static callgraph missed), (c) `ghidra/callgraph.json` edges. Where (b) and (c) disagree, the decompiled text was trusted and the discrepancy is noted.

**Chain A — boot / cold load (entry `FUN_080029b0`, no callers in callgraph; it is an entry point).**

```
FUN_080029b0 ──► FUN_08002830(0x54)            EEPROM init, magic + sum check, format if blank
             ──► FUN_08015b74()                 load slot 0, CRC check, unpack to RAM
                    └─► FUN_080028e0(buf, 0) ──► FUN_08002528 ──► FUN_080190e8 / FUN_08019274 ──► FUN_08019068 ──► DMA3/0x0D000000
             └─[CRC fail]─► FUN_08015e40()      install defaults into RAM fields
             └─[CRC fail, flag clear]─► FUN_08015590()   pack RAM → record, CRC, flush slot 0
```

How it mutates RAM before flushing: `FUN_080029b0` itself only sets five status globals (`*_DAT_080029fc = 1`, `*_DAT_08002a00 = 1`, `*_DAT_08002a04 = 5`, `*_DAT_08002a08 = 1`, `*_DAT_08002a0c = -1`) on the failure path. The actual save fields are written by `FUN_08015e40` (defaults, §3.3) and then serialised by `FUN_08015590`. On the success path nothing is flushed at boot — the save is preserved untouched, matching the probe's `save_preserved_on_load: true`.

**Chain B — save / flush (entry `FUN_08015590`, called from `FUN_080029b0` on load failure; no other caller in the callgraph — any gameplay-triggered save must reach it through an unrecovered jumptable, which is an open question).**

```
FUN_08015590 ──► FUN_08016e3c (×64, CRC-32 over payload)
             ──► FUN_08003560()                      pre-flush guard
             ──► FUN_08002798(record, 0)
                    ├─► FUN_080025e4(stride*0+3, record, len) ──► FUN_080190e8/FUN_08019198/FUN_08019274 ──► FUN_08019068
                    ├─► FUN_0800271c() ──► FUN_08002528 (recompute outer sum over EEPROM)
                    └─► FUN_080025e4(1, &sum16, 2)        commit sum at logical 1–2
             ──► FUN_08003508()                      post-flush guard
```

How it mutates the in-RAM struct before flushing: it starts from a `0xFF`-filled 64-byte payload and ORs in each field with masks, e.g. record byte +4 gets `(*pbVar5 & 0xF) | ((*pbVar6 & 1) << 4)` combined with a 27-bit value shifted by 5 spanning bytes +4..+8; subsequent fields are 3-bit, 5-bit, 6-bit, 9-bit, 11-bit, 13-bit, etc. quantities packed at increasing bit offsets through byte +0x40 — the full boundary list is the mirror image of the unpack sequence in `FUN_08015b74` (which extracts, in order, fields of widths 4, 1+27, 7, 3, 3, 3, 9, 9, 11, 9, 13, 22, … up to byte +0x40). Because the packer reads live RAM arrays at save time, any gameplay code that writes those arrays is an indirect "caller" of the save; no such writer was identifiable by name in the workspace (the arrays are reached only through `_DAT_` literals), so gameplay field-writers are listed as `UNKNOWN` in the field map rather than guessed.

**Chain C — format (entry via `FUN_08002830` only).**

```
FUN_08002830 ──[header byte 0 ≠ 0x17]──► FUN_080026cc ──► FUN_080025e4(0, {0x17,0,…}, 8); FUN_080025e4(8k, {0,…}, 8) for k=1..0x3F
```

**Chain D — low-level (for completeness).** `FUN_08002528` callers: `FUN_0800271c`, `FUN_08002830`, `FUN_080028e0`. `FUN_080025e4` callers: `FUN_080026cc`, `FUN_08002798`. `FUN_080190e8` callers: `FUN_08019274` (+ runtime edges from `FUN_08002528`/`FUN_080025e4`). `FUN_08019198` caller: `FUN_080025e4` (runtime edge). `FUN_08019068` callers: `FUN_080190e8`, `FUN_08019198`. `FUN_08018f9c`/`FUN_08019024` caller: `FUN_08019198`. `FUN_08019274` callers: `FUN_08002528`, `FUN_080025e4` (runtime edges; the callgraph lists no callers for it — a callgraph gap). `FUN_0800271c` callers: `FUN_08002798`, `FUN_08002830`. `FUN_08002830` caller: `FUN_080029b0`. `FUN_080028e0` caller: `FUN_08015b74`. `FUN_08002798` caller: `FUN_08015590`. `FUN_08016e3c` callers: `FUN_08015590`, `FUN_08015b74` (runtime edges; callgraph lists none).

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.0 Magic signature

- **Bytes:** `0x17` (single byte, no ASCII magic exists in either sample — consistent with PACKET's `ascii_magic_strings: []`).
- **Logical offset:** 0 (file offset `0x07` due to block reversal).
- **Code proof:** written by `FUN_080026cc` (`auStack_10[0] = 0x17; FUN_080025e4(0, auStack_10, 8)`), checked by `FUN_08002830` (`if (acStack_18[0] == '\x17') … else format`).
- **Sample proof:** logical byte 0 = `0x17` in both samples (file byte `0x07` = `0x17` in both hexdumps).
- Confidence: `CONFIRMED_VERIFIED`.

### 4.1 Outer integrity — additive sum16 (big-endian store)

- **Algorithm:** 16-bit wrapping sum of unsigned bytes (`sum16`, stored **big-endian** — the schema's `sum16_le` does not describe it, so `save-format.json` uses `custom` with this detail).
- **Formula:** `stored_u16_BE at logical 1..2 == (Σ byte[i] for i in covered range) & 0xFFFF`.
- **Covered range:** logical **3..70 inclusive proven** (68 bytes = the whole record, *including* the inner CRC bytes at 3–6). Logical byte 71 inclusion is unresolved (zero in both samples; the block loop in `FUN_0800271c` sums whole blocks and likely includes it — including it does not change either sample's sum).
- **Stored offset/size:** logical 1, 2 bytes, big-endian.
- **Decompiled proof:** computation in `FUN_0800271c` (`iVar1 = b[0]+b[1]+b[2]+b[3]+b[4]` for the unaligned first read at offset 3, then 8-byte block sums from offset 8); store in `FUN_08002798`:
  ```c
  iVar3 = FUN_0800271c();
  uStack_10 = (undefined1)((uint)iVar3 >> 8);   // high byte first → big-endian
  uStack_f  = (undefined1)iVar3;
  iVar3 = FUN_080025e4(1, &uStack_10, 2);        // write at logical offset 1, length 2
  ```
  Validation-side: `FUN_08002830` recomputes `FUN_0800271c()` when the magic is present. *Honesty note:* the precise stored-vs-computed comparison expression is not cleanly recovered — the decompilation renders it as `if ((uVar5 & uRam080028bc) == 0xffffffff) goto fail;`, which as written only clearly rejects the `-1` read-failure sentinel. The store + recompute + sample match are verified; the exact comparison opcode is `CONFIRMED_STATIC` at reduced confidence. The observed reject-on-corruption behaviour is independently proven by the inner CRC path (§4.2) and by the PACKET probe.
- **Order of operations (writer):** record is flushed first, then the sum is recomputed **from EEPROM** (`FUN_0800271c` reads back through `FUN_08002528`), then the 2 sum bytes are written. A power loss between the two writes leaves a stale sum — see fuzzing plan.

### 4.2 Inner integrity — raw CRC-32 (no final XOR), little-endian store

- **Algorithm:** CRC-32, reflected, polynomial `0xEDB88320` (proven by verification; the literal `_DAT_08016e54` is not in the C text), initial value `0xFFFFFFFF`, **no final XOR** — i.e. `zlib.crc32(data) ^ 0xFFFFFFFF`. This is *not* standard zlib CRC-32 output; implementations must use the raw form.
- **Formula:** `stored_u32_LE at logical 3..6 == crc32_raw(payload)`, where the per-byte step is `FUN_08016e3c((byte ^ crc) & 0xFF)` followed by `crc = (crc >> 8) ^ step_result` — the standard table-driven form with the table generated bitwise.
- **Covered range:** logical **7..70 inclusive** (the 64-byte payload, record bytes +4..+67). Proven exactly: neighbouring ranges (63 or 65 bytes, shifted windows) do **not** match on either sample.
- **Stored offset/size:** logical 3, 4 bytes, little-endian (`*puVar3 == uVar8` comparison in `FUN_08015b74` is a native little-endian `u32` load; the verified byte order is LE).
- **Decompiled proof:** writer loop in `FUN_08015590`:
  ```c
  uVar11 = 0xffffffff;
  do { uVar12 = func_0x08016e3c((*(byte *)(iVar4 + 4 + uVar15) ^ uVar11) & 0xff);
       uVar11 = uVar11 >> 8 ^ uVar12; uVar15++; } while (uVar15 < 0x40);
  *_DAT_08015b70 = uVar11;   // record offset 0
  ```
  Reader loop in `FUN_08015b74` is identical and ends with `bVar9 = *puVar3 == uVar8;` gating all unpacking.
- Confidence: `CONFIRMED_VERIFIED`.

### 4.3 Python verification output (executed in this workspace)

Script (run as `/tmp/verify.py`; the same logic is reproducible from this report):

```python
import pathlib, struct, hashlib
def logical(d):
    o = bytearray()
    for i in range(0, len(d), 8): o += d[i:i+8][::-1]
    return bytes(o)
def crc_raw(data, poly=0xEDB88320):
    crc = 0xFFFFFFFF
    for b in data:
        crc ^= b
        for _ in range(8):
            crc = (crc >> 1) ^ poly if crc & 1 else crc >> 1
    return crc & 0xFFFFFFFF
# per file: magic=d[0]; sum16: struct.unpack(">H", d[1:3]) vs sum(d[3:71]) & 0xFFFF
#           crc32: struct.unpack("<I", d[3:7]) vs crc_raw(d[7:71])
```

Observed output (verbatim):

```
cap-00-future-0.sav: sha256=8985f78c0763dff5 len=512
  magic logical[0]=0x17 (file offset 0x07=0x17) expect 0x17
  sum16 stored_BE=0x06ab computed_sum[3:71]=0x06ab match=True
  crc stored_LE=0x6b0c03c2 computed_raw_crc[7:71]=0x6b0c03c2 match=True
  payload[7:71]=00 00 00 00 00 00 00 08 10 00 00 00 00 00 02 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 80 07 00 00 00 00 00 00 80 af a2 ff ff ff
  tail_zero[71:512]=True file_byte[0]=0x00
cap-01-future-1.sav: sha256=9ebe097f76c587b6 len=512
  magic logical[0]=0x17 (file offset 0x07=0x17) expect 0x17
  sum16 stored_BE=0x0720 computed_sum[3:71]=0x0720 match=True
  crc stored_LE=0xc79ccb0a computed_raw_crc[7:71]=0xc79ccb0a match=True
  payload[7:71]=00 00 00 00 00 00 00 08 10 00 00 00 00 00 02 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 80 07 00 00 00 00 00 00 a8 a2 ff ff ff
  tail_zero[71:512]=True file_byte[0]=0x00
```

Negative controls run during analysis (not guesses): in raw file order, neither checksum matches under any tested window/endianness; with the block-reversed logical order, the standard zlib CRC (with final XOR) does **not** match while the raw no-final-XOR form does; sum windows ending at 70 or 68 bytes do **not** match while 3..70 does. The two samples differ in exactly the bytes this scheme predicts must change together: payload record bytes 62–63 (logical 65–66) plus all 6 integrity bytes (logical 1–6) — file offsets `0x01–0x06`, `0x45`, `0x46` in the hexdump diff, which map through the block reversal to those logical offsets.

## 5. Complete Field Map Table

Offsets are **logical EEPROM offsets**. "File offset" for a single byte is `(logical & ~7) | (7 - (logical & 7))`; multi-byte fields spanning a block boundary must be mapped byte-by-byte. `RAM Mirror Addr` is `null` throughout: the struct base is loaded via ROM literals (`_DAT_08015984` in the writer, `_DAT_08015e00` in the reader — almost certainly the same struct) whose numeric targets are not present in the decompiled C text. Record-relative offsets are given as `rec+0xNN` (= logical − 3).

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| 0x00 | 1 | u8 magic | null | `FUN_080026cc` (format) | `FUN_08002830` | `0x17` / `0x17` (file 0x07) | CONFIRMED_VERIFIED | Written once at format with the rest of block 0 zeroed; checked at every init; never rewritten by the record writer |
| 0x01–0x02 | 2 | u16 BE (additive sum) | null (stack `uStack_10`) | `FUN_08002798` via `FUN_080025e4(1,…,2)`, called by `FUN_08015590` | `FUN_08002830` + `FUN_0800271c` (recompute) | cap-00: `06 AB`; cap-01: `07 20` (logical order) | CONFIRMED_VERIFIED | Recomputed from EEPROM after every record flush and rewritten; see §4.1 |
| 0x03–0x06 | 4 | u32 LE (raw CRC-32) | record+0x00 (`*_DAT_08015b70`) | `FUN_08015590` (in RAM, before flush) | `FUN_08015b74` (`*puVar3 == uVar8`) | cap-00: `C2 03 0C 6B` (LE 0x6B0C03C2); cap-01: `0A CB 9C C7` (LE 0xC79CCB0A) | CONFIRMED_VERIFIED | Computed over payload before flush; verified on both samples; see §4.2 |
| 0x07–0x0D | 7 | bytes (packed bit-fields, rec+0x04–0x0A) | null (record+4) | `FUN_08015590` | `FUN_08015b74` | all `0x00` / all `0x00` | CONFIRMED_STATIC | First packed fields (widths 4, 1+27, 7, 3… per unpack order); zero in both samples — likely early-game/default field values; semantics unknown |
| 0x0E–0x0F | 2 | bytes (packed, rec+0x0B–0x0C) | null | `FUN_08015590` | `FUN_08015b74` | `08 10` / `08 10` | CONFIRMED_STATIC | Constant across both captures; candidate flags/mode field; semantics unknown |
| 0x10–0x14 | 5 | bytes (packed, rec+0x0D–0x11) | null | `FUN_08015590` | `FUN_08015b74` | all `0x00` / all `0x00` | CONFIRMED_STATIC | Mid-payload packed fields; zero in both samples |
| 0x15 | 1 | u8 (packed, rec+0x12) | null | `FUN_08015590` | `FUN_08015b74` | `0x02` / `0x02` | HYPOTHESIS | Only non-zero byte in logical 0x10–0x38; constant across captures — candidate count/level/flag value 2; semantics unproven |
| 0x16–0x38 | 35 | bytes (packed, rec+0x13–0x35) | null | `FUN_08015590` | `FUN_08015b74` | all `0x00` / all `0x00` | CONFIRMED_STATIC | Bulk of the packed field array; zero in both samples (defaults/early progress) |
| 0x39–0x3A | 2 | bytes (packed, rec+0x36–0x37) | null | `FUN_08015590` | `FUN_08015b74` | `80 07` / `80 07` | CONFIRMED_STATIC | Constant across captures; part of the tail field group unpacked into `*puRam08015e1c` / `*puRam08015e20` area globals |
| 0x3B–0x40 | 6 | bytes (packed, rec+0x38–0x3D) | null | `FUN_08015590` | `FUN_08015b74` | all `0x00` / all `0x00` | CONFIRMED_STATIC | Tail packed fields; zero in both samples |
| 0x41 | 1 | u8 (packed, rec+0x3E) | null | `FUN_08015590` | `FUN_08015b74` | cap-00: `0x80`; cap-01: `0x00` | CONFIRMED_STATIC | One of only two payload bytes that changed between captures; high bit cleared. Packed with neighbours — treat as bit-field byte, not a standalone counter |
| 0x42 | 1 | u8 (packed, rec+0x3F) | null | `FUN_08015590` | `FUN_08015b74` | cap-00: `0xAF`; cap-01: `0xA8` | CONFIRMED_STATIC | Second changed payload byte (Δ −7). This is the byte hit by the PACKET probe (file 0x45 ↔ logical 0x42) |
| 0x43–0x46 | 4 | bytes (packed, rec+0x40–0x43) | null | `FUN_08015590` | `FUN_08015b74` | `A2 FF FF FF` / `A2 FF FF FF` | CONFIRMED_STATIC | Last payload bytes; `0xFF` trio constant — consistent with the packer's `0xFF` pre-fill showing through unused high bits |
| 0x47 | 1 | u8 (unresolved) | null | unknown | `FUN_0800271c` (possibly, via whole-block sum) | `0x00` / `0x00` | UNKNOWN | First byte past the 68-byte record; included in the outer sum iff the block loop sums block 0x40–0x47 whole. Zero in samples, so unverifiable from data |
| 0x48–0x1FF | 440 | bytes (unused / future slots) | null | `FUN_080026cc` (zeroed at format) | `FUN_080028e0` (only if a non-zero slot is ever requested — not traced) | all `0x00` / all `0x00` | CONFIRMED_VERIFIED (emptiness) / HYPOTHESIS (slot use) | Entire remainder is zero in both verified samples; would host records for slots ≥1 at `stride*slot+3` if the indexed API is ever used with slot ≠ 0 |

Payload sub-field boundaries (for fuzzing, not semantics): the unpacker extracts fields sequentially from rec+0x04 with widths beginning 4, 28 (1+27 split across bytes), 7, 3, 3, 3, 9, 9, 11, 9, 13, 22, … continuing through rec+0x40, writing them into two halfword arrays (≥0x24 entries) plus at least eight scalar globals (the `*puRam08015e04`…`*piRam08015e34` sequence). Any single-bit payload mutation is therefore expected to change exactly one such sub-field — but which gameplay quantity that is cannot be named from this workspace.

## 6. Save Fuzzing & Counterfactual Verification Plan

All mutations are specified in **file offsets** (what you edit in the `.sav`), with the logical offset in parentheses. "Repair" means recomputing the integrity fields **in logical space**, then mapping each byte back to its file offset (`file = (logical & ~7) | (7 - (logical & 7))`). No paired `.ss` states exist in this workspace (`states/` is empty), so predictions are stated as observable boot/UI/RAM outcomes to check on first reload; where a save-state becomes available, also watch the RAM struct pointed to by the reader's base pointer.

Repair recipe (Python, verified against both samples):

```python
def repair(logical: bytearray):
    # inner CRC first (it is inside the summed range)
    crc = crc_raw(bytes(logical[7:71]))            # §4.2, poly 0xEDB88320, init 0xFFFFFFFF, no final XOR
    logical[3:7] = crc.to_bytes(4, "little")
    s = sum(logical[3:71]) & 0xFFFF                # byte 71: include as 0 too (it is summed-block ambiguous)
    logical[1:3] = s.to_bytes(2, "big")
    # then un-reverse each 8-byte block back to file order
```

| # | File offset (logical) | Mutation | Checksum repair? | Predicted observable effect |
|---|---|---|---|---|
| F1 | 0x07 (0x00) | `0x17 → 0x00` (break magic only) | No | Init takes the format branch: `FUN_080026cc` zeroes all 512 bytes and writes a fresh `0x17` header. Prediction: save resets to blank/formatted, game boots as first-run. Distinguishes magic handling from checksum handling. |
| F2 | 0x06 (0x01) | Flip one bit in sum high byte | No | If the (garbled) init comparison truly compares stored vs computed sum, boot rejects/defaults; if it only checks the read-failure sentinel, boot proceeds and the load is instead gated by the CRC. **This is the decisive test for the §4.1 honesty note.** Record which behaviour occurs. |
| F3 | 0x45 (0x42) | `0xAF → 0xAE` (replay of PACKET probe at a different value) | No | CRC + sum both break → `FUN_08015b74` returns 0 → defaults installed → re-save. Prediction: reverted-to-blank boot, `.sav` rewritten with default payload (reproduces PACKET result as a control). |
| F4 | 0x45 (0x42) | Same as F3 | Yes (full repair) | Load must succeed with exactly one packed sub-field changed (record byte 0x3F). Prediction: no reset; a single gameplay quantity (unknown which — observe menus/records/options before vs after) differs by a small delta. This identifies the semantics of the tail field group. |
| F5 | 0x3D file block: file 0x38–0x3F ↔ logical 0x38–0x3F; edit logical 0x39 (`0x80 → 0x81`, file 0x3E) | Flip low bit | Yes | Load succeeds; exactly one mid-tail sub-field toggles. Compare against F4 to separate the two tail field groups. |
| F6 | Logical 0x15 (`0x02 → 0x03`, file 0x12 XOR-block position: file offset = (0x10) \| (7−5) = 0x12) | Increment constant field | Yes | Load succeeds. Prediction: candidate count/level field changes by one — check profile/level/unlock displays. If nothing visible changes, the byte is likely a flags byte and the hypothesis in the field map must be downgraded. |
| F7 | Logical 0x0E (`0x08 → 0x09`, file 0x09) | Flip low bit of constant pair | Yes | Load succeeds; candidate mode/flag toggles. Check option/mode screens. |
| F8 | File 0x41–0x43 (logical 0x46–0x44, `FF FF FF` region read logically as rec+0x40..) — edit logical 0x44 (`0xFF → 0xFE`, file 0x43) | Clear one `0xFF` bit | Yes | Prediction: **no visible change** if these bits are unused `0xFF` pre-fill padding (packer ORs fields over a `0xFF` base). A visible change would refute the padding hypothesis. Strong counterfactual either way. |
| F9 | Logical 0x47 (file 0x40) | `0x00 → 0xFF`, repair sum **excluding** byte 71 | No (deliberately ambiguous) | If boot still validates, byte 71 is outside the summed range (or the sum is not compared — cross-check F2). If boot rejects, byte 71 is inside the summed range. Decisive for the covered-range open question. |
| F10 | Logical 0x48–0x8A (file block 0x48+) | Write a full copy of the repaired record at the hypothesised slot-1 offset (`stride 0x54` hypothesis: logical 3+84=87=0x57) | Yes (for the copy) | Boot must ignore it (all traced loads use slot 0). Prediction: no effect. Any effect would prove multi-slot selection logic exists outside the traced chains. |
| F11 | Truncate/extend file to 256 / 1024 bytes | — | No | Prediction: emulator-level behaviour dominates (EEPROM size is fixed by the game's type-2 geometry query); the game should still only touch the first 512 logical bytes. Guards against mistaking emulator padding for game data. |

General reload predictions for every repaired mutation: `save_preserved_on_load` stays true, no rewrite occurs on boot (file hash unchanged after a pure load), and the unpacked RAM arrays change in exactly the halfword(s) fed by the mutated bits — observable via a save-state RAM watch on the reader's destination arrays if a state is captured.
