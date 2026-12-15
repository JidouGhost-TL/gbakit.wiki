# How to Build a GBA Fan-Translation Patch with `gbakit`

This guide shows you how to map a Game Boy Advance ROM, extract and replace text scripts, audit shared background tiles before editing graphics, apply atomic batch replacements, inspect live PPU layers, repair the header checksum, and export a distributable IPS or BPS translation patch.

> **Learning objectives:** By the end of this guide, you will be able to:
> 1. Locate, extract, and relocate GBA text strings using `gbakit map generate` and `gbakit text extract|replace`.
> 2. Audit shared tile references with `gbakit assets tile-usage` and apply multi-asset + code edits atomically with `gbakit assets replace-batch --spec`.
> 3. Verify visual output with `gbakit ppu split`, repair the `0xBD` header checksum with `gbakit checksum --fix`, and distribute a clean IPS or BPS patch.

## Prerequisites

- `gbakit` CLI installed from [GitHub Releases ↗](https://github.com/JidouGhost-TL/gbakit/releases) or built from source (`cargo build --release -p gbakit-cli`) and available on your `PATH`.
- A clean, unmodified source GBA ROM (`original.gba`).
- Optional: a custom `.tbl` character-mapping file if your target game uses a non-ASCII encoding (run `gbakit text tables` to check the 8 built-in charmaps first).
- Optional: VRAM/PRAM/OAM/IO memory dumps from mGBA if you want to inspect split hardware PPU layers in Step 5.

---

## Step 1: Generate a ROM asset map

Generate a `formatkit.asset-map.v1` JSON map to index pointer tables, compressed graphics, tilemaps, text banks, and free space in your target ROM. Pass `--with-code-refs` so `gbakit` also scans 4-byte-aligned ROM words for `0x08xxxxxx` pointer references:

```bash
gbakit map generate original.gba --with-code-refs -o game.asset-map.json
```

Verify the map before making edits:

```bash
gbakit map verify original.gba game.asset-map.json
```

*(If your ROM has tight `0xFF` free space and you plan to relocate longer translated strings or expanded graphics, expand the ROM first with `gbakit rom expand original.gba --next-pow2 -o working.gba` and generate your map against `working.gba`.)*

---

## Step 2: Scan, extract, and replace text strings

List built-in charmaps (`ascii`, `pokemon-gen3-en`, `shift-jis`, `capcom-megaman-en`, `breath-of-fire-en`, `tactics-ogre-en`, `metroid-fusion-en`, `utf16-le`):

```bash
gbakit text tables
```

Scan the ROM for string pointer tables using a built-in charmap or your own `.tbl` file:

```bash
gbakit text scan original.gba --table pokemon-gen3-en --min-entries 10
```

Extract a string at a discovered ROM offset to verify decoding:

```bash
gbakit text extract original.gba --offset 0x1C582D --table pokemon-gen3-en
```

Replace the string. Pass `--allow-relocate` so `gbakit` automatically moves longer translations into `0xFF` free space and updates `0x08xxxxxx` ROM pointers:

```bash
gbakit text replace original.gba \
  --offset 0x1C582D \
  --table pokemon-gen3-en \
  --text "Welcome to the translated build!" \
  --allow-relocate \
  -o step2-text.gba
```

*(For BIOS LZ77-compressed strings, add `--lz77`. For Intelligent Systems or Camelot Huffman scripts, use `gbakit text huffman-extract|huffman-replace` or `gbakit text camelot-extract|camelot-replace`.)*

> **Keep your ROM and asset map in sync:** If `text replace --allow-relocate` wrote new bytes into `0xFF` free space in `step2-text.gba`, regenerate or merge your asset map against `step2-text.gba` (`gbakit map generate step2-text.gba --merge game.asset-map.json -o step2.asset-map.json --force`) before running `replace-batch` in Step 4 so free-space offsets stay exact.

---

## Step 3: Audit shared background tiles before editing graphics

GBA text-mode backgrounds reuse 8×8 tiles across multiple screen positions (for example, menu borders, repeated letters, or title-screen logos). Editing one pixel of a shared tile alters every cell that references it.

Each entry in your curated asset map (`curated.map.json`) gives an asset a stable `id` (for example `bg-title-map` or `item-names-table`):

```json
{
  "schema": "formatkit.asset-map.v1",
  "schema_version": 1,
  "kit": "gbakit",
  "media": {
    "kind": "flat-rom",
    "fingerprint": {}
  },
  "entries": [
    {
      "id": "bg-title-map",
      "offset": 1572864,
      "size": 2048,
      "status": "mapped",
      "format_id": "gfx.gba-tilemap",
      "mapping": {
        "kind": "raw-image",
        "params": { "width": 32, "height": 32 },
        "relations": { "tiles": "bg-title-tiles", "palette": "bg-title-pal" }
      }
    },
    {
      "id": "item-names-table",
      "offset": 2359296,
      "size": 1024,
      "status": "mapped",
      "format_id": "gba.data.schema",
      "mapping": {
        "kind": "schema",
        "schema_ref": "item_names_schema"
      }
    }
  ]
}
```

Merge `curated.map.json` into your working asset map so `bg-title-map` and `item-names-table` are present alongside the auto-detected extents, then audit the tilemap before editing its PNG:

```bash
gbakit map generate step2-text.gba --with-code-refs --merge curated.map.json -o step2.asset-map.json --force
gbakit assets tile-usage step2-text.gba step2.asset-map.json --id bg-title-map --json
```

Inspect the JSON report for shared vs. unique 10-bit tile indices. If your edited title-screen or UI PNG modifies only one instance of a shared tile, pass `--allocate` during replacement (Step 4) so `gbakit` allocates fresh tile slots automatically instead of corrupting sibling cells.

---

## Step 4: Apply code mods and asset replacements atomically (`replace-batch`)

Real fan translations combine edited graphics, updated data tables, and small assembly patches (such as VWF width tweaks or dialog-box layout fixes assembled externally with `arm-none-eabi-as` or `armips`). Use `gbakit assets replace-batch` to apply all edits atomically with byte-range collision detection and a single `0xBD` checksum recompute.

Create a batch specification file `build-spec.json` (relative `input` and `patch` paths resolve relative to `build-spec.json`'s parent directory):

```json
{
  "order": "code-mods-first",
  "code_mods": [
    {
      "label": "expand-dialog-width",
      "offset": "0x00012340",
      "expected": "18 20",
      "bytes": "1C 20"
    }
  ],
  "replacements": [
    {
      "id": "bg-title-map",
      "input": "edits/title-en.png"
    },
    {
      "id": "item-names-table",
      "input": "edits/item-names-en.json"
    }
  ]
}
```

Run the atomic batch build against your synced ROM and map. Pass `--allocate` for shared-tile safety, `--allow-relocate` for resized assets, `--map-out` to write the updated asset map, and `--ips` if you also want an IPS patch emitted:

```bash
gbakit assets replace-batch step2-text.gba step2.asset-map.json \
  --spec build-spec.json \
  --allocate \
  --allow-relocate \
  -o translated.gba \
  --ips mod.ips \
  --map-out translated.asset-map.json \
  --force
```

---

## Step 5: Inspect live PPU layers (`ppu split`)

When a translated graphic or dialog box clips, overlaps, or uses the wrong palette on screen, dump live PPU memory from **mGBA** (*Tools → View Memory*, then click **Export** for each region):

| File | Start Address | Size | Contents |
| --- | --- | --- | --- |
| `dumps/vram.bin` | `0x06000000` | `96 KiB` (`0x18000`) | Video RAM (tiles & tilemaps) |
| `dumps/pram.bin` | `0x05000000` | `1 KiB` (`0x400`) | Palette RAM (BGR555 BG + OBJ palettes) |
| `dumps/oam.bin` | `0x07000000` | `1 KiB` (`0x400`) | Object Attribute Memory (sprites) |
| `dumps/io.bin` | `0x04000000` | `1 KiB` (`0x400`) | LCD I/O registers (`DISPCNT`, `BG0CNT`–`BG3CNT`, scroll) |

Split every hardware layer into standalone RGBA PNGs:

```bash
gbakit ppu split \
  --vram dumps/vram.bin \
  --pram dumps/pram.bin \
  --oam dumps/oam.bin \
  --io dumps/io.bin \
  -o layers/ \
  --force
```

This writes `composite.png`, `bg0.png`–`bg3.png`, and `obj.png` into `layers/` so you can isolate BG priority, scroll offsets, and sprite overlays immediately.

---

## Step 6: Repair the header complement checksum and export a patch

Verify and repair the GBA 8-bit header complement checksum (`0xBD`) if any manual patch or header edit touched bytes `0xA0..0xBC`:

```bash
gbakit checksum translated.gba --fix -o translated-final.gba --force
```

Create a distributable patch comparing your clean source ROM (`original.gba`) to `translated-final.gba`. Prefer **BPS** (supports ROMs > 16 MiB and embeds CRC-32 source/target verification):

```bash
gbakit patch create original.gba translated-final.gba \
  -o my-translation.bps \
  --format bps
```

*(Use `--format ips` only when both source and target ROMs are `<= 16 MiB`, since the IPS format uses 24-bit offsets.)*

---

## Verify it worked

Apply your generated patch to a clean copy of `original.gba` and verify both the checksum and the updated asset map:

```bash
gbakit patch apply my-translation.bps original.gba verified.gba
gbakit checksum verified.gba --json
```

Expected output:

```json
{
  "rom": "verified.gba",
  "bytes": 16777216,
  "checksum_header": 61,
  "checksum_header_hex": "0x3D",
  "checksum_computed": 61,
  "checksum_computed_hex": "0x3D",
  "valid": true,
  "fixed": false
}
```

Boot `verified.gba` in an emulator or flashcart and confirm your translated strings, title graphics, and dialog boxes render cleanly.

---

## Troubleshooting

| Problem | Cause | Fix |
| --- | --- | --- |
| `gbakit text replace` fails with capacity error | Translated string is longer than the original slot | Add `--allow-relocate` (and expand the ROM first with `gbakit rom expand --next-pow2` if free space is exhausted). |
| Edited UI graphic alters unrelated tiles on screen | Modified tile index is shared across multiple tilemap cells | Run `gbakit assets tile-usage` to inspect sharing, then re-run replacement with `--allocate`. |
| `replace-batch` aborts with a collision error | A `code_mods` hunk overlaps a replacement extent or header (`0x00..0xC0`) | Check the reported byte range in `build-spec.json`; only pass `--allow-overlap` if the overlap is intentional. |
| IPS patch creation fails on an expanded ROM | IPS uses 24-bit offsets (16 MiB ceiling) | Export a BPS patch instead: `gbakit patch create ... -o out.bps --format bps`. |
| Emulator hangs on boot logo | Header byte `0xBD` checksum mismatch after header edits | Run `gbakit checksum <rom.gba> --fix -o <fixed.gba>`. |

---

## Related

- **[Getting Started](Getting-Started)** — 5-minute walkthrough of `gbakit` and the Browser Workbench.
- **[Text & Fonts](Text-and-Fonts)** — GBA charmaps, VWF blitters, and Huffman text architectures across 1,698 families.
- **[ROM Expansion & Classic NES Unlock](ROM-Expansion-and-Classic-NES-Unlock)** — Safe 32 MiB ROM expansion and >16 MiB patching notes.
- **[Common Data Formats](Common-Data-Formats)** — 149 registered formats and 49 flagship `gba.data.schema` packs.
- **[Modding Showcase](Modding-Showcase)** — End-to-end `libmgba` write-back proofs for graphics, audio, and text.
