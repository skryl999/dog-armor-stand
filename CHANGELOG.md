# Changelog

## 0.2.2

This release updates packaging and documentation for Minecraft Java Edition 26.4 and 26.4.1. Gameplay, crafting, network behavior and saved world data are unchanged from 0.2.1.

### Distribution

- Use the recipe book model as the project icon in both Fabric variants, the Paper resource pack and both README files.
- Include the MIT license in the full Fabric mod, optional Fabric client resources, Paper plugin and resource pack. The build checks the packaged license against the repository copy.
- Add author, source and issue links to Fabric metadata and a project website to the Paper plugin. Clarify which file to install in English and Czech.
- Document the current client requirements and separate the planned multiplayer compatibility work from supported configurations.

### Upgrading Paper

Replace the Paper JAR while the server is stopped. The embedded GitHub URL and SHA-1 now point to the 0.2.2 pack. If you host the ZIP yourself, update your mirror and checksum. Existing configuration keys and permissions still apply.

## [0.2.1](https://github.com/skryl999/dog-armor-stand/releases/tag/v0.2.1) — 2026-12-31

First tagged GitHub release for Minecraft Java Edition 26.4 and 26.4.1. Requires Java 25.

### For players

- Craft a wooden stand using string, a stick, an iron ingot and three cobblestone slabs. The recipe unlocks when you join.
- Display one piece of wolf armor, including its color and visible damage. Right-click with an empty main hand to take it back.
- Use the full Fabric mod in singleplayer or with a Fabric server. Paper players can use a standard client with the matching resource pack.
- The distributions share the stand model, item icon and 145 language files for the item name.

### For Paper administrators

- **Changed since the 0.2.0 test build:** an empty `resource-pack-url` now offers the matching GitHub Release ZIP on join. Set `resource-pack-enabled: false` if the server already provides the pack. A configured HTTPS mirror still takes precedence.
- The Paper JAR includes the release URL and SHA-1 of the matching ZIP. Pack acceptance is optional by default.
- The persistent interaction entity holds the original armor. The plugin recreates the wooden display and, when occupied, the invisible wolf that displays a copy of the armor.
- Supported 0.1.x stands migrate as chunks load. Back up the world before upgrading and exclude marked interactions from entity cleanup.

### Downloads

The release contains the full Fabric mod, a Paper plugin, a resource pack ZIP, an optional resources-only Fabric JAR for Paper players, and checksum files. The two Fabric JARs are alternatives. Install one per client profile.
