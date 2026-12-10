**🇬🇧 English** | [🇩🇪 Deutsch](README.de.md)

# 🐉 Ancient Demon Wings

<img src="pack_icon.png" alt="Ancient Demon Wings" width="256">

**Ancient Demon Wings** gives you animated demon wings for flying across your Minecraft Bedrock world. The wings respond to your movements, with animations for hovering, normal flight, speedflight and turning.

## ⬇️ Download

[**Download Ancient Demon Wings v1.8.109 RC05 (.mcaddon)**](https://github.com/Lilliput1274/Lilliputs-Minecraft-Bedrock-Addons/releases/download/ancient-demon-wings-v1.8.109-rc05/Ancient_Demon_Wings_1.8.109.mcaddon)

## 🔊 Wing flap sounds

Three natural sound variations synchronized with the flight animations; volume and pitch vary between hovering, normal flight, backward flight, banking and speedflight. Wings remain silent on the ground. Audio source: [Large Wings Flap](https://opengameart.org/content/large-wings-flap), CC0.

## 🎮 Installation and getting started

1. Download the `.mcaddon` file and open it with **Minecraft Bedrock Edition**.
2. Activate both the **Behavior Pack** and **Resource Pack** in your world.
3. Get the wings with this command:

   ```mcfunction
   /give @s ancient_demon_wings:wings
   ```

4. Equip the wings in your **chest armor slot**. You cannot wear a chestplate at the same time.
5. **Double-tap Space** to take off.

For existing worlds, activate both updated packs. You may need to replace older wing items with the new one.

## 🕹️ Flight controls (PC / keyboard)

| Key / action | Effect |
| --- | --- |
| **Double-tap Space** | Take off; double-tap again to end flight |
| **W** | Fly forward in the direction you are looking |
| **Double-tap W, then keep holding W** | Faster speedflight |
| **S** | Fly backward |
| **A / D** | Turn and bank |
| **Release movement keys** | Hover |
| **Hold Space** | Ascend |
| **Look downward without movement input (about 45–60°)** | Controlled descent; steeper view gives faster descent |
| **Approach a suitable floor** | Automatic landing when there is enough room to stand |

Flight animations transition smoothly between hovering, forward and backward flight, and turning. **Shift is not the descent control.**

## 🛡️ Protection and landing

Equipped wings grant **8 armor points (4 armor icons)** and prevent fall damage while worn. The wings occupy the chest armor slot instead of a chestplate. Landing includes ground and headroom checks. The extra mount-health HUD is hidden; normal player hearts, hunger and armor remain visible.

## 🧪 Optional debug logs

Diagnostics are **off by default** and can be toggled with `/scriptevent ancient_demon_wings:set debug on` or `/scriptevent ancient_demon_wings:set debug off`. The commands require permission to use `/scriptevent`.

## 🪽 Change wing size

Choose between **50%, 65% and 100%**. The **default size is 100%**.

Open Minecraft chat and enter:

| Size | Command |
| --- | --- |
| Small – 50% | `/scriptevent ancient_demon_wings:set size 50` |
| Medium – 65% | `/scriptevent ancient_demon_wings:set size 65` |
| Large – 100% | `/scriptevent ancient_demon_wings:set size 100` |

**Show current size:**

```mcfunction
/scriptevent ancient_demon_wings:set size status
```

The selection is **saved for each player** and applies to wings that are already equipped. The command requires permission to run `/scriptevent`.

## ℹ️ Notes

- Wings occupy your chest armor slot; you cannot equip a chestplate simultaneously.
- The equipped wings item handles flight controls and animations; no separate flight item is needed.
- If the wings do not display properly after updating, confirm that **both** current packs are activated in the world.


[⬅️ Back to the add-on collection](../../README.md)
