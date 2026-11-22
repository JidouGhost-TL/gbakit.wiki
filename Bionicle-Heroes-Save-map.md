> **[← Back to Bionicle Heroes](Bionicle-Heroes)** · **[Save Data Index](Save-Data)** · Release Key: `BIHP-r0-a199b7d391f34608` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/bionicle-heroes/bionicle-heroes.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/bionicle-heroes/save-format.json) (`gbakit-save-research/1`).

# Bionicle Heroes (Europe) (En,Fr,De,Es,It,Da) — Clean-Room GBA Save Format Report

- Release key: `BIHP-r0-a199b7d391f34608`
- Game code / header family: `BIHP` / `BIH`
- ROM SHA-256: `a199b7d391f346084a4eaa5703d5d14d423c55acaae0ee70977679fdefbf7b19`
- Engine/SDK community: `comm-006`
- Corpus: `saves/cap-00-future-0.sav`, `saves/cap-01-retained-3.sav` (512 B each), `ghidra/decompiled.c` (291 functions), `ghidra/callgraph.json`, `ghidra/save_related_functions.c` (3 MMIO seeds, 5 functions)
- Method note: every claim below is labelled **verified** (decompiled code *and* `.sav` bytes agree), **static-only** (code only), or **hypothesis/unknown**. No third-party game-specific source was used.

Key transform used throughout (proven in §4): the `.sav` file does **not** byte-match the RAM mirror. Each 8-byte EEPROM block appears in the file with its bytes **reversed within the block**, because the EEPROM read/write bitstreams (`FUN_080459d0` / `FUN_08045a94`) reverse word order and pack bits MSB-first. Thus `RAM[i] = sav[(i//8)*8 + 7 - (i%8)]`, file offsets in this report are `.sav` offsets unless prefixed "RAM".

---

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven (verified, code + both `.sav` files):

- Media is EEPROM 4K (512 B, 64 blocks of 8 B), filled with `0xFF`.
- Geometry is a single 24-byte global header at `0x00` plus three independent 160-byte slots at `0x18`, `0xB8`, `0x158`, plus one never-addressed tail block at `0x1F8`.
- Header magic, header integrity algorithm, and the exact reason the two samples differ (one flag byte + compensating checksum) are fully proven and recomputed in Python in §4.
- The complete low-level EEPROM-over-DMA3 I/O stack and every recovered caller of it are traced in §3.
- All three slots in both samples are empty/invalid: they contain only an 8-byte boot-time stamp over erased `0xFF`, and their checksums do not validate — which is itself verified against the validator code.

Still open (why not HIGH):

- No populated profile exists in the corpus, so the 160-byte slot payload layout (progress, levels, currency, …) is **unmapped — UNKNOWN**, not guessed.
- No full-slot (160-byte) writer was recovered; only header writes and the 8-byte slot stamp reach the EEPROM write API in the 291-function export.
- The absolute RAM address of the save-manager struct is hidden behind unresolved Ghidra `_DAT_` placeholders, so `ram_addr` is honestly `null` in `save-format.json`.
- Entry callers of the init and settings-flush functions are dispatched through unrecovered jumptables (`callgraph.json` lists no callers for them).

## 2. Physical Media, Slot Geometry & Redundancy

| Region | .sav offset | Size | EEPROM blocks | Role |
|---|---|---|---|---|
| Global header | `0x00` | `0x18` (24 B) | 0–2 | Single global config + magic + checksum |
| Slot 0 | `0x18` | `0xA0` (160 B) | 3–22 | Profile slot |
| Slot 1 | `0xB8` | `0xA0` (160 B) | 23–42 | Profile slot |
| Slot 2 | `0x158` | `0xA0` (160 B) | 43–62 | Profile slot |
| Tail | `0x1F8` | `0x08` | 63 | Never addressed; all `0xFF` |

- Total size 512 B = EEPROM 4K (`media.kind = eeprom512`). SDK save tags in ROM: none detected (per PACKET; the EEPROM library here is identified by code structure and the `0x0D000000` DMA port, not by an SDK string).
- Fill byte `0xFF` everywhere outside the active ranges listed in `saves/hexdump_and_diffs.txt` (31 B header area, 6 B at `0xB8`, 5 B at `0x158` — the last-block stamps; see §5).
- Address arithmetic proof: `FUN_080387c4` loads a slot with `FUN_08008b64((slot*0x14+3)*8, 0xA0, buf)`, i.e. byte offsets `0x18 / 0xB8 / 0x158` with stride `0xA0`; `FUN_080383a4` stamps first blocks starting at `iVar5 = 0x18`, incrementing `0xA0`. Writes and reads inside `FUN_08008b64`/`FUN_08008bcc` convert byte addresses to block addresses with `>> 3`.
- Redundancy: **none**. There is one header copy and one copy per slot; no backup/mirror region, no A/B generation scheme, and no sequence/generation counter was found in code or bytes. Integrity comes only from the per-region sum (§4). If the header fails validation at boot, `FUN_080383a4` recreates it from a ROM template (`FUN_08038830`) and re-stamps the slots — destructive repair, not failover.
- Selection rule: a slot is usable iff `FUN_0803880c(slot, 0xA0) == 0` (`FUN_08038798` stores this as a bool at manager `+0x34+slot`). The header is usable iff that sum is 0 **and** the first 8 RAM bytes match the template (`FUN_08038348`). There is no "newest wins" logic; slots are independent.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Low-level hardware I/O (EEPROM serial via DMA3)

- `FUN_08045950(src, dst, count)` — DMA3 driver. It saves bus/IRQ state, writes the DMA3 register block at `0x040000D4` (source, destination, `CNT = count | 0x80000000`), polls the busy bit (`CNT & 0x8000`), then restores state. Both EEPROM directions funnel through it with the EEPROM port `0x0D000000` as one endpoint (callers: `FUN_080459d0`, `FUN_08045a94`).
- `FUN_080459d0(block, buf)` — EEPROM **read** of one 8-byte block. It rejects `block >= *(u16*)(eeprom_desc+4)`, builds a bitstream of start bits `1,1` followed by the block address MSB-first (width `*(u8*)(desc+8)`), DMAs `addr_bits+3` units to `0x0D000000`, DMA-reads `0x44` units back, and extracts 64 data bits into 4 `u16`s stored in **reverse word order**. This reversal is exactly why each 8-byte block is byte-reversed between RAM and `.sav` (see §4).
- `FUN_08045a94(block, buf, wait_flag)` — EEPROM **write** of one 8-byte block. It expands the 4 `u16`s and the address into a write bitstream, DMAs `addr_bits + 0x43` units to `0x0D000000`, then polls the EEPROM ready bit (`0x0D000000 & 1`) against a timer-derived timeout (`0x88` ticks).
- `FUN_08045a80(block, buf)` — write wrapper calling `FUN_08045a94(block, buf, 1)`.
- `FUN_08045bf4(block, buf)` — **verify**: re-reads the block via `FUN_080459d0` and compares 4 `s16`s; returns `0` on match, `0x8000` on mismatch.
- `FUN_08045908(type)` — EEPROM type/config select. Called with `4` by `FUN_08008c44`; it installs the descriptor whose `+4`/`+8` fields bound block numbers and give the address-bit width. (Descriptor constants themselves are static-only; 64-block geometry is corroborated by the 512-byte media and max block 62 actually addressed.)
- `FUN_08008c44` / `FUN_08008c8c` — session open/close: save and restore the bus/WAITCNT state around EEPROM access; open gates every transfer on `FUN_08045908(4) == 0`. Note `FUN_08045ea8` in the seed file is an unrelated integer-division helper (it calls `func_0x08045d5c` on divide-by-zero) and plays no save role.

### 3.2 Block API

- `FUN_08008b64(byte_addr, len, buf)` — read API. `addr>>3` and `len>>3` give the block count; per block it retries `FUN_080459d0` up to 3 times, advancing `buf += 8`, `block++`. Returns 1 on success.
- `FUN_08008bcc(byte_addr, len, buf)` — write API. Per block: `FUN_08045a80` write + `FUN_08045bf4` verify, up to 3 retries. Returns 1 on success.
- Exhaustive grep of `ghidra/decompiled.c` shows the only `FUN_08008bcc` call sites are the header writes in `FUN_080382dc`/`FUN_08038830` (24 B at 0) and the slot stamps in `FUN_080383a4` (8 B each) — a negative result that matters for §5: **no 160-byte slot write exists in this export**.

### 3.3 Checksum routine

- `FUN_0803880c(short *p, u32 len)` — returns the `s16`-truncated sum of `len>>1` little-endian `s16`s. Validity everywhere is "sum == 0"; writers store the negated partial sum in the last word (details in §4).

### 3.4 Save-manager functions and ALL traced callers

Mapping method, stated once and used for every row: (a) exact textual `func_0x…`/`FUN_…` call sites grepped in `ghidra/decompiled.c` (line numbers cited), (b) `callers`/`callees` edges in `ghidra/callgraph.json`, (c) agreement of the two. Where both sources show no caller, the function is reached only through the pervasive `UNRECOVERED_JUMPTABLE` tail-dispatch and is reported as *entry, caller not recovered* rather than inventing one.

| Function | Role | Traced callers | How it mutates RAM before flush |
|---|---|---|---|
| `FUN_080383a4` | Save-system init | none recovered (entry) | Allocates the `0xA0` slot buffer (`FUN_0802b188(0xA0)`) at manager `+0x18`. If `FUN_08038348` fails: `FUN_08038830` creates the header, `FUN_08038414` memsets the slot buffer to 0, then it sets `buffer[slot] = 0xFF` cumulatively and writes one 8-byte block at `0x18/0xB8/0x158`. Finally calls `FUN_0803e278(manager byte +10)` and `FUN_08038730`. |
| `FUN_08038348` | Header validate | `FUN_080383a4` (decompiled.c:6669) | Reads 24 B at EEPROM 0 into the RAM header buffer; returns success only if `FUN_0803880c == 0` and the first 8 RAM bytes equal the template (8-byte loop, decompiled.c:6630–6640). Clears the flag on magic mismatch. |
| `FUN_08038830` | Header create | `FUN_080383a4` (decompiled.c:6671) | `FUN_0802b358` memcpy's the 24-byte template into RAM, sums 12 `s16`s, stores `word[11] = -sum`, then `FUN_08008bcc(0, 0x18)` flushes. |
| `FUN_080382dc` | Header load/flush | `FUN_08020a58` (decompiled.c:4239) | Zeroes RAM header word 11, sets it to `-FUN_0803880c(header, 0x18)`, reads the EEPROM header to the stack, compares 6 `u32`s; only if different, writes the RAM header back with `FUN_08008bcc(0, 0x18, RAM)`. This is the sole header write-back path. |
| `FUN_08020a58` | Settings → header | none recovered (entry) | Packs a 5-byte source record into the header: byte 8 = src[0], byte 9 = src[1], byte 10 = src[3], byte 13 bit 7 = src[2], byte 14 = src[4], and **forces byte 11 = 1**; then `FUN_0803cf20(); FUN_080382dc(); FUN_0803cf2c()` (the pair call `FUN_08042718`/`FUN_080426e8`, bodies unresolved — likely a lock/guard). Its inverse unpacker is `FUN_08020d58`, which reads bytes 8, 9, 13>>7, 10, 14 back into a 5-byte record — confirming these are live global-config fields, though their gameplay semantics (language? sound? difficulty?) are unknown. |
| `FUN_080383fc` | Header field setter | none recovered | Sets manager byte `+10` from `FUN_0803e2f4()` (a one-byte global getter) and byte `+11 = 1`. It does **not** flush; a later `FUN_080382dc` does. Supporting evidence that byte 11 is a "header dirty/applied" flag. |
| `FUN_08038730` | Load all slots | `FUN_080383a4` (decompiled.c:6683) | For slot 0–2 under the `FUN_0803cf20/2c` guard: `FUN_080387c4` loads, `FUN_08038798` validates. If valid and the `+0x34+slot` bool is set, it points manager `+0x3c` at the slot buffer, zeroes `+0x40`, and calls `func_0x08020d7c` on an 8-byte-per-slot descriptor (stride 8); otherwise it memsets that descriptor to 0. `func_0x08020d7c` has no recovered body in this export. |
| `FUN_080387c4` | Slot load | `FUN_08038730` (decompiled.c:6747) | `FUN_08008b64((slot*0x14+3)*8, 0xA0, *(manager+0x18))`. Read-only; no RAM mutation beyond the buffer. |
| `FUN_08038798` | Slot validate | `FUN_08038730` (decompiled.c:6750) | `*(bool*)(manager+0x34+slot) = (FUN_0803880c(slotbuf, 0xA0) == 0)`. |
| `FUN_08038414` | Slot buffer clear | `FUN_080383a4` (decompiled.c:6672) | `FUN_0802b2ec(*(manager+0x18), 0, 0xA0)` — memset to **0**, not `0xFF`. |
| `FUN_0803880c` | Checksum | `FUN_080382dc`, `FUN_08038348`, `FUN_08038798`, `FUN_08038830` | Pure; see §4. |

Manager struct (static-only layout, base address unresolved): `+0x00..0x17` header mirror (inferred because `FUN_080382dc`/`FUN_08038830` operate on a 24-byte buffer whose `+0x18` neighbour is the slot-buffer pointer allocated by `FUN_080383a4`), `+0x18` slot-buffer pointer, `+0x34` three slot-valid bools, `+0x3c/+0x40` current-slot pointers. Bytes `+10/+11` are also poked by `FUN_080383a4`/`FUN_080383fc` in ways consistent with the header mirror starting at `+0`.

### 3.5 Caller chains (summary)

1. Boot: `… → FUN_080383a4 → FUN_08038348 → FUN_08008b64 → FUN_080459d0 → FUN_08045950(DMA3→0x0D000000)`.
2. Boot repair: `FUN_080383a4 → FUN_08038830 → FUN_08008bcc → FUN_08045a80 → FUN_08045a94 → FUN_08045950`, plus `FUN_08008bcc` verify via `FUN_08045bf4 → FUN_080459d0`.
3. Boot slot scan: `FUN_080383a4 → FUN_08038730 → FUN_080387c4/FUN_08038798 → FUN_0803880c`.
4. Settings save: `… → FUN_08020a58 → FUN_080382dc → FUN_08008bcc → …` (chain 2's write path). This chain fully explains the only difference between the two samples (§4).

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic

- File bytes at `0x00–0x07`: `31 45 41 42 47 4F 49 42` = ASCII `"1EABGOIB"` in **both** samples.
- After the proven per-block reversal, the RAM magic is `"BIOGBAE1"` (`42 49 4F 47 42 41 45 31`).
- Code proof: `FUN_08038348` compares the first 8 RAM bytes after EEPROM read against a template, byte by byte (decompiled.c:6630–6640), and `FUN_08038830` installs the header from that template. `verified_in_code = true`, `verified_in_sav = true`.

### 4.2 The block-reversal transform (why file ≠ RAM)

Two independent proofs:

1. Code: `FUN_080459d0` stores the four reconstructed `u16`s of a block in descending address order (`puVar6 = buf+6`, decrementing), and `FUN_08045a94` builds its write bitstream in the mirrored order. A RAM block `[b0..b7]` therefore appears on the wire/file as `[b7..b0]`.
2. Bytes: `FUN_080383a4` stamps each empty slot by zeroing a 160-byte buffer, setting `buffer[slot]=0xFF` (cumulatively, reusing the same buffer), and writing the first 8 bytes. Predicted RAM stamps are `FF 00…`, `FF FF 00…`, `FF FF FF 00…`; the file shows exactly their reversals (`00…00 FF`, `00… FF FF`, `00… FF FF FF`) at `0x18`, `0xB8`, `0x158`. No other transform fits all three slots simultaneously.

### 4.3 Exact checksum algorithm

From `FUN_0803880c` (decompiled.c:6814–6832), `FUN_080382dc` (6584–6586) and `FUN_08038830` (6850–6858):

```
sum = 0 (s16, truncated each add)
for i in 0 .. (len/2 - 1):  sum = (s16)(sum + le_s16(p + 2*i))
valid  <=>  sum == 0
writer:  last_word = (u16)(-sum_of_all_words_with_last_word_zeroed)
```

- Header: len `0x18`, 12 words, stored word = index 11 at RAM `0x16`. In file terms the stored numeric value appears as big-endian `u16` at `0x10` (RAM low byte `0xD0` sits at file `0x11`, high byte at `0x10`), so equivalently: **sum of the twelve `u16_be` at file `0x00..0x17` ≡ 0 (mod 65536)**.
- Slots: same routine over `0xA0` bytes / 80 words (`FUN_08038798`). The stored-word position for a full slot write is *presumed* to be the last word by header analogy — the writer itself was not recovered, so this is static-only.
- No CRC, XOR fold, seed, or complement beyond the two's-complement negation exists in the traced code.

### 4.4 Python verification against the real `.sav` files (actual output)

Script (run in this workspace):

```python
import struct, hashlib, pathlib
def ram(d):
    out = bytearray()
    for i in range(0, len(d), 8): out += d[i:i+8][::-1]
    return bytes(out)
for fn in sorted(pathlib.Path('saves').glob('*.sav')):
    d = fn.read_bytes(); r = ram(d)
    print(fn.name, len(d), hashlib.sha256(d).hexdigest()[:16])
    for name, seg in [('header', r[:0x18]), ('slot0', r[0x18:0xB8]),
                      ('slot1', r[0xB8:0x158]), ('slot2', r[0x158:0x1F8])]:
        ws = struct.unpack(f'<{len(seg)//2}H', seg)
        print(f"  {name}: sum={sum(ws)&0xFFFF:#06x} stored_last={ws[-1]:#06x} "
              f"neg(sum_excl_last)={(-sum(ws[:-1]))&0xFFFF:#06x} valid={sum(ws)&0xFFFF==0}")
```

Observed output (verbatim):

```
cap-00-future-0.sav 512 fe57cd71b3c1884b
  header: sum=0x0000 stored_last=0xf6d0 neg(sum_excl_last)=0xf6d0 valid=True
  slot0: sum=0x00b3 stored_last=0xffff neg(sum_excl_last)=0xff4c valid=False
  slot1: sum=0xffb3 stored_last=0xffff neg(sum_excl_last)=0x004c valid=False
  slot2: sum=0x00b2 stored_last=0xffff neg(sum_excl_last)=0xff4d valid=False
cap-01-retained-3.sav 512 5ab451b2c7f85592
  header: sum=0x0000 stored_last=0xf5d0 neg(sum_excl_last)=0xf5d0 valid=True
  slot0: sum=0x00b3 stored_last=0xffff neg(sum_excl_last)=0xff4c valid=False
  slot1: sum=0xffb3 stored_last=0xffff neg(sum_excl_last)=0x004c valid=False
  slot2: sum=0x00b2 stored_last=0xffff neg(sum_excl_last)=0xff4d valid=False
```

Interpretation:

- Header checksum is **CONFIRMED_VERIFIED** on both samples: computed `0xF6D0`/`0xF5D0` equals stored.
- The inter-sample diff is exactly 2 bytes: file `0x0C` (`00→01`, i.e. RAM byte 11 `0→1`, the flag forced by `FUN_08020a58`) and file `0x10` (`F6→F5`, the checksum high byte, `0xF6D0→0xF5D0`). As RAM words, word 5 gains `0x0100` (byte 11 is its high byte) and word 11 loses `0x0100`; the sum stays 0. This is the retained-settings save caught in the act.
- All slots are invalid in both samples (`valid=False`), consistent with `FUN_08038798` rejecting them and `FUN_08038730` zeroing their descriptors: **these saves contain no profile data at all**, only a valid global header and boot-stamped empty slots.
- PACKET's cold-reload probe (mutating file `0x0C` → reverted to blank) is the expected consequence of breaking this sum: `FUN_08038348` fails and `FUN_080383a4` recreates the header.

## 5. Complete Field Map Table

Offsets are `.sav` file offsets. "RAM" gives the mirror offset after per-8-byte-block reversal. RAM mirror absolute address is unresolved (null) for every field — see §6/open questions.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` | 8 | ascii (file `"1EABGOIB"`, RAM `"BIOGBAE1"`) | RAM `0x00` (block-reversed), abs. null | `FUN_08038830` (template) | `FUN_08038348`, `FUN_080382dc` | `31 45 41 42 47 4F 49 42` in both | CONFIRMED_VERIFIED | 8-byte template compare in `FUN_08038348`; present verbatim in both files |
| `0x0F` | 1 | u8 (RAM byte 8, settings src[0]) | RAM `0x08`, abs. null | `FUN_08020a58` | `FUN_08020d58` | `0x09` in both | CONFIRMED_STATIC | `manager+8 = src[0]` (decompiled.c:4231); inverse read in `FUN_08020d58` |
| `0x0E` | 1 | u8 (RAM byte 9, settings src[1]) | RAM `0x09`, abs. null | `FUN_08020a58` | `FUN_08020d58` | `0x07` in both | CONFIRMED_STATIC | `manager+9 = src[1]` |
| `0x0D` | 1 | u8 (RAM byte 10, settings src[3]) | RAM `0x0A`, abs. null | `FUN_08020a58`, `FUN_080383fc` (byte +10) | `FUN_08020d58` | `0x00` in both | CONFIRMED_STATIC | `manager+10 = src[3]`; also set from `FUN_0803e2f4()` by `FUN_080383fc` |
| `0x0C` | 1 | u8 flag (RAM byte 11) | RAM `0x0B`, abs. null | `FUN_08020a58` (forces 1), `FUN_080383fc` (forces 1) | checksum coverage only | `0x00` → `0x01` (the inter-sample diff) | CONFIRMED_STATIC | Forced `=1` before flush; semantics ("settings applied/dirty") inferred, not named in code |
| `0x0B` | 1 | u8 (RAM byte 12) | RAM `0x0C`, abs. null | none traced | checksum coverage only | `0x00` in both | HYPOTHESIS | Gap in the `FUN_08020a58` packing offsets (8,9,10,11,13,14); reserved candidate |
| `0x0A` | 1 | bitflags (RAM byte 13, bit 7 = settings src[2]) | RAM `0x0D`, abs. null | `FUN_08020a58` | `FUN_08020d58` | `0x00` in both | CONFIRMED_STATIC | `byte13 = (byte13 & 0x7F) \| src[2]<<7`; read back as `byte13>>7`. Low 7 bits unmapped |
| `0x09` | 1 | u8 (RAM byte 14, settings src[4]) | RAM `0x0E`, abs. null | `FUN_08020a58` | `FUN_08020d58` | `0x01` in both | CONFIRMED_STATIC | `manager+14 = src[4]` |
| `0x08` | 1 | bytes (RAM byte 15) | RAM `0x0F`, abs. null | template (`FUN_08038830`) | checksum coverage only | `0xFF` in both | HYPOTHESIS | Erased/unused tail of the settings block |
| `0x17` | 1 | bytes (RAM byte 16) | RAM `0x10`, abs. null | template (`FUN_08038830`) | checksum coverage only | `0xFF` in both | HYPOTHESIS | Erased/unused |
| `0x16` | 1 | bytes (RAM byte 17) | RAM `0x11`, abs. null | template (`FUN_08038830`) | checksum coverage only | `0xFF` in both | HYPOTHESIS | Erased/unused |
| `0x15` | 1 | bitflags candidate (RAM byte 18) | RAM `0x12`, abs. null | none traced (template only) | checksum coverage only | `0x0F` in both | HYPOTHESIS | Constant `0x0F` (4 low bits set) in both samples; global unlock/settings mask candidate, semantics unknown |
| `0x14` | 1 | bytes (RAM byte 19) | RAM `0x13`, abs. null | template (`FUN_08038830`) | checksum coverage only | `0x00` in both | HYPOTHESIS | Reserved |
| `0x13` | 1 | bytes (RAM byte 20) | RAM `0x14`, abs. null | template (`FUN_08038830`) | checksum coverage only | `0x00` in both | HYPOTHESIS | Reserved |
| `0x12` | 1 | bytes (RAM byte 21) | RAM `0x15`, abs. null | template (`FUN_08038830`) | checksum coverage only | `0x00` in both | HYPOTHESIS | Reserved |
| `0x10` | 2 | u16 (file BE = RAM LE word 11) checksum | RAM `0x16`, abs. null | `FUN_080382dc`, `FUN_08038830` | `FUN_08038348`, `FUN_080382dc` via `FUN_0803880c` | `0xF6D0` → `0xF5D0` | CONFIRMED_VERIFIED | `word11 = -sum(words 0..10)`; verified numerically on both files (§4.4) |
| `0x18` | 8 | bytes, slot 0 first block | slot RAM `0x00`, abs. null | `FUN_080383a4` (stamp) | `FUN_080387c4`, `FUN_08038798` | file `00×7 FF` = RAM `FF 00×7` in both | CONFIRMED_VERIFIED | Boot stamp of an empty slot (§4.2); proves block reversal |
| `0x20` | 152 | bytes, slot 0 payload | slot RAM `0x08`, abs. null | **none recovered** | `FUN_080387c4`, `FUN_08038798` | all `0xFF` in both | UNKNOWN | Erased; no populated sample and no 160 B writer in export, so payload layout cannot be mapped clean-room |
| `0xB6` | 2 | u16 slot 0 checksum (presumed last word) | slot RAM `0x9E`, abs. null | none recovered | `FUN_08038798` via `FUN_0803880c` | `0xFFFF` (invalid; needed `0xFF4C`) | HYPOTHESIS | Validity (whole-slot sum == 0) is CONFIRMED_STATIC; *which* word the writer negates is header analogy only |
| `0xB8` | 8 | bytes, slot 1 first block | slot RAM `0x00`, abs. null | `FUN_080383a4` (stamp) | `FUN_080387c4`, `FUN_08038798` | file `00×6 FF FF` = RAM `FF FF 00×6` in both | CONFIRMED_VERIFIED | Cumulative-FF buffer-reuse artifact of the stamp loop, not a slot-index field |
| `0xC0` | 152 | bytes, slot 1 payload | slot RAM `0x08`, abs. null | none recovered | `FUN_080387c4`, `FUN_08038798` | all `0xFF` in both | UNKNOWN | As slot 0 payload |
| `0x156` | 2 | u16 slot 1 checksum (presumed) | slot RAM `0x9E`, abs. null | none recovered | `FUN_08038798` | `0xFFFF` (invalid; needed `0x004C`) | HYPOTHESIS | As slot 0 checksum |
| `0x158` | 8 | bytes, slot 2 first block | slot RAM `0x00`, abs. null | `FUN_080383a4` (stamp) | `FUN_080387c4`, `FUN_08038798` | file `00×5 FF FF FF` = RAM `FF FF FF 00×5` in both | CONFIRMED_VERIFIED | Third stamp iteration |
| `0x160` | 152 | bytes, slot 2 payload | slot RAM `0x08`, abs. null | none recovered | `FUN_080387c4`, `FUN_08038798` | all `0xFF` in both | UNKNOWN | As slot 0 payload |
| `0x1F6` | 2 | u16 slot 2 checksum (presumed) | slot RAM `0x9E`, abs. null | none recovered | `FUN_08038798` | `0xFFFF` (invalid; needed `0xFF4D`) | HYPOTHESIS | As slot 0 checksum |
| `0x1F8` | 8 | bytes, tail block 63 | — | none | none | `FF×8` in both | CONFIRMED_STATIC | Never addressed by any traced transfer (max block 62) |

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` states ship in this corpus (`states/` is empty), so predictions are stated for cold-reload from a mutated `.sav` (the PACKET probe already validated the reload path at `0x0C`). Checksum repair for the header always means: recompute RAM `word11 = (-sum of RAM u16_le words 0..10) & 0xFFFF`, write its low byte to file `0x11` and high byte to file `0x10`. For a slot: make the 80 RAM `u16_le` sum to 0 by adjusting the last word (file position: last word of the slot's final 8-byte block, block-reversed), unless testing whether the checksum word lives elsewhere.

| # | Mutation | Repair? | Predicted observable |
|---|---|---|---|
| 1 | File `0x00`: magic byte `0x31→0x32` | No | `FUN_08038348` magic compare fails → boot recreates header from template (`FUN_08038830`) and re-stamps slots; settings bytes lost. Falsifies/confirms magic-is-compared (vs. sum-only) |
| 2 | File `0x0C`: `0x00→0x01` (= PACKET probe) | No | Header sum ≠ 0 → header rejected/recreated on cold reload; already observed as reverted-to-blank in PACKET |
| 3 | File `0x0C`: `0x00→0x01` **and** file `0x10`: `F6→F5` | Yes (exact) | Header accepted; reproduces `cap-01` from `cap-00` byte-for-byte. Any UI/settings difference between the two boots isolates the semantics of RAM byte 11 |
| 4 | File `0x10–0x11`: corrupt checksum only | No | Header recreated from template on next init; header settings (file `0x09/0x0E/0x0F`) revert to template values |
| 5 | File `0x15` (RAM byte 18, `0x0F`): clear/set individual bits | Yes | If accepted and menus/features/languages change, byte 18 is a live bitmask; if nothing changes across all 8 bits, it is a template constant |
| 6 | File `0x0F/0x0E/0x0D/0x09` (settings src[0,1,3,4]): sweep values | Yes | Accepted header; watch global options screens/RAM 5-byte record via `FUN_08020d58` semantics — identifies language/sound/etc. mapping of the settings record |
| 7 | Slot 0 last word (file `0xB6`): write `0xFF4C` (block-reversed form) so slot sum = 0, payload still erased | Yes (slot) | `FUN_08038798` marks slot 0 valid; `FUN_08038730` builds its descriptor instead of zeroing it. A shown-but-garbage/empty profile proves payload is interpreted raw; rejection would prove an additional in-slot magic beyond the sum |
| 8 | Slot 0 first block (file `0x18`): zero it, with slot checksum repaired as in #7 | Yes (slot) | Distinguishes "first block is stamp-only" from "first block carries an in-slot header/magic" |
| 9 | Tail block 63 (file `0x1F8`): write non-`FF` pattern | No | Predicted: no effect whatsoever. Any effect falsifies the geometry map and implies a hidden accessor outside the traced set |
| 10 | Swap slots 0 and 2 wholesale (160 B each, stamps included) | No (sums travel with data) | If profiles follow the bytes, slots are position-independent except the stamp artifact; if boot re-stamps, position matters to `FUN_080383a4`'s loop only when the header is invalid — combine with a valid header |

Negative control for every run: an unmutated copy of `cap-01-retained-3.sav` must boot to the retained state with an unchanged file (header already matches RAM, so `FUN_080382dc` writes nothing).

---

*Deliverable B (`save-format.json`, schema `gbakit-save-research/1`) contains the same geometry, checksums with per-sample computed-vs-stored values, I/O driver and caller-chain tables, the field map, fuzzing targets, and open questions in machine-readable form. Confidence values there use the schema's `CONFIRMED_VERIFIED / CONFIRMED_STATIC / HYPOTHESIS / UNKNOWN` vocabulary, matching the labels in §5.*
