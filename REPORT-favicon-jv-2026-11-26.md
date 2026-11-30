# REPORT — Favicon → JV icon set (adaptive), Stage A

**Date:** 2026-11-26  
**Stage:** A only (install + verify). **No commit. No push. No deploy.**  
**Checkout:** `/Volumes/SOpenCode/JV/codeprojects/johnvicencio/blazorwebassemblystandaloneapp/New/johnvicencio/johnvicencio`  
**HEAD at start:** `b8e6bb8` (contact email makeover)  
**Typeface:** site `wwwroot/fonts/adamina-400.ttf` (Adamina)  
**Sizing:** masters fit “JV” ≈ **74% width**, ≤ **66% height**, centered, J hook inside frame; LANCZOS downscale.

---

## Files written

| File | Dimensions | Bytes | Role |
|------|------------|------:|------|
| `wwwroot/icon-512.png` | 512×512 RGBA | 21 193 | App icon — black tile `#0a0a0c`, white JV |
| `wwwroot/icon-192.png` | 192×192 RGBA | 7 557 | App icon — same tile |
| `wwwroot/favicon.png` | 64×64 RGBA | 2 393 | Root duplicate — same tile |
| `wwwroot/images/favicon/favicon.png` | 64×64 RGBA | 2 091 | Tab default — ink `#1e2025` on transparent |
| `wwwroot/images/favicon/favicon-white.png` | 64×64 RGBA | 1 444 | Tab dark — white on transparent (**new**) |
| `wwwroot/images/favicon/favicon.ico` | ICO 16×16, 32×32, 48×48 | 3 001 | Built from ink-on-transparent |

**Masters (ephemeral, not saved):** 1024×1024 black tile; 256×256 ink-transparent and white-transparent. Measured text box on 1024 tile: width **73.9%**, height **60.7%**.

---

## `wwwroot/index.html` change

Only addition — immediately after the existing icon link:

```html
<link rel="icon" type="image/png" href="/images/favicon/favicon.png" />
<link rel="icon" type="image/png" media="(prefers-color-scheme: dark)" href="/images/favicon/favicon-white.png" />
```

Nothing else in `index.html` changed. `manifest.webmanifest` untouched (still points at `icon-512.png` / `icon-192.png`).

---

## Preview board

**Path:** `PREVIEW-favicon-jv-2026-11-26.png` (636×468, 27 851 bytes)

Six cells: ink-transparent / white-transparent / black tile × light surface / dark surface.

---

## Checks

- Pixel dimensions verified with Pillow (table above); ICO entries confirmed 16 / 32 / 48.
- **No `dotnet build` run** (image + one markup swap only). `wwwroot/images/index.json` not modified.
- Working-tree intent: the six icon assets + `index.html` + preview + this report. SMB may still show unrelated mode-noise on other files; those are not part of this Stage A deliverable.

---

## Spec match / notes

| Spec item | Status |
|-----------|--------|
| Black tile app icons 512 / 192 / root 64 | Match |
| Ink-transparent + white-transparent tab PNGs | Match |
| ICO 16/32/48 from ink version | Match (PNG-compressed ICO entries) |
| `prefers-color-scheme: dark` link only | Match |
| Adamina, ~74% / ≤66%, centered | Match |
| Stage A no commit/push/deploy | Match |

**Stage B reminder (for later JV go):** commit author/committer must be `1386401+johnvicencio@users.noreply.github.com` (same as `b8e6bb8`) to avoid GH007.

---

## STOP

Await Orion verification + JV board review. Stage B only on JV’s word in the Orion chat.
