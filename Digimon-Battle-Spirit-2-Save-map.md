> **[← Back to Digimon - Battle Spirit 2](Digimon-Battle-Spirit-2)** · **[Save Data Index](Save-Data)** · Release Key: `BDSP-r0-6362b9ea3f4c9955` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/digimon-battle-spirit-2/digimon-battle-spirit-2.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/digimon-battle-spirit-2/save-format.json) (`gbakit-save-research/1`).

# Digimon - Battle Spirit 2 (Europe) (En,Fr,De,Es,It) — Clean-Room GBA Save Format Report

- Release key: `BDSP-r0-6362b9ea3f4c9955`
- Game code / header family: `BDSP` / `BDS`
- ROM SHA-256: `6362b9ea3f4c9955076953779635101111b3ac37ea43b7cdf22185b494e53495`
- Engine/SDK community: `comm-011`
- Corpus: `saves/cap-00-future-0.sav`, `saves/cap-01-future-1.sav` (512 bytes each), `ghidra/decompiled.c` (97 functions), `ghidra/save_related_functions.c` (20 functions), `ghidra/callgraph.json`
- Method: clean-room only. All claims derive from the workspace `.sav` binaries, the trace-guided Ghidra C, the call graph, and standard GBA hardware addresses. No third-party game-specific sources were used.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven by both decompiled code AND `.sav` bytes (`CONFIRMED_VERIFIED`):

- The save medium is serial EEPROM accessed at `0x0D000000` via DMA3 (`0x040000D4` block). The EEPROM read/write bitstream builders are present and readable in the decompilation (`FUN_0836a048` read, `FUN_0836a0f8` write, `FUN_08369fc8` DMA3 transfer).
- The serialized save image is 144 bytes (`0x90`): a 136-byte payload (`0x00-0x87`) plus an 8-byte integrity block (`0x88-0x8F`), transferred as 18 EEPROM blocks of 8 bytes.
- The integrity algorithm is an additive 32-bit byte sum over payload bytes `0x00-0x87`, stored together with its bitwise complement. The formula was recomputed in Python against both real `.sav` files and matches exactly on both (Section 4).
- A 16-byte header at `0x00-0x0F` is compared word-by-word against a ROM template by the load/validate routine (`FUN_080172e8`). Both samples share bytes `0x00-0x03` (`PS S`) and `0x08-0x0F` (`000 A-TR`); bytes `0x04-0x07` differ (`00 00 00 00` vs `PMID`) and therefore cannot be part of a fixed magic.
- Bytes `0x90-0x1FF` of every 512-byte `.sav` are unused `0xFF` fill. There is a single save copy; there is no backup slot, no mirroring, and no generation/sequence counter anywhere in the image or the code.
- The cold-reload mutation probe in `PACKET.md` (mutation at offset `0x4`, `integrity_check_confirmed: true`, save rewritten after mutation) is fully consistent with the code path `FUN_0801262c` (verify) → `FUN_080172e8` (validate-or-rewrite) → `FUN_080125b4` (recompute + rewrite).

Static-only (`CONFIRMED_STATIC`, code seen but not observable in the two `.sav` snapshots):

- The exact identities of the block-transfer thunks `0x0836a3a0` / `0x0836a3ac` (unrecovered jump-table stubs) as EEPROM write-block / read-block wrappers. Their call pattern (18 iterations, 8-byte stride, index `0..17`) makes the role inference strong but the thunk bodies were not recovered.
- The record sanitizer `FUN_0801744c` and record sorter `FUN_0801760c`, which operate on a same-shaped RAM structure. Their RAM base pointers are different literal-pool slots from the serializer's base, so their offsets are mapped onto the `.sav` layout as hypotheses, not proof. One sanitizer clamp conflicts with an observed `.sav` byte if applied to the saved image (see Section 5), so these functions may sanitize a working/display copy rather than the flushed struct itself.

Open / unknown:

- The numeric RAM mirror address of the save struct. The decompilation only exposes ROM literal-pool slots that hold the pointer (`0x08012628`, `0x080126a4`, `0x08017330`, `0x080175f4/f8`); the pointed-to EWRAM/IWRAM values are not present in the workspace files. All `ram_addr` entries are therefore `null`.
- The semantics of payload fields beyond the header and checksum (record meanings at `0x10-0x27`, settings bytes near `0x78-0x80`, and the large zero region `0x28-0x87`). The two snapshots differ in only 8 bytes, so almost no field semantics can be verified from data alone.
- The ROM template bytes at `0x08017378` compared by `FUN_080172e8` (the ROM itself is not in the workspace).

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM, 4 Kbit (`eeprom512`) | `PACKET.md` observed media `EEPROM 4K`; EEPROM bus at `0x0D000000` in `FUN_0836a048`/`FUN_0836a0f8`; no SRAM `0x0E000000` or Flash `0x5555/0x2AAA` sequences anywhere in `ghidra/decompiled.c` (0 matches each) |
| Physical `.sav` size | 512 bytes | Both `.sav` files are exactly 512 bytes |
| SDK save tags in ROM | none | `PACKET.md`: `none detected`; no tag strings in decompilation |
| Serialized image size | 144 bytes (`0x90`) = 18 blocks × 8 bytes | `FUN_080125b4` writes 17 blocks then 1 checksum block; `FUN_0801262c` reads 18 blocks; active range in both `.sav` files is `0x00-0x8F` |
| Active payload span | `0x00-0x87` (136 bytes) | Checksum loop in `FUN_080125b4`/`FUN_0801262c` sums exactly this span (verified, Section 4) |
| Integrity block | `0x88-0x8F` (8 bytes) | Stored sum + complement; verified on both files |
| Unused span | `0x90-0x1FF` (368 bytes), all `0xFF` | Byte scan of both files: zero non-`0xFF` bytes at or above `0x90` |
| Fill byte | `0xFF` | Dominant fill byte per `PACKET.md`; confirmed by scan |
| Save slots / copies | 1 | Only one 144-byte image exists in the 512-byte device; no second offset is read or written by any traced function |
| Mirroring / redundancy | None (other than the sum+complement pair inside the integrity block) | No duplicate payload copy in file or code |
| Generation / sequence counters | None found | No monotonic counter field changes between the two snapshots except the checksum block itself; no counter logic in the serializer/verifier |
| Selection rule | Single image: accept iff (a) byte-sum and complement verify in `FUN_0801262c`, and (b) the 16-byte header matches the ROM template in `FUN_080172e8`; otherwise the current RAM struct is (re)written via `FUN_080125b4` | `FUN_080172e8`, `FUN_08017410` control flow; probe behavior in `PACKET.md` |

Geometry note: EEPROM on GBA is not memory-mapped as a linear array. The game transfers the image in 8-byte blocks (the EEPROM block size for this device class): the writer loops block indices `0..16` over the payload with an 8-byte pointer stride, then writes block `17` containing the two checksum words; the reader loops block indices `0..17`. The `.sav` file is the emulator's linear dump of the EEPROM contents in block-address order, which is why file offsets equal serialized-struct offsets for the payload (proven by the checksum matching the raw file bytes in order).

Byte-order caveat (verified): the integrity block appears byte-reversed in the `.sav` relative to the little-endian RAM layout the code writes (Section 4). This is a property of the serial EEPROM transfer (the read builder `FUN_0836a048` reassembles each block's four 16-bit words in reverse order), and it does not affect the payload checksum because addition is order-independent. It does mean a save editor must treat offsets `0x88-0x8F` as reversed when patching a raw `.sav`.

## 3. Save Writer, Reader & Caller-Chain Architecture

Address-space summary: `0x080xxxxx` functions are ARM code in the main ROM bank; `0x0836xxxx` functions are Thumb code in a later ROM bank containing the EEPROM support library. DMA3 registers (`0x040000D4` SAD, `0x040000D8` DAD, `0x040000DC` CNT_L, `0x040000DE` CNT_H) appear throughout the decompilation under Ghidra names `uRam040000d4/d8/dc/de`. `WAITCNT` (`0x04000204`) is never touched (0 matches), consistent with EEPROM not needing SRAM wait-state setup. No code touches `0x0E000000` (SRAM/Flash) and no Flash `0x5555/0x2AAA` command sequence exists (0 matches each), ruling out SRAM/Flash save media.

### 3.1 Low-level hardware I/O drivers

| Function | Role | Evidence |
|---|---|---|
| `FUN_08369fc8` (`0x08369fc8`) | DMA3 raw transfer + wait. Stores SAD/DAD from parameters, writes `param_3 & 0xFFFF \| 0x80000000` (DMA enable) to CNT, spins while CNT bit 15 is set, restores the saved interrupt mask. Used for every EEPROM bitstream transfer. | Decompiled body; register pointers are `_DAT_0836a038/3c/40` |
| `FUN_0836a048` (`0x0836a048`) | EEPROM read one 8-byte block. Expands the block address MSB-first into a halfword bit buffer (each address bit stored as one halfword, plus start bits `1,1`), DMA-writes `addr_bits + 3` halfwords to `0x0D000000`, DMA-reads `0x44` (68) halfwords back from `0x0D000000`, then reassembles 4×16-bit words MSB-first (`uVar4 = uVar4 << 1 \| *puVar5 & 1`), storing them in reverse word order at `param_2 + 6` downwards. Guards `param_1 < *(ushort *)(type_ptr + 4)` (device block count). | Decompiled body, lines with `FUN_08369fc8(auStack_98, 0xd000000, ...)` and `FUN_08369fc8(0xd000000, auStack_98, 0x44)` |
| `FUN_0836a0f8` (`0x0836a0f8`) | EEPROM write one 8-byte block. Expands 4×16-bit data words (64 bits) plus the block address into a halfword bit buffer, DMA-writes `addr_bits + 0x43` halfwords to `0x0D000000`, arms the transfer-completion helper `FUN_08369efc`, polls the EEPROM data line (`uRam0d000000 & 1`) / completion flag, then releases via `FUN_08369f84`. Same device-size guard as the reader. | Decompiled body (`FUN_08369fc8(auStack_b0, 0xd000000, ... + 0x43)`, `uRam0d000000` polls) |
| `FUN_0836a1d4` (`0x0836a1d4`) | EEPROM read-and-compare (verify one block). Reads a block via `FUN_0836a048` into a stack buffer and compares 4 halfwords against the expected buffer; returns `0` on match, `0x8000` on mismatch. | Decompiled body; caller of `FUN_0836a048` |
| `FUN_08369efc` / `FUN_08369f84` (`0x08369efc`, `0x08369f84`) | EEPROM transfer timing setup/teardown helpers used around writes (program DMA0-style timing registers through `_DAT_` pointers, set/clear the busy flag word). Static-only detail; exact register identities are behind unrecovered `_DAT_` literals. | Called only from `FUN_0836a0f8` |
| `0x0836a3a0` (thunk) | Inferred EEPROM write-block wrapper used by the serializer. Body is an unrecovered jump table; call sites pass `(block_index, ptr)` with the pointer stepping 8 bytes per index. | 18 call sites in `FUN_080125b4` (17 payload + 1 checksum block) |
| `0x0836a3ac` (thunk) | Inferred EEPROM read-block wrapper used by the verifier. Same unrecovered-stub caveat. | 18 call sites in `FUN_0801262c` |
| `FUN_080008b0`, `FUN_080008e4`, `FUN_08000cfc`, `FUN_08000d34`, `FUN_08011040`, `FUN_080120d8`, `FUN_08012a68` | Generic DMA3 copy helpers (control words `0x8400`/`0x8000`), seeded into `ghidra/save_related_functions.c` only because they write DMA3 MMIO. None of them touches `0x0D000000` or `0x0E000000`; they are graphics/system DMA, not save I/O. Listed here to close the seed set honestly. | Bodies in `ghidra/save_related_functions.c`; `ghidra/callgraph.json` |

The remaining thunks at `0x0836a340-0x0836a3d0` (`FUN_0836a34c` memory-copy used at boot, `FUN_0836a358`, `FUN_0836a370`, `0x0836a388`, `0x0836a394`, `0x0836a3c4`, `0x0836a3d0`) are library entry points whose bodies Ghidra could not recover (indirect jump tables). `FUN_08012594` calls `0x0836a388(4)` and `0x0836a394(1, ...)` during initialization, consistent with an EEPROM detect/configure call pair, but the argument semantics cannot be proven from the workspace. This is recorded as an open question.

### 3.2 Serialization, deserialization & checksum routines

| Function | Role | Behavior |
|---|---|---|
| `FUN_080125b4` (`0x080125b4`) | Save / serializer + checksum writer. Loops `i = 0..16` calling `0x0836a3a0(i, base + 8*i)` to write payload blocks `0..16` (136 bytes). Then computes the byte sum over the RAM struct (first byte plus `0x87` following bytes), stores the 32-bit sum at struct offset `0x88` and its complement `~sum` at offset `0x8C`, and writes block `17` via `0x0836a3a0(17, base + 0x88)`. Returns the last block-write status. | Body lines: `iVar4 = 0x11` write loop; `uVar6 = *base; for 0x87 bytes uVar6 += byte; *p = uVar6; *(p+5) = ~uVar6` (Ghidra pointer rendering); final `0x0836a3a0` call |
| `FUN_0801262c` (`0x0801262c`) | Load / verifier. Loops `i = 0..17` calling `0x0836a3ac(i, base + 8*i)` to read all 18 blocks (144 bytes) into RAM. Recomputes the byte sum over offsets `0x00-0x87` and returns `0` iff `sum == *(u32 *)(base + 0x88)` and `~sum == *(u32 *)(base + 0x8C)`; otherwise returns `-1`. | Body lines: `iVar6 = 0x12` read loop; comparison `(uVar8 == *(uint *)(p + 1)) && (~uVar8 == *(uint *)(p + 5))` |
| `FUN_080172e8` (`0x080172e8`) | Validate-or-rewrite orchestrator. When its mode argument is `0`: calls `FUN_0801262c` to load+verify, then compares 4×32-bit words (16 bytes) at the struct base against a ROM template at `0x08017378`; if both pass it returns with the loaded struct intact. Otherwise it sets a status word (`0xFFFFFFFF` for mode `0`, else `1`), issues a DMA3 transfer via `FUN_080008b0`, and falls through to `FUN_080125b4` to (re)write the save. | Body; `piVar3 = (int *)0x8017378`, `iVar2 = 4` word-compare loop; trailing `FUN_080125b4()` |
| `FUN_08017410` (`0x08017410`) | Save/load dispatcher. If its stack argument is `0`: sanitize (`FUN_0801744c`), sort records (`FUN_0801760c`), then save (`FUN_080125b4`). Else: verify/load (`FUN_0801262c`). | Body; call graph edges to `FUN_080125b4` and `FUN_0801262c` |
| `FUN_0801744c` (`0x0801744c`) | Struct sanitizer (static-only mapping, see Section 5). Copies a source struct over the working struct, then clamps fields: three 8-byte records at `+0x10` (stride 8), eleven `u16` values at `+0x48` clamped to `<= 9`, a signed counter at `+0x70` clamped to `[0, max]`, mode bytes at `+0x78`/`+0x79` clamped to `0..2`, and a byte at `+0x80` clamped to `<= 4`. | Body offsets computed from the `undefined4 *` base |
| `FUN_0801760c` (`0x0801760c`) | Bubble-sorts three 8-byte records by their `u16` field at record offset `+6`, swapping whole 8-byte records. Static-only mapping onto the `0x10-0x27` records. | Body: 3-record loops, key `puVar8[3]` vs `puVar8[7]` |

### 3.3 Caller chains (how each caller was mapped, and how it mutates the RAM struct before flushing)

Mapping method: every chain below was traced by (1) taking the caller/callee edges from `ghidra/callgraph.json`, (2) reading the full body of each function in `ghidra/decompiled.c` (not just search hits), and (3) cross-checking argument flow (block index, base pointer, mode flags) at each call site. Where Ghidra lost a return value or a literal pointer value, that limitation is stated instead of guessed.

1. Boot/init chain: `FUN_08000368` → `FUN_08000494` (hardware init, programs DMA3 once for a font/tile upload), `FUN_0801195c` (zeroes a 16-byte control block, then generic DMA3 `FUN_08000d34` with length `0x1040`), `FUN_08011734` (starts a periodic DMA via `FUN_08000cfc`, length 7), `FUN_08012578` (stores a `u16` pair — likely EEPROM configuration, static-only). None of these write the save struct; they establish that the traced boot path reaches the game without an explicit save load, so the load must be triggered from an untraced caller of `FUN_08016dbc`/`FUN_080172e8` via an unrecovered jump table. The call graph confirms `FUN_080172e8`, `FUN_08017410`, and `FUN_08017054` have no recovered callers — their invocation is through indirect jumps Ghidra could not resolve.
2. Load-or-initialize chain: `FUN_08016dbc` → `FUN_080172e8` → (`FUN_0801262c` load+verify, header compare) or (`FUN_080008b0` DMA + `FUN_080125b4` rewrite). `FUN_08016dbc` first zeroes a field block, sets defaults (`puVar1[8] = 1`, byte at `+0xF` = 1), calls `FUN_080172e8`, and afterwards copies five fields out of the loaded struct area (`iRam08016e80 + 0x68/0x6A/0x6C/0x78/0x79`) into the live game struct (`+0x1C`, `+0x19`, `+0x18`, `+0x10`, `+0xF`). This is the one place where loaded save bytes demonstrably flow into gameplay state; the copied source offsets `0x68-0x79` fall inside the payload's otherwise-zero region, which is consistent with both snapshots having zeros there (a fresh/default profile). Confidence: `CONFIRMED_STATIC` for the copy mechanics, `HYPOTHESIS` for identifying `iRam08016e80` with the serializer's base, since both are unrecovered literal pointers.
3. Explicit save chain: `FUN_08017054` → `FUN_08016dbc` (above) → `FUN_08011990` (enqueues a DMA3 transfer descriptor via `FUN_08000d34`, length `0x48`). `FUN_08017054` itself has no recovered caller; it is a two-call sequencer, likely invoked per frame or on a state transition through a jump table.
4. Dispatcher save path: `FUN_08017410` (argument `0`) → `FUN_0801744c` (sanitize: clamps record fields, counters, and mode bytes in the working struct) → `FUN_0801760c` (sorts the three 8-byte records by their `+6` key) → `FUN_080125b4` (recompute checksum, write 18 blocks). This is the only chain that mutates payload fields immediately before flushing: sanitization forces out-of-range bytes to defaults and sorting reorders the records at `0x10-0x27`. Note the conflict flagged in Section 5: the sanitizer's record byte `+1` clamp would rewrite the observed value `0xF4` at file offset `0x11`, so either this chain was not the writer of the captured saves, or it sanitizes a different working copy than the flushed struct.
5. Dispatcher load path: `FUN_08017410` (argument non-zero) → `FUN_0801262c` only. No field mutation; failure (`-1`) is returned to the untraced caller.
6. EEPROM library chains (Thumb bank): `FUN_080125b4` → `0x0836a3a0` → (inferred) `FUN_0836a0f8` → `FUN_08369fc8` (DMA3 to `0x0D000000`) + `FUN_08369efc`/`FUN_08369f84`; `FUN_0801262c` → `0x0836a3ac` → (inferred) `FUN_0836a048` → `FUN_08369fc8`; `FUN_0836a1d4` → `FUN_0836a048` (read-compare, no traced caller — likely the body behind `0x0836a3ac` or a verify-after-write step). The `(inferred)` edges are the only non-proven links in the architecture; everything above and below them is directly decompiled.

How the in-RAM struct is mutated before flushing, summarized: gameplay-side writes land in the RAM struct during play (untraced jump-table callers); on save, `FUN_0801744c` clamps and `FUN_0801760c` sorts (dispatcher path only); `FUN_080125b4` then derives the two checksum words from the final payload bytes and writes all 18 blocks. On load, `FUN_0801262c` fills the struct from EEPROM, `FUN_080172e8` validates header + checksum, and `FUN_08016dbc` copies selected fields into live game state. No caller encrypts, compresses, or transforms payload bytes — the file image is a byte-for-byte dump of the RAM struct payload (proven by the raw byte sum matching).

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic signatures

| Offset | Bytes (hex) | ASCII | Meaning | Verified in code | Verified in `.sav` |
|---|---|---|---|---|---|
| `0x00` | `50 53 20 53` | `PS S` | Header prefix, part of the 16-byte template comparison | Yes (`FUN_080172e8` compares 4×`u32` from struct base against ROM `0x08017378`) | Yes, both files |
| `0x08` | `30 30 30 20 41 2D 54 52` | `000 A-TR` | Header suffix, part of the same comparison | Yes (same comparison, words 2-3) | Yes, both files |
| `0x04` | `00 00 00 00` / `50 4D 49 44` | `....` / `PMID` | Variable word inside the compared 16 bytes. Cannot be fixed magic: the two valid, retained saves differ here. Either the ROM template matches one sample and the other save was rewritten after capture, or this word is a mutable field (e.g. an identifier/name fragment) that the comparison tolerates through a template whose word 1 equals one of the observed values. The ROM is not in the workspace, so the template's word 1 cannot be read. Recorded honestly as partially verified. | Comparison exists; template contents unknown | Both variants observed in valid saves |

No other ASCII strings, SDK tags, or magic constants appear in the 512-byte images. Firmware-style signatures (`EEPROM_V`, Flash IDs, SRAM tags) are absent.

### 4.2 Checksum algorithm (exact)

- Algorithm: additive 32-bit byte sum (`sum32`, reported as `sum16_le`-family in the JSON enum sense: a plain unsigned byte sum kept in a 32-bit accumulator; values here fit in 16 bits).
- Formula: `sum = Σ data[i] for i in [0x00, 0x88)`, computed in RAM as the initial byte plus `0x87` (135) following bytes = 136 bytes total. `complement = ~sum` (bitwise NOT, 32-bit).
- Covered range: file/struct offsets `0x00` inclusive to `0x88` exclusive (the whole payload, header included).
- Stored offsets (RAM struct, little-endian `u32` stores in code): sum at `0x88`, complement at `0x8C`.
- Stored offsets (raw `.sav`): the 8-byte block is byte-reversed relative to RAM — offset `0x88` holds the complement as a big-endian `u32`, offset `0x8C` holds the sum as a big-endian `u32`. Equivalently, `.sav[0x88:0x90] == reverse(struct.pack('<I', sum) + struct.pack('<I', ~sum & 0xFFFFFFFF))`, verified true on both files.
- Decompiled proof (writer, `FUN_080125b4`): after the 17-block write loop, `uVar6 = (uint)*pbRam08012628; iVar4 = 0x87; do { uVar6 += (byte)*next; } while (...)` then `*puVar7 = uVar6; *(uint *)((int)puVar8 + 5) = ~uVar6;` followed by the block-17 write. (Verifier, `FUN_0801262c`): identical summation, then `if ((uVar8 == *(uint *)(p + 1)) && (~uVar8 == *(uint *)(p + 5))) return 0; else return -1;` (Ghidra renders the `+0x88`/`+0x8C` word pointers as byte offsets `+1`/`+5` from the last payload byte pointer — the arithmetic is over the same two stored words).
- Endianness note: the GBA CPU is little-endian and the code's RAM stores/comparisons are little-endian `u32`. The big-endian appearance in the file is produced by the serial EEPROM block transfer (see `FUN_0836a048` reassembling words in reverse order). A save editor working on the raw `.sav` must use the big-endian/reversed form; a tool patching the RAM image must use little-endian at the same offsets.

### 4.3 Python verification output (actual run against `saves/`)

Script (`/tmp/verify_checksum.py`, recomputed for this report):

```python
import struct
for fn in ["saves/cap-00-future-0.sav","saves/cap-01-future-1.sav"]:
    d=open(fn,'rb').read()
    s=sum(d[0x00:0x88]) & 0xFFFFFFFF
    comp=(~s)&0xFFFFFFFF
    stored_comp=int.from_bytes(d[0x88:0x8C],'big')
    stored_sum=int.from_bytes(d[0x8C:0x90],'big')
    print(f"{fn}: computed_sum=0x{s:08x} ({s}) computed_comp=0x{comp:08x} stored@0x88_BE=0x{stored_comp:08x} stored@0x8C_BE=0x{stored_sum:08x} comp_match={stored_comp==comp} sum_match={stored_sum==s}")
    ram_le = struct.pack('<I', s)+struct.pack('<I', comp)
    print(f"  RAM-LE layout would be {ram_le.hex(' ')} ; .sav block is {d[0x88:0x90].hex(' ')} ; sav==reversed(ram_le): {d[0x88:0x90]==ram_le[::-1]}")
    print(f"  fill beyond 0x90 all 0xFF: {all(b==0xFF for b in d[0x90:])}; header={d[0:16]!r}")
```

Observed output:

```text
saves/cap-00-future-0.sav: computed_sum=0x00000741 (1857) computed_comp=0xfffff8be stored@0x88_BE=0xfffff8be stored@0x8C_BE=0x00000741 comp_match=True sum_match=True
  RAM-LE layout would be 41 07 00 00 be f8 ff ff ; .sav block is ff ff f8 be 00 00 07 41 ; sav==reversed(ram_le): True
  fill beyond 0x90 all 0xFF: True; header=b'PS S\x00\x00\x00\x00000 A-TR'
saves/cap-01-future-1.sav: computed_sum=0x0000086b (2155) computed_comp=0xfffff794 stored@0x88_BE=0xfffff794 stored@0x8C_BE=0x0000086b comp_match=True sum_match=True
  RAM-LE layout would be 6b 08 00 00 94 f7 ff ff ; .sav block is ff ff f7 94 00 00 08 6b ; sav==reversed(ram_le): True
  fill beyond 0x90 all 0xFF: True; header=b'PS SPMID000 A-TR'
```

Cross-checks run in the same pass: (a) the inter-sample sum delta `2155 - 1857 = 298` equals `0x50+0x4D+0x49+0x44` (`PMID`), proving the only payload change is the word at `0x04-0x07` and that the checksum tracks it; (b) grep over `ghidra/decompiled.c` finds 0 occurrences of `0x0E000000`, `0x5555`, `0x2AAA`, and `0x04000204` (WAITCNT), ruling out SRAM/Flash; (c) both files have zero non-`0xFF` bytes at or above `0x90`. Confidence for the algorithm, covered range, and stored offsets: `CONFIRMED_VERIFIED`.

## 5. Complete Field Map Table

RAM Mirror Addr is `unknown (null)` for every row: the decompilation exposes only ROM literal-pool slots holding the struct pointer (`0x08012628` for the writer, `0x080126a4` for the verifier, `0x08017330` for the header compare, `0x080175f4/0x080175f8` for the sanitizer). The pointed-to EWRAM/IWRAM values are not in the workspace files, so no numeric RAM address is claimed.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` | 4 | ascii | unknown (null) | `0x080125b4` | `0x080172e8`, `0x0801262c` | `50 53 20 53` (`PS S`) in both files | `CONFIRMED_VERIFIED` | Word 0 of the 16-byte ROM-template comparison in `FUN_080172e8`; included in checksum range. Written only via whole-image serialization. |
| `0x04` | 4 | bytes | unknown (null) | `0x080125b4` | `0x080172e8`, `0x0801262c` | `00 00 00 00` (cap-00); `50 4D 49 44` (`PMID`, cap-01) | `CONFIRMED_VERIFIED` (as proven variable field; semantics unknown) | Only differing payload word between the two retained saves; sum delta +298 equals its byte sum. Cannot be fixed magic. Probed by `PACKET.md` mutation at `0x4`. No traced semantic writer; trigger unknown. |
| `0x08` | 8 | ascii | unknown (null) | `0x080125b4` | `0x080172e8`, `0x0801262c` | `30 30 30 20 41 2D 54 52` (`000 A-TR`) in both files | `CONFIRMED_VERIFIED` | Words 2-3 of the `FUN_080172e8` template comparison; constant across valid saves; checksummed. |
| `0x10` | 24 (3×8) | bytes (record array) | unknown (null) | `0x0801744c`, `0x0801760c`, `0x080125b4` (hypothesized) | `0x0801262c` | `01 F4 00 4E 45 4B 00 00` / `01 90 00 4F 59 52 01 01` / `01 2C 00 45 45 4C 02 00`, identical in both files | `HYPOTHESIS` | `FUN_0801744c` iterates 3 records stride 8 from `+0x10` (flag `&1`, byte `+1` clamp, bytes `+2..+5` validated with `0x50 0x00` default, `i16` at `+6` floored); `FUN_0801760c` bubble-sorts 3×8-byte records by `u16` at `+6`. Contains 3-char fragments at `+3..+5` (`NEK`/`OYR`/`EEL`) and `u16`-LE-like values at `+1` (`0x00F4`/`0x0090`/`0x002C`). Conflict: the byte-`+1` clamp (0..7) would rewrite observed `0xF4` at `0x11`, so the sanitizer may act on a working copy. |
| `0x28` | 64 | bytes | unknown (null) | `0x080125b4` (whole-image only) | `0x0801262c` | all `0x00` in both files | `UNKNOWN` | Inside checksummed payload. Hypothesized sanitizer `u16` array at `+0x48..+0x5D` (11 words clamped `<=9`) falls in the upper half and is consistent with zeros. No semantic writer traced. |
| `0x68` | 24 | bytes | unknown (null) | `0x0801744c`, `0x080125b4` (hypothesized) | `0x0801262c`, `0x08016dbc` (hypothesized) | `0x68-0x7D` all `0x00`; `0x7E=0x01`, `0x7F=0x01` in both files | `HYPOTHESIS` | `FUN_0801744c` clamps counter at `+0x70`, mode bytes at `+0x78/0x79` to `0..2`; `FUN_08016dbc` copies `+0x68/0x6A/0x6C/0x78/0x79` into live state after load. Source-base identity with the serializer struct is unproven. `0x7E/0x7F=01 01` has no traced writer. |
| `0x80` | 8 | bytes | unknown (null) | `0x0801744c`, `0x080125b4` (hypothesized) | `0x0801262c` | all `0x00` in both files | `UNKNOWN` | Last payload bytes. Hypothesized byte at `+0x80` clamped `<=4` by `FUN_0801744c`; observed `0x00` satisfies it. Otherwise reserved. |
| `0x88` | 4 | u32 (BE in .sav / LE in RAM) | unknown (null) | `0x080125b4` | `0x0801262c` | `FF FF F8 BE` (cap-00), `FF FF F7 94` (cap-01) = `~sum` big-endian | `CONFIRMED_VERIFIED` | `FUN_080125b4` stores `~sum` as LE `u32` at RAM `+0x8C`; EEPROM block byte-reversal puts it BE at file `0x88`. `FUN_0801262c` requires `~computed == stored`. Repair: write BE `~sum` here. |
| `0x8C` | 4 | u32 (BE in .sav / LE in RAM) | unknown (null) | `0x080125b4` | `0x0801262c` | `00 00 07 41` (1857, cap-00), `00 00 08 6B` (2155, cap-01) = sum big-endian | `CONFIRMED_VERIFIED` | `FUN_080125b4` stores sum over `[0x00,0x88)` as LE `u32` at RAM `+0x88`; file holds it BE at `0x8C`. Python-verified on both files. Repair: write BE sum here. |
| `0x90` | 368 | bytes (fill) | n/a | none | none | all `0xFF` in both files | `CONFIRMED_VERIFIED` | Never addressed: serializer/verifier stop at EEPROM block 17. Erased EEPROM state in the emulator dump. No second slot exists here. |

Field-map honesty notes: (1) Only the header, the integrity block, the geometry, and the fill are `CONFIRMED_VERIFIED`, because only they are proven by code and bytes together. (2) Record/settings rows rest on static code whose RAM base could not be proven identical to the serializer's base, plus a live clamp conflict, so they are capped at `HYPOTHESIS`. (3) The zero regions are written EEPROM zeros inside the checksum, not erased `0xFF` fill — an editor must keep them zero (or repair the checksum) even though their meaning is unknown.

## 6. Save Fuzzing & Counterfactual Verification Plan

General repair rule for any payload mutation at offsets `0x00-0x87`: recompute `sum = Σ bytes[0x00:0x88] mod 2^32`, then write big-endian `~sum` at `0x88` and big-endian `sum` at `0x8C` (equivalently write the byte-reversal of `pack('<I', sum) + pack('<I', ~sum)` into `0x88-0x8F`). Mutations without this repair test the rejection path; mutations with repair test field semantics. No paired `.ss` save states exist in this workspace (`states/` is empty per `PACKET.md`), so each test below names the observable to capture once states are available: the re-flushed `.sav` bytes, the loaded RAM struct, and the gameplay/UI state on cold reload.

| # | Offset(s) | Mutation | Checksum repair | Predicted observable |
|---|---|---|---|---|
| 1 | `0x04` (1 byte) | Flip `0x00 -> 0x01`, no repair (control; mirrors the `PACKET.md` probe at `0x4`) | No | `FUN_0801262c` returns -1; `FUN_080172e8` rewrite path fires; re-flushed `.sav` reverts toward blank/default with a fresh checksum; visual state changes on reload. Proves the integrity gate independently of field semantics. |
| 2 | `0x04-0x07` | Swap `00 00 00 00 <-> PMID` between the two known-good images | Yes | Save retained (already proven by the sample pair). Diff gameplay/UI/RAM against the other image to identify what, if anything, this word controls; no diff means it is an identifier/timestamp-like word tolerated by the loader. |
| 3 | `0x00` | Corrupt magic `0x50 -> 0x51` | Yes | Checksum passes but the `FUN_080172e8` ROM-template comparison fails: save rejected/rewritten despite a valid sum. Isolates the header gate from the checksum gate. |
| 4 | `0x88-0x8B` | Corrupt only the complement word (BE `~sum`) | No | Second comparison in `FUN_0801262c` fails on its own; load rejected. Proves the complement is independently enforced, not decorative. |
| 5 | `0x11` | Change record byte `0xF4 -> 0x05` | Yes | Decisive test of the Section 5 conflict: if `FUN_0801744c` sanitizes the flushed struct, the next save rewrites this byte (to `0x00` per its clamp) in the re-flushed `.sav`; if `0x05` persists across a save cycle, the sanitizer acts on a different working copy and the record mapping must be downgraded. Also observe any score/ranking UI change. |
| 6 | `0x7E-0x7F` | Try `00 00`, `02 02`, `FF FF` in separate trials | Yes (each trial) | Settings-like behavior (language/sound/difficulty) or clamping on re-save identifies the only non-zero tail bytes. `FF FF` tests whether any `0..2` clamp touches these offsets or the hypothesized `+0x78/0x79` pair instead. |
| 7 | `0x10-0x27` | Permute the three 8-byte records; separately increment the `+1` value bytes | Yes (each trial) | If `FUN_0801760c` sorts the flushed struct, record order normalizes by the `+6` key after one save cycle; value changes reveal whether the `+1` field is a score. Watch ranking/table UI. |
| 8 | `0x90-0x9F` | Write a non-`0xFF` pattern in the unused span | No | No observable effect; bytes never appear in RAM. Confirms the `0x90` boundary and the absence of a hidden second slot. Negative control for all other tests. |

Execution order: run test 1 first (gate control), then 3 and 4 (gate isolation), then 2, 5, 6, 7 (semantics, each with repair), with 8 as the standing negative control. After every mutation, cold-reload, let the game save once, and diff the re-flushed `.sav` against the injected file: bytes the game rewrites identify sanitizer-owned fields; bytes it preserves identify free fields; a full revert identifies a failed gate. Record RAM-side effects by diffing the loaded struct (once its base address is recovered) and by the field copies in `FUN_08016dbc` (`+0x68..+0x79` source range) for tail-field tests.

Open questions carried forward: the RAM mirror address (literal pointer values unrecovered); the ROM template word at `0x0801737C` (template +4) and whether it tolerates both observed values at `0x04-0x07`; the bodies of thunks `0x0836a3a0/0x0836a3ac/0x0836a388/0x0836a394`; whether `FUN_0801744c/FUN_0801760c` act on the flushed struct; the semantics of the `0x10-0x27` records, the `0x04-0x07` word, and bytes `0x7E/0x7F`; and the untraced gameplay triggers that call `FUN_080172e8/FUN_08017410/FUN_08017054` through unrecovered jump tables.
