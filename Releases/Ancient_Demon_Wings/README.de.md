[🇬🇧 English](README.md) | **🇩🇪 Deutsch**

# 🐉 Ancient Demon Wings

<img src="pack_icon.png" alt="Ancient Demon Wings" width="256">

**Ancient Demon Wings – V143 RC02 für Minecraft Bedrock Edition**

Animierte Drachenflügel mit unterschiedlichen Flughaltungen und Bewegungen. Die bereinigte V143 ist in Minecraft getestet und wird in drei Größen geliefert.

| Eigenschaft | Stand |
| --- | --- |
| Modellreferenz | V143 RC02 (bereinigt) |
| Release | v1.8.37 |
| Build | #115 |
| Flügelgrößen | 50 %, 65 %, 100 %; Standard 65 % |
| Paketformat | .mcaddon (Behavior Pack + Resource Pack) |
| Animationen | Flying, Standby, Speedflight, Roll Left/Right, Sleep/Wake, Walking, Running und Ground Pose |

## ⬇️ Download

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

## 🪽 Flügelgröße einstellen

Die Flügel sind in **50 %, 65 % und 100 %** verfügbar. Ohne Änderung werden automatisch **65 %** verwendet.

Öffne den Minecraft-Chat und gib einen dieser Befehle ein (die Welt muss die Ausführung von `/scriptevent` erlauben):

| Größe | Befehl |
| --- | --- |
| Klein – 50 % | `/scriptevent ancient_demon_wings:set size 50` |
| Standard – 65 % | `/scriptevent ancient_demon_wings:set size 65` |
| Groß – 100 % | `/scriptevent ancient_demon_wings:set size 100` |

**Aktuelle Größe anzeigen:**

```mcfunction
/scriptevent ancient_demon_wings:set size status
```

Die Auswahl wird **für jeden Spieler separat gespeichert**. Bei bereits ausgerüsteten Flügeln wird die gewählte Größe automatisch übernommen, auch während des Fluges. Im Chat bestätigt das Add-on die Auswahl.

## Entwicklungsstand

Die V143 RC02 wurde aus der bereinigten Blockbench-Referenz erzeugt. Die bestehenden Flugfunktionen und die Auswahl der drei Flügelgrößen wurden beibehalten.

[**Quellstand im Entwicklungsrepository**](https://github.com/Lilliput1274/MineCraft_Addons/tree/master/Ancient_Demon_Wings)

[⬅️ Zurück zur Add-on-Sammlung](../../README.de.md)
