# lib/

This folder holds jars needed **only to compile** the addon. Nothing here is bundled into the mod.

Included in the repo (redistributable):
- `javacpp-1.5.14.jar` (Apache 2.0)
- `ffmpeg-8.1.2-1.5.14.jar` (Bytedeco FFmpeg preset, LGPL 3+)

**NOT included - you must add your own copies** (they are not redistributable):
- `flashback-<version>.jar`: your own copy of the Flashback mod from
  https://modrinth.com/mod/flashback (Flashback is "All rights reserved, do not redistribute").
- `renderpearl*.jar` / `minecraft*.jar`: the Mojang classes (`com.mojang.renderpearl.*`)
  extracted from your own Minecraft installation, if the build needs them.

Copy them here, keeping a name that starts with `flashback`, `renderpearl` or `minecraft`.
They are git-ignored, so they will never be committed by accident.
