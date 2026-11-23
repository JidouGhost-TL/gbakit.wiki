> **[← Back to Minna no Shiiku Series 1 - Boku no Kabutomushi](Minna-no-Shiiku-Series-1-Boku-no-Kabutomushi)** · **[Save Data Index](Save-Data)** · Release Key: `AB7J-r0-995c6036a84841f7` · Confidence: `MEDIUM`

**Sample save file:** [download `.sav` (32,768 bytes)](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/saves/minna-no-shiiku-series-1-boku-no-kabutomushi/minna-no-shiiku-series-1-boku-no-kabutomushi.sav) — raw battery-save dump captured from clean-room emulation.

**Machine-readable format schema:** [save-format.json](https://raw.githubusercontent.com/wiki/JidouGhost-TL/gbakit/formats/minna-no-shiiku-series-1-boku-no-kabutomushi/save-format.json) (`gbakit-save-research/1`).

# Clean-Room Save Format Report — Minna no Shiiku Series 1: Boku no Kabutomushi (Japan)

- **Release Key:** `AB7J-r0-995c6036a84841f7`
- **Game Code:** `AB7J` (header family `AB7`)
- **ROM SHA-256:** `995c6036a84841f792bf4c644789ea9dbdd3b6af25c436ab347b21823c43be9e`
- **Community:** `comm-009`
- **Save Media:** SRAM 256K (32,768 bytes), SDK tag `SRAM_V112@3579328` (`0x369dc0`)

All findings below are derived exclusively from `ghidra/decompiled.c`, `ghidra/callgraph.json`,
`ghidra/save_related_functions.c`, and the two real `.sav` files in `saves/`. No third-party
game-specific research was consulted.

## 1. Executive Summary & Overall Confidence

**Overall confidence: MEDIUM.**

What is **proven** (code + byte evidence agree):

- The save medium is plain byte-addressable SRAM at `0x0E000000`, written with simple byte-copy
  loops guarded by a SRAM wait-state register write (`*_DAT_0802cbe0 |= 3`). There is **no**
  Flash command sequence (`0x5555`/`0x2AAA`) and **no** EEPROM DMA3 bitstream (`0x040000D4`)
  anywhere in the 246-function decompiled corpus — this independently confirms the PACKET's
  `SRAM 256K` media classification from the code side.
- There are exactly two low-level "record save" primitives, `FUN_08022b24` (fire-and-forget,
  unverified write) and `FUN_08022b88` (checksummed, write-with-verify-and-retry×3). Both funnel
  through a shared 8-bit additive checksum routine, `FUN_08022ae0`.
- The one non-blank 110-byte record actually present in `saves/cap-01-future-1.sav`
  (offsets `0x301c`–`0x3089`) is a `FUN_08022b88`-style record: a 28-byte (`0x1c`) header
  immediately followed by an 82-byte (`0x52`) payload, and its stored checksum byte
  **verifies exactly** against a from-scratch Python recomputation of the documented algorithm
  (see §4). This is the strongest result in this report.
- The call site that produced this exact record, `FUN_0801df08`, is identified and traced:
  it zero-fills an 82-byte RAM payload buffer, then calls `FUN_08022b88(slot=1, fresh=0,
  buf, 0x52)` — matching the observed header length, payload length, and all-zero payload
  bytes byte-for-byte.

What remains **open / unresolved**:

- Neither `FUN_08022b24` nor `FUN_08022b88` (nor their only identified callers, `FUN_08007ab4`
  and `FUN_0801df08`) has **any** caller in the static call graph (`callgraph.json` lists
  `"callers": []` for all four). Every one of them is reached only through an
  "`UNRECOVERED_JUMPTABLE`"/indirect-call site that Ghidra could not statically resolve. This
  means we have **not** identified the in-game trigger (menu action, autosave timer, state-machine
  dispatch) that invokes a save. This is a real, acknowledged gap, not an oversight.
  from a fresh/default template buffer during normal gameplay.
- We only have **two** `.sav` snapshots (one fully blank, one with a single populated record), so
  slot/redundancy structure, the meaning of most header fields, and the behavior of the
  `param_2 != 0` ("reuse existing record") code path in `FUN_08022b88` are all unverified by
  byte evidence — they are static-code-only or pure hypothesis, and are labeled as such below.
- No ASCII magic string exists anywhere in either `.sav` file (confirmed by direct byte scan);
  the PACKET's `ascii_magic_strings: []` is independently confirmed.

## 2. Physical Media, Slot Geometry & Redundancy

| Property | Value | Confidence |
|---|---|---|
| Media | SRAM, mapped at `0x0E000000`–`0x0E007FFF` | CONFIRMED_VERIFIED (no Flash/EEPROM code paths exist anywhere in corpus) |
| Total size | 32,768 bytes (256 Kbit) | CONFIRMED_VERIFIED (both `.sav` files are exactly this size) |
| Fill/blank byte | `0xFF` | CONFIRMED_VERIFIED (both files are 100% `0xFF` outside the one active window) |
| Observed active data | Exactly one contiguous window `0x301c`–`0x3089` (110 bytes) in `cap-01-future-1.sav`; `cap-00-future-0.sav` is **entirely** `0xFF` (no save ever written) | CONFIRMED_VERIFIED (full-file byte scan, not just the diff tool's reported ranges) |
| Slot/record size (this record) | 28-byte header + 82-byte payload = 110 bytes total | CONFIRMED_VERIFIED (matches `FUN_0801df08`'s literal `0x52` argument and the header length constant `0x1c` used by both writer primitives) |
| Slot table / multi-slot layout | A per-slot base-address lookup table exists in ROM data (`*(int*)((slot&0xff)*4 + _DAT_08022bfc)` for the verified writer, and a separate table `_DAT_08022b70` for the unverified writer) | CONFIRMED_STATIC (table *mechanism* is proven by code; table *contents* for slots other than the one slot we observed (`slot=1` → base `0x301c`) are UNKNOWN — no byte evidence) |
| Redundancy / backup copy | **No evidence of a second/mirrored copy.** The header contains a field whose value (`0x401c`) happens to equal `0x301c + 0x1000`, which superficially resembles a "backup slot pointer," but a full-file byte scan shows **no** data anywhere near file offset `0x401c` — it is `0xFF` like the rest of the unused SRAM. This field is far more likely a coincidental ROM template constant than an active backup-slot pointer. | Downgraded from an earlier working hypothesis to **UNKNOWN / likely not redundancy** based on direct byte evidence |
| Generation/sequence counter | None identified | UNKNOWN |
| Selection rule (which slot is "current") | None identified — only one slot (`id=1`) was ever observed being written | UNKNOWN |

## 3. Save Writer, Reader & Caller-Chain Architecture

### 3.1 Checksum primitive — `FUN_08022ae0` (0x08022ae0)

```c
void FUN_08022ae0(int param_1,int param_2,uint param_3)
{
  char cVar1 = '\0';
  uint uVar2 = 0;
  do {                                   // sum first 0x1c (28) bytes of header @ param_1
    cVar1 = cVar1 + *(char *)(param_1 + uVar2);
    uVar2 = (uVar2 + 1) & 0xffff;
  } while (uVar2 < 0x1c);
  uVar2 = 0;
  if ((param_3 & 0xffff) != 0) {         // then sum param_3 bytes of payload @ param_2
    do {
      cVar1 = cVar1 + *(char *)(param_2 + uVar2);
      uVar2 = (uVar2 + 1) & 0xffff;
    } while (uVar2 < (param_3 & 0xffff));
  }
  (*UNRECOVERED_JUMPTABLE)(cVar1);        // returns cVar1 (8-bit wraparound sum) via indirect return thunk
}
```

Callers (from `callgraph.json`): `0x08022b24`, `0x08022b88` — the two writer primitives below.
No other function calls this routine. Role: **checksum** (unsigned 8-bit additive sum, header
then payload, wraparound on overflow).

### 3.2 Writer A (unverified, "fast") — `FUN_08022b24` (0x08022b24)

```c
void FUN_08022b24(uint param_1,undefined4 param_2,undefined2 param_3)
{
  uVar1 = _DAT_08022b74;                                     // ROM/RAM header template pointer
  iVar3 = *(int *)((param_1 & 0xff) * 4 + _DAT_08022b70);    // slot-id -> SRAM base offset
  func_0x0802cb44(iVar3 + 0xe000000, _DAT_08022b74, 0x1c);   // raw-copy 28B header -> SRAM[iVar3]
  func_0x0802cb44(iVar3 + _DAT_08022b78, param_2, param_3);  // raw-copy payload -> SRAM[iVar3+headerSize]
  cVar2 = FUN_08022ae0(uVar1, param_2, param_3);             // checksum computed but NOT stored anywhere observed
  (*UNRECOVERED_JUMPTABLE)(cVar2 == -1);                      // only used as a boolean "all-0xFF?" status flag
}
```

- **Only identified caller:** `FUN_08007ab4` (`0x08007ab4`), which calls
  `func_0x08022b24(0, 0x2000000, 0x3000)` — slot `0`, source = EWRAM `0x02000000`, size `0x3000`
  (12,288 bytes). This is a **bulk raw mirror** of a large EWRAM buffer straight into SRAM, with
  no checksum persisted.
  - **How mapped:** found by `grep`-ing `decompiled.c` for literal references to
    `08022b24`/`08022b88` (the two save-write addresses); this was the only call site found for
    the first symbol.
  - **How it mutates RAM before flushing:** `FUN_08007ab4` itself does no mutation — it is a thin
    wrapper that only forwards a pre-existing EWRAM buffer. Nothing in the traced corpus shows who
    populates that EWRAM region; that producer is outside the 246-function trace set.
  - **Byte evidence:** NONE. Neither `.sav` file shows any write consistent with a 12,288-byte
    bulk SRAM write (the entire file outside the 110-byte window is untouched `0xFF`). This path
    is **CONFIRMED_STATIC only** — plausibly unexercised during the captured session, or its
    destination table entry (`_DAT_08022b70[0]`) points somewhere we have not sampled.
- `FUN_08007ab4` itself has **no caller** anywhere in `callgraph.json` — it is only reachable via
  an unresolved indirect/jumptable dispatch.

### 3.3 Writer B (checksummed, verified, retried) — `FUN_08022b88` (0x08022b88)

```c
void FUN_08022b88(uint param_1,int param_2,undefined4 param_3,undefined2 param_4)
{
  puVar1 = _DAT_08022bf4;                 // fixed global 28-byte header staging buffer
  *_DAT_08022bf4 = 0;                      // zero header bytes [0..3]
  puVar1[0x17] = 0;                        // zero the checksum byte before computing it
  if (param_2 == 0) {                      // "fresh record" flag
    func_0x0802e77c(puVar1 + 1, _DAT_08022bf8, 0x16);   // memcpy 22B ROM default template -> header[1..22]
  }
  bVar2 = FUN_08022ae0(puVar1, param_3, param_4);        // checksum(header[0..27] w/ byte23==0, payload)
  puVar1[0x17] = ~bVar2;                                 // store ONE'S COMPLEMENT at header byte offset 0x17 (23)
  iVar5 = *(int *)((param_1 & 0xff) * 4 + _DAT_08022bfc); // slot-id -> SRAM base offset (separate table from Writer A)
  cVar3 = func_0x0802cc7c(puVar1, iVar5 + 0xe000000, 0x1c);                 // write+verify+retry(x3) header
  if (cVar3 == 0 && (cVar3 = func_0x0802cc7c(param_3, iVar5 + _DAT_08022c00, param_4), cVar3 == 0))
    uVar4 = 1; else uVar4 = 0;             // uVar4 = overall success flag
  (*UNRECOVERED_JUMPTABLE)(uVar4);
}
```

- **Only identified caller:** `FUN_0801df08` (`0x0801df08`):
  ```c
  void FUN_0801df08(void)
  {
    uVar1 = _DAT_0801df28;                       // RAM payload buffer pointer
    func_0x0802e864(_DAT_0801df28, 0, 0x52);     // memset(buf, 0, 82) — zero-fill the payload
    func_0x08022b88(1, 0, uVar1, 0x52);          // slot=1, fresh=0 (use template), payload=buf, size=82
  }
  ```
  - **How mapped:** same literal-reference `grep` as above; this was the only call site found for
    `08022b88`.
  - **How it mutates RAM before flushing:** `FUN_0801df08` zero-fills the 82-byte payload buffer
    at `_DAT_0801df28` with `FUN_0802e864` (a `memset`-style primitive — word-at-a-time when
    4-byte aligned, byte fallback otherwise) immediately before invoking the writer. It does not
    otherwise populate the buffer in this traced path, i.e. this call site always saves an
    **all-zero payload** together with the **ROM default template header**.
  - **Byte evidence — exact match:** this is the call that produced the real 110-byte record in
    `saves/cap-01-future-1.sav`. See §4 for the full verification. The payload bytes `0x3038`–`0x3089`
    are all `0x00`, matching the `memset(buf,0,0x52)` call exactly; the header length (28 bytes,
    `0x301c`–`0x3037`) matches the `0x1c` constant used by `FUN_08022b88`.
  - `FUN_0801df08` itself has **no caller** in `callgraph.json` — same jumptable-dispatch gap as
    `FUN_08007ab4`.

### 3.4 Shared low-level I/O / support primitives

| Addr | Name | Role | Notes |
|---|---|---|---|
| `0x0802cb44` | `FUN_0802cb44` | write (raw copy, Writer A path) | Sets a SRAM/bus wait-state-looking control word, then calls `func_0x0802ccc0` to do the actual byte transfer. Used only by Writer A. |
| `0x0802cba8` | `FUN_0802cba8` | write (raw byte copy) | `*_DAT_0802cbe0 = *_DAT_0802cbe0 & mask \| 3;` (sets 2 wait-control bits to `3`, the slowest/safest SRAM timing) then a tight byte-copy loop `*dst++ = *src++`. Used by Writer B's retry wrapper. |
| `0x0802cc18` | `FUN_0802cc18` | read / verify | Structurally parallel to `0x0802cb44` (same wait-control pattern) but used as the read-back half of the verify step. |
| `0x0802cc7c` | `FUN_0802cc7c` | write-with-retry wrapper | `for (i=0;i<3;i++) { write(0802cba8); verify(0802cc18); if (ok) break; }` — up to 3 write+verify attempts, returns last verify status. This is the "verified write" building block used twice per `FUN_08022b88` call (once for header, once for payload). |
| `0x0802e77c` | `FUN_0802e77c` | serialize (template copy) | Generic `memcpy`, word-at-a-time with alignment check, byte fallback. Used to seed the header's 22 "template" bytes from a fixed ROM default when `fresh==0`. |
| `0x0802e864` | `FUN_0802e864` | serialize (buffer init) | Generic `memset`, word-at-a-time with alignment check, byte fallback. Used to zero the payload buffer before the one traced save call. |

**Explicitly ruled out:** `FUN_0802cf40` (`0x0802cf40`) was flagged by the trace heuristics as an
"MMIO-SEED" candidate but decompiles to a pure unsigned-integer long-division routine with no
memory, SRAM, or save-bus access whatsoever. It is **not** part of the save subsystem and is
excluded from this report's function map. This is called out explicitly per the clean-room rule
of being honest about false positives in the seed set.

## 4. Magic Signatures & Checksum / Integrity Algorithm — Python-Verified

**No ASCII/binary magic signature exists.** A full-file byte scan of both `.sav` files found
no fixed marker string; the only "magic-like" bytes are the checksum below and two template
constants (`0x301c`, `0x401c`) that read back as little-endian `u16`s but are not validated as
pointers against any other part of the file (see §2).

**Algorithm: `sum8` with one's-complement storage.**

- Covered range: 28-byte header (with the checksum byte itself treated as `0` during the sum)
  **plus** the full variable-length payload that follows it.
- Formula: `stored_byte = (~(sum(header_bytes_with_csum_byte_zeroed) + sum(payload_bytes))) & 0xFF`
- Equivalently, as an integrity check on a loaded record: `(sum(header_bytes_as_stored) +
  sum(payload_bytes)) & 0xFF == 0xFF` for any valid record.
- Stored offset: header-relative `0x17` (decimal 23), i.e. absolute file offset `record_base + 0x17`.
- Endianness: not applicable (byte-wise sum, no multi-byte checksum field).
- Decompiled-C proof: `FUN_08022ae0` (checksum computation, §3.1) + `puVar1[0x17] = ~bVar2;`
  in `FUN_08022b88` (storage, §3.3).

**Python verification against the real `saves/cap-01-future-1.sav`:**

```
$ python3 - <<'EOF'
data = open('saves/cap-01-future-1.sav','rb').read()
base = 0x301c
HEADER_LEN, PAYLOAD_LEN, CSUM_REL = 0x1c, 0x52, 0x17

header  = bytearray(data[base:base+HEADER_LEN])
payload = data[base+HEADER_LEN:base+HEADER_LEN+PAYLOAD_LEN]
stored  = header[CSUM_REL]

header[CSUM_REL] = 0
computed_sum  = (sum(header) + sum(payload)) & 0xff
computed_csum = (~computed_sum) & 0xff

print("stored checksum byte  @0x3033:", hex(stored))          # -> 0x15
print("computed one's-complement csum:", hex(computed_csum))  # -> 0x15
print("MATCH:", computed_csum == stored)                      # -> True
print("sanity total (incl. stored byte) mod 256:",
      hex((sum(data[base:base+HEADER_LEN]) + sum(payload)) & 0xff))  # -> 0xff
EOF
stored checksum byte  @0x3033: 0x15
computed one's-complement csum: 0x15
MATCH: True
sanity total (incl. stored byte) mod 256: 0xff
```

**Result: CONFIRMED_VERIFIED.** The checksum algorithm derived purely from the decompiled C
(`FUN_08022ae0` + `FUN_08022b88`) exactly reproduces the stored byte in the real `.sav` file,
and the "total sum ≡ 0xFF" invariant holds, which is the expected signature of a
zero-the-checksum-byte / sum / one's-complement scheme.

## 5. Complete Field Map Table

Record base (this sample): `0x301c` in `saves/cap-01-future-1.sav` (slot id `1`, per `FUN_0801df08`
→ `FUN_08022b88(1, ...)`). All offsets below are absolute file offsets for this record.

| Offset (hex) | Size | Type / Endianness | RAM Mirror Addr | Writers / Callers | Readers | Observed Values | Confidence | How Mapped & Updated |
|---|---|---|---|---|---|---|---|---|
| `0x301c` | 1 | u8 | `_DAT_08022bf4[0]` (global header staging buffer) | `FUN_08022b88` (zeroed via `*_DAT_08022bf4=0`) | none traced | `0x00` | CONFIRMED_VERIFIED (write mechanism) / HYPOTHESIS (semantic meaning — likely a "record version/type" or flags byte, always 0 in this sample) | `*_DAT_08022bf4 = 0;` zeros the first 4 bytes incl. this one; no other writer observed |
| `0x301d`–`0x3032` | 22 | bytes (ROM default template) | `_DAT_08022bf4[1..22]` | `FUN_08022b88` → `FUN_0802e77c(hdr+1, _DAT_08022bf8, 0x16)` | none traced | `00 60 00 9a 00 6e 00 7b 00 66 fe ff 00 00 00 00 1c 30 00 00 1c 40` | CONFIRMED_STATIC (these are a verbatim memcpy of a fixed ROM template, proven by code) / HYPOTHESIS for any game-specific meaning of individual bytes within this span | Template is only copied in when `param_2==0` ("fresh" flag); the `param_2!=0` reuse path is never exercised in our 2-sample evidence, so we cannot confirm these fields ever change |
| `0x3033` | 1 | u8 (one's complement sum8) | `_DAT_08022bf4[0x17]` | `FUN_08022b88`: `puVar1[0x17] = ~bVar2;` | implicitly verified by `FUN_0802cc7c`'s read-back retry loop | `0x15` | **CONFIRMED_VERIFIED** (Python-reproduced, §4) | Checksum byte; see §4 for full algorithm |
| `0x3034`–`0x3037` | 4 | bytes | `_DAT_08022bf4[0x18..0x1b]` | none observed to write a non-`0xFF` value | none traced | `FF FF FF FF` (unchanged from blank fill) | UNKNOWN | These 4 bytes fall inside the 28-byte range passed to `func_0x0802cc7c(puVar1, ..., 0x1c)`, so they ARE written every save — their value in RAM at `_DAT_08022bf4[0x18..0x1b]` must independently equal `0xFF` at save time for this sample, since the written byte matches the pre-existing fill. Could not confirm whether this is intentional padding or residue from a prior SRAM read into the same global buffer |
| `0x3038`–`0x3089` | 82 (`0x52`) | bytes (payload) | `_DAT_0801df28` (RAM payload buffer) | `FUN_0801df08` → `func_0x0802e864(buf, 0, 0x52)` (zero-fill) → `FUN_08022b88` | none traced | all `0x00` | CONFIRMED_VERIFIED (write path + exact length + exact all-zero content all match code) | Entire payload is memset to zero immediately before the save call in the only traced caller; no other producer of this buffer's contents was found in the 246-function corpus |
| (all other file offsets) | 32,658 | — | — | — | — | `0xFF` | CONFIRMED_VERIFIED (direct full-file byte scan) | Untouched blank SRAM; no other slot/record has been exercised in the available evidence |

## 6. Save Fuzzing & Counterfactual Verification Plan

All mutations below should be applied to a copy of `saves/cap-01-future-1.sav`, loaded from a
paired `.ss` pre-save state captured at the moment immediately before the game's save routine
runs (none are currently available in `states/` for this release — this plan assumes future
capture rounds will supply `sav-XX-pre.ss` / `sav-XX-post.ss` pairs per the standing retention
requirement).

| # | Offset | Size | Mutation | Checksum repair required? | Predicted effect / observable |
|---|---|---|---|---|---|
| 1 | `0x3033` | 1 | Flip one bit of the stored checksum byte (e.g. XOR `0x01`) | N/A (this IS the checksum) | If the game's loader calls `FUN_0802cc18`/validates via `FUN_08022ae0` on load, a corrupted checksum should cause a visibly different load path (reset to defaults, error, or silently re-templated record) versus the unmutated file. This is the single highest-value falsification test for "is this checksum actually checked on load," which our static trace could not confirm (no load-side caller was found). |
| 2 | `0x301d`–`0x3032` (template bytes) | 22 | Change one byte, e.g. `0x301e` (`0x60`→`0x61`) | Yes — recompute per §4 and rewrite `0x3033` | If this byte is genuinely read as a game stat/flag, expect a visible UI/stat difference (e.g. a different displayed value in a beetle-stats or save-select screen) after reload. If it is dead/unused padding, expect no observable change. This directly tests the HYPOTHESIS confidence fields in §5. |
| 3 | `0x3038`–`0x3089` (payload) | 82 | Set all 82 bytes to `0xAB` instead of `0x00`, repair checksum | Yes | Tests whether the payload is actually read/interpreted anywhere, vs. being fully dead/reserved space in this build. Any crash, garbage display, or stat change confirms the payload is live data; no change at all would suggest this record/slot is not yet consumed by game logic as of this capture. |
| 4 | `0x3034`–`0x3037` (unknown reserved bytes) | 4 | Set to `0x00` instead of leaving `0xFF`, repair checksum | Yes | Tests the UNKNOWN classification of these bytes — since they fall inside the checksummed+rewritten header range, a repair-and-reload test will show whether the game ever reads or re-validates them structurally (e.g. rejects the record if non-`0xFF`). |
| 5 | slot id `0` region | up to `0x3000` (`_DAT_08022b70[0]` target, address unknown) | Attempt to force/trigger whatever in-game action drives `FUN_08007ab4` (the only identified caller of the unverified Writer A), then re-diff the full `.sav` | N/A (no checksum stored by Writer A) | This is a reachability test for the entirely unconfirmed `0x08007ab4`/Writer-A path — currently we have zero byte evidence it ever executes. A successful trigger would reveal the real slot-0 base offset and give us a second, independently-verifiable record to cross-check the slot table theory in §2. |
| 6 | fresh vs. reuse | — | Capture a `.sav` after a save made with the game in a state where `FUN_08022b88`'s `param_2` argument would plausibly be non-zero (i.e. not on a guaranteed "fresh record" path) | — | Currently 100% of our evidence is the `param_2==0` ("use ROM template") branch. A reuse-path capture is required before any of the 22 template bytes in §5 can be reclassified from CONFIRMED_STATIC/HYPOTHESIS to CONFIRMED_VERIFIED as *live, mutable* game fields rather than static boilerplate. |

### Open questions carried into `save-format.json`

1. What in-game action/dispatch path actually invokes `FUN_08007ab4` and `FUN_0801df08`? Both are
   unreferenced in the static call graph.
2. What are the slot-table (`_DAT_08022b70`, `_DAT_08022bfc`) entries for slot IDs other than `1`?
3. Do the 22 "template" header bytes (`0x301d`–`0x3032`) ever differ from the ROM default — i.e.
   what does the `param_2 != 0` reuse path actually write?
4. What is the semantic meaning (if any) of the per-byte values inside the template, and of the
   82-byte payload region, in terms of actual game state (species/stats/currency/etc.)? No
   evidence currently supports any specific interpretation.
5. Are bytes `0x3034`–`0x3037` intentional reserved padding or incidental RAM residue?
6. Is the checksum actually validated on load, and if invalid, what is the game's fallback
   behavior (default record vs. refusal vs. crash)?
