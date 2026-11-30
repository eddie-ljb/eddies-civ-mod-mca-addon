# Modrinth-Eintrag

Alles, was beim Anlegen des Projekts auf Modrinth einzutragen ist. Das Icon liegt in `docs/modrinth/icon.png` (512 x 512).

## Name und Kurzbeschreibung

**Name:** Eddies Civ Mod x MCA Reborn

**Slug:** `eddies-civ-mod-mca-addon`

**Summary** (max. 256 Zeichen):
> Add-on für Eddies Civ Mod und MCA Reborn: MCA-Villager werden Bürger mit MCA-Namen, Ehen bleiben in beiden Mods gleich, und Kinder der Zivilisation kommen als MCA-Babys zur Welt.

## Einstellungen
| Feld | Wert |
|---|---|
| Projekttyp | Mod |
| Loader | Fabric |
| Minecraft | 26.3 |
| Client-Seite | unnötig (`unsupported`) |
| Server-Seite | erforderlich (`required`) |
| Kategorien | Adventure, Social, Game mechanics |
| Lizenz | MPL-2.0 (Link: https://github.com/eddie-ljb/eddies-civ-mod-mca-addon/blob/main/LICENSE) |

**Abhängigkeiten der Version:** Eddies Civ Mod (erforderlich), MCA Reborn (`minecraft-comes-alive-reborn`, erforderlich), Fabric API (erforderlich).

## Externe Links
| Feld | URL |
|---|---|
| Issue tracker | https://github.com/eddie-ljb/eddies-civ-mod-mca-addon/issues |
| Source code | https://github.com/eddie-ljb/eddies-civ-mod-mca-addon |
| Wiki | https://github.com/eddie-ljb/eddies-civ-mod/blob/master/wiki/Admin-MCA-Addon.md |
| Discord | (keiner vorhanden, Feld leer lassen) |
| Spenden | (keine, Felder leer lassen) |

## Beschreibung (Markdown, in das Beschreibungsfeld einfügen)

````markdown
# Eddies Civ Mod × MCA Reborn

**Zwei Dorfbewohner-Mods, ein Dorf.** Dieses Add-on verbindet [Eddies Civ Mod](https://modrinth.com/mod/eddies-civ-mod) mit [MCA Reborn](https://modrinth.com/mod/minecraft-comes-alive-reborn) (Minecraft Comes Alive), damit die menschlichen MCA-Dorfbewohner als echte Bürger deiner Zivilisation leben: mit Namen, Ehe, Kindern, Ausweis und Stimme bei der Wahl.

Ohne das Add-on laufen beide Mods nebeneinander, kennen sich aber nur halb. MCA-Villager zählen zwar schon als Bürger, doch ihr Name im Ausweis, ihre Ehe und ihre Kinder stimmen in beiden Mods nicht überein.

## Was das Add-on abgleicht

- **Name und Geschlecht:** Ein MCA-Villager behält seinen MCA-Namen und sein Geschlecht, auch in Personalausweisen, Zeitungen, Gerichtsakten und Menüs. Benennst du ihn in MCA um, zieht die Zivilisation nach.
- **Ehen:** Heiratet oder trennt MCA zwei Erwachsene, folgt die Zivilisation. Verheiratet die Partnersuche der Zivilisation zwei MCA-Villager, heiratet MCA nach. Ehen mit Spielern bleiben bei MCA.
- **Geburten:** Kinder, die die Zivilisation zur Welt bringt, erscheinen als MCA-Baby mit gemischten Genen der Eltern. Bei Vanilla-Eltern bleibt alles wie bisher.
- **Tod:** Stirbt ein MCA-Villager, endet seine Ehe in der Zivilisation (Witwenstand).

## Installation

1. Eddies Civ Mod und MCA Reborn (ab 8.2.0) installieren, dazu Fabric Loader ab 0.19.5, Fabric API und Java 25.
2. Dieses Add-on in den `mods`-Ordner des **Servers** legen. **Spieler brauchen es nicht.**
3. Fertig, es gibt nichts zu konfigurieren.

## Gut zu wissen

- Läuft nur mit **Minecraft 26.3**, wie die beiden Hauptmods.
- Nicht abgeglichen sind Skins nach Beruf (MCA zeichnet eigene Modelle), Stimmung, Geschenke und Verlobung.
- Wurde eine MCA-Ehe geschieden, während der Server aus war, lebt sie nach dem Start in MCA wieder auf.

## Für Entwickler

Das Add-on nutzt die öffentliche API von Eddies Civ Mod und ist selbst ein Beispiel für Zusatz-Mods. Quellcode und Bauanleitung findest du im GitHub-Repository.
````
