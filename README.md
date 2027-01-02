<img align="right" src="docs/images/icon.png" width="112" height="112" alt="Wooden dog armor stand on a stone base">

# Dog Armor Stand

[Česky](README.cs.md) · [Downloads](https://github.com/skryl999/dog-armor-stand/releases) · [Changelog](CHANGELOG.md) · [Report a problem](https://github.com/skryl999/dog-armor-stand/issues)

Craft a wooden stand for one piece of wolf armor. You can see its dye color and damage cracks at a glance. Take the armor back whenever you need it, with its name and durability intact.

## Choose your installation

Minecraft Java Edition **26.4 and 26.4.1**, Java **25**. In the filenames below, `<version>` is the Dog Armor Stand release number, for example `0.2.2`.

| Where you play | File and installation |
| --- | --- |
| Fabric singleplayer | Install `dogarmorstand-<version>.jar` and Fabric API in `mods/`. Use Fabric Loader 0.20.1+ and Fabric API 0.169.4+ built for your Minecraft version. |
| Fabric multiplayer | The remote server controls the stand. Install the full mod and matching dependencies on the server and every client. Vanilla clients cannot use the Fabric block in this version. |
| Paper server | Put `dogarmorstand-paper-<version>.jar` in `plugins/`. The server controls the stand and offers the matching resource pack on join. [Configuration (Czech)](paper/README.md) · [Setup and permissions (English)](docs/listings/HANGAR.md). |
| Player joining Paper | Accept the pack in Minecraft. For manual installation, enable `dogarmorstand-paper-resourcepack-<version>.zip` in `resourcepacks/`. |
| Fabric client joining Paper | Optionally install `dogarmorstand-<version>-client-resources.jar` to provide the models locally. It uses Fabric Loader alone. Install only one Dog Armor Stand JAR in your client profile. |

The client resources file contains models and translations only. It does not add crafting to a server. A server can still require its own pack. There is no Forge or NeoForge build in 0.2.2. See the [compatibility plan](docs/compatibility.md) for the proposed behavior when switching servers.

## Crafting and controls

Open a crafting table and search for **Dog Armor Stand**. Turn off the craftable-only filter if you are missing ingredients. Alternatively, arrange the recipe by hand:

| Left | Middle | Right |
| --- | --- | --- |
| String | Stick | Iron ingot |
| Cobblestone slab | Cobblestone slab | Cobblestone slab |

Leave the third row empty. Place the stand on a solid surface. Right-click it with wolf armor to display it, then right-click with an empty main hand to retrieve it. To dismantle a stand, break the block on Fabric or hit the stand on Paper.

## Paper upgrades

Back up your world before updating. The plugin migrates supported 0.1.x stands as chunks load. Keep marked `Interaction` entities out of cleanup jobs, since they hold the stored armor. Fabric and Paper use different world data formats.

Since 0.2.1, a blank `resource-pack-url` in `plugins/DogArmorStand/config.yml` means the client will be offered a ZIP from the corresponding public GitHub Release. To disable the offer, set `resource-pack-enabled: false`. If players see a missing model, check pack acceptance and make sure the ZIP matches the server plugin version. If you host the ZIP yourself, update both the file and `resource-pack-sha1` when upgrading.

## Build from source

Use JDK 25. On Windows replace `./gradlew` with `gradlew.bat`.

```sh
./gradlew clean build
./gradlew :test :validateAccessWidener -Pminecraft_version=26.4.1 -Pfabric_api_version=0.170.1+26.4.1
```

`build/distribution/` contains the four installable files. `verifyDistribution` compares client assets, the shared recipe, and the URL and SHA-1 embedded in the Paper JAR. Tests use Minecraft codecs and MockBukkit. For a fork, pass `-Prelease_repository=owner/repository` to target its public releases.

For maintainers: follow the [publication checklist](docs/publishing.md). Until the matching release is public, test Paper with the local ZIP and `resource-pack-enabled: false`.

## License, credits and support

By **skliba** and the [Dog Armor Stand contributors](https://github.com/skryl999/dog-armor-stand/graphs/contributors). The project's original code, stand model, translations and documentation are covered by the [MIT license](LICENSE). Minecraft and its built-in assets belong to their respective owners. Development and documentation were assisted by generative AI.

When reporting a problem, include the Minecraft, loader or Paper, and Dog Armor Stand versions, what you expected and the steps to reproduce it.

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.
