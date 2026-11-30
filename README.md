# Eddies Civ Mod × MCA Reborn

Add-on, das [Eddies Civ Mod](https://github.com/eddie-ljb/eddies-civ-mod) mit [MCA Reborn](https://modrinth.com/mod/minecraft-comes-alive-reborn) (Minecraft Comes Alive) verbindet.

MCA-Villager sind Villager und zählen im Kern schon als Bürger. Das Add-on gleicht an drei Stellen ab:

| Bereich | Verhalten |
|---|---|
| Name und Geschlecht | Ein MCA-Villager behält Namen und Geschlecht aus MCA, auch in Ausweisen, Zeitungen, Gerichtsakten und Menüs. Umbenennungen werden alle 10 s übernommen. |
| Ehen | MCA gewinnt: Heiratet oder trennt MCA zwei Erwachsene, folgt die Zivilisation. Verheiratet die Zivilisation zwei MCA-Villager (Partnersuche), heiratet MCA nach. Ehen mit Spielern bleiben bei MCA. |
| Geburten | Kinder von MCA-Eltern, die die Zivilisation zur Welt bringt, erscheinen als MCA-Baby mit gemischten Genen. Bei Vanilla-Eltern bleibt alles wie bisher. |

Nicht abgeglichen: Skins nach Beruf (MCA zeichnet eigene Modelle), Stimmung, Geschenke, Verlobung.

## Installation
`eddies-civ-mca-addon-<Version>.jar` zusätzlich in `mods/` des **Servers** legen (Clients brauchen sie nicht).
Voraussetzungen: Eddies Civ Mod, MCA Reborn ab 8.2.0 für Minecraft 26.3, Fabric Loader ab 0.19.5, Fabric API, Java 25.

## Bauen
```
./gradlew build
```
Das Jar liegt danach in `build/libs/`. Der Kern kommt über [JitPack](https://jitpack.io) (`core_version` in `gradle.properties` ist ein Git-Tag oder Commit-Hash von eddies-civ-mod; der erste Abruf eines Tags baut ihn dort und dauert einige Minuten).

Gegen einen lokalen Kern bauen:
```
# im Kern-Repo
./gradlew publishToMavenLocal
# hier
./gradlew build -Pcore_group=de.etiennebader
```

## Aufbau
`de.etiennebader.civ.mca`: `McaAddon` (Einstieg, Abgleich alle 10 s), `McaIdentity`, `McaMarriages`, `McaBirths`.
Der Kern bietet dafür Haken im Paket `api`: `CivApi.overrideVillagerIdentity`, `forgetVillagerIdentity`, `registerBirthSpawner` und `server()`.

## Bekannte Einschränkungen
- Die Liste „war in MCA verheiratet" liegt nur im Speicher. Wurde eine MCA-Ehe geschieden, während der Server aus war, lebt sie nach dem Start in MCA wieder auf, statt in der Zivilisation zu enden.
- Namen aus MCA werden nicht in schon ausgestellten Ausweisen nachgetragen.

## Lizenz
Quellcode unter MPL-2.0 (siehe `LICENSE`). MCA Reborn steht unter GPL-3.0; das Add-on liefert keinen MCA-Code mit, spricht aber MCA-Klassen direkt an. Prüfe die Lizenzfrage, bevor du das Add-on weiterverbreitest.
