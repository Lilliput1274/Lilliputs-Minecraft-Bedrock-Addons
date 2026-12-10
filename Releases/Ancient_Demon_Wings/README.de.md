[🇬🇧 English](README.md) | **🇩🇪 Deutsch**

# 🐉 Ancient Demon Wings

<img src="pack_icon.png" alt="Ancient Demon Wings" width="256">

Mit **Ancient Demon Wings** bekommst du animierte Dämonenflügel, mit denen du durch deine Minecraft-Bedrock-Welt fliegen kannst. Die Flügel reagieren auf deine Bewegungen: Schweben, normaler Flug, schneller Flug und Kurven haben jeweils passende Animationen.

## ⬇️ Download

[**Ancient Demon Wings v1.8.109 RC05 herunterladen (.mcaddon)**](https://github.com/Lilliput1274/Lilliputs-Minecraft-Bedrock-Addons/releases/download/ancient-demon-wings-v1.8.109-rc05/Ancient_Demon_Wings_1.8.109.mcaddon)

## 🔊 Flügelschlag-Geräusche

Drei natürliche Soundvarianten, synchron zur Fluganimation; unterschiedliche Lautstärke und Tonhöhe für Schweben, Normalflug, Rückwärtsflug, Kurven und Speedflug. Am Boden bleiben die Flügel still. Audioquelle: [Large Wings Flap](https://opengameart.org/content/large-wings-flap), CC0.

## 🎮 Installation und erste Schritte

1. Lade die `.mcaddon`-Datei herunter und öffne sie mit **Minecraft Bedrock Edition**.
2. Aktiviere in deiner Welt sowohl das **Verhaltenspaket (Behavior Pack)** als auch das **Ressourcenpaket (Resource Pack)**.
3. Besorge dir die Flügel mit dem Befehl:

   ```mcfunction
   /give @s ancient_demon_wings:wings
   ```

4. Rüste die Flügel im **Brustslot** aus. Du kannst sie deshalb nicht gleichzeitig mit einem Brustpanzer tragen.
5. Drücke **zweimal kurz die Leertaste**, um abzuheben.

Bei einer bereits bestehenden Welt müssen beide neuen Packs aktiviert sein. Alte Flügel gegebenenfalls durch das neue Item ersetzen.

## 🕹️ Flugsteuerung (PC / Tastatur)

| Taste / Aktion | Wirkung |
| --- | --- |
| **2× Leertaste** | Abheben; erneut zweimal drücken zum Beenden des Flugmodus |
| **W** | In Blickrichtung vorwärtsfliegen |
| **2× W, dann W halten** | Schneller Speedflug |
| **S** | Rückwärtsfliegen |
| **A / D** | Kurvenflug mit seitlicher Neigung |
| **Bewegungstasten loslassen** | Schweben |
| **Leertaste halten** | Aufsteigen |
| **Ohne Bewegungseingabe nach unten schauen (etwa 45–60°)** | Kontrollierter Sinkflug; je steiler der Blick, desto schneller |
| **Geeigneten Boden erreichen** | Automatische Landung, sofern ausreichend Platz zum Aufrichten vorhanden ist |

Die Flughaltungen wechseln weich zwischen Schweben, Vorwärts- und Rückwärtsflug sowie Kurven. **Shift ist keine Sinkflug-Taste.**

## 🛡️ Schutz und Landung

Ausgerüstete Flügel gewähren **8 Rüstungspunkte (4 Rüstungssymbole)** und verhindern Fallschaden, solange sie getragen werden. Sie belegen den Brustslot anstelle eines Brustpanzers. Bei der Landung prüft die Logik Boden und Freiraum. Zusätzliche Reittierherzen bleiben ausgeblendet; normale Herzen, Hunger- und Rüstungsanzeige bleiben erhalten.

## 🧪 Optionale Debug-Logs

Diagnosen sind **standardmäßig ausgeschaltet**. Aktivierung mit `/scriptevent ancient_demon_wings:set debug on`, Deaktivierung mit `/scriptevent ancient_demon_wings:set debug off`. Die Befehle erfordern die Berechtigung für `/scriptevent`.

## 🪽 Flügelgröße einstellen

Du kannst zwischen **50 %, 65 % und 100 %** wählen. Die **Standardgröße ist 100 %**.

Öffne den Minecraft-Chat und verwende:

| Größe | Befehl |
| --- | --- |
| Klein – 50 % | `/scriptevent ancient_demon_wings:set size 50` |
| Mittel – 65 % | `/scriptevent ancient_demon_wings:set size 65` |
| Groß – 100 % | `/scriptevent ancient_demon_wings:set size 100` |

**Aktuelle Größe anzeigen:**

```mcfunction
/scriptevent ancient_demon_wings:set size status
```

Die gewählte Größe wird **pro Spieler gespeichert** und auch bei bereits ausgerüsteten Flügeln übernommen. Der Befehl benötigt die Berechtigung, `/scriptevent` auszuführen.

## ℹ️ Hinweise

- Die Flügel belegen den Brustslot; Rüstung und Flügel können dort nicht gleichzeitig ausgerüstet werden.
- Flugsteuerung und Animationen funktionieren mit dem ausgerüsteten Flügel-Item; es ist kein zweites Flug-Item erforderlich.
- Wenn die Flügel nach einem Update nicht richtig angezeigt werden, prüfe, ob **beide** aktuellen Packs in der Welt aktiviert sind.


[⬅️ Zurück zur Add-on-Sammlung](../../README.de.md)
