# Dog Armor Stand pro Paper

## Instalace a upgrade

1. Zastav server a zazálohuj svět i konfiguraci. U verze 0.1.x zachovej zálohu až do ověření převodu starších stojánků.
2. Ponech v `plugins/` pouze aktuální Paper JAR z [GitHub Releases](https://github.com/skryl999/dog-armor-stand/releases), například `dogarmorstand-paper-0.2.2.jar`. Vyžaduje Paper 26.4 nebo 26.4.1 a Java 25.
3. Ve výchozím nastavení plugin nabízí odpovídající ZIP z GitHubu. Pokud už balíček nabízíš přes `server.properties`, nastav v pluginu `resource-pack-enabled: false`, aby hráč nedostával dvě nabídky.
4. Po spuštění zkontroluj log `Registered recipe dogarmorstand:dog_armor_stand`. Odemčení receptu nevyžaduje oprávnění správce. Při neúspěchu plugin zapíše varování. Výsledek se zobrazuje v knize u pracovního stolu, ve stávající kategorii `MISC`.

## Automatická distribuce ZIPu

Po připojení stáhne balíček klient přímo z veřejné HTTPS adresy GitHub Releases. Minecraft může podle nastavení hráče vyžádat souhlas. `resource-pack-required` zapni jen pokud má odmítnutí balíčku bránit připojení. Výchozí hodnoty v `plugins/DogArmorStand/config.yml`:

```yaml
resource-pack-enabled: true
resource-pack-url: ""
resource-pack-sha1: ""
resource-pack-required: false
```

**Od 0.2.1** prázdná URL včetně původní konfigurace znamená automatickou nabídku z GitHubu. K vypnutí přidej `resource-pack-enabled: false`. Plugin má v JAR přesnou adresu vydání a SHA-1 balíčku, takže další aktualizace nevyžaduje přepis konfigurace. ZIP musí být zveřejněný u příslušného tagu. Pro 0.2.2: `https://github.com/skryl999/dog-armor-stand/releases/download/v0.2.2/dogarmorstand-paper-resourcepack-0.2.2.zip`.

Při přechodu z 0.2.1 se herní data nemění. ZIP má novou ikonu `pack.png`, licenci a upravený popis. Pokud máš vlastní zrcadlo, aktualizuj ZIP i jeho kontrolní součet. Před zveřejněním tagu testuj s lokálně aktivovaným ZIPem a vypnutou nabídkou pluginu.

K vlastnímu hostování vyplň `resource-pack-url` přímou veřejnou HTTPS adresou a volitelně `resource-pack-sha1` kontrolním součtem vlastního ZIPu (`sha1sum soubor.zip`). Dosavadní vlastní URL má přednost před GitHubem. Při návratu na automatickou distribuci ponech URL prázdnou.

Bez načteného modelu může klient místo konstrukce ukazovat chybějící texturu. Pokud klient používá volitelný Fabric JAR `client-resources`, potřebné modely už obsahuje. Automatická nabídka se řídí konfigurací serveru a je pro všechny stejná.

## Oprávnění a interakce

- `dogarmorstand.use` – základní manipulace pro všechny hráče v survivalu a creative. Plugin respektuje předchozí zrušení událostí a pro položení posílá také `EntityPlaceEvent`. Konkrétní integraci s ochranou pozemků ověř na zkušebním serveru.
- `dogarmorstand.give` – výchozí přístup mají správci. Příkaz `/dogarmorstand give` vydá jeden stojan. Běžná výroba ho nepotřebuje.
- Pravé tlačítko na horní plochu položí stojan. Pravé tlačítko s brněním ho vloží, prázdná hlavní ruka vyjme. Úder stojan rozebere.

## Data a vykreslení

`Interaction` je hlavní entita. Její UUID propojuje dočasné části. Obsahuje verzi dat, výšku podpory a při obsazení kompletní serializovaný předmět v PDC `dogarmorstand:wolf_armor`. `ItemDisplay` nese celý model dřevěného psa i podstavce. Vlastní vizuální vrstvu nasazeného brnění umí vanilla klient přehrát na dospělém vlkovi. Plugin proto pouze u obsazeného stojanu vytváří neviditelného vlka s vypnutou AI, nulovou šancí na drop a kopií výbavy. Hráči s viditelností neviditelných entit mohou vidět i jeho tělo.

Po načtení chunku a při startu plugin znovu vytvoří potřebné dočasné části. Každých 40 ticků kontroluje načtené stojany, jejich podpory a chybějící části. Pokud jiný plugin blokuje spawny, může vložení selhat. Při obnově zůstává předmět uložený v hlavní entitě. **V nástrojích pro hromadné čištění entit zachovej zejména označené `Interaction`.** Odstranění hlavní entity administrátorským příkazem odstraní i její data.

Starší označený `Wolf` nebo `ArmorStand` se při načtení převádí na novou sestavu. Původní objekt se odstraní až po úspěšném vytvoření náhrady. Při neplatné podpoře, chybějícím oprávnění ke spawnu či nečitelném obsahu zkontroluj varování v logu. Převod zpět není automatický. Při návratu na starou verzi obnov zálohu světa.

## Kontrola po instalaci

Připoj hráče bez OP, ověř ikonu i kliknutí v knize a spotřebu jednoho předmětu. Zkus obě ruce, chráněný pozemek a zablokovaný spawn. Vlož pojmenované, obarvené a poškozené brnění. Po odchodu z dosahu i po restartu ověř stejný vzhled a návrat přesně jednoho původního kusu. Porovnej pohled běžného klienta a klienta s Fabricem. U starého světa vyzkoušej na kopii i původní stojánky.
