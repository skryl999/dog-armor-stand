<img align="right" src="docs/images/icon.png" width="112" height="112" alt="Dřevěný stojan na vlčí brnění na kamenném podstavci">

# Dog Armor Stand

[English](README.md) · [Ke stažení](https://github.com/skryl999/dog-armor-stand/releases) · [Historie změn](CHANGELOG.md) · [Hlášení chyb](https://github.com/skryl999/dog-armor-stand/issues)

Stojan na vlčí brnění pro Minecraft Java Edition 26.4 a 26.4.1. Konstrukce ze smrkových prken a kamenná základna používají stejný model na Fabricu i na Paperu. Nasazené brnění vykresluje Minecraft včetně barvy a prasklin.

## Instalace

Hotové soubory jsou ke stažení v [GitHub Releases](https://github.com/skryl999/dog-armor-stand/releases). Lokální sestavení je uloží do `build/distribution/`. Níže jsou názvy pro verzi 0.2.2.

| Kde hraješ | Co nainstalovat |
| --- | --- |
| Singleplayer s Fabricem | `dogarmorstand-0.2.2.jar` do `mods/` spolu s Fabric API od 0.169.4 pro danou verzi hry. Použij Java 25 a Fabric Loader 0.20.1 nebo novější. |
| Fabric server | Stojan řídí vzdálený server. Ve verzi 0.2.2 potřebují plný mod a odpovídající Fabric API server i všichni hráči. Čistý klient s tímto vlastním blokem zatím nepodporujeme. |
| Paper | `dogarmorstand-paper-0.2.2.jar` z vydání do `plugins/`. Stojan řídí server. Při připojení nabídne odpovídající ZIP z GitHubu. Podrobnosti v [návodu pro Paper](paper/README.md). |
| Běžný hráč na Paperu | Stačí přijmout serverový balíček nebo vložit `dogarmorstand-paper-resourcepack-0.2.2.zip` do `resourcepacks/` a aktivovat ho. |
| Hráč na Paperu s Fabric Loaderem | Volitelný `dogarmorstand-0.2.2-client-resources.jar` do `mods/` poskytuje stejnou grafiku bez vlastních registrů. Nevyžaduje Fabric API. |

**Zvol jen jeden Fabric JAR.** Plný mod obnovuje původní vlastní blok, předmět a blokovou entitu. Pro profil určený výhradně pro Paper stačí klientská varianta. Server může i při lokálně dostupném modelu vyžadovat svůj balíček. Další verze Minecraftu vyžadují novou kontrolu rendereru, formátu prostředků a API.

Forge ani NeoForge v této verzi nejsou podporované. [Plán kompatibility](docs/compatibility.md) popisuje budoucí řešení přechodů mezi světy a servery.

## Použití

Recept se odemyká při připojení do hry. Otevři knihu u pracovního stolu 3 × 3. Pokud nemáš všechny suroviny, vypni filtr vyrobitelných předmětů.

| 1 | 2 | 3 |
| --- | --- | --- |
| Provázek | Klacek | Železný ingot |
| Cobblestone slab | Cobblestone slab | Cobblestone slab |

Polož stojan na pevný povrch. Klikni pravým tlačítkem s vlčím brněním pro vložení, prázdnou hlavní rukou pro vyzvednutí. Při rozebrání se uložené brnění vrátí i v kreativním režimu. V survivalu se vrátí také stojan. Na Paperu lze využít i spodní půlblok.

## Společné zdroje

- `common/src/main/java` – identifikátory, výška brnění a pravidla vkládání a vyjímání.
- `src/main/resources/assets/dogarmorstand` – jediný zdroj modelů, transformací a překladů pro všechny tři klientské balíčky. Textury smrkových prken, dlažebních kostek i brnění poskytuje hra.
- `src/main/resources/data/dogarmorstand/recipe/dog_armor_stand.json` – stejný předpis načítá Fabric a ze svého JAR i Paper. Zachovej tvar `crafting_shaped`, jednotlivá ID vanilla surovin a výsledek jeden stojan.
- `src/main/java` – plný Fabric mod včetně klientského rendereru. Vrstva `WolfArmorLayer` se vyhledá po výměně rendereru. Přístup k seznamu vrstev zajišťuje `dogarmorstand.accesswidener`.
- `paper/` – serverová implementace a `pack.mcmeta`. Stav uloženého brnění spravuje vždy server daného světa. Přímý přenos uložených světů mezi Fabricem a Paperem není součástí pluginu.

## Sestavení a ověření

```sh
./gradlew clean build
./gradlew :test :validateAccessWidener -Pminecraft_version=26.4.1 -Pfabric_api_version=0.170.1+26.4.1
```

Na Windows použij `gradlew.bat`. Hlavní sestavení cílí na nejnižší podporovanou verzi 26.4. Úloha `distribution` vytvoří čtyři soubory bez testů. `check` spustí také `verifyDistribution`, která srovná obsah prostředků, oba recepty a vazby modelu. Testy Fabricu používají registry a kodeky Minecraftu. Paper testy běží na MockBukkit 4.134.1 s odpovídajícími testovacími registry 26.3; tato závislost se do pluginu nebalí.

Před vydáním zkontroluj ve hře orientaci modelu ve všech čtyřech směrech, obarvené a poškozené brnění, chování dvou hráčů, ochrany pozemků, opětovné připojení i návrat do chunku po restartu.

## GitHub Actions a vydání

Workflow `Build and release` testuje každý pull request, push do `master` a tag `v*`. Výsledky sestavení jsou v artefaktu `dog-armor-stand`. Úloha `release` běží po úspěšných testech při pushi tagu nebo při ručním vydání z `master`. Tag musí přesně odpovídat `mod_version` v `gradle.properties` daného tagu.

Po sloučení změn správce označí otestovaný commit na `master` například `git tag v0.2.2` a odešle `git push origin v0.2.2`. Workflow zveřejní otestované soubory v GitHub Releases a ověří anonymní stažení ZIPu. Při změně modelu nebo balíčku vydej novou verzi, aby starší pluginy dál dostaly svůj původní ZIP.

### Jak doplnit soubory do existujícího vydání

Pokud vydání vzniklo ručně v rozhraní GitHubu nebo předchozí publikování selhalo, správce otevře [Actions → Build and release](https://github.com/skryl999/dog-armor-stand/actions/workflows/build.yml), zvolí **Run workflow**, jako větev ponechá **master**, do pole `release_tag` zadá například `v0.2.1` a potvrdí **Run workflow**. Prázdné pole spustí pouze sestavení a testy.

Ruční běh načte opravené workflow z `master` a sestaví zdrojový kód z vybraného tagu. Starý tag zachovej. Tlačítko **Re-run failed jobs** v původním běhu by znovu použilo tehdejší workflow. Pokud už vydání existuje, doplní se pouze chybějící soubory. Stávající soubory se stejným názvem se porovnají po bajtech; při rozdílu se publikování zastaví bez přepsání. Název a popis vydání zůstanou zachovány.

Adresu a SHA-1 generuje Gradle uvnitř Paper JAR podle skutečného archivu. Výchozí repozitář lokálního sestavení je `skryl999/dog-armor-stand`; pro vlastní fork použij `-Prelease_repository=uzivatel/repozitar`. CI používá repozitář právě probíhajícího workflow. **Dokud příslušná verze není zveřejněná, pro testy nastav vlastní URL nebo aktivuj ZIP ručně a vypni distribuci pluginem.**

## Licence a autorství

Autor: **skliba** a [přispěvatelé projektu](https://github.com/skryl999/dog-armor-stand/graphs/contributors). Vlastní kód, model, překlady a dokumentace projektu jsou pod [licencí MIT](LICENSE). Hra a její vestavěné prostředky patří jejich držitelům práv. Při vývoji a přípravě dokumentace byla využita generativní AI.

Neoficiální projekt pro Minecraft. Společnosti Mojang a Microsoft jej neschválily a nejsou s ním propojeny.
