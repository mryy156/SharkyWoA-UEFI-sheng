# Private build modification notes

Base source: `zus12873/SharkyWoA-UEFI-sheng`, branch `feat/macos-hyperos-dualboot`,
commit `3658b49cc5c1bfda056a1dd170ee18f86b9bde8c`.

Changes for this private build:

- Boot menu wallpaper replaced by a uniform RGB565 `#101010` dark background
  (`Resources/brand_bg.jpg` placeholder and `Include/SharkyBootMenuBg.h`).
- Creator avatar and signature removed from the boot menu UI. The avatar
  resource and avatar generator were removed; `Include/SharkyBootMenuBrand.h`
  is now an empty placeholder so the unmodified CI workflow copy step succeeds.
- macOS card subtitle now reports the hardware-detected RAM value
  (`苹果桌面系统 · 8 GB 内存` / `Apple Silicon · 8 GB RAM`) instead of an
  ambiguous APFS partition capacity fallback.
- Boot selection, default entry, countdown and partition handling are otherwise
  unchanged.

Upstream licensing and attribution files remain in this repository (AGPL-3.0).
This repository is private and only used to produce a device-specific build.
