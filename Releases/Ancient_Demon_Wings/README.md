**🇬🇧 English** | [🇩🇪 Deutsch](README.de.md)

# 🐉 Ancient Demon Wings

<img src="pack_icon.png" alt="Ancient Demon Wings" width="256">

**Ancient Demon Wings** gives you animated demon wings for flying across your Minecraft Bedrock world. The wings respond to your movements, with animations for hovering, normal flight, speedflight and turning.

## ⬇️ Download

[**Download Ancient Demon Wings v1.8.77 RC03 (.mcaddon)**](https://github.com/Lilliput1274/Lilliputs-Minecraft-Bedrock-Addons/releases/download/ancient-demon-wings-v1.8.77-rc03/Ancient_Demon_Wings_v1.8.77.mcaddon)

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

| Key | Action |
| --- | --- |
| **Double-tap Space** | Start flying |
| **W** | Fly in the direction you are looking |
| **Double-tap W, then hold W** | **Speedflight** – fly significantly faster |
| **Release W** | Stop speedflight; hover when not moving |
| **Hold Space** | Ascend |
| **Look down + W** | Glide toward the ground |
| **Double-tap Space when landing** | End flight |

**Important:** Flight follows your **view direction**. Look up while moving forward to climb or look down to descend. To end flight, glide to the ground and **double-tap Space**.

**Shift does not control descent.** **Ctrl + W** does not reliably trigger speedflight either; use **double-tap W and keep holding W on the second press**.

Wing animations adapt to your movement, including hovering, turning and faster flight.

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

[Source code and development](https://github.com/Lilliput1274/MineCraft_Addons/tree/e5c4ed330368f218379d865cfed1c69d85da6288/Ancient_Demon_Wings)

[⬅️ Back to the add-on collection](../../README.md)
