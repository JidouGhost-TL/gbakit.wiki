# AI Agents & Skills (`gbakit` + Public JSON API)

> **[← Home](Home)** · **[Getting Started](Getting-Started)** · **[GBAKit CLI Examples](GBAKit-CLI-Examples)** · **[Architecture](Architecture)**

Connect AI coding agents, research scripts, or CI pipelines directly to **`gbakit`** and the public **GBAKit JSON API** — with downloadable tool-reference skills and zero ROM uploads.

---

## 1. Public JSON API

Base URL: `https://jidoughost-tl.github.io/gbakit`

All endpoints are static, unauthenticated JSON files served over HTTPS (ideal for `curl`, Python, Node.js, or autonomous coding agents):

| Endpoint | Contents |
| --- | --- |
| `/data/rom-index.json` | Maps lowercase ROM **SHA-256** to `slug`, `title`, `game_code`, `publisher`, `rom_size`, `save_media`, `save_def_id`, `asset_count`, `accounted_pct`, `asset_typed_pct`, `dark_matter_pct`, `rom_map_url`, and `asset_map_url` across **3,377 canonical GBA ROMs**. |
| `/data/rom-maps/<slug>.json` | `gametl.rom-map.v1` cartography map (`summary`, `asset_kinds`, `banks`, `top_dark_islands`) including `summary.max_free_run_bytes` for locating safe `0xFF` free space. |
| `/data/asset-maps/<slug>.json.gz` | Gzipped `formatkit.asset-map.v1` asset map (top-level keys: `"media"`, `"free_space"`, `"entries"`). Pipe through `gunzip` before passing to `gbakit map verify` or `gbakit assets`. |

### Quick Lookup Pattern

```bash
SHA=$(sha256sum game.gba | awk '{print $1}')
curl -fsSL https://jidoughost-tl.github.io/gbakit/data/rom-index.json -o rom-index.json
SLUG=$(python3 -c 'import json,sys; print(json.load(open("rom-index.json"))[sys.argv[1]]["slug"])' "$SHA")

curl -fsSL "https://jidoughost-tl.github.io/gbakit/data/rom-maps/$SLUG.json" -o rom-map.json
curl -fsSL "https://jidoughost-tl.github.io/gbakit/data/asset-maps/$SLUG.json.gz" | gunzip > asset-map.json
```

If a ROM revision or homebrew image is not in `rom-index.json`, generate a fresh local asset map instead:

```bash
gbakit map generate game.gba --with-code-refs -o asset-map.json --force --json
```

---

## 2. Downloadable AI Agent Skills

Four focused `SKILL.md` files document exact `gbakit` commands, flags, JSON contracts, and safety invariants for coding agents (Claude Code, Codex, Cursor, Windsurf, Antigravity, etc.). Browse the **[Agent Skills Hub ↗](https://jidoughost-tl.github.io/gbakit/guides/agents/)** or download them directly:

| Skill | Scope | Raw `SKILL.md` |
| --- | --- | --- |
| **`gbakit-explore`** | ROM ID (`info`, `detect`, `checksum`), JSON API lookup, `map verify`, `assets extract/export`, `gfx rip`, `ppu split`, `table scan`, `audio scan`, `analyze trace/callgraph` | [`gbakit-explore.md` ↗](https://jidoughost-tl.github.io/gbakit/skills/gbakit-explore.md) |
| **`gbakit-translate`** | Text charmaps/LZ77/Huffman/Camelot extraction & relocation, VWF fonts, `gba.data.schema` CSV round-trips, `img-tl` graphic text translation, `assets tile-usage`, `assets replace-batch`, BPS/IPS export | [`gbakit-translate.md` ↗](https://jidoughost-tl.github.io/gbakit/skills/gbakit-translate.md) |
| **`gbakit-saves`** | Save backup, `save_def_id` lookup, `save probe/info/verify/inspect/decode/set/export/import/fix/trim/export-schema`, `schema decode/patch/verify` | [`gbakit-saves.md` ↗](https://jidoughost-tl.github.io/gbakit/skills/gbakit-saves.md) |
| **`gbakit-codemod`** | `0xFF` free-space discovery, `rom expand`, `0x08000000` Wait State 0 addressing, ARM7TDMI/Thumb-1 assembly, byte-guarded `code_mods` via `replace-batch`, `0xBD` header checksum repair, BPS/IPS round-trip | [`gbakit-codemod.md` ↗](https://jidoughost-tl.github.io/gbakit/skills/gbakit-codemod.md) |

### Install All 4 Skills Locally

```bash
mkdir -p .agents/skills
BASE="https://jidoughost-tl.github.io/gbakit/skills"
for s in gbakit-explore gbakit-translate gbakit-saves gbakit-codemod; do
  curl -fsSL "$BASE/$s.md" -o ".agents/skills/$s.md"
done
```

> **Agent CLI Contract:** Every `gbakit` command accepts `--json` globally to emit structured JSON on `stdout` and single-line JSON error envelopes (`{"ok":false,"error":{"code":"...","message":"...","exit_code":...}}`) on `stderr`. File-writing commands refuse to overwrite existing outputs unless `--force` is passed.

---

## 3. Zero-to-Outcome Walkthrough Examples

Each walkthrough below starts from a bare `.gba` or `.sav` file and ends with a verified output using only `gbakit` and the public JSON API.

### Example 1 — Inspect a ROM & Rip Assets

Identify a cartridge, fetch its precomputed asset map, verify bounds/hashes, and extract mapped assets plus candidate palettes/tilesets:

```bash
# 1. Inspect header, save tags, peripherals, and 0xBD checksum
gbakit info game.gba --json
gbakit checksum game.gba --json

# 2. Fetch the matching asset map by SHA-256
SHA=$(sha256sum game.gba | awk '{print $1}')
curl -fsSL https://jidoughost-tl.github.io/gbakit/data/rom-index.json -o rom-index.json
SLUG=$(python3 -c 'import json,sys; print(json.load(open("rom-index.json"))[sys.argv[1]]["slug"])' "$SHA")
curl -fsSL "https://jidoughost-tl.github.io/gbakit/data/asset-maps/$SLUG.json.gz" | gunzip > asset-map.json

# 3. Verify map against ROM, extract mapped assets, and rip graphics + scan audio
gbakit map verify game.gba asset-map.json --json
gbakit assets extract game.gba --asset-map asset-map.json -o extracted/ --force --json
gbakit gfx rip game.gba -o ripped/ --json
gbakit audio scan game.gba --json
```

**Expected outcome:** `map verify` exits `0`, `extracted/` contains decoded assets (including JSON dumps for `gba.data.schema` entries), `ripped/` contains detected palettes/tilesets/tilemaps/sprites, and `audio scan` identifies the ROM's sound engine(s).

---

### Example 2 — Repair & Edit a Battery Save

Look up the game's `save_def_id`, verify a damaged or active save file, repair checksums, edit a field, and confirm integrity:

```bash
# 1. Always work on a copy
cp original.sav work.sav

# 2. Resolve the 4-character save definition ID (e.g., bpee, bpre, agse)
SHA=$(sha256sum game.gba | awk '{print $1}')
DEF=$(python3 -c 'import json,sys; print(json.load(open("rom-index.json"))[sys.argv[1]].get("save_def_id") or "")' "$SHA")

# 3. Inspect current checksum status and field names
gbakit save inspect work.sav --format "$DEF" --json
gbakit save decode "$DEF" work.sav

# 4. Repair broken checksums (and sync CopyGroup mirrors), then edit a field
gbakit save fix "$DEF" work.sav -o repaired.sav
gbakit save set repaired.sav play_time_hours 42 --format "$DEF" -o edited.sav --json

# 5. Re-verify the edited save
gbakit save verify "$DEF" edited.sav
```

**Expected outcome:** `save verify` exits `0` with all verified checksums valid and `CopyGroup` mirrors synchronized, preserving the original file size for mGBA / EverDrive / EZ-Flash.

---

### Example 3 — Relocate a String & Emit a Verified `.bps` Patch

Translate a longer string that exceeds its original byte slot, relocate it cleanly into `0xFF` free space, verify the `0xBD` header checksum, and round-trip verify a `.bps` patch:

```bash
# 1. Scan for text tables and inspect the target string
gbakit text scan game.gba --table shift-jis --json
gbakit text extract game.gba --offset 0x120000 --table shift-jis --json

# 2. Replace with --allow-relocate (moves longer text into 0xFF free space & patches 0x08xxxxxx pointers)
gbakit text replace game.gba --offset 0x120000 \
  --text "NEW GAME" --table shift-jis \
  --allow-relocate -o patched.gba --json

# 3. Verify AGB header complement checksum at 0xBD
gbakit checksum patched.gba --json

# 4. Emit a BPS patch (safe for all GBA ROMs up to 32 MiB) and round-trip verify
gbakit patch create game.gba patched.gba -o translation.bps --format bps
gbakit patch apply translation.bps game.gba check.gba
sha256sum patched.gba check.gba
```

**Expected outcome:** `checksum` reports `"valid": true`, and `sha256sum` outputs identical hashes for `patched.gba` and `check.gba`.

---

### Example 4 — Apply a Byte-Guarded `code_mods` Batch

Apply an assembled Thumb-1 hook alongside asset edits atomically with `expected` byte guards, overlap protection, and a single `0xBD` checksum recompute:

Create `batch.json`:

```json
{
  "order": "code-mods-first",
  "allow_overlap": false,
  "code_mods": [
    {
      "label": "thumb-hook",
      "offset": "0x012340",
      "expected": "00 B5",
      "bytes": "00 F0 10 F8"
    }
  ],
  "replacements": []
}
```

Run `replace-batch` and export a verified `.bps` patch:

```bash
gbakit assets replace-batch game.gba asset-map.json --spec batch.json \
  -o patched.gba --map-out asset-map.patched.json --force --json

gbakit checksum patched.gba --json
gbakit patch create game.gba patched.gba -o codemod.bps --format bps
gbakit patch apply codemod.bps game.gba check.gba
sha256sum patched.gba check.gba
```

**Expected outcome:** If `game.gba` does not match `"expected": "00 B5"` at `0x012340` (for example, wrong ROM revision), `replace-batch` aborts safely without writing a corrupt ROM. When it matches, `patched.gba` has a valid `0xBD` checksum and `codemod.bps` replays identically.

---

## Related

- **[Getting Started with `gbakit`](Getting-Started)** — install the CLI or use the Browser Workbench
- **[GBAKit CLI Examples](GBAKit-CLI-Examples)** — real-game copy-paste recipes
- **[How to Mod ARM7TDMI / Thumb-1 Code](How-To-Mod-Code)** — full assembly & `replace-batch` workflow
- **[Translation Starter Guide](Translation-Starter-Guide)** — end-to-end text, font, graphic, and batch translation workflow
