> **[← Back to All-Star Baseball 2004](All-Star-Baseball-2004-AA3E)** · **[Save Data Index](Save-Data)** · Release Key: `AA3E-r0-8f637c204f2aec1f` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/all-star-baseball-2004-aa3e/all-star-baseball-2004-aa3e.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/all-star-baseball-2004-aa3e/save-format.json) (`gbakit-save-research/1`).

# GBA Clean-Room Save Format Report — All-Star Baseball 2004 (USA) (Beta 2)

- Release key: `AA3E-r0-8f637c204f2aec1f`
- Game code / header family: `AA3E` / `AA3`
- ROM SHA-256: `8f637c204f2aec1fd3285c083865b6266a32288b19a6fe21f560bff8e222346d`
- Engine / SDK community: `comm-009`
- Method: clean-room analysis of workspace files only (`saves/*.sav`, `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c` — 364 trace-guided functions, `ghidra/callgraph.json`, `ghidra/save_related_functions.c`) plus Python byte-level verification against the real `.sav` binaries. No third-party game-specific sources were used.

---

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

### Proven (code + `.sav` bytes agree)

- The save image is a 32,768-byte SRAM image containing **11 contiguous chunks** that tile offsets `0x0000..0x7F4F` with no gaps and no overlap. Every chunk has a 12-byte header `{magic[4], u16 version/flag, u16 block_size, u16 block_count, u16 checksum}` followed by `block_size * block_count` payload bytes.
- The per-chunk integrity algorithm is a **16-bit byte-sum over the payload only**, implemented in `FUN_0802eae0` (`0x0802eae0`) and stored little-endian at header offset `+10`. Python re-implementation matches the stored value for **all 11 chunks in both samples (22/22)** — including the non-trivial checksums `LINE=0x9586`, `SEAS=0x05C9`, `OPTS=0x0200`, `CARD=0x003F`, `WSLU=0x000E`.
- The low-level SRAM driver, chunk verifier, chunk writer, single-record reader, and single-record writer were all located in the decompilation and cross-checked against the on-disk layout (Section 3, Section 4).
- Boot behaviour matches the packet probe: on load every chunk is verified; a chunk that fails magic/shape/checksum validation is **rewritten from RAM** (`FUN_0802ea38` → `FUN_0802eb00` / `FUN_0802ec10`). This is the mechanism behind "reverted to blank / save rewritten after mutation".

### Static-only (code seen, bytes cannot confirm)

- Descriptor-table semantics beyond the file-visible fields: each of the 11 ROM descriptors is 20 bytes (`5 × u32`); fields `+0/+4/+8/+12` are visible in the file headers, but field `+16` (RAM record stride used by the writer via `func_0x08044018`) and all RAM mirror base addresses are referenced only through unresolved `_DAT_` literal-pool symbols in the trace-guided decompilation. No concrete `0x02xxxxxx`/`0x03xxxxxx` mirror address can be stated honestly.
- The two pre-extracted "MMIO seed" functions in `ghidra/save_related_functions.c` (`0x080440e8`, `0x08044230`) are **signed/unsigned divide/modulo runtime helpers, not save code**. The seed heuristic produced false positives; the real save stack sits at `0x0802e8xx–0x0802efxx` + `0x080435xx–0x080436xx` and was found by tracing byte-loop/checksum shapes and textual `func_0x…` call sites, not by the seed file.

### Open / unresolved (stated plainly)

- The byte at **`0x7FFC`** (`0x60` in `cap-00-future-0.sav`, `0xE0` in `cap-01-retained-3.sav`) is **not explained**. It lies outside the chunk area (chunks end at `0x7F50`), the chunk areas of both files are byte-identical (same SHA-256 prefix), and no traced function reads or writes that offset. It therefore **cannot be a deterministic checksum over the chunk content** (identical content would give an identical value). The two values differ only in bit 7 (`0x60` vs `0xE0`; low 7 bits `0x60` in both), which suggests a toggled flag/generation bit on a base value, SRAM residue, or a check value salted by state outside the image — all hypotheses, none proven. The packet probe reports that mutating `0x7FFC` reverted the game to blank; that observation is **not reproduced by any code path visible in this workspace** and is flagged as an open question in Section 6 rather than silently absorbed into a checksum claim.
- Only two `.sav` samples exist and both are the same blank/default state (all statistic tables are zero). Field *semantics* inside the `LINE`/`SEAS`/`WSLU`/`CARD` blobs (schedule grids, ID ramps, charset tables) are therefore labelled `HYPOTHESIS`/`UNKNOWN`, not confirmed gameplay meanings.
- `ghidra/decompiled.c` is a trace-guided subset (364 functions), not the full ROM. Gameplay-time writers beyond the traced boot/record paths may exist outside the trace; absence of a caller in this corpus is not proof of absence in the ROM.

---

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | SRAM 256K (`sram`) | Packet metadata `SRAM 256K`; byte-wide copy driver `FUN_080435b4` with WAITCNT setup (Section 3); 32 KiB image size |
| Total size | 32,768 bytes (`0x8000`) | Both `.sav` files are exactly 32,768 bytes |
| SDK save tags in ROM | none detected | Packet metadata |
| Fill / erased byte | `0x00` dominant in chunk area; `0xFF` in the unused tail `0x7F50..0x7FFF` | Byte census: `0x00` ×27,546, `0xFF` ×1,003, `0x01` ×424 in `cap-00-future-0.sav`; tail is 175×`0xFF` + 1 exceptional byte |
| Chunk area | `0x0000..0x7F4F` (32,592 bytes, 11 chunks, contiguous) | Header walk (Section 4 verification output) |
| Unused tail | `0x7F50..0x7FFF` (176 bytes), nominally `0xFF` | Hexdump; no traced reader/writer |
| Exceptional tail byte | `0x7FFC` = `0x60` / `0xE0` (sample-dependent) | `cmp -l` single-byte diff; Section 4 |

### Slots, copies, mirroring, generation counters

- **There are no save slots and no mirrored/backup copies.** The image is a single linear sequence of 11 named chunks. No duplicate chunk, no A/B bank, and no per-slot header exists anywhere in the 32 KiB.
- **There is no generation/sequence counter inside the chunk area.** Headers contain magic, version/flag, block size, block count, and payload checksum only (Section 5). Nothing increments between the two samples inside `0x0000..0x7F4F` (the chunk areas are byte-identical).
- **Selection rule:** there is nothing to select. At boot, `FUN_0802ea38` walks all 11 descriptors in order, computes each chunk's SRAM offset by accumulation (`offset[0]=0; offset[n+1]=offset[n]+12+block_size*block_count`), verifies each chunk independently, and rewrites **only the failing chunk** from RAM (`FUN_0802ec10`). Validity is therefore per-chunk, not per-image: corrupting one chunk costs that chunk, not the whole save — with the caveat that the packet's cold-reload probe mutated the out-of-area byte `0x7FFC` and still observed a blank revert, which this per-chunk model does not explain (open question Q1, Section 6).
- **Redundancy** is limited to (a) the per-chunk checksum, (b) write-with-verify (up to 3 attempts, `FUN_08043688`), and (c) boot-time rewrite-from-RAM of invalid chunks. There is no second copy to fall back to; "recovery" means resetting the chunk to whatever the RAM image currently holds (defaults at boot).

### Chunk geometry (file order = SRAM offset order)

| # | Magic | Offset | Header | Block size | Count | Payload bytes | Total span |
|---|---|---|---|---|---|---|---|
| 0 | `STAT` | `0x0000` | 12 B | 4 | 1 | 4 | 16 |
| 1 | `BATT` | `0x0010` | 12 B | 16 | 775 | 12,400 | 12,412 |
| 2 | `PITC` | `0x308C` | 12 B | 16 | 400 | 6,400 | 6,412 |
| 3 | `WBAT` | `0x4998` | 12 B | 16 | 50 | 800 | 812 |
| 4 | `WPIT` | `0x4CC4` | 12 B | 16 | 50 | 800 | 812 |
| 5 | `WSLU` | `0x4FF0` | 12 B | 500 | 1 | 500 | 512 |
| 6 | `LINE` | `0x51F0` | 12 B | 8,256 | 1 | 8,256 | 8,268 |
| 7 | `SEAS` | `0x723C` | 12 B | 2,736 | 1 | 2,736 | 2,748 |
| 8 | `SERI` | `0x7CF8` | 12 B | 152 | 1 | 152 | 164 |
| 9 | `CARD` | `0x7D9C` | 12 B | 400 | 1 | 400 | 412 |
| 10 | `OPTS` | `0x7F38` | 12 B | 12 | 1 | 12 | 24 |

End of chunk area: `0x7F50`. Two chunk shapes exist: **tables** (version/flag `0`, 16-byte records, count = roster size: `BATT` 775, `PITC` 400, `WBAT`/`WPIT` 50) and **blobs** (version/flag `1`, one block whose size is the whole payload: `STAT`, `WSLU`, `LINE`, `SEAS`, `SERI`, `CARD`, `OPTS`). The version/flag field correlates perfectly with this split in both samples; whether it means "version", "kind", or something else is `CONFIRMED_STATIC` as a descriptor-matched field with `UNKNOWN` semantics.

---

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.0 How functions were mapped (method)

1. The `ghidra/save_related_functions.c` seeds (`0x080440e8`, `0x08044230`) were inspected first and **rejected**: both are shift/subtract division helpers (signed modulo / unsigned division runtime), with no memory I/O. Treating them as save code would have been a false lead.
2. `ghidra/decompiled.c` was split into its 364 functions. Byte-loop shapes were searched (`byte *`/`undefined1 *` dereference loops with an accumulator), which surfaced `FUN_0802eae0` — a textbook byte-sum — plus `strcpy`-family false positives at `0x080438d4`/`0x08043974`/`0x08043794` (rejected: NUL-terminated string copies, no length/checksum semantics).
3. Callers of the checksum were traced textually. Ghidra emits two call spellings: `FUN_…` (resolved, present in `ghidra/callgraph.json`) and `func_0x…` (unresolved/external-style, **absent** from the callgraph's callee lists). Both spellings were searched; the callgraph was used where it has edges (`FUN_0802eae0` ← `0x0802eb00/0x0802ec10/0x0802eda0`; `FUN_0802eabc` ← five chunk functions) and textual search supplied the edges the callgraph misses (e.g. `FUN_0802ea38` → `func_0x0802eb00`, `FUN_08000f90` → `func_0x0802ece8`). Every caller chain below states which evidence type backs it.
4. The resulting chunk functions were then validated against the `.sav` bytes: their header size (`0xC`), field offsets, record arithmetic (`base + 12 + block_size * index`), and checksum seed/accumulation all reproduce the file layout exactly (Section 4). Code and bytes corroborate each other; neither was trusted alone.

### 3.1 Low-level hardware I/O driver (SRAM, byte-wide)

All SRAM traffic funnels through three functions in the `0x080435xx–0x080436xx` runtime region. No Flash command sequence (`0x5555/0x2AAA`), no EEPROM DMA3 serial bitstream, and no `0x0E000000` literal appear in the decompilation — SRAM base/bus details live behind unresolved `_DAT_` pointers, consistent with a library SRAM driver. WAITCNT (`0x04000204`) handling is visible only as `*ptr = *ptr & mask | 3` through an unresolved pointer in each entry point (setting the SRAM wait-state field to `3`); the mask/base values are `_DAT_`-hidden, so the WAITCNT claim is `CONFIRMED_STATIC` by shape, not by literal.

| Function | Role | Behaviour (from decompiled C) |
|---|---|---|
| `FUN_080435b4` (`0x080435b4`) | SRAM write core | Sets WAITCNT SRAM bits (`& mask \| 3` via `_DAT_080435ec`), then byte loop `while (len-- != -1) *dst++ = *src++;`. Byte-wide copies only — correct for GBA SRAM, which is 8-bit accessible. Callers: only `FUN_08043688` (callgraph). |
| `FUN_08043550` (`0x08043550`) | SRAM read | Sets WAITCNT the same way, copies a small halfword routine to the stack (`(end-start)*0x8000` sized trampoline, `^1` Thumb-bit address), then executes it via `func_0x08044020(src, dst, len, stack_trampoline)`. Copying the reader to RAM and executing from there is the classic SRAM-library pattern. Callers (textual): `FUN_0802eb00`, `FUN_0802ece8`, `FUN_0802eda0`, `FUN_0802eef0`. |
| `FUN_08043624` (`0x08043624`) | SRAM verify/compare | Same WAITCNT + stack-trampoline construction as the reader; returns a compare result consumed by the write wrapper (0 = match). Callers: only `FUN_08043688` (callgraph). |
| `FUN_08043688` (`0x08043688`) | Write-with-verify wrapper | `for (try=0; try<3; try++) { FUN_080435b4(src,dst,len); if (FUN_08043624(src,dst,len)==0) break; }` — writes, verifies, retries up to 3 times, returns the final verify result. Callers (textual): `FUN_0802ec10`, `FUN_0802eef0`. |

BIOS helpers nearby confirm the runtime context but are not save I/O: `FUN_080434d4` is `software_interrupt(0xB)` (CpuSet/memcpy SWI), `FUN_08043508` is SWI `0x05`, `FUN_080434e0` is SWI `0x12`. `FUN_08030564`/`FUN_0803094c`, used by the chunk verifier, are a **heap malloc/free pair** (8-byte block headers, `(size+7)>>3` block arithmetic) — scratch allocation, not serialization.

### 3.2 Chunk-system functions (serialization / deserialization / checksum)

Descriptor table: 11 entries × 20 bytes. Entry layout inferred from all five consumers:

| Descriptor field | Meaning | Evidence |
|---|---|---|
| `+0` (`u32`) | Magic (e.g. `STAT`) | Compared to header bytes `0..3`; searched by `FUN_0802eabc` |
| `+4` (`u32`, low `u16` used) | Expected header version/flag | Written at header `+4`; verified in `FUN_0802eb00` |
| `+8` (`u32`) | Block size (record size for tables; total size for blobs) | Header `+6`; loop stride in read/write/checksum |
| `+12` (`u32`) | Block count | Header `+8`; loop trip count; record-index bound check |
| `+16` (`u32`) | RAM record stride (writer only) | `func_0x08044018(index, desc[+16])` = multiply for RAM source offset in `FUN_0802ec10`; never stored in the file |

| Function | Role | Behaviour |
|---|---|---|
| `FUN_0802eabc` (`0x0802eabc`) | Descriptor lookup | Linear search of the 11×20-byte table comparing entry `+0` to the requested magic; returns index or `0xFFFFFFFF`. Callers (callgraph): `0x0802eb00`, `0x0802ec10`, `0x0802ece8`, `0x0802eda0`, `0x0802eef0`. |
| `FUN_0802eae0` (`0x0802eae0`) | **Checksum** | `short acc=seed; while(len-->0) acc=(u16)*ptr++ + acc; return acc;` Byte-sum, 16-bit truncation each step. Callers (callgraph): `0x0802eb00`, `0x0802ec10`, `0x0802eda0`. Full proof in Section 4. |
| `FUN_0802eb00` (`0x0802eb00`) | Whole-chunk verify (deserialize-check) | Reads the 12-byte header with `FUN_08043550`; requires magic, version/flag (`desc+4`), block size (`desc+8`), and count (`desc+12`) to all match the descriptor. Then reads each block into a malloc'd scratch buffer (`FUN_08030564`), accumulating `FUN_0802eae0` over every block, frees the scratch (`FUN_0803094c`), and returns 1 iff the accumulated sum equals header checksum `+10`. Note: data is **not** retained — this is verification only; game code fetches records on demand via `FUN_0802ece8`. |
| `FUN_0802ec10` (`0x0802ec10`) | Whole-chunk writer (serialize) | Builds the 12-byte header on the stack (magic, `desc+4`, `desc+8`, `desc+12`, checksum slot), accumulates the checksum over RAM blocks (source block `i` at `func_0x08044018(i, desc+16)` — index × RAM stride), writes each block with `FUN_08043688` (write+verify), and writes the header **last**. Writing the header last means an interrupted write leaves a stale/absent header that fails validation on next boot instead of a valid-looking corrupt chunk. |
| `FUN_0802ece8` (`0x0802ece8`) | Single-record reader | Bounds-checks `index < desc+12`, reads and validates the header (magic, block size, count), then reads one block: `FUN_08043550(sram_base + chunk_offset + 12 + block_size*index, dst)`. Returns 1 on success, 0 on header mismatch. No checksum is checked on this path — header shape only. Callers (textual): `FUN_08000f90`, `FUN_0800adb4`. |
| `FUN_0802eda0` (`0x0802eda0`) | Whole-chunk checksum recompute | Reads every block from SRAM and returns the accumulated `FUN_0802eae0` sum without comparing it. Caller (callgraph): only `FUN_0802eef0`. |
| `FUN_0802eef0` (`0x0802eef0`) | Single-record writer | Validates the header, writes one block (`sram + chunk_offset + 12 + block_size*index`) with `FUN_08043688`, then recomputes the whole-chunk checksum via `FUN_0802eda0`, patches it into the header image, and rewrites the 12-byte header. Returns 1 on success, 0 if the header didn't validate (in which case nothing is written). Callers (textual): `FUN_0800adb4`. |
| `FUN_0802ea38` (`0x0802ea38`) | Boot validate-all / repair | Computes the SRAM offset table (`offset[n+1]=offset[n]+12+size*count`, asserts total fits the SRAM size limit), then for each of the 11 magics: `if (FUN_0802eb00(magic)==0) FUN_0802ec10(magic);` — verify, and rewrite-from-RAM on failure. Caller (textual): `FUN_0802e928` (main). This is the "reverted to blank" engine. |

### 3.3 ALL traced callers and how each mutates the in-RAM save state before flushing

Only three game-side call sites touch the chunk API in the traced corpus. Each is listed with its caller chain, mapping evidence, and RAM mutation. RAM addresses are `_DAT_`-unresolved throughout, so mutations are described by buffer/field offsets, not absolute addresses — inventing `0x02…` values would be fabrication.

#### Chain A — boot validation (no RAM mutation; SRAM-only repair)

```
FUN_0802e928 (main, no callers — entry)
  └─ func_0x0802ea38()                     [textual call in FUN_0802e928]
       ├─ func_0x0802eb00(magic) ×11       [verify each chunk; textual]
       └─ func_0x0802ec10(magic) on failure [rewrite chunk from current RAM; textual]
```

- `FUN_0802e928` is the traced main function (callgraph: no callers; it calls `FUN_08000f90`, `FUN_08001098`, `FUN_0802a8cc` plus unresolved `func_0x…` targets including `func_0x0802ea38`).
- Mutation semantics: `FUN_0802ea38` itself mutates only SRAM (via the writer) and its stack offset table. If a chunk is rewritten, the bytes come from whatever the RAM record buffers hold at that moment — at boot, before any load has populated them, that means default/zero RAM. Hence a corrupted chunk reverts to blank/default content, matching the packet probe's `reverted_to_blank_on_mutation` / `save_rewritten_after_mutation`.

#### Chain B — boot config/record fetch

```
FUN_0802e928 (main)
  └─ FUN_08000f90()                        [callgraph + textual]
       ├─ func_0x0800adb4()                [textual; see Chain C]
       └─ func_0x0802ece8(magic=_DAT_08001084, index=0, dst=_DAT_08001088)  [textual]
```

- After the record read, `FUN_08000f90` unpacks the fetched record into the game struct: `struct+0x294 = (u16)(dst+4)`, `+0x298 = (u16)(dst+6)`, `+0x29C = dst[1]`, `+0x2A0 = dst[2]`, `+0x2A4 = dst[0]`, `+0x2A8 = dst[3]`, then passes `+0x294/+0x298` to `func_0x0803789c`/`func_0x08037884`. So record bytes `0..7` (two bytes, two bytes, then two `u16`s — or overlapping views thereof) seed live game state at boot.
- Which chunk? The magic is `_DAT_08001084` (unresolved literal). By elimination it must be one of the 11 magics, and the 8-byte field extraction suits a small blob (`STAT` 4-byte payload is too small for offsets up to `+6` unless the destination buffer overlaps the following RAM; `OPTS` 12-byte payload fits best). Assignment to `OPTS` is a **hypothesis** (Section 5), not a confirmation.
- Mutation semantics: this chain mutates RAM from SRAM (deserialize-on-demand). It does not flush anything itself.

#### Chain C — 64-byte default-pattern record ensure (write-then-read)

```
FUN_08000f90()
  └─ FUN_0800adb4()                        [textual from FUN_08000f90; callgraph lists it caller-less
       │                                    because the call uses the func_0x spelling]
       ├─ fill RAM buffer[0..63] = 0x01; buffer[0x3F] = 0x00
       ├─ func_0x0802eef0(magic=_DAT_0800ae18, index=0, src=buffer)   [write record + fix checksum; textual]
       └─ func_0x0802ece8(magic, index=0, dst=buffer)                 [read it back; textual]
            └─ if read-back failed: refill buffer[0..63] = 0x01 (defaults stay in RAM)
```

- This function **writes SRAM on every boot** (via `FUN_0802eef0`), independent of corruption. That alone explains the probe's `save_rewritten_after_mutation: true` without invoking the `0x7FFC` byte: a mutated image can be rewritten by routine boot traffic, not only by integrity repair.
- The 64-byte pattern (63×`0x01` + terminating `0x00`) matches the start of the `CARD` payload (63×`0x01`, byte 63 = `0x00`, rest zero) byte-for-byte. That makes `CARD` the leading candidate for `_DAT_0800ae18` — still a **hypothesis**, because the literal is unresolved and `FUN_0802eef0` writes `block_size` bytes (400 for `CARD`) from a buffer that this function only explicitly initializes for 64 bytes (the remainder would be whatever RAM already holds, zeros in a fresh boot, which also matches).

#### What is NOT in the traced corpus

- No traced caller invokes `FUN_0802ec10` (whole-chunk write) except the boot repair path, and no traced caller invokes `FUN_0802eef0` except Chain C. Season/gameplay stat flushing (e.g. updating `BATT`/`PITC` records after a game) must either reuse these same entry points from untraced code or live outside the 364-function trace. The report therefore claims these chains as **all traced callers**, not all ROM callers.

---

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signatures

Eleven 4-byte ASCII magics, each at its chunk offset, each verified in both samples and each required by code (`FUN_0802eb00`/`FUN_0802ece8`/`FUN_0802eef0` compare header `+0` against the descriptor magic):

`STAT` @`0x0000`, `BATT` @`0x0010`, `PITC` @`0x308C`, `WBAT` @`0x4998`, `WPIT` @`0x4CC4`, `WSLU` @`0x4FF0`, `LINE` @`0x51F0`, `SEAS` @`0x723C`, `SERI` @`0x7CF8`, `CARD` @`0x7D9C`, `OPTS` @`0x7F38`.

Other ASCII found in the images (`0123456789ABCDEFL`, the full printable charset at file `0x7052`, `Miscellaneous`, `Illegal`) lies **inside** the `LINE` payload (file `0x51FC..0x723B`) and is payload data — likely text/charset tables — not chunk magics. No code in the traced corpus references them as signatures.

### 4.2 Checksum algorithm (CONFIRMED_VERIFIED)

- **Algorithm:** 16-bit additive byte sum (`sum16` over payload bytes), seed `0`, no complement, no XOR, no CRC.
- **Covered range:** the chunk payload only — `block_size * block_count` bytes starting at `chunk_offset + 12`. Header bytes are excluded (including the magic and the checksum field itself).
- **Stored:** header offset `+10`, `u16_le`, 2 bytes.
- **Computation order in code:** accumulated block-by-block (`acc = FUN_0802eae0(block, block_size, acc)` per block), which is arithmetically identical to summing the concatenated payload.

Decompiled proof — `FUN_0802eae0` (`0x0802eae0`), in full:

```c
int FUN_0802eae0(byte *param_1, int param_2, short param_3)
{
  byte bVar1;
  if (0 < param_2) {
    do {
      bVar1 = *param_1;
      param_1 = param_1 + 1;
      param_3 = (ushort)bVar1 + param_3;
      param_2 = param_2 + -1;
    } while (param_2 != 0);
  }
  return (int)param_3;
}
```

Accumulation back into the `short` parameter truncates to 16 bits each iteration; the verifier compares the result against the header's `short` at `+10` (`if (sVar1 == sStack_1e)` in `FUN_0802eb00`), and the record writer recomputes it after every single-record update (`FUN_0802eef0` → `FUN_0802eda0` → header rewrite).

### 4.3 Python verification output (both real samples)

Verification script: walk headers from offset 0, parse `{magic, version, block_size, count, stored_checksum}`, recompute the byte-sum over the payload, compare. Full script was executed against both files; output:

```
== saves/cap-00-future-0.sav len=32768 sha256=8c72cd329ca86f52
  @0x0000 STAT ver=1 blk=4 cnt=1 payload=4 stored_ck=0x0000 computed=0x0000 match=True
  @0x0010 BATT ver=0 blk=16 cnt=775 payload=12400 stored_ck=0x0000 computed=0x0000 match=True
  @0x308c PITC ver=0 blk=16 cnt=400 payload=6400 stored_ck=0x0000 computed=0x0000 match=True
  @0x4998 WBAT ver=0 blk=16 cnt=50 payload=800 stored_ck=0x0000 computed=0x0000 match=True
  @0x4cc4 WPIT ver=0 blk=16 cnt=50 payload=800 stored_ck=0x0000 computed=0x0000 match=True
  @0x4ff0 WSLU ver=1 blk=500 cnt=1 payload=500 stored_ck=0x000e computed=0x000e match=True
  @0x51f0 LINE ver=1 blk=8256 cnt=1 payload=8256 stored_ck=0x9586 computed=0x9586 match=True
  @0x723c SEAS ver=1 blk=2736 cnt=1 payload=2736 stored_ck=0x05c9 computed=0x05c9 match=True
  @0x7cf8 SERI ver=1 blk=152 cnt=1 payload=152 stored_ck=0x0000 computed=0x0000 match=True
  @0x7d9c CARD ver=1 blk=400 cnt=1 payload=400 stored_ck=0x003f computed=0x003f match=True
  @0x7f38 OPTS ver=1 blk=12 cnt=1 payload=12 stored_ck=0x0200 computed=0x0200 match=True
  chunks_tiled=11 end_of_chunks=0x7f50 tail_ff=175/176 byte@0x7FFC=0x60
  chunk_area_sha256=7c86af6f8935f1a7 sum8_chunkarea=0xa4
== saves/cap-01-retained-3.sav len=32768 sha256=143799514f5275b2
  @0x0000 STAT ver=1 blk=4 cnt=1 payload=4 stored_ck=0x0000 computed=0x0000 match=True
  @0x0010 BATT ver=0 blk=16 cnt=775 payload=12400 stored_ck=0x0000 computed=0x0000 match=True
  @0x308c PITC ver=0 blk=16 cnt=400 payload=6400 stored_ck=0x0000 computed=0x0000 match=True
  @0x4998 WBAT ver=0 blk=16 cnt=50 payload=800 stored_ck=0x0000 computed=0x0000 match=True
  @0x4cc4 WPIT ver=0 blk=16 cnt=50 payload=800 stored_ck=0x0000 computed=0x0000 match=True
  @0x4ff0 WSLU ver=1 blk=500 cnt=1 payload=500 stored_ck=0x000e computed=0x000e match=True
  @0x51f0 LINE ver=1 blk=8256 cnt=1 payload=8256 stored_ck=0x9586 computed=0x9586 match=True
  @0x723c SEAS ver=1 blk=2736 cnt=1 payload=2736 stored_ck=0x05c9 computed=0x05c9 match=True
  @0x7cf8 SERI ver=1 blk=152 cnt=1 payload=152 stored_ck=0x0000 computed=0x0000 match=True
  @0x7d9c CARD ver=1 blk=400 cnt=1 payload=400 stored_ck=0x003f computed=0x003f match=True
  @0x7f38 OPTS ver=1 blk=12 cnt=1 payload=12 stored_ck=0x0200 computed=0x0200 match=True
  chunks_tiled=11 end_of_chunks=0x7f50 tail_ff=175/176 byte@0x7FFC=0xe0
  chunk_area_sha256=7c86af6f8935f1a7 sum8_chunkarea=0xa4
```

Result: **22/22 chunk checksums match** across both samples, the header walk tiles exactly 11 chunks ending at `0x7F50` in both files, and the chunk areas are byte-identical between samples (equal `chunk_area_sha256`).

Worked non-trivial examples (payload-only byte sum, mod 65536):

- `LINE`: stored `0x9586`, computed `0x9586` — match.
- `SEAS`: stored `0x05C9`, computed `0x05C9` — match.
- `OPTS`: payload `01 01 00 00 FF 00 FF 00 00 00 00 00` sums to `0x0200` — match (also proves `0xFF` payload bytes are summed as data, not treated as erased).
- `CARD`: 63 payload bytes of `0x01` sum to `0x003F` — match.
- `WSLU`: a single payload byte `0x0E` at payload `+0x103` sums to `0x000E` — match.
- Empty tables (`BATT`/`PITC`/`WBAT`/`WPIT`/`STAT`/`SERI`) sum to `0x0000` — match, but trivially (all-zero payloads); they confirm the field position, not the algorithm's strength. The algorithm rests on the five non-trivial chunks above.

### 4.4 The `0x7FFC` byte — explicitly NOT verified as a checksum

- `cmp -l` between the samples shows exactly one differing byte: file offset `0x7FFC`, `0x60` → `0xE0`.
- Both files have byte-identical chunk areas (`chunk_area_sha256` equal) and all 22 chunk checksums pass in both. Any deterministic checksum over the chunk area, the whole image (excluding its own byte), or the `0x7F50`-bounded content would be identical in both files. Tested candidates (sum8/XOR over `0..0x8000` excl. self, over `0..0x7F50`, over the `0xFF` tail, sum of chunk checksums `=0x9C` low byte) — none equals `0x60`/`0xE0`, and none can explain the variation. **Conclusion: `0x7FFC` is not a content checksum under any standard formula tested. Confidence: the negative result is verified; the byte's purpose is `UNKNOWN`.**
- The bit-7-only difference (`0x60` vs `0xE0`, shared low bits `0x60`) is consistent with a flag/generation toggle over a constant base, or with unmanaged SRAM residue retained by the emulator. The packet probe's claim that mutating this byte reverted the game to blank (`integrity_check_confirmed: true`) cannot be reproduced from the traced code — no traced function addresses `0x7FFC` — and Chain C shows the game rewrites SRAM at boot regardless. Section 6 includes a discriminating test.

---

## 5. Complete Field Map Table

Conventions: "Payload offset" is relative to the chunk payload start (`chunk_offset + 12`). `RAM Mirror Addr` is `null` everywhere — all RAM references in the decompilation are unresolved `_DAT_` symbols; stating addresses would be invention. Writers/Readers use: `W-ALL` = `FUN_0802ec10` (whole-chunk write), `W-REC` = `FUN_0802eef0` (single-record write), `R-VER` = `FUN_0802eb00` (verify), `R-REC` = `FUN_0802ece8` (single-record read), `CKSUM` = `FUN_0802eda0`/`FUN_0802eae0`. Every chunk header and payload is additionally read by `R-VER` and written by `W-ALL` on boot repair; per-row entries note only additional/specific paths.

### 5.1 Chunk headers (same 12-byte layout × 11 chunks)

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `0x0000` (`STAT` hdr) | 12 B | magic `STAT`; u16_le ver=1; u16_le blk=4; u16_le cnt=1; u16_le ck=0x0000 | null | W-ALL; W-REC hdr rewrite | R-VER, R-REC | `53 54 41 54 01 00 04 00 01 00 00 00` | CONFIRMED_VERIFIED | Header layout from `FUN_0802eb00` stack struct + file walk; ck verified §4.3 |
| `0x0010` (`BATT` hdr) | 12 B | magic `BATT`; ver=0; blk=16; cnt=775; ck=0x0000 | null | W-ALL | R-VER | `42 41 54 54 00 00 10 00 07 03 00 00` | CONFIRMED_VERIFIED | Same; table shape (ver 0, 16-B records) |
| `0x308C` (`PITC` hdr) | 12 B | magic `PITC`; ver=0; blk=16; cnt=400; ck=0x0000 | null | W-ALL | R-VER | `50 49 54 43 00 00 10 00 90 01 00 00` | CONFIRMED_VERIFIED | Same |
| `0x4998` (`WBAT` hdr) | 12 B | magic `WBAT`; ver=0; blk=16; cnt=50; ck=0x0000 | null | W-ALL | R-VER | `57 42 41 54 00 00 10 00 32 00 00 00` | CONFIRMED_VERIFIED | Same |
| `0x4CC4` (`WPIT` hdr) | 12 B | magic `WPIT`; ver=0; blk=16; cnt=50; ck=0x0000 | null | W-ALL | R-VER | `57 50 49 54 00 00 10 00 32 00 00 00` | CONFIRMED_VERIFIED | Same |
| `0x4FF0` (`WSLU` hdr) | 12 B | magic `WSLU`; ver=1; blk=500; cnt=1; ck=0x000E | null | W-ALL | R-VER | `57 53 4C 55 01 00 F4 01 01 00 0E 00` | CONFIRMED_VERIFIED | Same; ck matches single 0x0E payload byte |
| `0x51F0` (`LINE` hdr) | 12 B | magic `LINE`; ver=1; blk=8256; cnt=1; ck=0x9586 | null | W-ALL | R-VER | `4C 49 4E 45 01 00 40 20 01 00 86 95` | CONFIRMED_VERIFIED | Same; non-trivial ck match |
| `0x723C` (`SEAS` hdr) | 12 B | magic `SEAS`; ver=1; blk=2736; cnt=1; ck=0x05C9 | null | W-ALL | R-VER | `53 45 41 53 01 00 B0 0A 01 00 C9 05` | CONFIRMED_VERIFIED | Same; non-trivial ck match |
| `0x7CF8` (`SERI` hdr) | 12 B | magic `SERI`; ver=1; blk=152; cnt=1; ck=0x0000 | null | W-ALL | R-VER | `53 45 52 49 01 00 98 00 01 00 00 00` | CONFIRMED_VERIFIED | Same |
| `0x7D9C` (`CARD` hdr) | 12 B | magic `CARD`; ver=1; blk=400; cnt=1; ck=0x003F | null | W-ALL; W-REC (Chain C candidate) | R-VER; R-REC (Chain C candidate) | `43 41 52 44 01 00 90 01 01 00 3F 00` | CONFIRMED_VERIFIED (chunk); HYPOTHESIS (Chain C identity) | Header verified; Chain C link is payload-pattern match only |
| `0x7F38` (`OPTS` hdr) | 12 B | magic `OPTS`; ver=1; blk=12; cnt=1; ck=0x0200 | null | W-ALL | R-VER; R-REC (Chain B candidate) | `4F 50 54 53 01 00 0C 00 01 00 00 02` | CONFIRMED_VERIFIED (chunk); HYPOTHESIS (Chain B identity) | Header verified; Chain B link is size/field-shape match only |

Header field semantics (applies to every row above): `+0..3` magic compared in `FUN_0802eb00/0802ece8/0802eef0`; `+4` u16 compared against descriptor `+4` in `FUN_0802eb00` only (single-record paths skip it); `+6` u16 block size and `+8` u16 count compared in all three validators; `+10` u16 checksum compared only in `FUN_0802eb00`, recomputed by `FUN_0802eda0` after each `FUN_0802eef0` record write, and written last by `FUN_0802ec10`.

### 5.2 Chunk payloads and mapped sub-fields

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `0x000C` (`STAT` payload) | 4 B | bytes | null | W-ALL | R-VER | `00 00 00 00` | CONFIRMED_VERIFIED (extent); UNKNOWN (meaning) | Extent from header tiling; no traced record-path caller identifies `STAT` |
| `0x001C` (`BATT` payload, 775×16 B records) | 12,400 B | bytes (16-B records) | null | W-ALL | R-VER | all `0x00` (775 empty records) | CONFIRMED_VERIFIED (extent); UNKNOWN (record layout) | Record size/count from header+descriptor checks in code; both samples blank, so no field inside a record can be mapped |
| `0x3098` (`PITC` payload, 400×16 B records) | 6,400 B | bytes (16-B records) | null | W-ALL | R-VER | all `0x00` | CONFIRMED_VERIFIED (extent); UNKNOWN (record layout) | Same as `BATT` |
| `0x49A4` (`WBAT` payload, 50×16 B records) | 800 B | bytes (16-B records) | null | W-ALL | R-VER | all `0x00` | CONFIRMED_VERIFIED (extent); UNKNOWN (record layout) | Same |
| `0x4CD0` (`WPIT` payload, 50×16 B records) | 800 B | bytes (16-B records) | null | W-ALL | R-VER | all `0x00` | CONFIRMED_VERIFIED (extent); UNKNOWN (record layout) | Same |
| `0x4FFC` (`WSLU` payload) | 500 B | bytes | null | W-ALL | R-VER | all `0x00` except payload `+0x103` = `0x0E` (file `0x50FF`) | CONFIRMED_VERIFIED (extent+sole byte); UNKNOWN (meaning) | Sole non-zero byte is the entire checksum mass (ck=0x000E); offset `+0x103` recurs in `LINE`/`SEAS` (below) |
| `0x51FC` (`LINE` payload) | 8,256 B | bytes | null | W-ALL | R-VER | 4,320 non-zero bytes; see sub-rows | CONFIRMED_VERIFIED (extent); HYPOTHESIS (internals) | Largest blob; shares its first 2,736 bytes byte-for-byte with `SEAS` payload |
| `0x51FC+0x103` (file `0x52FF`) | 1 B | u8 | null | W-ALL | R-VER | `0x0E` | HYPOTHESIS | Same payload offset `+0x103` = `0x0E` in `WSLU`, `LINE`, `SEAS` — a common blob-internal field position (count/length?) with value 14 in this blank state |
| `0x51FC+0x449` (file `0x5645`) | ~5,9xx B region | bytes (values mostly `0x00/0x01/0x02/0x03`, plus `0x1C..0x1E`) | null | W-ALL | R-VER | dense `00 03 00 03 01…` patterns from file `0x5645` onward | HYPOTHESIS | Grid-like small-value array (schedule/results-shaped); identical prefix shared with `SEAS`; no code in trace indexes inside blobs, so no field boundary is provable |
| `0x51FC+0x1154` (file `0x6350`) | 17 B | ascii | null | W-ALL | R-VER | `0123456789ABCDEFL` | HYPOTHESIS | Charset/digit table inside `LINE`; payload data, not a signature (no code compares it) |
| `0x51FC+0x135C` (file `0x6558` area) | ~2 KB region | bytes + ascii fragments (`Illegal`, printable charset at file `0x7052`) | null | W-ALL | R-VER | mixed tables/text fragments | UNKNOWN | Present in bytes only; function unknown |
| `0x51FC+0x1Fxx` (file ~`0x70Fx..0x723B`) | ~300 B | bytes (ascending ramp + `0xFF` run) | null | W-ALL | R-VER | byte ramp `…CA CB … FE FF` then `0xFF` padding to payload end | HYPOTHESIS | Sequential-ID/default table plus `0xFF` slack inside the blob; note `0xFF` here is payload (checksummed), distinct from the erased tail |
| `0x7248` (`SEAS` payload) | 2,736 B | bytes | null | W-ALL | R-VER | 572 non-zero bytes; **byte-identical to `LINE` payload bytes `0..2735`** | CONFIRMED_VERIFIED (identity); HYPOTHESIS (meaning) | `SEAS` is exactly a prefix-length copy of the `LINE` blob's start in this blank state — either shared default template or one blob derived from the other; gameplay divergence unobservable with blank samples |
| `0x7D04` (`SERI` payload) | 152 B | bytes | null | W-ALL | R-VER | all `0x00` | CONFIRMED_VERIFIED (extent); UNKNOWN (meaning) | Blank |
| `0x7DA8` (`CARD` payload) | 400 B | bytes | null | W-ALL; W-REC (hyp.) | R-VER; R-REC (hyp.) | bytes `0..62` = `0x01`, byte `63` = `0x00`, bytes `64..399` = `0x00` | CONFIRMED_VERIFIED (bytes); HYPOTHESIS (Chain C identity) | Matches Chain C's 64-byte RAM default (`0x01`×63 + `0x00` at `+0x3F`) exactly; ck `0x003F`=63 confirms only 63 mass bytes exist |
| `0x7F44` (`OPTS` payload) | 12 B | bytes / u16_le views | null | W-ALL; W-REC (hyp.) | R-VER; R-REC (hyp.) | `01 01 00 00 FF 00 FF 00 00 00 00 00` | CONFIRMED_VERIFIED (bytes); HYPOTHESIS (fields) | ck `0x0200` = 1+1+255+255 confirms bytes; Chain B reads bytes `0..7` of some record into game struct `+0x294..+0x2A8` at boot — `OPTS` is the best-fitting candidate, unproven |
| `0x7F50` (unused tail) | 176 B | bytes (`0xFF`) | null | none traced | none traced | 175×`0xFF` + byte at `0x7FFC` | CONFIRMED_VERIFIED (bytes); UNKNOWN (purpose) | Outside every chunk; no traced access |
| `0x7FFC` (tail byte) | 1 B | u8 | null | unknown | unknown | `0x60` (cap-00) / `0xE0` (cap-01); low 7 bits `0x60` in both | UNKNOWN | Not a content checksum (§4.4); bit-7 toggle hypothesis only |

---

## 6. Save Fuzzing & Counterfactual Verification Plan

General repair rule for all payload mutations: after editing payload bytes, recompute the target chunk's checksum as `sum(payload_bytes) mod 65536` (Python: `sum(data[off+12:off+12+size]) & 0xFFFF`) and store it little-endian at `chunk_offset + 10`. Header mutations (magic/shape) must **not** be checksum-repaired when the goal is to test the validator. No `.ss` save states were provided in this workspace (`states/` is empty), so every prediction below is phrased for cold-boot reload of a mutated `.sav` (the packet's own probe method) and can be re-run verbatim if paired states become available. Predictions derive from `FUN_0802ea38` (verify-or-rewrite), `FUN_0802eb00` (verify), `FUN_0802ece8` (header-only record read), and Chain C's every-boot write.

| # | Mutation | Checksum repair? | Predicted observable effect (cold boot) | What it discriminates |
|---|---|---|---|---|
| F1 | Flip one payload byte in `BATT` record 0 (file `0x001C`), no repair | No | `BATT` fails `FUN_0802eb00`; `FUN_0802ea38` rewrites the whole `BATT` chunk from RAM. Reloaded `.sav` shows `BATT` payload zeroed/repaired and a fresh valid checksum; other chunks untouched. In-game: batting stats blank, season/options intact. | Per-chunk (not per-image) recovery; checksum enforcement on the verify path |
| F2 | Same flip as F1, **with** checksum repair at `0x001A` | Yes | Save accepted; the flipped byte persists after reload. If record 0 maps to a visible player, one stat field changes in UI/RAM; all-zero neighbours keep the stat implausible-looking but valid. | Proves the byte-sum is the *only* payload integrity gate (no secondary hash) |
| F3 | Corrupt `LINE` magic (`0x51F0`: `LINE`→`XINE`), no repair | No | Header magic mismatch → `LINE` rewritten from RAM at boot (default template restored, ck `0x9586` recomputed over restored bytes). Any `LINE`-backed screen (lineup/schedule-shaped data) resets; `SEAS` (which shares the template prefix) is *not* rewritten — its header is independent. | Magic validation; chunk independence of `LINE` vs `SEAS` despite shared payload prefix |
| F4 | Corrupt stored checksum only (`OPTS` ck at `0x7F42`: `0x0200`→`0x0201`), payload untouched | No | `OPTS` verify fails → chunk rewritten from RAM; payload likely rewritten byte-identical (RAM holds the same defaults), so the only durable diff is the checksum returning to `0x0200`. Boot-time options (Chain B fields) unchanged. | Stored-checksum comparison in `FUN_0802eb00` (`sVar1 == sStack_1e`) |
| F5 | Set `OPTS` payload byte 0 (file `0x7F44`): `0x01`→`0x02`, with repair (ck `0x0200`→`0x0201`) | Yes | If Chain B's magic is `OPTS`, the game struct field fed by record byte 0 (`+0x2A4` in `FUN_08000f90`) changes at boot — observable as an options/default-mode flip in UI or in RAM at the struct. If nothing changes, Chain B's chunk is a different magic — falsifying the `OPTS` hypothesis without touching code. | Chain B chunk identity (hypothesis test) |
| F6 | Set `CARD` payload byte 0 (file `0x7DA8`): `0x01`→`0x00`, with repair (ck `0x003F`→`0x003E`) | Yes | If Chain C's magic is `CARD`, the next boot's `FUN_0800adb4` sequence (write-defaults → read-back) may overwrite the edit before it can be observed in SRAM, while the RAM buffer still shows defaults — predicted SRAM diff ≈ none, RAM diff = none. A *durable* SRAM change would argue Chain C targets a different chunk. | Chain C chunk identity; every-boot-write masking effect |
| F7 | Mutate the out-of-area byte `0x7FFC` (`0x60`→`0x61`, then separately `0x60`→`0xE0`), no other change | N/A (no known checksum covers it) | **Chunk-model prediction: no effect at all** — image loads, all chunks verify, no chunk is rewritten; only routine Chain C boot writes occur. The packet probe instead reported blank-revert on mutating this byte. Re-running this exact mutation is the decisive test: blank-revert ⇒ an untraced whole-image check exists (hunt outside the 364-function trace); no-revert ⇒ the probe's revert came from routine boot rewriting/misattribution and `0x7FFC` is residue/a toggle. Also compare a *freshly written* save's `0x7FFC` across two consecutive boots with no gameplay: toggling `0x60↔0xE0` ⇒ generation/flag bit; constant ⇒ residue. | The §4.4 open question — the single most informative test in this plan |
| F8 | Zero the entire `0xFF` tail except `0x7FFC` (`0x7F50..0x7FFB`, `0x7FFD..0x7FFF` → `0x00`) | N/A | Chunk-model prediction: loads identically to the unmutated save (tail is never read). Any behavioural difference implicates untraced tail access and bounds the search to tail offsets actually changed. | Whether the tail is truly dead space |
| F9 | Truncate/erase one table record's worth of `PITC` (set record 5, file `0x3098+80..0x3098+95`, to `0xFF`×16) with repair (recompute ck from `0x0000` base: new ck = 16×255 mod 65536 = `0x0FF0`) | Yes | Save accepted with record 5 = all-`0xFF`. When that pitcher's data is surfaced (roster/stats UI or `FUN_0802ece8` fetch), expect maxed/garbage fields or a crash-free clamp — the record path has no checksum or range check, so nothing sanitizes it. | Record-path (header-only) trust boundary vs whole-chunk verify path |
| F10 | Swap `WSLU` and `SEAS` payload bytes at shared offset `+0x103` (`0x0E`→`0x0D`) in both, with per-chunk repair (ck `0x000E`→`0x000D`, `0x05C9`→`0x05C8`) | Yes | Both chunks still verify. If `+0x103` is a count/length, expect an off-by-one in whatever list the blobs back (one fewer entry rendered); if it is an enum/mode, expect a mode change; if nothing observable changes, it is likely a stored constant/version marker. | Meaning of the cross-blob `+0x103` field (currently `HYPOTHESIS`) |

Safety notes: never "repair" a header-shape mutation (magic/block-size/count) when testing the validator — a self-consistent forged header *with* a correct payload checksum is predicted to **pass** `FUN_0802eb00` only if block size/count also match the ROM descriptor (they are compared against the descriptor, not trusted from the header), so forging geometry should still fail; that asymmetry is itself worth one confirmation run (variant of F3: rewrite `BATT` header count `775`→`774`, truncate payload accordingly, repair checksum → predicted rewrite-from-RAM because count ≠ descriptor).

---

## Appendix A — Function index (save-relevant)

| Addr | Name used here | One-line role |
|---|---|---|
| `0x0802e928` | main | Traced entry; calls boot validation + boot init |
| `0x0802ea38` | validate-all | Computes chunk offsets; verify-or-rewrite per chunk |
| `0x0802eabc` | descriptor lookup | Magic → descriptor index (11 entries × 20 B) |
| `0x0802eae0` | byte-sum | `acc += (u16)byte` over a block; the checksum |
| `0x0802eb00` | chunk verify | Header-shape + checksum verification (scratch via malloc/free) |
| `0x0802ec10` | chunk write | Serializes RAM blocks; header written last |
| `0x0802ece8` | record read | Single block fetch, header-shape checked only |
| `0x0802eda0` | chunk re-sum | Checksum recompute over SRAM-resident chunk |
| `0x0802eef0` | record write | Single block store + checksum fix-up + header rewrite |
| `0x08000f90` | boot init | Calls Chain C; fetches record 0 into game struct `+0x294…` |
| `0x0800adb4` | record ensure | 64×`0x01`-pattern write-then-read at boot |
| `0x080435b4` | SRAM write core | WAITCNT setup + byte copy loop |
| `0x08043550` | SRAM read | WAITCNT + stack-trampoline reader |
| `0x08043624` | SRAM verify | Compare counterpart of the writer |
| `0x08043688` | write+verify | Up-to-3-attempts verified write wrapper |
| `0x08030564` / `0x0803094c` | malloc / free | Heap pair used for the verifier's scratch buffer |
| `0x080440e8` / `0x08044230` | div/mod runtime | **Not save code** (seed-file false positives) |
| `0x080434d4` | SWI 0x0B wrapper | BIOS CpuSet; general runtime, not save-specific |

## Appendix B — Provenance & limits

- Every offset, size, checksum, and observed byte string in Sections 2/4/5 was computed from `saves/cap-00-future-0.sav` and `saves/cap-01-retained-3.sav` by Python and cross-checked against `saves/hexdump_and_diffs.txt` (agreement on all active ranges and on the single-byte diff at `0x7FFC`).
- Every function claim cites `ghidra/decompiled.c` behaviour; caller edges cite `ghidra/callgraph.json` where present and textual `func_0x…` references where the callgraph is silent (the callgraph records only `FUN_`-spelled callees for these functions — e.g. `FUN_0802ea38` shows no callers/callees there despite the textual call in `FUN_0802e928`).
- `_DAT_`/`_RAM` literal values are not present in the workspace files, so no SRAM base address beyond the standard `0x0E000000` bus mapping, no WAITCNT mask value, no descriptor ROM address, and no RAM mirror address is asserted anywhere in this report.
