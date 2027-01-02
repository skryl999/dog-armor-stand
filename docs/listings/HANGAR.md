# Dog Armor Stand

## Summary

Let players craft a wooden display for wolf armor and see its color and wear on a Paper server.

## Description

Players can display one piece of wolf armor on a wooden stand, then take it back with the same custom name, dye and remaining durability. The recipe unlocks on join. Players can use a standard Java client with the server resource pack.

### Install on Paper

1. Back up your world before upgrading. Stop the server and put the Paper JAR in `plugins/`. Keep only one version installed. Requires Java 25 and Paper 26.4 or 26.4.1.
2. Start the server. The plugin offers the matching resource pack on join. Players may need to accept the prompt to see the wooden stand and its recipe icon.
3. To manage packs through `server.properties` instead, set `resource-pack-enabled: false` in `plugins/DogArmorStand/config.yml`. Ensure the pack you distribute includes the stand model and translations.

**Resource pack downloads:** By default the client downloads the ZIP directly from GitHub Releases over HTTPS. The host receives the client's download request. Each plugin version includes the URL and SHA-1 of its matching ZIP. The plugin does not download or install client mods. You can use your own HTTPS host.

```yaml
resource-pack-enabled: true
resource-pack-url: ""
resource-pack-sha1: ""
resource-pack-required: false
```

Since 0.2.1, leaving the URL empty selects GitHub delivery, including on upgrades. A custom URL takes precedence. Set `resource-pack-required: true` only if players must accept the pack to join.

### Craft and use

At a crafting table, put string, a stick and an iron ingot in the first row, then three cobblestone slabs directly beneath. Place the stand on a solid surface. Right-click with wolf armor to display it. Right-click with an empty main hand to retrieve it. Hit the stand to dismantle it. In Survival, the stand and any stored armor drop separately.

### Permissions

| Permission | Default | Purpose |
| --- | --- | --- |
| `dogarmorstand.use` | Everyone | Place, use and dismantle stands in Survival or Creative. |
| `dogarmorstand.give` | Operators | Use `/dogarmorstand give` to receive one stand. Players can craft it without this permission. |

### World data and upgrades

The plugin saves the item on a persistent `Interaction` entity. Exclude marked interactions from entity cleanup. An `ItemDisplay` renders the wooden model. While occupied, the stand uses an invisible wolf with a copy of the armor to display the game's equipment layer. Plugins that prevent wolf spawns can interfere with this display. Players who can see invisible mobs may also see the wolf.

The plugin migrates supported 0.1.x stands when their chunks load. Test on a world copy before upgrading. To roll back after conversion, restore the backup. Check region protection with an ordinary player account.

### Česky

Na server stačí nainstalovat Paper JAR. Hráč se připojí běžným klientem a přijme nabídku balíčku z GitHubu. Pokud už prostředky obsahuje vlastní serverový balíček, nastav `resource-pack-enabled: false`. Od verze 0.2.1 prázdná URL zapíná nabídku z GitHubu.

Recept se odemkne při připojení. Do první řady pracovního stolu dej provázek, klacek a železný ingot, pod ně tři desky z dlažebních kostek. Pravým kliknutím s brněním ho vložíš, prázdnou hlavní rukou vyjmeš. Správce může použít `/dogarmorstand give`.

Před aktualizací zálohuj svět. Staré stojany se převádějí při načtení. Při hromadném čištění entit zachovej označené `Interaction`, na nichž jsou uložené předměty.

[Configuration and upgrade guide](https://github.com/skryl999/dog-armor-stand/blob/master/paper/README.md) · [Report an issue](https://github.com/skryl999/dog-armor-stand/issues)

By skliba and the Dog Armor Stand contributors. MIT license. Development and documentation were assisted by generative AI.

NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.
