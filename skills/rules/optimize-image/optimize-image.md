# Image Optimization Rule

Whenever the user asks to **"optimize this image"** (or optimize images/assets in general), always use the repository's WebP optimization script instead of manual or ad-hoc conversion:

- **Script**: `script/convert-to-webp.mjs` (or root scripts `pnpm images:webp` / `pnpm images:webp:keep`)
- **Target specific image or directory**:
  ```bash
  node script/convert-to-webp.mjs <path-to-image-or-directory>
  ```
- **Scan all workspace `public/` and `src/assets/` directories**:
  ```bash
  pnpm images:webp
  ```
- **Optional flags**:
  - `--keep-original` / `-k`: Keep original source files alongside `.webp`
  - `--force` / `-f`: Re-generate `.webp` even if one already exists
  - `--quality=<1-100>` / `-q=<1-100>`: Override default quality (`80`)
  - `--dry-run`: Preview files without writing or deleting

After running the script, check for any code references to the replaced filename/extension (e.g. `.png` / `.jpg` -> `.webp`) and update imports or paths if needed.
