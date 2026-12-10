# Changes in this fork

ExtraProfessionTabs by [PixelCatt](https://github.com/PixelCattt). Original program:
https://github.com/PixelCattt/ExtraProfessionTabs (v1.0.0, commit 76c05e2). Licensed under the Ethical Use Software License v1
(LICENSE, unchanged).

This fork bundles an open pull request on the original repository until it is merged there. If the original
author releases a version with these fixes, use that one instead.

## 1.0.2 (fork release)

- Our own Skinning icon change (PixelCattt/ExtraProfessionTabs#1) is taken back out: #2 already fixes the same blank tab with
  the same icon (`Interface\\Icons\\INV_Misc_Pelt_Wolf_01`), so this release is the original plus #2 only.
- Version 1.0.2 in `ExtraProfessionTabs_Camelot.toc`.

## 1.0.1 (fork release)

- **Action bars no longer disappear in combat** (PixelCattt/ExtraProfessionTabs#2 by
  [liyong-leo](https://github.com/liyong-leo), unchanged). With more than two primary professions, opening the professions
  window and then entering combat could hide the action bars until combat ended, and Blizzard's profession-card cooldowns
  could raise a taint error. Professions beyond the first two now show in their own panel built from Blizzard's
  profession-card template, instead of cards added to Blizzard's own frame. Changes `ExtraProfessionTabs.lua`.
- **Skinning tab icon** (PixelCattt/ExtraProfessionTabs#1 by [jabartik](https://github.com/jabartik)). The tab used
  `Trade_Skinning`, a texture the 1.60 client doesn't have, so it was blank; it now uses the Skinning spell's icon (file id
  134366, INV_Misc_Pelt_Wolf_01). #2 makes the same fix with the texture path; this release keeps #1's line.
- Version 1.0.1 in `ExtraProfessionTabs_Camelot.toc`; this file and a note in README.md.
