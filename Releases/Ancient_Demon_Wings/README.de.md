[🇬🇧 English](README.md) | **🇩🇪 Deutsch**

# 🐉 Ancient Demon Wings

<img src="pack_icon.png" alt="Ancient Demon Wings" width="256">

**Ancient Demon Wings – v1.8.77 RC03 für Minecraft Bedrock Edition**

Animierte Drachenflügel mit unterschiedlichen Flughaltungen und Bewegungen. Die bereinigte V143 ist in Minecraft getestet und wird in drei Größen geliefert.

| Eigenschaft | Stand |
| --- | --- |
| Modellreferenz | V143 RC02 (bereinigt) |
| Release | v1.8.77 RC03 |
| Build | #155 |
| Flügelgrößen | 50 %, 65 %, 100 %; Standard 100 % |
| Paketformat | .mcaddon (Behavior Pack + Resource Pack) |
| Animationen | Flying, Standby, Speedflight, Roll Left/Right, Sleep/Wake, Walking, Running und Ground Pose |

## ⬇️ Download

**RC03 – bestätigter Build #155:** [Actions-Artefakt (ZIP, GitHub-Anmeldung erforderlich)](https://github.com/Lilliput1274/MineCraft_Addons/actions/runs/48269153368). Der dauerhafte öffentliche Release-Download steht noch aus. Vorherige Veröffentlichung:

[**Ancient Demon Wings v1.8.37 (.mcaddon)**](https://github.com/Lilliput1274/Lilliputs-Minecraft-Bedrock-Addons/releases/download/ancient-demon-wings-v1.8.37/Ancient_Demon_Wings_v1.8.37.mcaddon)

Bei bestehenden Welten die neue Version von Behavior Pack und Resource Pack aktivieren. Alte Wings gegebenenfalls neu vergeben.

## 🎮 Installation

1. Die `.mcaddon`-Datei mit Minecraft Bedrock öffnen.
2. In der gewünschten Welt **Behavior Pack und Resource Pack** aktivieren.
3. Flügel per Befehl erhalten:

   ```mcfunction
   /give @s ancient_demon_wings:wings
   ```

4. Flügel im Brustslot ausrüsten.

## 🎮 Flugsteuerung (Tastatur)

| Eingabe | Funktion |
| --- | --- |
| 2× Leertaste | Flug starten/beenden |
| W | Flug in Blickrichtung |
| 2× W + halten | Speedfly |
| W loslassen | Speedfly beenden / schweben |
| Leertaste halten | Aufsteigen |
| Nach unten schauen + W | Zum Boden gleiten, dann 2× Leertaste |

Shift und Strg + W sind keine unterstützten Flugbefehle.

## 🪽 Flügelgröße einstellen

Die Flügel sind in **50 %, 65 % und 100 %** verfügbar. Ohne Änderung werden automatisch **100 %** verwendet.

Öffne den Minecraft-Chat und gib einen dieser Befehle ein (die Welt muss die Ausführung von `/scriptevent` erlauben):

| Größe | Befehl |
| --- | --- |
| Klein – 50 % | `/scriptevent ancient_demon_wings:set size 50` |
| Medium – 65 % | `/scriptevent ancient_demon_wings:set size 65` |
| Standard – 100 % | `/scriptevent ancient_demon_wings:set size 100` |

**Aktuelle Größe anzeigen:**

```mcfunction
/scriptevent ancient_demon_wings:set size status
```

Die Auswahl wird **für jeden Spieler separat gespeichert**. Bei bereits ausgerüsteten Flügeln wird die gewählte Größe automatisch übernommen, auch während des Fluges. Im Chat bestätigt das Add-on die Auswahl.

## Entwicklungsstand

Die V143 RC02 wurde aus der bereinigten Blockbench-Referenz erzeugt. Die bestehenden Flugfunktionen und die Auswahl der drei Flügelgrößen wurden beibehalten.

[**Quellstand im Entwicklungsrepository**](https://github.com/Lilliput1274/MineCraft_Addons/tree/e5c4ed330368f218379d865cfed1c69d85da6288/Ancient_Demon_Wings)

[⬅️ Zurück zur Add-on-Sammlung](../../README.de.md)
