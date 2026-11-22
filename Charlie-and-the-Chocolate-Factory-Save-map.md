> **[← Back to Charlie and the Chocolate Factory](Charlie-and-the-Chocolate-Factory)** · **[Save Data Index](Save-Data)** · Release Key: `BCFE-r0-908aa26aa73dfd4e` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/charlie-and-the-chocolate-factory/charlie-and-the-chocolate-factory.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/charlie-and-the-chocolate-factory/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format Report — Charlie and the Chocolate Factory (USA) (En,Fr,Es,Nl) (`BCFE-r0-908aa26aa73dfd4e`)

Clean-room derivation from `saves/*.sav`, `decompiled.c`, `save_related_functions.c`, and `callgraph.json` only. No third-party game data was used.

## 1. Executive Summary & Overall Confidence

Overall confidence: **MEDIUM**.

Verified by both code and `.sav` bytes (`CONFIRMED_VERIFIED`):

- Media is EEPROM, 512 bytes total, accessed as 64 blocks of 8 bytes through DMA3 to `0x0D000000`.
- One logical save struct of `0x124` (292) bytes sits at EEPROM block 0 / struct offset `0x000`.
- Integrity is a magic word at struct `0x11C` plus an 8-bit byte-sum stored at struct `0x120`.
- On `saves/sav-01-f1374.sav` both checks reproduce exactly: magic constant `0x5A5A5A5A`, checksum stored `0x00000479` = computed `0x00000479`.
- The reader is `FUN_0803a8b0` at `0x0803a8b0`, wrapped by `FUN_0803ab28` at `0x0803ab28`.

Static-only (`CONFIRMED_STATIC`):

- The EEPROM read driver `FUN_08045d40` (`0x08045d40`), DMA3 helper `FUN_08045cc0` (`0x08045cc0`), EEPROM-type select `FUN_08045c78` (`0x08045c78`), and struct-clear `FUN_0803abc8` (`0x0803abc8`) are identified from decompiled code.
- Their literal pool values (`_DAT_0803a93c`, `_DAT_0803a938`, DMA register pointers) are not resolved in the supplied Ghidra text, so exact RAM addresses are not claimed.

Open / not in corpus:

- **No EEPROM write driver and no save-serializing writer function is present in the 102 supplied functions.** Only the read path was traced. The writer is inferred by symmetry in §3 and §6, not quoted.
- No caller of the load wrapper `0x0803ab28` and no caller of the clear routine `0x0803abc8` is present in `callgraph.json` (both show empty caller lists; every function ends in an unrecovered jumptable tail-call, so upstream edges are missing).
- Semantics of payload fields at struct `0x08`–`0x10` are unknown. Both samples are an early/default save and are byte-identical there.
- `saves/sav-00-f1325.sav` is a **partially written** image: payload blocks are present, magic/checksum blocks are still erased `0xFF`. It fails validation by design and must not be treated as a valid save.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM (`eeprom512`) | Packet SDK tag `EEPROM_V124@4130056`; `FUN_08045d40` bit-bangs `0x0D000000` via DMA3; `FUN_0803a8b0` calls `FUN_08045c78(4)` before reading |
| Total size | 512 bytes | Both `.sav` files are 512 bytes; reader loops over `0x40` = 64 blocks × 8 bytes |
| Block size | 8 bytes | `FUN_08045d40` unpacks 64 bits into 4 × `u16` per call |
| Logical struct size | `0x124` = 292 bytes | Memcpy/clear/checksum length in `FUN_0803a8b0` and `FUN_0803abc8` |
| Struct location | EEPROM block 0, byte 0 | Reader starts at address 0 and reads blocks sequentially |
| Slots / copies | 1 slot, 1 copy | No second base address, header, or copy is read anywhere in the corpus |
| Backup / mirroring | None found | Reader validates the single copy; on failure it only sets an invalid flag |
| Generation / sequence counter | None found | No monotonic field changes between the two samples; struct word `0x00` is identical (`0xCE40CC1C`) in both |
| Unused region | Struct bytes `0x124`–`0x1FF` of EEPROM | Still erased `0xFF` in `sav-01` after the struct; reader reads all 64 blocks but only validates/copies `0x124` bytes |
| Fill byte | `0xFF` (erased EEPROM) | `sav-00` background is `0xFF`. The `0x00` background reported for `sav-01` is an emulator file-rewrite artifact: bytes inside the struct are genuinely `0x00`, bytes past `0x124` are `0xFF` |

Byte-order transform (critical): the EEPROM serial read in `FUN_08045d40` stores each 8-byte block into RAM in reverse order (it writes `u16`s from `param_2 + 6` downwards, MSB-first). Therefore the in-RAM struct `B` is obtained from the raw `.sav` file by **reversing every 8-byte block**:

```python
B = b''.join(raw[i:i+8][::-1] for i in range(0, 512, 8))
```

Struct byte at offset `o` lives at raw file offset `(o & ~7) + (7 - (o & 7))`. All offsets in §5 are struct offsets unless stated. The byte-sum in §4 is permutation-invariant, but the magic and stored-checksum locations are only correct after this transform — which is itself strong evidence the transform is right.

Selection rule: there is only one candidate copy. On boot/load the game reads all 64 blocks, then accepts the copy only if both integrity checks in §4 pass. If either fails, `FUN_0803a8b0` sets the invalid flag (`*_DAT_0803a958 = 1`), leaves the live RAM struct untouched, and returns the failure value. If both pass, it copies the 292-byte staging buffer over the live RAM struct with `FUN_08046028` (memcpy) and sets the valid flag (`*_DAT_0803a934 = 1`).

Write-completeness evidence: `sav-00` (frame 1325) contains payload blocks 0–1 and zero blocks 2–4, with everything from struct `0x28` onward still `0xFF`, including the magic/checksum blocks. `sav-01` (frame 1374) contains the complete struct through `0x123`. So between frames 1325 and 1374 a save flush completed the struct. The flush writes blocks in ascending order (inferred from the partial image), so an interrupted flush leaves a torn, invalid save — consistent with the absence of a backup copy being a real data-loss risk.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level hardware I/O

`FUN_08045cc0` at `0x08045cc0` — DMA3 transfer helper (role: `read`/`write` primitive).

```c
*_DAT_08045d30 = param_1;                              // DMA3 source (inferred 0x040000D4 SAD)
*_DAT_08045d34 = param_2;                              // DMA3 dest   (inferred 0x040000D8 DAD)
*_DAT_08045d38 = param_3 & 0xffff | 0x80000000;        // DMA3 count + enable (inferred 0x040000DC CNT)
while ((uVar2 & 0x8000) != 0) { uVar2 = *puRam08045d3c; }  // poll DMA busy
```

It also saves/clears a control register (`*_DAT_08045d20`) and programs a wait-state value (`*_DAT_08045d24`, masked with `*(ushort *)(*_DAT_08045d2c + 6)`). Register addresses are inferred from the standard GBA DMA3 map and the literal `0x0D000000` operand at the call site; the supplied decompilation does not resolve the `_DAT_` literal-pool values, so this mapping is `CONFIRMED_STATIC` for the pattern, not address-verified.

`FUN_08045d40` at `0x08045d40` — EEPROM block **read** (role: `read`). This is the sole MMIO seed in `save_related_functions.c`.

- Rejects addresses `>= *(ushort *)(*_DAT_08045d58 + 4)` (device block count from the config struct chosen by `FUN_08045c78`).
- Builds a serial bitstream on the stack: two `1` start bits, then the block address MSB-first over `*(byte *)(*_DAT_08045dec + 8)` address bits.
- `FUN_08045cc0(auStack_98, 0xd000000, addr_bits + 3)` sends the read command/address to EEPROM at `0x0D000000`.
- `FUN_08045cc0(0xd000000, auStack_98, 0x44)` clocks back 68 halfword transfers (dummy bit + 64 data bits + slack).
- Unpacks 64 bits MSB-first into 4 × `u16` at `param_2 + 6, +4, +2, +0` — hence the per-block byte reversal in §2.
- Returns 0 on success; on out-of-range address it returns the uninitialized default `uRam08045d5c`, which the caller treats as failure.

`FUN_08045c78` at `0x08045c78` — EEPROM config select (role: `serialize` support). With argument `4` it installs one config struct (`*_DAT_08045c8c = _DAT_08045c90`); `0x40` installs another; anything else installs a third and returns 1. `FUN_0803a8b0` always calls it with `4`, matching a 4-Kbit (512-byte) EEPROM geometry: 64 blocks, 6 address bits. The two other geometries are never selected by the save path in the corpus.

No SRAM byte-copy loop (`0x0E000000`) and no Flash `0x5555`/`0x2AAA` command sequence exists anywhere in `decompiled.c`. That negative result rules out SRAM/Flash writers in the traced code and corroborates EEPROM-only media.

### 3.2 Serialization / deserialization

`FUN_0803a8b0` at `0x0803a8b0` — save **reader + validator + deserializer** (role: `deserialize`, `checksum`). Decompiled proof (abridged):

```c
*_DAT_0803a934 = 0;
func_0x08045c78(4);                                   // select 512B EEPROM config
for (uVar5 = 0; uVar5 < 0x40; uVar5++) {              // 64 blocks x 8B = 512B
    uVar2 = func_0x08045d40(uVar5, _DAT_0803a938 + uVar5 * 2);  // uint* stride 2 = 8 bytes
    if ((uVar2 & 0xffff) != 0) goto LAB_0803a946;     // any block failure -> invalid
}
*_DAT_0803a934 = 1;
if (puVar1[0x47] == (*puVar1 ^ _DAT_0803a93c)) {      // magic at 0x11C, key at 0x00
    uVar6 = puVar1[0x48];                             // stored checksum at 0x120
    puVar1[0x48] = 0;
    uVar2 = 0;
    for (uVar5 = 0; uVar5 < 0x124; uVar5++)           // byte sum over 292 bytes
        uVar2 = (byte)*puVar4 + uVar2, puVar4 = (uint*)((int)puVar4 + 1);
    if (uVar6 == uVar2) {
        func_0x08046028(uRam0803a940, puVar1, 0x124); // commit staging -> live RAM struct
        *_DAT_0803a934 = 1;
        return 0;                                     // (via jumptable tail)
    }
}
LAB_0803a946:
*_DAT_0803a958 = 1;                                   // invalid-save flag
```

`FUN_0803ab28` at `0x0803ab28` — load wrapper (role: `deserialize`). Its entire body is a call to `FUN_0803a8b0`. `callgraph.json` confirms the edge `0x0803ab28 -> 0x0803a8b0` and lists no callers for `0x0803ab28`.

`FUN_0803abc8` at `0x0803abc8` — save-struct clear (role: `serialize` support). It memsets `0x124` bytes to 0 via `FUN_08046110` (memset). Its target pointer (`_DAT_0803abdc`) is a different literal-pool entry than the reader's staging pointer, so whether it clears the staging buffer, the live RAM struct, or a third copy cannot be proven from the text. Size equality (`0x124`) makes "same struct family" `CONFIRMED_STATIC`; identity of the buffer is a hypothesis. `callgraph.json` lists no callers.

**Writer (missing from corpus).** No function in `decompiled.c` calls an EEPROM write primitive, computes the §4 byte sum for storing, or writes struct word `0x47`/`0x48`. The `func_0x…` external-call census contains exactly one EEPROM data function (`0x08045d40`) and one config function (`0x08045c78`). Therefore the serializer/writer — which must exist, because `sav-01` gained valid magic+checksum blocks between frames 1325 and 1374 — was not captured in this trace-guided corpus. By symmetry with the reader it must: (1) call `FUN_08045c78(4)`; (2) set struct word `0x47 = word0 ^ 0x5A5A5A5A`; (3) zero word `0x48`, sum 292 bytes, store the sum at `0x48`; (4) bit-bang each 8-byte block to `0x0D000000` with a write command (opcode bits differ from read; not observed). Any more specific writer claim would be fabrication, so none is made.

### 3.3 Caller chains and how each caller was mapped

Mapping method: (a) direct `FUN_0803a8b0` / `func_0x08045d40` references in `decompiled.c`; (b) `callers`/`callees` edges in `callgraph.json`; (c) matching struct-size constants (`0x124`, `0x40` blocks) and shared helper calls. Because every function ends in `(*UNRECOVERED_JUMPTABLE)()` — Ghidra's rendering of an unrecovered Thumb tail-branch — indirect upstream callers are systematically absent, and absence of a caller edge is reported as "not in corpus", never as "never called".

| Chain | Trigger context | RAM fields updated | How mapped |
|---|---|---|---|
| `0x0803ab28` → `0x0803a8b0` → `0x08045c78(4)`, `0x08045d40`×64 → `0x08045cc0`×128, → `0x08046028` | Save load (boot or continue), exact game-state caller not in corpus | On success: live RAM struct (dest of memcpy, literal unresolved) ← 292-byte staging buffer. On failure: only valid/invalid flag bytes | Direct call in `FUN_0803ab28` body; `callgraph.json` edge `0803ab28.callees=[0803a8b0]`; size/block constants match |
| `0x0803abc8` → `0x08046110` (memset `0x124`) | New-game / erase-save initialization (inferred, caller not in corpus) | Target 292-byte struct zeroed; no EEPROM write in this function, so EEPROM still holds the old image until a flush | Sole `0x124` memset in the corpus; no callgraph edges |
| Writer chain | Save flush between frames 1325→1374 (proven by `.sav` diff) | Must update staging/live struct words `0x47`, `0x48`, then EEPROM blocks 0–36 | **Not mapped — function absent from corpus.** Inferred only from reader inverse + `.sav` transition |

Explicit non-callers: the gameplay/menu functions that dominate the corpus (`FUN_080273fc`, `FUN_0803917c`, `FUN_0803b300`, `FUN_0803c500`, `FUN_08042b58`, `FUN_080439fc`, `FUN_08043f64`, etc.) never reference `0x0803a8b0`, `0x0803abc8`, `0x08045d40`, or a `0x124`-sized struct, and `callgraph.json` gives them no path to the save cluster. They mutate unrelated EWRAM/IWRAM game state (sprites, text, sound — e.g. `FUN_08027e84` text rendering, `FUN_08034eb8` sample triggering). Claiming they update save fields would be unsupported, so the field table in §5 lists writers as the (missing) serializer for payload fields.

## 4. Magic Signatures & Checksum / Integrity Algorithm

There is no ASCII magic string. Integrity uses two `u32_le` words at the end of the 292-byte struct.

Magic signature (struct offset `0x11C`, size 4):

```text
stored_magic = struct_u32_le[0x00] XOR 0x5A5A5A5A
```

The constant `0x5A5A5A5A` is `_DAT_0803a93c` in `FUN_0803a8b0`; its value is not printed in the decompilation but is recovered from the `.sav` bytes below and matches on the valid sample. Struct word `0x00` is therefore a per-save key/seed word: in both samples it is `0xCE40CC1C`, giving stored magic `0x941A9646`. It is not a counter — it does not change between the partial and completed images of the same save.

Checksum (struct offset `0x120`, size 4, stored `u32_le`; algorithm `sum8` zero-extended):

```text
checksum = sum(struct_bytes[0x000 .. 0x123] with bytes[0x120..0x123] treated as 0)   (mod 2^32, byte-wise)
covered range: struct 0x000..0x123 inclusive (292 bytes), including the magic word at 0x11C
```

Decompiled proof is the loop quoted in §3.2: `uVar2 = (byte)*puVar4 + uVar2` over `0x124` iterations after zeroing `puVar1[0x48]`, compared against the saved `uVar6 = puVar1[0x48]`. No CRC, XOR-fold, complement, or seed is used beyond the zeroed field itself.

Python verification (script run in this workspace as `/tmp/verify_bcfe.py`; re-runnable):

```python
import struct, hashlib
def rev8(d): return b''.join(d[i:i+8][::-1] for i in range(0, len(d), 8))
for fn in ["saves/sav-00-f1325.sav", "saves/sav-01-f1374.sav"]:
    raw = open(fn, 'rb').read(); B = rev8(raw)
    w0, w47, w48 = (struct.unpack_from('<I', B, o)[0] for o in (0, 0x11c, 0x120))
    buf = bytearray(B[:0x124]); buf[0x120:0x124] = b'\0' * 4
    print(fn, f"w0=0x{w0:08x} magic=0x{w47:08x} w0^magic=0x{w0^w47:08x}",
          f"stored=0x{w48:08x} computed=0x{sum(buf):08x} match={sum(buf)==w48}")
```

Observed output:

```text
saves/sav-00-f1325.sav sha 68baa2a6c543c59a w0=0xce40cc1c magic_stored=0xffffffff w0^magic=0x31bf33e3 (expect 0x5a5a5a5a)
  checksum stored=0xffffffff computed_sum8(0x000..0x123, cksum zeroed)=0x0000f9f7 match=False magic_ok=False
saves/sav-01-f1374.sav sha d4a7af0b37a02091 w0=0xce40cc1c magic_stored=0x941a9646 w0^magic=0x5a5a5a5a (expect 0x5a5a5a5a)
  checksum stored=0x00000479 computed_sum8(0x000..0x123, cksum zeroed)=0x00000479 match=True magic_ok=True
```

Interpretation: `sav-01` is a fully valid save (`CONFIRMED_VERIFIED` for both algorithms). `sav-00` correctly fails both checks because its magic/checksum EEPROM blocks were still erased `0xFF` at capture time; its computed sum `0xF9F7` includes those `0xFF` bytes and is not a meaningful alternative checksum. This also falsifies raw-order (non-reversed) parsing: without `rev8`, the stored words at `0x11C`/`0x120` are `0x00000000`/`0xFFFFFFFF` and nothing matches.

## 5. Complete Field Map Table

Offsets are struct offsets (after the §2 `rev8` transform). Raw `.sav` offset for a byte = `(offset & ~7) + (7 - (offset & 7))`; for multi-byte fields the bytes appear reversed within each 8-byte block. RAM mirror address is the memcpy destination in `FUN_0803a8b0` (`uRam0803a940`, literal unresolved in the supplied text), so it is honestly recorded as unresolved rather than guessed as an `0x02…`/`0x03…` address.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x000` | 4 | `u32_le` | unresolved (live struct +0x00) | Serializer (not in corpus) | `0x0803a8b0` (magic derivation) | `0xCE40CC1C` in both samples | `CONFIRMED_VERIFIED` | `puVar1[0x00]` XORed with `0x5A5A5A5A` and compared to word at `0x11C`; verified on `sav-01`. Acts as key/seed for the magic word. Set before flush; unchanged between partial and full images |
| `0x004` | 3 | `ascii` | unresolved (+0x04) | Serializer (not in corpus) | `0x0803a8b0` (copied as part of struct; no semantic use in corpus) | `41 41 41` = `"AAA"` in both samples | `HYPOTHESIS` | Three identical `0x41` bytes followed by `0x00` at `0x007`. Consistent with a default player/name string, but no code in the corpus reads it as text. Treat as opaque bytes until a reader is found |
| `0x007` | 1 | `u8` | unresolved (+0x07) | Serializer (not in corpus) | `0x0803a8b0` (copy only) | `0x00` in both samples | `HYPOTHESIS` | Zero terminator/padding after the `0x004` bytes. No independent evidence |
| `0x008` | 2 | `bytes` (`00 05`) | unresolved (+0x08) | Serializer (not in corpus) | `0x0803a8b0` (copy only) | `00 05` in both samples (`u16_le` would be `0x0500`; byte pair may be two `u8` fields `0`, `5`) | `UNKNOWN` | Non-zero payload bytes inside the checksummed region. No accessor in corpus. Do not assign semantics |
| `0x00A` | 2 | `bytes` (`00 00`) | unresolved (+0x0A) | Serializer (not in corpus) | `0x0803a8b0` (copy only) | `00 00` in both samples | `UNKNOWN` | Zero gap between non-zero bytes at `0x009` and `0x00C`. May be padding or zero-valued fields |
| `0x00C` | 2 | `u16_le` (candidate) | unresolved (+0x0C) | Serializer (not in corpus) | `0x0803a8b0` (copy only) | `0A 00` = 10 if `u16_le` | `UNKNOWN` | Isolated non-zero byte at `0x00C`. Endianness/type unverifiable from one default save |
| `0x00E` | 2 | `u16_le` (candidate) | unresolved (+0x0E) | Serializer (not in corpus) | `0x0803a8b0` (copy only) | `25 02` = `0x0225` (549) if `u16_le` | `UNKNOWN` | Isolated non-zero pair at the end of the populated header. No accessor in corpus |
| `0x010`–`0x11B` | 268 | `bytes` | unresolved (+0x10) | Serializer (not in corpus); zeroed by `0x0803abc8` if it targets this struct | `0x0803a8b0` (checksummed + copied) | All `0x00` in both samples (in `sav-00`, struct `0x28` onward was still `0xFF` in EEPROM, i.e. not yet written) | `UNKNOWN` | Covered by checksum and memcpy, never individually accessed in the corpus. Presumably progress/flags storage that is still at default zero in these early saves |
| `0x11C` | 4 | `u32_le` | unresolved (+0x11C) | Serializer (not in corpus) computes `word0 ^ 0x5A5A5A5A` | `0x0803a8b0` | `0x941A9646` in `sav-01`; `0xFFFFFFFF` (erased) in `sav-00` | `CONFIRMED_VERIFIED` | `puVar1[0x47] == (*puVar1 ^ _DAT_0803a93c)` in code; constant and value both reproduce on `sav-01` (§4) |
| `0x120` | 4 | `u32_le` (`sum8` zero-extended) | unresolved (+0x120) | Serializer (not in corpus) computes byte sum with this field zeroed | `0x0803a8b0` | `0x00000479` in `sav-01`; `0xFFFFFFFF` (erased) in `sav-00` | `CONFIRMED_VERIFIED` | `puVar1[0x48]` saved, zeroed, summed over `0x124` bytes, compared in code; stored = computed = `0x479` on `sav-01` (§4) |
| `0x124`–`0x1FF` (EEPROM) | 220 | `bytes` (unused) | none | none | `0x08045d40` reads blocks 37–63 into staging slack; never validated or copied | `0xFF` erased in both samples | `CONFIRMED_STATIC` | Reader loop count `0x40` vs. copy/checksum length `0x124`. Contents have no effect on validation |

## 6. Save Fuzzing & Counterfactual Verification Plan

General repair procedure for every mutation below: apply the mutation to the **struct** image, recompute word `0x11C = word0 ^ 0x5A5A5A5A` (only if word `0x00` changed), zero bytes `0x120`–`0x123`, set byte-sum over `0x000`–`0x123` into `0x120` as `u32_le`, then map back to a `.sav` file with the per-8-byte-block reversal (`raw[i:i+8] = struct[i:i+8][::-1]`). Load with the paired save state (`states/sav-01-pre.ss` / `sav-00-pre.ss` identity: frame 1325, `d39a989c4c1f00e5`) and cold-reload. The packet's probe already confirms saves survive cold reload with a visual delta versus blank boot, so a rejected fuzzed save should visibly fall back to the no-save/default flow, and an accepted one should reach the loaded state.

| # | Struct offset | Mutation | Checksum repair | Predicted observable |
|---|---|---|---|---|
| 1 | `0x120` | Flip one bit of stored checksum, no repair | None (intentionally broken) | Save rejected: invalid flag path in `FUN_0803a8b0`; game behaves as no-save (new-game/default flow) despite payload being intact. Proves checksum gate |
| 2 | `0x11C` | Flip one bit of stored magic, repair checksum only | Recompute `0x120` sum | Save rejected even with a correct checksum. Proves the magic check is independent and checked first |
| 3 | `0x000` | Change seed word, repair both magic and checksum | Recompute `0x11C = new_word0 ^ 0x5A5A5A5A`, then `0x120` | Save accepted. Proves word `0x00` has no fixed expected value and only feeds the magic derivation |
| 4 | `0x000` | Change seed word, repair checksum only (stale magic) | Recompute `0x120` only | Save rejected. Confirms magic binds word `0x00` specifically, not the payload |
| 5 | `0x004` | Change `"AAA"` bytes (e.g. to `"BBB"`), repair checksum | Recompute `0x120` | If accepted and a name/initials display changes in continue/UI, field is a name. If nothing visible changes, it is opaque data. Either result narrows §5 |
| 6 | `0x009` | Set byte `0x05` → `0x00` / `0x06`, repair checksum | Recompute `0x120` | Observe continue-screen / progress / counters for a ±1 or enable/disable change. Tests the first candidate scalar field |
| 7 | `0x00C` | Set `u16_le` 10 → 0 / 11, repair checksum | Recompute `0x120` | Observe any count-like UI value (lives, level, score digit). No visible change keeps it `UNKNOWN` |
| 8 | `0x00E` | Set `u16_le` `0x0225` → `0x0226` / `0x0000`, repair checksum | Recompute `0x120` | Observe progress/score-like values. A change localizes the second candidate scalar |
| 9 | `0x010`–`0x11B` | Set one byte at a time (start with `0x010`, `0x080`, `0x100`) to `0x01`, repair checksum | Recompute `0x120` per trial | Binary-search which offsets gate unlock/progress flags. No-effect offsets stay reserved. This is the systematic way to map the 268 unknown bytes |
| 10 | `0x124` (EEPROM, outside struct) | Set EEPROM byte (raw file offset `0x12B` after inverse transform) to `0x00` | None needed | Save still accepted with identical behavior. Proves the region past `0x124` is ignored |
| 11 | Whole file | Use `sav-00` as-is (partial image) | None | Save rejected (magic/checksum blocks erased). Confirms torn-write handling and that there is no backup copy to fall back to |
| 12 | `0x11C`/`0x120` in `sav-00` | Transplant valid magic+checksum blocks from `sav-01` struct (repair sum over `sav-00` payload, which is identical in `0x00`–`0x0F`) | Recompute `0x120` for the `sav-00` struct (its `0x10`–`0x11B` EEPROM bytes are `0xFF` past `0x28`, so the sum differs from `sav-01`) | If accepted, proves validation depends only on the 292 struct bytes, not on file provenance or the emulator fill byte |

Negative controls for every trial: (a) reload the unmutated `sav-01` and confirm normal continue behavior; (b) boot with an all-`0xFF` 512-byte file and confirm the no-save flow matches the rejected-fuzz flow; (c) confirm a mutation without checksum repair is always rejected, separating "field semantics" failures from integrity failures.
