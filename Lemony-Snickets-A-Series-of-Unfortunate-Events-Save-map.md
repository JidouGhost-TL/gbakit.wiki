> **[← Back to Lemony Snicket's A Series of Unfortunate Events](Lemony-Snickets-A-Series-of-Unfortunate-Events)** · **[Save Data Index](Save-Data)** · Release Key: `BLYX-r0-135e13f36b883066` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/lemony-snickets-a-series-of-unfortunate-events/lemony-snickets-a-series-of-unfortunate-events.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/lemony-snickets-a-series-of-unfortunate-events/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format Report — Lemony Snicket's A Series of Unfortunate Events (Europe) (Fr,Es)

Release key: `BLYX-r0-135e13f36b883066` · Game code `BLYX` · ROM SHA-256 `135e13f36b8830662130d7b6019714e876e16a384afd9a4533a7bce1fd2305d5`

Clean-room derivation: only `saves/*.sav`, `ghidra/decompiled.c` (273 functions), `ghidra/callgraph.json`, `ghidra/save_related_functions.c`, and standard GBA hardware facts were used. No third-party game-specific source was consulted.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

Proven by both decompiled code and `.sav` bytes (verified):

- The save medium is a 512-byte EEPROM (EEPROM 4K, 4096 bits) accessed as 64 blocks of 8 bytes through DMA3 to `0x0D000000`.
- The EEPROM layout is: a 16-byte header at blocks 0–1 (file offset `0x00–0x0F`), then three 160-byte slots at blocks 2–21, 22–41, 42–61 (file offsets `0x10–0xAF`, `0xB0–0x14F`, `0x150–0x1EF`). Blocks 62–63 (`0x1F0–0x1FF`) are unused/erased.
- The header carries the ASCII magic `7500EUSA` at offset `0x00–0x07`, validated byte-by-byte in code.
- The integrity algorithm is a 16-bit additive sum: the sum of all eight u16 words of a checksummed region must be `0 (mod 65536)`, with the last word stored as the negated sum of the preceding words. This verifies exactly on both real `.sav` files for the header (see §4 for Python output).
- Both corpus saves are blank/initialized saves: every slot contains only the 8-byte zero prefix written by the blank-save initializer, with the remaining 152 bytes still in the erased `0xFF` state. No populated gameplay slot exists in the corpus.

Static-only (code-proven, not byte-proven): the EEPROM read/write/verify driver behavior, retry counts (3 attempts per block), the slot-validity rule (slot sum over `0xA0` bytes must be zero), and the boot-time blank-save creation path.

Open / unknown: the semantics of header bytes `0x08–0x0D`, every field inside a populated 160-byte slot, the RAM mirror addresses (Ghidra `_DAT_` pointer values are not present in the corpus, so no `0x02xxxxxx`/`0x03xxxxxx` address can be honestly assigned), the full slot-payload writer (no caller flushing a complete 20-block slot was found in the corpus), and any generation/selection counter (none was found; selection appears to be by per-slot validity flag only).

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | EEPROM, 512 bytes total (`eeprom512`) | PACKET media probe; 512-byte `.sav` files; driver targets `0x0D000000` via DMA |
| SDK save tag | none detected | PACKET §1 |
| Fill / erased byte | `0xFF` | Both `.sav` files are `0xFF` outside active ranges |
| Block size | 8 bytes (4 × u16, 64 bits) | `FUN_08039bb4`/`FUN_08039c30` advance the RAM pointer by 8 and the EEPROM address by 1 per iteration; write bitstream length is address-bits + `0x43` (64 data bits + start/opcode bits) in `FUN_08051238` |
| Address space | 64 blocks (blocks 0–63) | 512 bytes ÷ 8; address-width byte in the EEPROM config struct (`+8`) and block-count limit (`+4`) are read by `FUN_08051174`/`FUN_08051238`; exact config values live in ROM data not included in the corpus, so 64 blocks is inferred from the verified 512-byte image size |
| Header | 16 bytes, blocks 0–1, file `0x00–0x0F`, single copy | `FUN_08039bb4(0, 2, buf)` / `FUN_08039c30(0, 2, buf)` |
| Slot 0 | 160 bytes (`0xA0`), blocks 2–21, file `0x10–0xAF` | `FUN_080399d0`: address `slot*0x14 + 2`, count `0x14` (20 blocks) |
| Slot 1 | 160 bytes, blocks 22–41, file `0xB0–0x14F` | Same formula, `slot = 1` |
| Slot 2 | 160 bytes, blocks 42–61, file `0x150–0x1EF` | Same formula, `slot = 2` |
| Unused | Blocks 62–63, file `0x1F0–0x1FF`, all `0xFF` in both samples | Direct byte inspection |

Redundancy and selection:

- There is **no mirrored/backup header copy** and no mirrored slot copy in the image. The only redundancy is the per-block write-verify retry (write, read back, compare, up to 3 attempts, `FUN_08039c30` calling `FUN_08051224` then `FUN_08051398`) and the analogous 3-attempt read retry in `FUN_08039bb4`.
- There is **no generation/sequence counter** anywhere in the code paths traced. The only candidate counter-like bytes are header offsets `0x0C–0x0D` (see §5), and nothing in the corpus compares them to choose between copies, because there are no copies to choose between.
- Slot selection at load is by **validity flag**, not recency: `FUN_08039988(slot)` computes the slot sum and stores a boolean (`sum == 0`) at manager-struct offset `0x20 + slot*4`; `FUN_08039474(slot)` then consumes that flag (populating a per-slot pointer/state at `+0x14 + slot*4` when valid, zeroing 4 bytes there when invalid). Which valid slot the game then presents as "continue" is decided outside the traced functions and remains unknown.
- Blank-save creation (`FUN_0803935c`, when header validation fails): writes a fresh header, zeroes the 160-byte RAM slot buffer (`FUN_080393fc`, memset over `0xA0` bytes), and writes only the **first 8-byte block** of that zeroed buffer to each slot start (`FUN_08039c30(2,1,…)`, `(22,1,…)`, `(42,1,…)`). This exactly matches both corpus files: each slot is 8 × `0x00` followed by 152 × `0xFF` (never-written EEPROM cells retain the erased state). This is a strong code↔bytes cross-confirmation of the geometry.

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 How callers were mapped

Two evidence sources were combined, because neither is complete alone:

1. `ghidra/callgraph.json` records only a subset of edges (e.g. it lists no callers for `FUN_08039bb4`/`FUN_08039c30` at all).
2. The decompiled text in `ghidra/decompiled.c` contains explicit `func_0x080…` / `FUN_080…` call sites, which were extracted for every function body to build a text-based caller map. Every chain below was confirmed in the function bodies themselves, not just in the graph.

Ghidra could not recover the tail-call jumptables (`UNRECOVERED_JUMPTABLE` in nearly every function), so functions whose only references would be through those tables appear caller-less in both sources. Those cases are flagged explicitly rather than guessed.

RAM addresses: the decompilation references all globals through unresolved `_DAT_080xxxxx` literal-pool symbols whose target values are not in the corpus. Therefore no honest `0x02xxxxxx`/`0x03xxxxxx` mirror address can be given; §5 records struct-relative offsets instead and `save-format.json` uses `ram_addr: null`.

### 3.2 Low-level hardware I/O driver (EEPROM serial bitstream over DMA3)

- `FUN_080510f4(src, dst, count)` — DMA3 transfer primitive. It saves and clears an interrupt/DMA control register (`*_DAT_08051154`), programs a WAITCNT-related register (`*_DAT_08051158`), stores source (`*_DAT_08051164`) and destination (`*_DAT_08051168`), then writes `count & 0xFFFF | 0x80000000` (DMA enable) to the DMA control register (`*_DAT_0805116c`) and busy-waits on its busy bit (`0x8000` of the upper halfword). Callers pass `0x0D000000` (the GBA EEPROM window) as one endpoint. This is the only function that touches the EEPROM bus.
- `FUN_08051174(block_addr, ram_ptr)` — EEPROM **read** one 8-byte block. It rejects `block_addr >= *(u16*)(cfg+4)`, expands the address MSB-first into a bit array on the stack, issues two `FUN_080510f4` DMA transfers against `0x0D000000` (command length = address-bits + 3; data length `0x44` = 68 halfword bit-cells), then packs the received bits MSB-first into 4 u16 words stored at `ram_ptr`. Returns 0 on success (nonzero error value otherwise, propagated from the config-error path).
- `FUN_08051238(block_addr, ram_ptr, wait_flag)` — EEPROM **write** one 8-byte block. It expands the 4 u16 data words plus the address into a serial bit array and DMA-writes address-bits + `0x43` bit-cells to `0x0D000000`, then polls the EEPROM busy line (`uRam0d000000 & 1`) with a timer-based timeout (accumulated tick delta threshold `0x88`). This MSB-first serial packing is why each u16 appears byte-swapped (big-endian) in the raw `.sav` image relative to RAM word order — see §4.
- `FUN_08051224(block_addr, ram_ptr)` — write wrapper: calls `FUN_08051238(addr, ptr, 1)` (wait-for-completion enabled) and returns its status.
- `FUN_08051398(block_addr, ram_ptr)` — **verify**: reads the block back via `FUN_08051174` into a stack buffer and compares all 4 u16 words against `ram_ptr`; returns 0 on match, `0x8000` on mismatch.
- `FUN_080510ac(mode)` — bus timing setup: mode `4`, `0x40`, or other selects among three WAITCNT/timing register writes. Called with `4` from `FUN_08039cb8` before every EEPROM session.
- `FUN_08039cb8()` / `FUN_08039d04()` — EEPROM session begin/end: save/restore the bus-control registers around a transfer session and invoke `FUN_080510ac(4)`. Both block readers/writers below wrap their loops in this pair.
- `FUN_08051824` — listed as an MMIO seed in `ghidra/save_related_functions.c` but is actually an unsigned division/modulo helper (shift-subtract algorithm, calls `func_0x080517a8` on divide-by-zero). It has no callers, no MMIO access, and **no save role**; it is a seed false positive and is excluded from the save architecture.

Support helpers used by the save layer: `FUN_0800c2bc` (memcpy), `FUN_0800c234` (memset), `FUN_0800c064` (zeroing allocator: aligns size to 16, allocates via `FUN_0800bfcc`, zeroes the block).

### 3.3 Block transfer layer

- `FUN_08039bb4(block_addr, block_count, ram_ptr)` — **read** `block_count` consecutive 8-byte blocks starting at `block_addr` into `ram_ptr` (advancing `ram_ptr += 8`, `addr += 1` per block). Each block is retried up to 3 times until `FUN_08051174` returns 0. Returns success boolean (`last_status == 0`). Wrapped in `FUN_08039cb8()`/`FUN_08039d04()`.
- `FUN_08039c30(block_addr, block_count, ram_ptr)` — **write + verify** the same geometry: per block, `FUN_08051224` (write) then `FUN_08051398` (read-back compare), up to 3 attempts per block until verify passes. Returns success boolean. Same session wrappers.

### 3.4 Checksum / serialization routines

- `FUN_08039ac0(u16* ptr, u32 byte_count)` — the sole checksum primitive: sums `byte_count >> 1` consecutive u16 words, keeping the running total modulo `0x10000` (`uVar1 = *param_1 + uVar1 & 0xffff`). No seed, no final XOR/complement inside the function; callers negate the result when storing (see §4).
- Header fix-up appears identically in two writers: zero the u16 at header `+0x0E`, compute `FUN_08039ac0(header, 0x10)`, store its negation (`-sum`) at `+0x0E`. Validation is the dual: the sum over the full 16 bytes must be exactly 0.

### 3.5 High-level managers and every traced caller

| Function | Role | Traced callers (text-verified) | Behavior |
|---|---|---|---|
| `FUN_08039b4c()` | Header validator | `FUN_0803935c` only | Reads header (`FUN_08039bb4(0,2,buf)`); returns 1 iff read succeeded **and** `FUN_08039ac0(buf,0x10) == 0` **and** the first 8 bytes match an 8-byte expected-magic constant (`pcRam08039bb0`). Any failure returns 0. |
| `FUN_08039afc()` | Blank-header creator + flush | `FUN_0803935c` only | Memcpy 16 bytes from a ROM template (`_DAT_08039b48`) into the RAM header buffer (`_DAT_08039b44`), then (without explicitly zeroing `+0x0E` first — see note in §4) computes the sum over `0x10` bytes, stores `-sum` at `+0x0E`, and writes blocks 0–1 via `FUN_08039c30(0,2,buf)`. |
| `FUN_08039a48()` | Header re-checksum + flush | none found (caller-less; likely reached via an unrecovered jumptable or a caller outside the 273-function corpus) | Reads blocks 0–1 into a stack buffer; if the read succeeded, zeroes RAM header `+0x0E`, recomputes the sum over `0x10` bytes, stores `-sum` at `+0x0E`, and — if the first u32 of the RAM header still equals the first u32 just read from EEPROM (magic dword unchanged) — writes the header back with `FUN_08039c30(0,2,buf)`. This is the only path that persists mutations of header bytes `0x08–0x0D` together with a refreshed checksum. Which gameplay event triggers it, and which code mutates header `+0x08`/`+0x0C` in RAM beforehand, is **not in the corpus** (unknown). |
| `FUN_0803935c()` | Boot-time save init/load orchestrator | none found (top-level; presumably called from the boot/main flow through an unrecovered jumptable) | Allocates the 160-byte slot buffer (`FUN_0800c064(0xA0)`), stores it at manager `+0x10`. If `FUN_08039b4c()` reports an invalid header: creates a blank header (`FUN_08039afc`), zeroes the slot buffer (`FUN_080393fc`), and writes the 8-byte zero prefix to each of the three slot starts. Then applies a settings byte (`FUN_0801af40` on manager `+0x0A`, mirrored to a second struct at `+0x17`) and loads/validates all slots (`FUN_0803994c`). |
| `FUN_080399d0(slot)` | Slot loader | `FUN_0803994c` only | Zeroes the slot buffer (`FUN_080393fc`), then reads 20 blocks from EEPROM address `slot*0x14 + 2` into the buffer at manager `+0x10` (`FUN_08039bb4`). |
| `FUN_08039988(slot)` | Slot validator | `FUN_0803994c` only | Stores boolean (`FUN_08039ac0(slot_buffer, 0xA0) == 0`) at manager `+0x20 + slot*4`. |
| `FUN_0803994c()` | Load-all-slots loop | `FUN_0803935c` only | For `slot = 0,1,2`: `FUN_080399d0(slot)`, `FUN_08039988(slot)`, `FUN_08039474(slot)`. |
| `FUN_08039474(slot)` | Per-slot post-load state | `FUN_0803994c` only | If the validity flag at `+0x20 + slot*4` is 0, zeroes 4 bytes at `+0x14 + slot*4`; otherwise records the slot buffer pointer at manager `+0x30`, clears `+0x34`, and dispatches `func_0x080322c0(+0x14 + slot*4)` (outside the save cluster; presumably builds the loadable-game state for a valid slot). |
| `FUN_080393fc()` | Slot-buffer clear | `FUN_0803935c`, `FUN_080399d0` | Memset the 160-byte buffer at manager `+0x10` to 0 over `0xA0` bytes (`FUN_0800c234`). |
| `FUN_080393cc()` | Settings-byte setter (context) | none found | Stores `FUN_0801af78()`'s byte at manager `+0x0A` and sets `+0x0B = 1`. Included because it mutates the same manager struct; whether manager `+0x0A/+0x0B` correspond to persisted header/slot bytes cannot be proven from the corpus (the manager struct base value is unresolved), so no field mapping is claimed from it. |

Caller-chain summary (entry → leaf):

1. **Boot / load**: `FUN_0803935c` → `FUN_08039b4c` → `FUN_08039bb4` → `FUN_08051174` → `FUN_080510f4` (DMA3 → `0x0D000000`), with `FUN_08039cb8`/`FUN_08039d04` session framing via `FUN_080510ac(4)`.
2. **Blank-save creation** (invalid header at boot): `FUN_0803935c` → `FUN_08039afc` → `FUN_0800c2bc` (template memcpy) + `FUN_08039ac0` (checksum) + `FUN_08039c30` → `FUN_08051224` → `FUN_08051238` → `FUN_080510f4`, verified by `FUN_08051398` → `FUN_08051174`; then `FUN_0803935c` → `FUN_080393fc` → `FUN_08039c30(…,1,…)` per slot prefix.
3. **Slot load/validate**: `FUN_0803935c` → `FUN_0803994c` → per slot `FUN_080399d0` → `FUN_08039bb4`, `FUN_08039988` → `FUN_08039ac0`, `FUN_08039474`.
4. **Header update flush**: `FUN_08039a48` → `FUN_08039bb4` (read) + `FUN_08039ac0` (recompute) + `FUN_08039c30` (write+verify).

How each caller mutates the in-RAM save data before flushing — exhaustively, from the bodies:

- `FUN_08039afc`: replaces the entire 16-byte RAM header with the ROM template, then overwrites only `+0x0E` with the negated checksum. No other header byte is touched.
- `FUN_08039a48`: touches only `+0x0E` (zero, then negated sum). All other header bytes (`0x08–0x0D` included) must already have been mutated by code **outside** the corpus before this flush; no such mutator was found.
- `FUN_0803935c` (blank path): zeroes the whole 160-byte slot buffer in RAM, of which only the first 8 bytes are ever flushed per slot.
- No traced function mutates any populated slot payload byte, because no populated-slot writer exists in the corpus. This is stated as an open question rather than filled in.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### Magic

- Bytes `0x00–0x07` = `37 35 30 30 45 55 53 41` = ASCII `7500EUSA`, present identically in both `.sav` files.
- Verified in code: `FUN_08039b4c` compares the first 8 read-back bytes byte-by-byte against a constant (`pcRam08039bb0`); the constant's bytes are not in the corpus, but the comparison length (8) and position (header start) match the observed magic exactly. Verified in sav: yes, both files.

### Checksum formula (exact)

- Primitive (`FUN_08039ac0(ptr, byte_count)`): `sum = (Σ u16[i]) mod 65536` over `byte_count/2` words. Plain additive sum16; no seed, no XOR, no CRC, no complement inside the primitive.
- Storing (writers `FUN_08039afc`, `FUN_08039a48`): zero the u16 at stored offset, then `stored = (−sum) mod 65536` over the region **including** the zeroed stored word.
- Validating (`FUN_08039b4c` for the header; `FUN_08039988` for slots): the region is valid **iff the sum over the full region, stored word included, equals 0**.
- Header instance: covered range file `0x00–0x0F` (16 bytes, 8 words), stored word at file `0x0E–0x0F`.
- Slot instance: covered range = the slot's full 160 bytes (`0xA0`, 80 words); validity rule proven in code (`FUN_08039988`). The stored word's position inside the slot is **inferred** as the final word (slot offset `+0x9E`, by analogy with the header's last-word placement); no slot-checksum writer exists in the corpus to prove it, so this is `HYPOTHESIS`.
- Endianness / file byte order: in RAM the sum is over native (little-endian) u16 words. The EEPROM wire format packs bits MSB-first (`FUN_08051238`/`FUN_08051174`), so in the raw `.sav` image each u16 appears with its high byte first. Verification against the files must therefore sum **big-endian-interpreted** word pairs. Both worked examples below use exactly that and match; the equivalent little-endian file interpretation fails (sums `0x01FE`/`0x02FE` ≠ 0), which is itself evidence for the MSB-first packing reading of the driver.

One subtlety in `FUN_08039afc`: unlike `FUN_08039a48`, it does not explicitly zero `+0x0E` before summing — it sums the freshly copied template (including whatever the template holds at `+0x0E`) and stores the negation. For the resulting header to validate (total sum 0), the ROM template's `+0x0E` word must be 0. The template bytes are not in the corpus; this is consistent-but-unproven, and the two real blank headers both validate, which supports it.

### Python verification against the real `.sav` files (actual output)

```
saves/cap-00-future-0.sav sha256=33c78b0685f5c149 size=512 magic=b'7500EUSA' BEsum_all=0x0000 stored=0xff80 computed_neg=0xff80 match=True
  slot0 file_off=0x0010 eeprom_blocks=2..21 sum80=0xffb4 valid(sum==0)=False first8=0000000000000000 rest_all_FF=True
  slot1 file_off=0x00b0 eeprom_blocks=22..41 sum80=0xffb4 valid(sum==0)=False first8=0000000000000000 rest_all_FF=True
  slot2 file_off=0x0150 eeprom_blocks=42..61 sum80=0xffb4 valid(sum==0)=False first8=0000000000000000 rest_all_FF=True
  tail 0x1F0-0x1FF all_FF=True nonFF=39
saves/cap-01-future-1.sav sha256=0338089bd00cb3ad size=512 magic=b'7500EUSA' BEsum_all=0x0000 stored=0xff80 computed_neg=0xff80 match=True
  slot0 file_off=0x0010 eeprom_blocks=2..21 sum80=0xffb4 valid(sum==0)=False first8=0000000000000000 rest_all_FF=True
  slot1 file_off=0x00b0 eeprom_blocks=22..41 sum80=0xffb4 valid(sum==0)=False first8=0000000000000000 rest_all_FF=True
  slot2 file_off=0x0150 eeprom_blocks=42..61 sum80=0xffb4 valid(sum==0)=False first8=0000000000000000 rest_all_FF=True
  tail 0x1F0-0x1FF all_FF=True nonFF=38
```

Reading of the result:

- Header: stored word `0xFF80` equals the computed negated sum of the other seven words, and the total sum is `0x0000`, in **both** files. Header checksum: **CONFIRMED_VERIFIED**.
- The two files differ only at `0x08` (`0x00→0xFF`) and `0x0C` (`0x00→0x01`). In big-endian word terms those deltas are `+0xFF00` and `+0x0100`, which cancel modulo 65536 — so the unchanged stored checksum is arithmetically consistent with both files having been flushed through the re-checksumming writer `FUN_08039a48`. (It also means these two samples alone cannot prove the checksum *covers* bytes `0x08`/`0x0C`; the code sum over `0x10` bytes proves coverage, the bytes prove the formula.)
- Slots: sum `0xFFB4 ≠ 0` → invalid/empty, exactly as expected for blank-initialized slots (8 zero bytes + erased `0xFF` remainder). No valid-slot sample exists to verify the slot checksum end-to-end; slot checksum confidence is therefore `CONFIRMED_STATIC` for the algorithm/rule and `HYPOTHESIS` for the stored-word position.
- This also matches the PACKET cold-reload probe: a single-byte mutation at `0x08` breaks the header sum (no compensating change), the header is rejected, and the game rewrites a blank save — the observed `integrity_check_confirmed` behavior.

## 5. Complete Field Map Table

RAM mirror addresses are `null`/unknown throughout: the corpus contains no resolved `_DAT_` values, so only EEPROM file offsets and struct-relative offsets are claimed. "Header struct" = the 16-byte RAM header buffer (`_DAT_08039b44`/`_DAT_08039abc` in the respective functions; whether these are the same global is unproven). "Manager struct" = the load-orchestrator struct (`_DAT_080393c4` et al.).

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00–0x07` | 8 | ascii | null (header struct +0x00) | Template copy in `FUN_08039afc`; preserved by `FUN_08039a48` | `FUN_08039b4c` (8-byte compare), `FUN_08039a48` (first-u32 compare) | `7500EUSA` in both files | CONFIRMED_VERIFIED | Written once at blank-header creation from a ROM template; validated on every boot |
| `0x08` | 1 | u8 (file byte; high byte of file-order word 4) | null (header struct +0x08) | Unknown mutator outside corpus; flushed by `FUN_08039a48` | `FUN_08039b4c` via checksum coverage | `0x00` (cap-00) → `0xFF` (cap-01) | HYPOTHESIS | Changes between the two captures and is covered by the header sum; semantics unknown (flag-like `0x00/0xFF` pattern). Single-byte mutation here was probe-confirmed to trigger blank-save rewrite |
| `0x09` | 1 | u8 | null (header struct +0x09) | Unknown; flushed by `FUN_08039a48` | Checksum coverage in `FUN_08039b4c` | `0x85` in both files | HYPOTHESIS | Constant across captures; possibly a version/flags byte paired with `0x08` as a u16. No code in the corpus reads it individually |
| `0x0A–0x0B` | 2 | u16 (endianness unproven) | null (header struct +0x0A) | Unknown; flushed by `FUN_08039a48` | Checksum coverage only | `0x0000` in both files | UNKNOWN | Zero in both blank captures; no individual reader/writer traced. (Manager-struct `+0x0A/+0x0B` writes in `FUN_080393cc` cannot be proven to be this field) |
| `0x0C–0x0D` | 2 | u16_le (candidate counter) | null (header struct +0x0C) | Unknown mutator outside corpus; flushed by `FUN_08039a48` | Checksum coverage only | `0x0000` (cap-00) → `0x0001` as LE u16 (`01 00`) in cap-01 | HYPOTHESIS | Incremented by 1 between captures while the checksum stayed valid only via the compensating `0x08` delta; counter semantics are plausible but unproven. Alternative reading as file-order BE u16 (`0x0000→0x0100`) cannot be excluded |
| `0x0E–0x0F` | 2 | u16, sum16 checksum (RAM LE word; file bytes high-first due to MSB-first EEPROM packing) | null (header struct +0x0E) | `FUN_08039afc`, `FUN_08039a48` (zero, sum over `0x10` bytes, store negation) | `FUN_08039b4c` (full-region sum must be 0) | `FF 80` (word `0xFF80`) in both files; computed negated sum `0xFF80` in both files | CONFIRMED_VERIFIED | See §4 for formula and Python proof |
| `0x10–0x17` (slot 0 prefix) | 8 | bytes | null (slot buffer +0x00, manager struct +0x10 points to buffer) | `FUN_0803935c` blank-init via `FUN_08039c30(2,1,zeroed_buffer)` | `FUN_080399d0(0)` → `FUN_08039bb4` | `00×8` in both files | CONFIRMED_VERIFIED | Only the first block of a blank slot is ever written; matches code exactly |
| `0x18–0xAF` (slot 0 rest) | 152 | bytes (erased) | null (slot buffer +0x08…) | None in blank state (never written) | `FUN_080399d0(0)`, summed by `FUN_08039988(0)` | `0xFF×152` in both files | CONFIRMED_STATIC | Part of the 160-byte slot region (blocks 3–21) by the `FUN_080399d0` address/count formula; payload semantics unknown — no populated sample |
| `0xB0–0xB7` (slot 1 prefix) | 8 | bytes | null (slot buffer +0x00) | `FUN_0803935c` via `FUN_08039c30(22,1,…)` | `FUN_080399d0(1)`, `FUN_08039988(1)` | `00×8` in both files | CONFIRMED_VERIFIED | As slot 0 |
| `0xB8–0x14F` (slot 1 rest) | 152 | bytes (erased) | null | None in blank state | `FUN_080399d0(1)`, `FUN_08039988(1)` | `0xFF×152` in both files | CONFIRMED_STATIC | As slot 0 rest |
| `0x150–0x157` (slot 2 prefix) | 8 | bytes | null (slot buffer +0x00) | `FUN_0803935c` via `FUN_08039c30(42,1,…)` | `FUN_080399d0(2)`, `FUN_08039988(2)` | `00×8` in both files | CONFIRMED_VERIFIED | As slot 0 |
| `0x158–0x1EF` (slot 2 rest) | 152 | bytes (erased) | null | None in blank state | `FUN_080399d0(2)`, `FUN_08039988(2)` | `0xFF×152` in both files | CONFIRMED_STATIC | As slot 0 rest |
| slot `+0x9E` (file `0xAE`, `0x14E`, `0x1EE` resp.) | 2 | u16 sum16 checksum (candidate stored word) | null (slot buffer +0x9E) | No writer in corpus | `FUN_08039988` (full-slot sum must be 0) | `0xFFFF` (erased) in both files, all slots | HYPOTHESIS | Stored-word position inferred from header layout (last word of the checksummed region); the validity rule itself is code-proven, the position is not |
| `0x1F0–0x1FF` | 16 | bytes (unused) | null | None | None | `0xFF×16` in both files | CONFIRMED_STATIC | Blocks 62–63: inside the 512-byte EEPROM image but outside every traced read/write range |

Struct-relative (non-persisted) state, for completeness: manager `+0x10` = pointer to the malloc'd 160-byte slot buffer (`FUN_0803935c`); manager `+0x20 + slot*4` = per-slot validity booleans (`FUN_08039988` writer, `FUN_08039474` reader); manager `+0x0A` = settings byte (`FUN_0803935c`, `FUN_080393cc`). None of these RAM-only fields are claimed as `.sav` offsets.

## 6. Save Fuzzing & Counterfactual Verification Plan

No paired `.ss` save states exist in this workspace (`states/` is empty), so every test below is phrased as: patch the `.sav`, repair checksums where noted, cold-boot, and observe the title/file-select UI plus (where an emulator debugger is available) the manager-struct validity flags at `+0x20 + slot*4`. Predictions follow strictly from the traced code.

1. **Header checksum break (control).** Flip one bit at `0x08` in cap-01 with no repair. Prediction: header sum ≠ 0 → `FUN_08039b4c` returns 0 → `FUN_0803935c` recreates a blank header and rewrites slot prefixes; game boots as blank/no-save. (Already probe-confirmed per PACKET; retest as the harness control.)
2. **Magic break with checksum repair.** Change `0x00` `37→38`, then recompute: sum the eight big-endian file words with word 7 zeroed, store the negated sum big-endian at `0x0E`. Prediction: checksum passes but the 8-byte magic compare in `FUN_08039b4c` fails → same blank-rewrite as (1). This separates the magic check from the checksum check.
3. **Header field semantics probe.** Set `0x0C–0x0D` (LE u16) to `0x0002`, `0x0010`, `0xFFFF` in three runs, repairing the header checksum each time (recompute as in (2)). Prediction if `0x0C` is a benign counter: normal boot, no blank rewrite, value either preserved or incremented by the next `FUN_08039a48` flush — dump the `.sav` after boot to see. Any boot-to-blank outcome refutes "benign counter".
4. **Byte `0x08` semantics probe.** Set `0x08` to `0x01`, `0x7F`, `0x80` (repairing checksum each time). Prediction: if `0x08` is a pure flag/counter byte, boot proceeds normally in all cases; if any value triggers blank-rewrite or a different title-screen state, `0x08` is a validated selector (e.g. language/mode) — correlate with the Fr/Es language UI.
5. **Slot-validity forgery.** In slot 0, write a single `0x01` at `0x10`, then repair the *slot* checksum under the hypothesized rule (sum all 80 big-endian words of `0x10–0xAF` with the word at `0xAE` zeroed; store the negation big-endian at `0xAE`). Prediction if the rule and stored position are right: `FUN_08039988(0)` sets the validity flag, `FUN_08039474(0)` takes the valid branch, and the file-select UI shows slot 0 as loadable (likely then failing or showing garbage/zero progress when entered, since the payload is synthetic). Blank-rewrite or "empty" display refutes the stored-word position — then repeat with the stored word at `+0x00` and at `+0x08` to locate it.
6. **Slot payload mapping (needs a real populated save — the key missing sample).** Capture a `.sav` after creating a real in-game save, diff against the blank baseline, then mutate one changed byte at a time (repairing the slot checksum per (5) once its position is confirmed). Prediction per byte: name/progress/settings bytes produce visible file-select text or loaded-state changes; unmapped regions produce no observable change. This is the only path from `UNKNOWN` to mapped slot fields.
7. **Unused-tail canary.** Write `0x00` over `0x1F0–0x1FF` (no checksum covers it). Prediction: no behavioral change and the bytes survive a boot/save cycle untouched, confirming blocks 62–63 are never accessed. If they are rewritten, an untraced accessor exists.
8. **EEPROM geometry stress.** Zero the entire image except a valid repaired header. Prediction: slots read as all-zero buffers whose sum is 0 → all three slots spuriously "valid" (`FUN_08039988` flags set) with zeroed payloads — a distinctive file-select signature (three loadable blank games) that would confirm the sum-only validity rule has no secondary magic inside slots. If slots instead show empty, a secondary slot check exists outside the corpus.

Checksum repair recipe (header and, hypothetically, slots): interpret the region as big-endian u16 words (file order), zero the stored word, sum all words modulo 65536, store the two's-complement negation big-endian at the stored offset. Equivalent RAM-side statement: little-endian sum16 with negated store, per `FUN_08039ac0`/`FUN_08039a48`.

---

*Confidence key: `CONFIRMED_VERIFIED` = proven by code and `.sav` bytes; `CONFIRMED_STATIC` = proven in decompiled code only; `HYPOTHESIS` = consistent inference, unproven; `UNKNOWN` = no usable evidence in the corpus.*
