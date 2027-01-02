# Publishing Dog Armor Stand

The GitHub workflow builds and publishes GitHub Releases only. The catalog texts are drafts for the project maintainers. Upload the tested binaries from the official tag after verifying the release.

## Release checklist

1. Confirm the intended `mod_version` in `gradle.properties`, the changelog, the author credit and the [MIT license](../LICENSE). Check permissions for all original contributions and promotional images. Keep the Minecraft attribution and accurate AI disclosures.
2. Run `./gradlew clean build` and the [26.4.1 check](../README.md#build-from-source). The distribution contains three JARs and one ZIP. Check that versions, license, shared resources, crafting recipe and pack SHA-1 match. The build uses MockBukkit with 26.3 fixtures for Paper tests; it compiles the plugin against Paper 26.4. Test a dedicated server and the intended clients before claiming additional support.
3. After merge, tag the tested commit on `master` using the version prefixed by `v`. For example, `git tag v0.2.2` followed by `git push origin v0.2.2`. The workflow publishes the tested files and checksums, then downloads the ZIP without credentials and compares it to the build.
4. If an existing release is missing files, select [Build and release](https://github.com/skryl999/dog-armor-stand/actions/workflows/build.yml) → **Run workflow** → branch **master** and enter the existing tag in `release_tag`. The workflow builds that tag and uploads missing files. It stops if files with the same names differ. Leave `release_tag` empty for a build without publishing.
5. Check the [public downloads](https://github.com/skryl999/dog-armor-stand/releases) against `SHA256SUMS`. Join Paper using a clean client, accept the pack, check the recipe and return an item after a restart. Leave old ZIPs online for older plugin versions. Do not substitute a different ZIP for an existing version.

## Catalog submissions

| Catalog | Primary file for 0.2.2 | Metadata and description |
| --- | --- | --- |
| CurseForge → Minecraft Mods | `dogarmorstand-0.2.2.jar` | Fabric, client and server. Mark Fabric API required for the Fabric file. [Listing text](listings/CURSEFORGE.md). |
| Hangar → Paper | `dogarmorstand-paper-0.2.2.jar` | Paper, server only. Include the pack download behavior and client requirements. [Listing text](listings/HANGAR.md). |

Use **Dog Armor Stand** as the title. Use the summary and description fields separately, English first. Select Minecraft Java 26.4 and 26.4.1 where supported and verified. Choose MIT, set the source and issue tracker fields to the [repository](https://github.com/skryl999/dog-armor-stand) and [issues](https://github.com/skryl999/dog-armor-stand/issues), and include the relevant [changelog entry](../CHANGELOG.md). Keep `client-resources` and the standalone Paper ZIP on GitHub so they cannot be confused with the full mod. Do not label any current file as Forge or NeoForge.

Upload the [400 × 400 PNG](images/icon.png) as the project avatar. The [1024 × 1024 original](images/icon-1024.png) is a render of the stand using the recipe book view and Minecraft's built-in spruce and cobblestone textures. Both Fabric variants use the [128 × 128 copy](../src/main/resources/assets/dogarmorstand/icon.png). Gradle places that same image at `pack.png` in the Paper resource pack.

Before submitting, prepare real gameplay screenshots showing the empty and occupied stand, dyed or damaged armor, and the recipe book. Check the [CurseForge submission policy](https://support.curseforge.com/support/solutions/articles/9000197279-moderation-policies) and [Hangar guidelines](https://hangar.papermc.io/guidelines). Review [Modrinth's content rules](https://modrinth.com/legal/rules), especially section 6, before considering a separate submission there.
