**🇬🇧 English** | [🇩🇪 Deutsch](README.de.md)

# 🐉 Ancient Demon Wings

<img src="pack_icon.png" alt="Ancient Demon Wings" width="256">

**Ancient Demon Wings – V143 RC02 for Minecraft Bedrock Edition**

Animated dragon wings with different flight poses and movements. The refined V143 model has been tested in Minecraft and comes in three sizes.

| Feature | Details |
| --- | --- |
| Model reference | V143 RC02 (refined) |
| Release | v1.8.37 |
| Build | #115 |
| Wing sizes | 50%, 65%, 100%; default 65% |
| Package format | .mcaddon (Behavior Pack + Resource Pack) |
| Animations | Flying, Standby, Speedflight, Roll Left/Right, Sleep/Wake, Walking, Running and Ground Pose |

## ⬇️ Download

[**Ancient Demon Wings v1.8.37 (.mcaddon)**](https://github.com/Lilliput1274/Lilliputs-Minecraft-Bedrock-Addons/releases/download/ancient-demon-wings-v1.8.37/Ancient_Demon_Wings_v1.8.37.mcaddon)

For existing worlds, activate the new versions of both packs. Obtain new wings if necessary.

## 🎮 Installation

1. Open the `.mcaddon` file with Minecraft Bedrock.
2. Activate both the **Behavior Pack and Resource Pack** in your world.
3. Obtain the wings using:

   ```mcfunction
   /give @s ancient_demon_wings:wings
   ```

4. Equip the wings in the chest slot.

## 🪽 Adjust wing size

Choose between **50%, 65% and 100%**. The default is **65%**.

Open Minecraft chat and enter one of these commands (permission to execute `/scriptevent` is required):

| Size | Command |
| --- | --- |
| Small – 50% | `/scriptevent ancient_demon_wings:set size 50` |
| Standard – 65% | `/scriptevent ancient_demon_wings:set size 65` |
| Large – 100% | `/scriptevent ancient_demon_wings:set size 100` |

**Check the current size:**

```mcfunction
/scriptevent ancient_demon_wings:set size status
```

The selection is **saved separately for each player**. Equipped wings automatically adopt the selected size, even during flight. The add-on confirms your selection in chat.

## Development status

V143 RC02 was generated from the refined Blockbench reference. Existing flight features and all three wing sizes were retained.

[**Source in the development repository**](https://github.com/Lilliput1274/MineCraft_Addons/tree/master/Ancient_Demon_Wings)

[⬅️ Back to the add-on collection](../../README.md)
