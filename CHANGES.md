# Changes in this fork

ExtraProfessionTabs by [PixelCatt](https://github.com/PixelCattt). Original program:
https://github.com/PixelCattt/ExtraProfessionTabs (v1.0.0, commit 76c05e2). Licensed under the Ethical Use Software License v1
(LICENSE, unchanged).

This fork bundles the two open pull requests on the original repository until they are merged there. If the original
author releases a version with these fixes, use that one instead.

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
