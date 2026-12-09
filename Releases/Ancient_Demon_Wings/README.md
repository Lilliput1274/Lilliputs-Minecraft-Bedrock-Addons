**🇬🇧 English** | [🇩🇪 Deutsch](README.de.md)

# 🐉 Ancient Demon Wings

<img src="pack_icon.png" alt="Ancient Demon Wings" width="256">

**Ancient Demon Wings – v1.8.77 RC03 for Minecraft Bedrock Edition**

Animated dragon wings with different flight poses and movements. The refined V143 model has been tested in Minecraft and comes in three sizes.

| Feature | Details |
| --- | --- |
| Model reference | V143 RC02 (refined) |
| Release | v1.8.77 RC03 |
| Build | #155 |
| Wing sizes | 50%, 65%, 100%; default 100% |
| Package format | .mcaddon (Behavior Pack + Resource Pack) |
| Animations | Flying, Standby, Speedflight, Roll Left/Right, Sleep/Wake, Walking, Running and Ground Pose |

## ⬇️ Download

**RC03 – confirmed build #155:** [Actions artifact (ZIP, GitHub sign-in required)](https://github.com/Lilliput1274/MineCraft_Addons/actions/runs/48269153368). Permanent public release download pending. Previous release:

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

## 🎮 Flight controls (keyboard)

| Input | Function |
| --- | --- |
| Double-tap Space | Start/end flight |
| W | Fly in view direction |
| Double-tap W and hold | Speedflight |
| Release W | End speedflight / hover |
| Hold Space | Ascend |
| Look down + W | Glide to ground, then double-tap Space |

Shift and Ctrl + W are not supported flight controls.

## 🪽 Adjust wing size

Choose between **50%, 65% and 100%**. The default is **100%**.

Open Minecraft chat and enter one of these commands (permission to execute `/scriptevent` is required):

| Size | Command |
| --- | --- |
| Small – 50% | `/scriptevent ancient_demon_wings:set size 50` |
| Medium – 65% | `/scriptevent ancient_demon_wings:set size 65` |
| Default – 100% | `/scriptevent ancient_demon_wings:set size 100` |

**Check the current size:**

```mcfunction
/scriptevent ancient_demon_wings:set size status
```

The selection is **saved separately for each player**. Equipped wings automatically adopt the selected size, even during flight. The add-on confirms your selection in chat.

## Development status

V143 RC02 was generated from the refined Blockbench reference. Existing flight features and all three wing sizes were retained.

[**Source in the development repository**](https://github.com/Lilliput1274/MineCraft_Addons/tree/e5c4ed330368f218379d865cfed1c69d85da6288/Ancient_Demon_Wings)

[⬅️ Back to the add-on collection](../../README.md)
