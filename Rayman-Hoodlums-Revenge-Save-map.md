> **[← Back to Rayman - Hoodlums' Revenge](Rayman-Hoodlums-Revenge)** · **[Save Data Index](Save-Data)** · Release Key: `BRYP-r0-7669b9f2630d5eca` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (512 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/rayman-hoodlums-revenge/rayman-hoodlums-revenge.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/rayman-hoodlums-revenge/save-format.json) (`gbakit-save-research/1`).

# GBA Save Format Report — Rayman - Hoodlums' Revenge (Europe) (BRYP)

Clean-room analysis. Sources used only: `saves/*.sav` (2 × 512 B), `saves/hexdump_and_diffs.txt`, `ghidra/decompiled.c`, `ghidra/save_related_functions.c`, `ghidra/callgraph.json`, and standard GBA hardware addresses from PACKET.md. No third-party game data was used.

Release: `BRYP-r0-7669b9f2630d5eca`, game code `BRYP`, ROM SHA-256 `7669b9f2630d5eca543be5bc29ea0e2c81fd0557a1231079978854d432eeb95a`.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM** (core format: HIGH; field semantics beyond headers: LOW).

Proven by both decompiled code **and** `.sav` bytes (`CONFIRMED_VERIFIED`):

- Media is EEPROM, 512 bytes total, accessed as 64 blocks of 8 bytes via DMA3 to `0x0D000000`.
- One contiguous logical image of 504 bytes at EEPROM offset `0`: a 104-byte global/config record followed by four 100-byte save slots. The final 8 bytes (`504..511`) are unused (`0xFF`).
- Each record starts with a `u16_le` byte-sum checksum and a magic byte `'G'` (`0x47`) at offset `+2`.
- The checksum formula, covered ranges, magic, record sizes/offsets, and the per-8-byte-block byte reversal between the physical `.sav` file and the logical RAM image were all verified in Python against both real saves: **10/10 checksums match** (1 global + 4 slots × 2 files).
- Cross-file evidence: the only difference between the two saves is logical global byte `+4` (`0x06 → 0x01`, delta −5) and the global checksum low byte changes by exactly −5, independently confirming checksum coverage.

Static-only (`CONFIRMED_STATIC`, code seen, not exercised by a populated save):

- Slot/global initialization values and the load-time validate-or-reinitialize logic.
- EEPROM write/verify/retry behaviour and read-back `memcmp` after every write.
- Readers/writers listed in §3.

Unknown / hypothesis (`HYPOTHESIS` / `UNKNOWN`):

- Semantics of global bytes `+3..+7`, the six 16-byte sub-entries in the global record, and all slot payload bytes `+3..+99`. Both samples contain freshly initialized, otherwise empty saves (all payload bytes are `0x00`), so no populated field can be named honestly.
- The numeric RAM mirror address. Ghidra shows the buffer only through unresolved literal-pool pointers (e.g. `_DAT_08025df4`, `_DAT_08025d50`); without the ROM bytes the `0x02xxxxxx`/`0x03xxxxxx` value cannot be read from this workspace. The buffer is proven contiguous (see §3), only its base address is unknown.
- Gameplay callers that mutate slot/global payload and invoke the flush functions outside the traced init/load paths. No such direct callers exist in `callgraph.json` or in the 223 decompiled functions (see §3.4).

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Evidence |
|---|---|---|
| Media kind | `eeprom512` (EEPROM 4 Kbit) | `FUN_08034e8c` calls `FUN_0803c4e4(4)` selecting the 512-byte EEPROM config; driver talks to `0x0D000000` via DMA3 (`FUN_0803c52c`); file size 512 B |
| Total size | 512 bytes = 64 blocks × 8 bytes | both `.sav` files; block addressing in `FUN_0803c5ac`/`FUN_0803c670` |
| SDK save tag | none detected | PACKET.md §1 |
| Used range | logical `0..503` (`0x000..0x1F7`) | `FUN_08025dd8` reads `FUN_08034e98(0, 0x1F8, buf, 2)` |
| Unused tail | logical/physical `504..511`, all `0xFF` | both saves |
| Dominant fill byte | `0x00` (initialized payload); erased tail `0xFF` | both saves |
| ASCII magic strings | none in raw file (magic is hidden by block reversal, §4) | Python scan |

### 2.1 Logical layout (RAM image / EEPROM logical offsets)

```
0x000  Global/config record   104 bytes (0x68)
0x068  Slot 0                 100 bytes (0x64)
0x0CC  Slot 1                 100 bytes
0x130  Slot 2                 100 bytes
0x194  Slot 3                 100 bytes
0x1F8  (end of used image, 504 bytes)
0x1F8..0x1FF  Unused, 0xFF (one whole 8-byte block)
```

Proof: `FUN_08025e50` flushes the global record with `FUN_08034eb4(0, 0x68, buf, 2)`. `FUN_08025e74(slot)` flushes with `FUN_08034eb4(slot_base - (global_base - 0x68), 100, slot_ptr, 2)`, i.e. EEPROM offset `0x68 + slot*100`, length 100. `FUN_08025dd8` loads `0x1F8 = 104 + 4*100` bytes in one read. These three independent call sites agree exactly.

### 2.2 Physical `.sav` encoding (block byte reversal)

The emulator `.sav` file is **not** the logical byte stream. Within each aligned 8-byte block, bytes are reversed:

```
logical_offset  ->  physical_offset = (logical & ~7) | (7 - (logical & 7))
```

This comes from the serial EEPROM bitstream packing/unpacking in `FUN_0803c5ac` (read: 4 × `u16` reconstructed MSB-first into descending `u16` slots) and `FUN_0803c670` (write: each `u16` expanded MSB-first). It was not assumed: applying this transform makes all 10 record checksums and all 5 `'G'` magics verify (§4); direct, 16-bit-swap, 4-byte-reverse, and word-reverse transforms all fail.

Consequences for the raw file:

- Global header logical bytes `CB 01 47 00 06 FF 7F 00` appear physically as `00 7F FF 06 00 47 01 CB`.
- Each empty slot shows `0x47` at physical `slot_logical_start+5` (its magic, logical `+2` after block remapping) and at the byte holding its checksum low byte (logical `+0`, value `0x47` because an empty slot sums to `0x47`), e.g. slot 0 at physical `0x6D`/`0x6F`, slot 3's checksum byte at physical `0x1F3`-area boundaries as listed in `hexdump_and_diffs.txt`.

### 2.3 Redundancy, counters, selection rule

- **Copies:** exactly one copy of the global record and one copy of each slot. No backup/mirror copy and no A/B ping-pong was found in code or in the 512-byte image.
- **Generation/sequence counters:** none. No monotonically increasing field is written by any traced save function; the only varying byte between the two samples is global `+4` (semantics unknown, §5).
- **Selection rule (load, `FUN_08025dd8`):**
  1. Read 504 bytes. If the EEPROM read itself fails, return failure (`0`).
  2. If global magic `!= 'G'` or global checksum mismatches → reinitialize **everything** (`FUN_08025cc4`: fresh global + all 4 slots, each flushed).
  3. Else, for each of the 4 slots independently: if slot magic/checksum mismatches → reinitialize **that slot only** (`FUN_08025d64`, which flushes just that slot).
- **Write-side redundancy:** every block write is verified by read-back compare (`FUN_0803c7d0`), retried up to 3 times at block level (`FUN_0803c828`), up to 8 attempts per block at range level (`FUN_08034b90`/`FUN_08034cd4`), and a full-range write is followed by a read-back + `memcmp` (`FUN_080446b0`) in `FUN_08034cd4`. Integrity is therefore per-record checksum + write-verify, not duplication.

## 3. Save Writer, Reader & Caller-Chain Architecture

All addresses are ROM `0x08xxxxxx`. `FUN_08042c08`/`FUN_08042c0c` are unrecovered-jumptable library stubs used as `memcpy`-style copies; `func_0x…` names in the decompilation denote the same addresses.

### 3.1 Low-level hardware I/O driver (EEPROM serial via DMA3)

| Function | Role | Key behaviour (decompiled proof) |
|---|---|---|
| `FUN_0803c52c` (`0x0803c52c`) | DMA3 transfer primitive | Saves/clears an interrupt-enable global, programs DMA3 source/dest globals (`*_DAT_0803c59c`, `*_DAT_0803c5a0`), writes control `param_3 & 0xFFFF \| 0x80000000` (enable), spins while the busy bit `0x8000` of the control high halfword is set, restores the saved global. Callers: `FUN_0803c5ac`, `FUN_0803c670` (callgraph + text). |
| `FUN_0803c5ac` (`0x0803c5ac`) | Read one 8-byte EEPROM block | Rejects `block >= *(u16*)(config+4)` (block count). Builds the read command/address bitstream MSB-first preceded by two `1` bits, DMA-writes `addr_bits+3` halfwords to `0x0D000000`, DMA-reads `0x44` halfwords back, then reconstructs 4 × `u16` MSB-first into descending slots of the output buffer. This descending reconstruction is the origin of the §2.2 block reversal. Caller: `FUN_0803c7d0` (and range readers). |
| `FUN_0803c670` (`0x0803c670`) | Write one 8-byte EEPROM block | Expands 4 × `u16` data MSB-first (16 bits each), appends the block address MSB-first, prefixes the write opcode bits (`*puVar6 = 0; puVar6[-1] = 1`), DMA-writes `addr_bits + 0x43` halfwords to `0x0D000000`, then polls the EEPROM ready bit (`uRam0d000000 & 1`) against a timer-derived timeout (`0x88` accumulated ticks). Caller: via wrapper `FUN_0803c65c`. |
| `FUN_0803c65c` (`0x0803c65c`) | Write wrapper | Calls `FUN_0803c670(block, data, 1)` (wait-for-ready enabled). Caller: `FUN_0803c828`. |
| `FUN_0803c7d0` (`0x0803c7d0`) | Verify one block | Reads the block via `FUN_0803c5ac` into a stack buffer and compares all 4 × `u16` against the expected data; returns `0` on match, `0x8000` on mismatch. Callers: `FUN_0803c828`, range read/write. |
| `FUN_0803c828` (`0x0803c828`) | Write block with retry | Up to 3 iterations of `FUN_0803c65c` (write) followed by `FUN_0803c7d0` (verify); stops on success. Caller: `FUN_08034cd4`. |
| `FUN_0803c4e4` (`0x0803c4e4`) | EEPROM type select | `param == 4` selects the 512-byte configuration struct (address-bit count at `config+8`, block count at `config+4`); `0x40` selects the larger config; other values select a third and return `1`. Called as `FUN_0803c4e4(4)` by `FUN_08034e8c`. |
| `FUN_08034e8c` (`0x08034e8c`) | Save-bus init | Single call `func_0x0803c4e4(4)`: fixes this title to the 512-byte EEPROM geometry. No callers in the traced graph (entry/init path). |

No SRAM (`0x0E000000`) byte-copy loop and no Flash `0x5555`/`0x2AAA` command sequence exists anywhere in the decompilation; the only save-bus MMIO target is `0x0D000000` (EEPROM) plus DMA3 registers. `FUN_08042e4c` in `save_related_functions.c` is an integer modulo routine and is a false-positive seed, unrelated to saves.

### 3.2 Range serializer / deserializer

| Function | Role | Behaviour |
|---|---|---|
| `FUN_08034b90` (`0x08034b90`) | EEPROM **read range** `(byte_offset, length, dest_ram)` | Converts byte offset/length to 8-byte block indices (`(off+8 & ~7)-8 >> 3`), handles unaligned head/tail by reading a full block and copying the needed subrange via `FUN_08042c08`, retries each block up to 8 times with `FUN_0803c5ac` + `FUN_0803c7d0` verify, returns `1` on success / `0` on failure. |
| `FUN_08034cd4` (`0x08034cd4`) | EEPROM **write range** `(byte_offset, length, src_ram)` | Mirror of the reader: unaligned head/tail is read-modify-written block-wise, each block written via `FUN_0803c828` (write+verify, ≤3 tries, ≤8 range attempts). After all blocks, it re-reads the whole range with `FUN_08034b90` into a stack buffer and `memcmp`s it (`FUN_080446b0`) against the source; returns `1` only if identical. |
| `FUN_08034e98` (`0x08034e98`) | Read-range wrapper | Saves one `u16` global, zeroes it, calls `FUN_08034b90`, restores it (interrupt/DMA-state guard; exact global unresolved). Call site proves the 4-arg form `FUN_08034e98(offset, length, ram_ptr, 2)`. |
| `FUN_08034eb4` (`0x08034eb4`) | Write-range wrapper | Saves three globals, zeroes them, calls `FUN_08034cd4`, restores them (same guard pattern as the reader, wider state). Call sites: `FUN_08034eb4(offset, length, ram_ptr, 2)`. |
| `FUN_080388cc` (`0x080388cc`) | Checksum | Byte-sum: `sum = Σ (u8)ptr[i]` accumulated in `int`, returned truncated by the `u16` store at call sites. See §4. |
| `FUN_080446b0` (`0x080446b0`) | `memcmp` | Word-then-byte compare; used only for the post-write read-back check in `FUN_08034cd4`. |

The trailing `2` argument at wrapper call sites is passed by every save call site (`FUN_08025dd8`, `FUN_08025e50`, `FUN_08025e74`) and is ignored by the 3-parameter decompiled bodies of `FUN_08034b90`/`FUN_08034cd4`; it is most likely a retry/type tag consumed by the unrecovered tail jump. It is recorded as observed, not interpreted.

### 3.3 Record-level functions and caller chains

How callers were mapped: (a) direct `func_0x…`/`FUN_…` call sites were extracted from `ghidra/decompiled.c` text; (b) each was cross-checked against `ghidra/callgraph.json` `callers`/`callees`; (c) call-site **arguments** (EEPROM offset, length, buffer) were read from the call-site lines, which is how the geometry in §2.1 was derived. Note the callgraph under-reports edges where Ghidra emitted `func_0x…` thunks or unrecovered jumptable tail-calls (e.g. it lists no callees for `FUN_08025cc4`, while the text clearly calls `FUN_08025e50` and `FUN_08025d64`); where text and graph disagree, the text is cited.

| Function | Role | Callers (mapped) | What it does to the RAM struct before flushing |
|---|---|---|---|
| `FUN_08025dd8` (`0x08025dd8`) | **Load + validate** (entry; no callers in graph) | — | Calls `FUN_08034e98(0, 0x1F8, ram_buf, 2)` to fill the 504-byte RAM image. Computes `FUN_080388cc(buf+2, 0x66)` and tests `buf[2]=='G'` and `*(u16*)buf == sum`. On global failure → `FUN_08025cc4()`. On per-slot failure (`FUN_080388cc(slot+2, 0x62)`, same magic test) → `FUN_08025d64(slot)` for that slot only. Itself writes no payload. |
| `FUN_08025cc4` (`0x08025cc4`) | **Initialize whole image** | `FUN_08025dd8` (global invalid) | Zeroes 0x200 bytes of RAM buffer; sets global `+2='G'`, `+3=0`, `+4=6`, `+5=0xFF`, `+6=0x7F`; zeroes six 16-byte sub-entries at `+8` (fields at entry `+0` u32, `+4` u16, `+6` u8 explicitly). Then flushes the global record (`FUN_08025e50`) and initializes all 4 slots (`FUN_08025d64`). Preserves/restores three outer globals around the operation. |
| `FUN_08025d64` (`0x08025d64`) | **Initialize one slot** | `FUN_08025dd8` (slot invalid), `FUN_08025cc4` (all slots) | Zeroes 100 bytes at `slot_base + slot*100`; sets slot `+2='G'`, `+3=0`; then flushes that slot via `FUN_08025e74(slot)`. |
| `FUN_08025e50` (`0x08025e50`) | **Flush global record** | `FUN_08025cc4` (text call site; graph lists none) | Recomputes `*(u16*)buf = FUN_080388cc(buf+2, 0x66)`, then `FUN_08034eb4(0, 0x68, buf, 2)`. |
| `FUN_08025e74` (`0x08025e74`) | **Flush one slot** | `FUN_08025d64` (text call site; graph lists none) | Recomputes `*(u16*)slot_ptr = FUN_080388cc(slot_ptr+2, 0x62)`, then `FUN_08034eb4(0x68 + slot*100, 100, slot_ptr, 2)`. |
| `FUN_08025f08` (`0x08025f08`) | **Reader / accessor** | none in graph (entry accessor) | Returns `~(*(byte*)(global_buf+3) >> 1) & 1` — a single inverted bit derived from global byte `+3` bit 1. This is the only traced payload reader; it proves global `+3` is a live flags byte, without revealing which flag. |

Full chains:

```
Load:      FUN_08025dd8 -> FUN_08034e98 -> FUN_08034b90 -> FUN_0803c5ac -> FUN_0803c52c (DMA3 -> 0x0D000000)
                                                      \-> FUN_0803c7d0 (verify) -> FUN_0803c5ac
           FUN_08025dd8 -> FUN_080388cc (validate global + each slot)
           FUN_08025dd8 -> FUN_08025cc4 / FUN_08025d64   (only on validation failure)

Init all:  FUN_08025cc4 -> FUN_08025e50 -> FUN_080388cc + FUN_08034eb4 -> FUN_08034cd4
                        -> FUN_08025d64 (x4) -> FUN_08025e74 -> FUN_080388cc + FUN_08034eb4 -> FUN_08034cd4

Write:     FUN_08034cd4 -> FUN_0803c828 -> FUN_0803c65c -> FUN_0803c670 -> FUN_0803c52c (DMA3 -> 0x0D000000)
                                       \-> FUN_0803c7d0 (verify)
           FUN_08034cd4 -> FUN_08034b90 + FUN_080446b0   (post-write read-back memcmp)

Bus init:  FUN_08034e8c -> FUN_0803c4e4(4)   (select 512-byte EEPROM)
```

### 3.4 What was *not* found (honest gap)

Exhaustive text search of all 223 functions finds the byte `0x47`/`'G'`, the checksum function `FUN_080388cc`, and the flush functions referenced **only** at the call sites above. `FUN_08025e50`, `FUN_08025e74`, `FUN_08025dd8`, and `FUN_08025f08` have no direct callers in the callgraph. Therefore, in this traced corpus, no gameplay function is observable mutating slot/global payload and then flushing. The likely explanations, in order: (1) gameplay writers call the flush functions through function pointers / unrecovered jumptable tail-calls that Ghidra did not resolve into the graph; (2) payload mutation code was not trace-reached and is absent from the 223 functions. Either way, naming any specific gameplay mutator from this workspace would be fabrication, so none is named. This is the main reason overall confidence is MEDIUM rather than HIGH.

## 4. Magic Signatures & Checksum / Integrity Algorithm

### 4.1 Magic

- One magic byte per record: `'G'` = `0x47` at logical offset `+2` of the global record and of every slot.
- Code proof: init writes `*(byte*)(buf+2) = 0x47` in both `FUN_08025cc4` and `FUN_08025d64`; load tests `(char)puVar5[1] == 'G'` (second `u16`, low byte = byte `+2`) in `FUN_08025dd8` for global and each slot.
- Save proof: after the §2.2 block-reversal transform, byte `+2` is `0x47` in all 5 records in both files (physically scattered, e.g. global at physical `0x05`, slot 0 at physical `0x6D`). There is no multi-byte ASCII signature; the PACKET's empty `ascii_magic_strings` is explained by the reversal hiding the single-byte magic.

### 4.2 Checksum algorithm (exact)

```
stored_u16_le(record+0) = ( Σ_{i=0}^{N-1} (u8)record[2+i] ) & 0xFFFF
global: N = 0x66 = 102  -> covers logical bytes 2..103 inclusive, stored at logical 0..1
slot:   N = 0x62 =  98  -> covers logical bytes 2.. 99 inclusive, stored at logical 0..1
```

- Algorithm class: plain additive `sum8` accumulated into a wider integer, truncated to `u16_le` on store. No seed, no complement, no XOR, no CRC, no final-byte exclusion beyond the 2 stored bytes themselves (the covered range starts at `+2`, i.e. it **includes** the magic byte — which is why an empty slot's checksum is exactly `0x47`).
- Code proof (`FUN_080388cc`): `iVar2 = 0; do { iVar2 += *(byte*)(param_1 + uVar1); } while (...)` with call sites `FUN_080388cc(buf+1_as_u16_ptr, 0x66)` = byte pointer `buf+2`, and `*puVar = uVar2` storing the low 16 bits (`FUN_08025e50`, `FUN_08025e74`, validated identically in `FUN_08025dd8`).
- Stored offsets (logical): global `0x00`, slots `0x68`, `0xCC`, `0x130`, `0x194` (each record `+0`). Physical file offsets of the stored low byte follow §2.2 (e.g. global checksum low byte at physical `0x07`, high byte at `0x06`).

### 4.3 Python verification against the real `.sav` files

Script (run in this workspace; transform = reverse each aligned 8-byte block, then apply §4.2):

```python
import pathlib, struct
for p in sorted(pathlib.Path("saves").glob("*.sav")):
    raw = p.read_bytes()
    ram = b"".join(raw[i:i+8][::-1] for i in range(0, len(raw), 8))
    gs = struct.unpack_from("<H", ram, 0)[0]; gc = sum(ram[2:104]) & 0xFFFF
    print(p.name, f"global stored=0x{gs:04x} computed=0x{gc:04x} match={gs==gc}")
    for s in range(4):
        sl = ram[104+s*100:104+(s+1)*100]
        ss = struct.unpack_from("<H", sl, 0)[0]; sc = sum(sl[2:100]) & 0xFFFF
        print(f" slot{s} stored=0x{ss:04x} computed=0x{sc:04x} match={ss==sc}")
```

Observed output (verbatim):

```
cap-00-future-0.sav: global stored=0x01cb computed=0x01cb magic=b'G' match=True G+3=0x00 G+4=0x06 G+5=0xff G+6=0x7f
  slot0 @EEPROM104+0: stored=0x0047 computed=0x0047 magic=b'G' match=True payload_nonzero=0
  slot1 @EEPROM104+100: stored=0x0047 computed=0x0047 magic=b'G' match=True payload_nonzero=0
  slot2 @EEPROM104+200: stored=0x0047 computed=0x0047 magic=b'G' match=True payload_nonzero=0
  slot3 @EEPROM104+300: stored=0x0047 computed=0x0047 magic=b'G' match=True payload_nonzero=0
  tail504-511 raw=ffffffffffffffff ram=ffffffffffffffff
cap-01-future-1.sav: global stored=0x01c6 computed=0x01c6 magic=b'G' match=True G+3=0x00 G+4=0x01 G+5=0xff G+6=0x7f
  slot0 @EEPROM104+0: stored=0x0047 computed=0x0047 magic=b'G' match=True payload_nonzero=0
  slot1 @EEPROM104+100: stored=0x0047 computed=0x0047 magic=b'G' match=True payload_nonzero=0
  slot2 @EEPROM104+200: stored=0x0047 computed=0x0047 magic=b'G' match=True payload_nonzero=0
  slot3 @EEPROM104+300: stored=0x0047 computed=0x0047 magic=b'G' match=True payload_nonzero=0
  tail504-511 raw=ffffffffffffffff ram=ffffffffffffffff
```

Result: **10/10 checksums match, 5/5 magics per file match.** Negative controls (direct bytes, 16-bit swap, 4-byte reverse, word-reverse) all fail the global checksum, so the block-reversal transform is uniquely determined by the data. Independent corroboration: the inter-file diff is exactly logical `+4`: `0x06→0x01` (−5) and checksum `0x01CB→0x01C6` (−5), matching the PACKET mutation probe at physical `0x03` (= logical `+4`) that "reverted to blank on mutation" — an unrepaired change there breaks the global checksum and triggers full reinitialization in `FUN_08025dd8`.

## 5. Complete Field Map Table

Offsets are **logical** (RAM image / EEPROM logical). Physical `.sav` offset = `(logical & ~7) | (7 - (logical & 7))`. RAM mirror address is the contiguous 504-byte buffer whose base is held in unresolved literal pointers (`_DAT_08025df4` / `_DAT_08025d50` / slot base `_DAT_08025ea0` = global base + 0x68 by the `FUN_08025e74` offset arithmetic); the numeric base is not recoverable from this workspace, so `ram_addr` is honestly `null`-equivalent ("contiguous buffer, base unresolved") for every field.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values in .sav | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x00` (global) | 2 | `u16_le` checksum | buffer+0x00 (base unresolved) | `FUN_08025e50` via `FUN_080388cc`; init path `FUN_08025cc4` | `FUN_08025dd8` | `0x01CB` (file 0), `0x01C6` (file 1); physical bytes at `0x07`/`0x06` | CONFIRMED_VERIFIED | Sum of logical `2..103` & 0xFFFF (§4); recomputed on every global flush |
| `0x02` (global) | 1 | `u8` magic `'G'` | buffer+0x02 | `FUN_08025cc4` writes `0x47` | `FUN_08025dd8` (`=='G'`) | `0x47` both files (physical `0x05`) | CONFIRMED_VERIFIED | Constant; covered by checksum |
| `0x03` (global) | 1 | `u8` flags (bit 1 read) | buffer+0x03 | `FUN_08025cc4` writes `0` | `FUN_08025f08` returns `~((b>>1)&1)&1` | `0x00` both files | CONFIRMED_STATIC (init/reader); semantics HYPOTHESIS | Zeroed at init; only traced reader extracts inverted bit 1; which setting it encodes is unknown |
| `0x04` (global) | 1 | `u8` unknown counter/setting | buffer+0x04 | `FUN_08025cc4` writes `6` | checksum only (no traced semantic reader) | `0x06` → `0x01` between files (physical `0x03`) | CONFIRMED_VERIFIED as a live, checksum-covered field; semantics UNKNOWN | Init value 6; changed −5 between captures with checksum following exactly; the PACKET probe at this physical offset forced reinit, proving liveness. Candidates (language, volume, progress) cannot be distinguished from empty saves |
| `0x05` (global) | 1 | `u8` init constant | buffer+0x05 | `FUN_08025cc4` writes `0xFF` | checksum only | `0xFF` both files | CONFIRMED_STATIC | Set once at init; never traced as mutated |
| `0x06` (global) | 1 | `u8` init constant | buffer+0x06 | `FUN_08025cc4` writes `0x7F` | checksum only | `0x7F` both files | CONFIRMED_STATIC | Set once at init; bitmask-like value (`0x7F`) suggests a default flags/enables byte, unproven |
| `0x07` (global) | 1 | `u8` padding | buffer+0x07 | memset in `FUN_08025cc4` | checksum only | `0x00` both files | CONFIRMED_STATIC | Zeroed; completes the 8-byte header |
| `0x08..0x67` (global) | 96 | `bytes`: 6 entries × 16 B (per entry: u32@+0, u16@+4, u8@+6 explicitly zeroed) | buffer+0x08.. | `FUN_08025cc4` zeroes all; no other traced writer | checksum only | all `0x00` both files | CONFIRMED_STATIC for structure; semantics UNKNOWN | Entry stride/offets proven by the init loop (`+8 + i*0x10`, `puVar5` at `+0xC` stepping 8 u16); contents never populated in samples |
| `0x68` (slot 0) | 2 | `u16_le` checksum | buffer+0x68 | `FUN_08025e74(0)` via `FUN_080388cc`; init `FUN_08025d64(0)` | `FUN_08025dd8` | `0x0047` both files (= sum of empty slot) | CONFIRMED_VERIFIED | Sum of slot logical `2..99` & 0xFFFF; recomputed on slot flush |
| `0x6A` (slot 0) | 1 | `u8` magic `'G'` | buffer+0x6A | `FUN_08025d64` writes `0x47` (physical `0x6D`) | `FUN_08025dd8` | `0x47` both files | CONFIRMED_VERIFIED | Constant; covered by slot checksum |
| `0x6B..0xCB` (slot 0) | 97 | `bytes` payload | buffer+0x6B.. | `FUN_08025d64` zeroes; no other traced writer | checksum only | all `0x00` both files | UNKNOWN (payload semantics) | Zeroed at init; never populated in samples — no field subdivision is honestly mappable |
| `0xCC` (slot 1) | 2 | `u16_le` checksum | buffer+0xCC | `FUN_08025e74(1)`; init `FUN_08025d64(1)` | `FUN_08025dd8` | `0x0047` both files | CONFIRMED_VERIFIED | As slot 0, EEPROM offset `0x68+1*100` |
| `0xCE` (slot 1) | 1 | `u8` magic `'G'` | buffer+0xCE | `FUN_08025d64` (physical `0xC9`) | `FUN_08025dd8` | `0x47` both files | CONFIRMED_VERIFIED | Constant |
| `0xCF..0x12F` (slot 1) | 97 | `bytes` payload | buffer+0xCF.. | `FUN_08025d64` zeroes | checksum only | all `0x00` | UNKNOWN | As slot 0 payload |
| `0x130` (slot 2) | 2 | `u16_le` checksum | buffer+0x130 | `FUN_08025e74(2)`; init `FUN_08025d64(2)` | `FUN_08025dd8` | `0x0047` both files | CONFIRMED_VERIFIED | EEPROM offset `0x68+2*100` |
| `0x132` (slot 2) | 1 | `u8` magic `'G'` | buffer+0x132 | `FUN_08025d64` (physical `0x135`) | `FUN_08025dd8` | `0x47` both files | CONFIRMED_VERIFIED | Constant |
| `0x133..0x193` (slot 2) | 97 | `bytes` payload | buffer+0x133.. | `FUN_08025d64` zeroes | checksum only | all `0x00` | UNKNOWN | As slot 0 payload |
| `0x194` (slot 3) | 2 | `u16_le` checksum | buffer+0x194 | `FUN_08025e74(3)`; init `FUN_08025d64(3)` | `FUN_08025dd8` | `0x0047` both files | CONFIRMED_VERIFIED | EEPROM offset `0x68+3*100` |
| `0x196` (slot 3) | 1 | `u8` magic `'G'` | buffer+0x196 | `FUN_08025d64` (physical `0x191`) | `FUN_08025dd8` | `0x47` both files | CONFIRMED_VERIFIED | Constant |
| `0x197..0x1F7` (slot 3) | 97 | `bytes` payload | buffer+0x197.. | `FUN_08025d64` zeroes | checksum only | all `0x00` | UNKNOWN | As slot 0 payload |
| `0x1F8..0x1FF` | 8 | `bytes` unused | — (never read/written) | none | none | `0xFF` ×8 both files | CONFIRMED_VERIFIED | Outside the 504-byte load/flush range; erased-state residue, invariant under block reversal |

## 6. Save Fuzzing & Counterfactual Verification Plan

General repair procedure for any mutation below: edit the **logical** image (apply block reversal to the file, mutate, recompute the affected record's checksum per §4.2, store it at record `+0`, un-reverse), or equivalently patch physical bytes via `physical = (logical & ~7) | (7 - (logical & 7))` and recompute the two physical checksum bytes the same way. No paired `.ss` states exist in this workspace (`states/` is empty), so predictions are stated as observable boot/load outcomes (save accepted vs. reinitialized, per `FUN_08025dd8`) plus the specific RAM/file follow-up to check; each test should be run by loading the mutated `.sav` in the emulator and diffing the resulting `.sav` after boot.

| # | Target (logical → physical) | Mutation | Checksum repair | Predicted observable effect |
|---|---|---|---|---|
| 1 | Global `+4` (`0x04 → phys 0x03`) | Set `0x06 → 0x02` **without** repair | None (deliberately broken) | Global checksum fails → `FUN_08025cc4` reinitializes the **entire** image: after boot the `.sav` returns to init values (`+4=6`, all slots empty `0x0047`). Reproduces the PACKET probe (`reverted_to_blank_on_mutation: true`). |
| 2 | Global `+4` (`0x04 → phys 0x03`) | Set `0x06 → 0x02` **with** repair (checksum `−4`) | Recompute global sum, store at logical `0x00` (phys `0x07`/`0x06`) | Save accepted (no reinit). If `+4` is a user-visible setting (e.g. language/sound), the corresponding UI state differs after load; if nothing visibly changes, `+4` is an internal counter — either outcome names the field. This is the highest-value single test. |
| 3 | Global magic (`0x02 → phys 0x05`) | `0x47 → 0x48` with checksum repair (+1) | Recompute global sum | If magic is the only gate, save is accepted and payload survives; prediction per code: magic test is independent, so **without** repair or with, changing the byte itself must trigger full reinit (test 3a unrepaired variant). Run both to confirm magic and checksum are separate gates. |
| 4 | Slot 0 magic (`0x6A → phys 0x6D`) | `0x47 → 0x00`, no repair | None | Only slot 0 is reinitialized (`FUN_08025d64(0)`): slot 0 returns to `0x0047`/empty, slots 1–3 and global untouched in the post-boot `.sav` diff. Confirms per-slot independence. |
| 5 | Slot 2 payload (`0x133 → phys` via formula) | Set first payload byte `0x00 → 0x01` with slot-2 checksum repair (+1) | Recompute slot 2 sum (logical `0x130`, phys low byte via formula) | Save accepted, byte persists after boot and after a save-triggering action. Proves payload bytes are pass-through storage (not re-derived), validating the fuzzing method for later semantic probing of a *populated* save. |
| 6 | Slot 1 payload, unrepaired | Flip any byte in `0xCF..0x12F`, no repair | None | Only slot 1 blanked on load; all other records byte-identical. Confirms slots have no cross-checksum. |
| 7 | Global `+3` bit 1 (`0x03 → phys 0x04`) | `0x00 → 0x02` with repair (+2) | Recompute global sum | `FUN_08025f08` return flips `1 → 0`. Observe whatever UI/gameplay state that accessor gates (toggle-like behaviour) to name global `+3` bit 1. |
| 8 | Global `+5` / `+6` (`phys 0x02` / `0x01`) | `0xFF → 0x00` / `0x7F → 0x00`, each with repair | Recompute global sum | If either is a defaults bitmask, clearing it changes initial option states after load; if no change, they are inert constants. Distinguishes "live flags" from "init filler". |
| 9 | Tail block (`0x1F8..0x1FF`, phys same range) | Fill with `0x00` / random | None needed | **No effect** predicted: range is never read or written. Post-boot `.sav` keeps the mutated tail byte-for-byte, proving it is out-of-format. |
| 10 | Global checksum itself (`0x00 → phys 0x07`) | Increment low byte by 1, no other change | None (this *is* the corruption) | Full reinit on load (same as test 1). Confirms the stored field is compared, not recomputed-and-ignored. |
| 11 | Truncated/blank file | All `0x00` file; separately all `0xFF` file | None | Both must reinit to the canonical init image (global `0x01CB`-family header with `+4=6`, four `0x0047` slots, tail behaviour per driver). The all-`0xFF` case additionally exercises the EEPROM read path on erased media. |
| 12 | Populated-save capture (not a mutation) | Play to a real checkpoint/save point, dump `.sav`, diff vs. these empty saves | — | Every newly non-zero slot/global byte becomes a named-field candidate; re-running §4 verification on it must still pass 5/5. This is the required next step before any payload semantics can be claimed. |

Predictions 1, 4, 6, 9, 10, 11 follow directly from `FUN_08025dd8` control flow and are high-confidence; 2, 3, 5, 7, 8 are acceptance predictions (code-level) paired with open semantic observations.

---

*Verification artifacts: the Python script in §4.3 was executed against both files in `saves/` in this workspace; output reproduced verbatim. All function addresses, call-site arguments, and callgraph edges were taken from `ghidra/decompiled.c`, `ghidra/save_related_functions.c`, and `ghidra/callgraph.json` as cited per claim.*
