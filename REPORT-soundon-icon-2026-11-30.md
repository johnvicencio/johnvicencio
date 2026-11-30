# SoundOn footer icon — Stage A

Date: 2026-11-30. Code and verify only. No commit, no push, no deploy.

## Checkout

The Cursor workspace `/Volumes/SOpenCode/JV/johnvicencio` is not a git repo (notes and drafts only). The live site used for the contact-email commit `b8e6bb8` and the favicon job is:

`/Volumes/SOpenCode/JV/codeprojects/johnvicencio/blazorwebassemblystandaloneapp/New/johnvicencio/johnvicencio`

Remote: `https://github.com/johnvicencio/johnvicencio.git`. HEAD: `b8e6bb8` (`contact: mirror MythosLife notification email`). The June sibling folders `blazorwebassemblystandaloneapp/johnvicencio` and `johnvicencio-bak` were not used.

The working tree was already dirty before this edit (file-mode `100644` → `100755` across many files, plus other uncommitted work). Those files were left as they were.

## Diff

Only `wwwroot/js/richEditor.js` content changed. LinkedIn, GitHub, and Twitter entries are unchanged. `git diff --numstat` is `7 1`.

A thicker fit (outer 9.75, inner 4.50) was tried against a 24×24 bitmap and then removed. JV kept the original SVG. The path below is that ring: outer radius 9.50, inner radius 4.75, centered on 12, outer winding clockwise, inner winding counter-clockwise.

```diff
   twitter: "M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z",
+  soundon: "M 2.50 12.00 A 9.50 9.50 0 1 1 21.50 12.00 A 9.50 9.50 0 1 1 2.50 12.00 Z M 7.25 12.00 A 4.75 4.75 0 1 0 16.75 12.00 A 4.75 4.75 0 1 0 7.25 12.00 Z"
};
```

```diff
   lucide.Twitter = [["path", {
     d: window.customLucideIcons.twitter,
     fill: "currentColor",
     stroke: "none"
   }]];
+  lucide.Soundon = [["path", {
+    d: window.customLucideIcons.soundon,
+    fill: "currentColor",
+    stroke: "none"
+  }]];
```

The path winding was not altered. The file-mode bit on `richEditor.js` matches the pre-existing mode flip on untouched files such as `wwwroot/js/lucide-init.js` and `wwwroot/js/seo.js`.

CMS / footer data was not touched.

## Build

`dotnet build` on `johnvicencio.sln` (Debug, the only configuration the solution maps to a build):

- Build succeeded. 0 warnings, 0 errors. Elapsed 00:13:20.97.
- Output: `bin/Debug/net8.0/johnvicencio.dll` and Blazor output `bin/Debug/net8.0/wwwroot`.

Service worker manifest: after restoring the original path, `dotnet build` succeeded in 00:01:36.46 with 0 warnings and 0 errors. `bin/Debug/net8.0/wwwroot/service-worker-assets.js` lists `js/richEditor.js` as `sha256-T1k86Wyio7hN6ikGe9gJqDxgnCPgVl3lzzdSHtWJKBo=`, which matches that file.

## Render proof

Scratch page served from `/tmp` (not added to the repo) at `http://127.0.0.1:8765/soundon-preview.html`, loading the site `richEditor.js`, `lucide.min.js`, and `app.css` the same way `index.html` does. The page is gone with the server. Nothing named `soundon-preview` remains in the tree.

`PREVIEW-soundon-icon-2026-11-30.png` is in the project root.

Measured in the page:

- Footer SoundOn, LinkedIn, GitHub, and Twitter match each other. On the refit pass they rendered at 16×16 CSS pixels (`1rem` in that browser). The earlier pass rendered the same rule at 21px because the browser root font-size was 21px.
- Light footer fill: `rgb(74, 78, 87)` (`--app-footer-text` / `#4a4e57`) on the light footer background `#e8eaee`.
- Dark panel fill: `rgb(230, 232, 238)` on `#1a1c22`.
- Enlarged mark (96px) on a checkerboard: hole alpha 0 on both backgrounds, ring alpha 255 on both. The checks show through the center. `lucide.Soundon` is registered.

## What did not match this spec

- Debug `bin/Debug/net8.0/wwwroot/js/` does not contain `richEditor.js`. After this build that folder only has `service-worker.js`. Blazor's Debug output does not copy the static `wwwroot/js` sources there; the dev host serves them from the project `wwwroot`. The asset manifest hash above is the proof the build saw the new file. The older `bin/Release/net8.0/publish/wwwroot/js/richEditor.js` (8141 bytes) is from a previous publish and does not contain `soundon`. This build does not refresh the Release publish folder.
- The site footer is light-only (`app.css` sets footer colors on `:root` and has no dark theme). The dark row in the preview is a local proof panel, not a shipped theme.
- `dotnet build` runs `GenerateImageIndex` and rewrote `wwwroot/images/index.json` (upload timestamps and entries for images already on disk). That rewrite was reverted with `git checkout -- wwwroot/images/index.json` so this stage does not leave it. A later build will regenerate it.
- The preview PNG also shows the same mark at 96px on a checkerboard, so the hole is visible. The footer-size rows are the Connect lists above that.
- A thicker ring (outer 9.75, inner 4.50) was fitted to a supplied 24×24 bitmap, then reverted. The file is back to the original 9.50/4.75 SVG.

## Stage B (not done)

No commit and no push. When JV asks for Stage B, the commit author and committer must be the GitHub noreply identity used on `b8e6bb8`:

`John Vicencio <1386401+johnvicencio@users.noreply.github.com>`
