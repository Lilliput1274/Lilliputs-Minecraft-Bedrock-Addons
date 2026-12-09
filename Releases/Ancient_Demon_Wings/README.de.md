[🇬🇧 English](README.md) | **🇩🇪 Deutsch**

# 🐉 Ancient Demon Wings

<img src="pack_icon.png" alt="Ancient Demon Wings" width="256">

Mit **Ancient Demon Wings** bekommst du animierte Dämonenflügel, mit denen du durch deine Minecraft-Bedrock-Welt fliegen kannst. Die Flügel reagieren auf deine Bewegungen: Schweben, normaler Flug, schneller Flug und Kurven haben jeweils passende Animationen.

## ⬇️ Download

[**Ancient Demon Wings v1.8.77 RC03 herunterladen (.mcaddon)**](https://github.com/Lilliput1274/Lilliputs-Minecraft-Bedrock-Addons/releases/download/ancient-demon-wings-v1.8.77-rc03/Ancient_Demon_Wings_v1.8.77.mcaddon)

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

| Taste | Wirkung |
| --- | --- |
| **2× Leertaste** | Flug starten |
| **W** | In Blickrichtung fliegen |
| **2× W, dann W halten** | **Speedfly** – deutlich schneller fliegen |
| **W loslassen** | Speedfly beenden; ohne Bewegungsinput schweben |
| **Leertaste halten** | Aufsteigen |
| **Maus nach unten + W** | Zum Boden hinabgleiten |
| **2× Leertaste beim Landen** | Flugmodus beenden |

**Wichtig:** Im Flug orientiert sich die Bewegung an deiner **Blickrichtung**. Schaust du nach oben und fliegst vorwärts, steigst du entsprechend; schaust du nach unten, sinkst du. Zum Beenden des Fluges kannst du zum Boden gleiten und dort **zweimal die Leertaste** drücken.

**Shift ist keine Sinkflug-Taste.** Auch **Strg + W** aktiviert Speedfly nicht zuverlässig; verwende stattdessen **zweimal W und halte beim zweiten Drücken W gedrückt**.

Die Flügel animieren sich passend zur Bewegung, etwa beim Schweben, bei Kurven und beim Schnellflug.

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

[Quellcode und Entwicklung](https://github.com/Lilliput1274/MineCraft_Addons/tree/e5c4ed330368f218379d865cfed1c69d85da6288/Ancient_Demon_Wings)

[⬅️ Zurück zur Add-on-Sammlung](../../README.de.md)
