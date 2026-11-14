<!-- crumb --><sub>Texture and font packs</sub><!-- /crumb -->

A texture pack changes how the game looks without adding anything new: it is a
package of PNG images that replace the game's own sprites, with no code at all.
You can draw them on a PC or right on the phone with BL Editor's pixel editor,
and resource packs made for Terraria on PC can be imported too.

## Texture packs

PNGs that replace the game's sprites. The package has no `.cs` and no `.dll`:

```text
MyPack/
  manifest.json      "type": "texture", "blVersion": 3
  icon.png
  Images/
    Item_1.png
    NPC_4.png
    Tiles_0.png
```

`Images/` mirrors the game's `Images` folder: `Item_N.png` replaces
`TextureAssets.Item[N]`, `NPC_N`, `Projectile_N`, `Tiles_N`, `Wall_N`,
`Buff_N`, `Gore_N` and the armor sheets go to their tables, and any other path
(`UI/...`, `Backgrounds/...`) replaces the asset with that name when the game
loads it. A texture pack may carry a `Fonts/` folder too.

| File in `Images/` | Game table |
|---|---|
| `Item_N.png` | `TextureAssets.Item[N]` |
| `NPC_N.png` | `TextureAssets.Npc[N]` |
| `Projectile_N.png` | `TextureAssets.Projectile[N]` |
| `Tiles_N.png` | `TextureAssets.Tile[N]` |
| `Wall_N.png` | `TextureAssets.Wall[N]` |
| `Buff_N.png` | `TextureAssets.Buff[N]` |
| `Gore_N.png` | `TextureAssets.Gore[N]` |
| `Armor_Head_N.png`, `Armor_Body_N.png`, `Armor_Arm_N.png`, `Armor_Legs_N.png` | `TextureAssets.ArmorHead`/`ArmorBody`/`ArmorArm`/`ArmorLeg[N]` |
| `Female_Body_N.png` | `TextureAssets.FemaleBody[N]` |
| `Armor/Armor_N.png` | `TextureAssets.ArmorBodyComposite[N]` |

`N` is the vanilla number (`Item_1` is the Copper Pickaxe, `NPC_4` the Eye of
Cthulhu, `Tiles_0` dirt). Any other path must match the `Name` of the asset
the game requests (`Images/Inventory_Back.png`,
`Images/UI/Minimap/Default/MinimapFrame.png`, `Images/TownNPCs/Wizard_Default.png`);
the match ignores case and normalizes slashes. PC-only images and UI the phone
draws differently may have no visible effect.

To import a PC resource pack, pick its ZIP (`pack.json`, `icon.png` and
`Content/Images/`) in *Packages → Import package*: the launcher writes the
`manifest.json` with `type: "texture"`, and a `workshop.json` keeps the
identity across updates.

<!-- nav -->

---

<p align="center"><a href="Making-Font-Packs">Making font packs →</a></p>
<!-- /nav -->
