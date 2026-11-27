<!-- crumb --><sub>Reference</sub><!-- /crumb -->

Every public class a mod can use in Bunny Loader, member by member, side by side
with tModLoader. Use the [guides](Making-Mods) to learn how something works and
this reference to look up what exists.

## The classes you build a mod with

Create a class that derives from one of these and Bunny Loader finds it by itself. Click a name to see all its hooks.

### The mod itself

| Class | What you use it for |
|---|---|
| [Mod](API-Systems#mod) | The mod's main class. Every mod needs one. It holds `Load`, `Call` and `HandlePacket`. |
| [ModSystem](API-Systems#modsystem) | Code for the whole mod: world data, recipes, interface layers, world generation. |
| [ModPlayer](API-Players#modplayer) | Data and hooks attached to each player. |
| [ModConfig](API-Interface#modconfig) | Options the player can change in the game. |
| [ModCommand](API-Systems#modcommand) | A chat command. |

### Items

| Class | What you use it for |
|---|---|
| [ModItem](API-Items#moditem) | An item: weapon, tool, armor, accessory, material, potion... |
| [ModPrefix](API-Items#modprefix) | A prefix, such as Legendary. |
| [ModRarity](API-Items#modrarity) | A rarity, with its own color. |

### NPCs and enemies

| Class | What you use it for |
|---|---|
| [ModNPC](API-NPCs#modnpc) | An enemy, a boss or a town NPC. |
| [ModInvasion](API-NPCs#modinvasion) | A wave-based event. Only in Bunny Loader. |
| [ModBossBar](API-NPCs#modbossbar) | The health bar of a boss. |
| [ModBossBarStyle](API-NPCs#modbossbarstyle) | Replaces the whole boss bar display. |
| [ModEmoteBubble](API-NPCs#modemotebubble) | An emote. |

### Projectiles and buffs

| Class | What you use it for |
|---|---|
| [ModProjectile](API-Projectiles#modprojectile) | A projectile: arrow, magic bolt, minion, whip, hook... |
| [ModBuff](API-Players#modbuff) | A buff or debuff. |

### Player

| Class | What you use it for |
|---|---|
| [ModMount](API-Players#modmount) | A mount or minecart. |
| [ModHair](API-Players#modhair) | A hairstyle. |
| [ModResourceOverlay](API-Players#modresourceoverlay) | Draws over the hearts and the mana stars. |

### Blocks and the world

| Class | What you use it for |
|---|---|
| [ModTile](API-Tiles#modtile) | A block or piece of furniture. |
| [ModWall](API-Tiles#modwall) | A wall. |
| [ModBannerTile](API-Tiles#modbannertile) | An enemy banner tile. |
| [ModPylon](API-Tiles#modpylon) | A pylon tile. |
| [ModTileEntity](API-Tiles#modtileentity) | Data and updates attached to a placed tile. |
| [ModTree](API-Tiles#modtree) | A kind of tree. |
| [ModCactus](API-Tiles#modcactus) | A kind of cactus. |
| [ModBiome](API-Tiles#modbiome) | A biome. |
| [ModBiomeConversion](API-Tiles#modbiomeconversion) | A conversion, such as the one the Clentaminator does. |

### Scenery and effects

| Class | What you use it for |
|---|---|
| [ModSceneEffect](API-Tiles#modsceneeffect) | Music and scenery that apply under a condition. |
| [ModSurfaceBackgroundStyle](API-Tiles#modsurfacebackgroundstyle) | A surface background. |
| [ModUndergroundBackgroundStyle](API-Tiles#modundergroundbackgroundstyle) | An underground background. |
| [ModWaterStyle](API-Tiles#modwaterstyle) | A water style. |
| [ModWaterfallStyle](API-Tiles#modwaterfallstyle) | A waterfall style. |
| [ModCloud](API-Tiles#modcloud) | A cloud. |
| [ModDust](API-Tiles#moddust) | A dust particle. |
| [ModGore](API-Tiles#modgore) | A gore piece. |

### Interface and input

| Class | What you use it for |
|---|---|
| [ModMenu](API-Interface#modmenu) | A title menu theme. |
| [ModMapLayer](API-Tiles#modmaplayer) | Draws icons over the map. |
| [ModAchievement](API-Interface#modachievement) | An achievement. |
| [ModKeybind](API-Interface#modkeybind) | An input binding, a touch button on the phone. Not derived: created with `KeybindLoader.RegisterKeybind`. |
| [ModTouchButton](API-Interface#modtouchbutton) | A button on the screen. Only in Bunny Loader. Not derived: created with `TouchButtonLoader.RegisterButton`. |
| [ModTouchJoystick](API-Interface#modtouchjoystick) | A button the player drags to aim. Only in Bunny Loader. Not derived: created with `TouchButtonLoader.RegisterJoystick`. |

### Change what already exists

| Class | What you use it for |
|---|---|
| [GlobalItem](API-Items#globalitem) | Every item, from the game or from any mod. |
| [GlobalNPC](API-NPCs#globalnpc) | Every NPC. |
| [GlobalProjectile](API-Projectiles#globalprojectile) | Every projectile. |
| [GlobalBuff](API-Players#globalbuff) | Every buff. |
| [GlobalTile](API-Tiles#globaltile) | Every tile. |
| [GlobalWall](API-Tiles#globalwall) | Every wall. |
| [GlobalPylon](API-Tiles#globalpylon) | Every pylon. |
| [GlobalBossBar](API-NPCs#globalbossbar) | Every boss bar. |
| [GlobalEmoteBubble](API-NPCs#globalemotebubble) | Every emote. |
| [GlobalBackgroundStyle](API-Other#globalbackgroundstyle) | Every background. |

### Also content, without Mod in the name

| Class | What you use it for |
|---|---|
| [DamageClass](API-Items#damageclass) | A damage class. |
| [ExtraJump](API-Other#extrajump) | An extra jump, like the Cloud in a Bottle. |
| [InfoDisplay](API-Other#infodisplay) | A line of information accessories. |
| [BuilderToggle](API-Other#buildertoggle) | A builder accessory switch. |
| [PlayerDrawLayer](API-Players#playerdrawlayer) | A layer of the player's drawing. |


## How to read the tables

| Column | Meaning |
|---|---|
| **Member** | The signature, with short type names |
| **Kind** | `hook` is a `virtual` you override. Otherwise `method`, `property`, `field`, `event`, `const`, `constructor`, `indexer`, with `static` when it applies |
| **tModLoader** | `same`: same name and parameters, in tModLoader or in the PC game it runs on. `differs`: same name, other signature, which the row shows. **only here**: exists only in Bunny Loader. **not here**: exists in tModLoader, a mod that uses it does not compile here. `XNA` and `ReLogic`: from a library tModLoader also uses, not compared |
| **What it does** | What the member is for. **Phone:** marks a behavior different from the PC |

The game's own members, such as `Item.damage` or `Main.dayTime`, come from the
mobile game and are not listed: only what Bunny Loader adds to those classes is.
The `On_` classes are generated for each game method, as
[Hooks](Hooks) explains.

These pages are generated from the code by `tools/docs/ApiReference`. Descriptions
of members that tModLoader also has come from its documentation (MIT license); the
rest are in `tools/docs/ApiReference/notes.txt`.

The `tModLoader` column looks at signatures only. A member can be `same` and still
act differently on the phone, and an `only here` member can be a wrapper around
something the PC game has under another shape, such as `GameList` for a `List<T>`.

**666 classes, 6053 members:** 4947 the same as tModLoader or the PC game, 151 with a different signature, 629 only here, 326 not here. tModLoader's loaders have 297 more methods that only run hooks: each page counts them under its loader.

## [Items](API-Items)

| Class | Kind | In tModLoader | What it is |
|---|---|---|---|
| [AmmoID](API-Items#ammoid) | static class | yes | Ammo types: the value of `Item.ammo` and `Item.useAmmo`. |
| [AmmoID.Sets](API-Items#ammoidsets) | struct | yes | Tables indexed by ammo. |
| [AmmoID.Sets.LauncherAmmoMatches](API-Items#ammoidsetslauncherammomatches) | class | **no** | Which rocket each launcher fires for a given ammo. |
| [ArmorIDs](API-Items#armorids) | struct | yes | Equipment texture slots: the numbers in `Item.headSlot`, `bodySlot` and `legSlot`. |
| [ArmorIDs.Body](API-Items#armoridsbody) | struct | yes | Body slots. |
| [ArmorIDs.Body.Sets](API-Items#armoridsbodysets) | struct | yes | Tables indexed by body slot. |
| [ArmorIDs.Head](API-Items#armoridshead) | struct | yes | Head slots. |
| [ArmorIDs.Head.Sets](API-Items#armoridsheadsets) | struct | yes | Tables indexed by head slot. |
| [ArmorIDs.Head.Sets.DrawHeadSet](API-Items#armoridsheadsetsdrawheadset) | class | **no** | Whether the player's head shows under a given helmet. |
| [ArmorIDs.Legs](API-Items#armoridslegs) | struct | yes | Leg slots. |
| [ArmorIDs.Legs.Sets](API-Items#armoridslegssets) | struct | yes | Tables indexed by leg slot. |
| [Condition](API-Items#condition) | record | yes | A named check with text, used by recipes and shops. |
| [Conditions](API-Items#conditions) | static class | yes | The game's drop conditions, each as a nested class. |
| [Conditions.BeatAnyMechBoss](API-Items#conditionsbeatanymechboss) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.CorruptKeyCondition](API-Items#conditionscorruptkeycondition) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.CrimsonKeyCondition](API-Items#conditionscrimsonkeycondition) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.DesertKeyCondition](API-Items#conditionsdesertkeycondition) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.DontStarveIsNotUp](API-Items#conditionsdontstarveisnotup) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.DontStarveIsUp](API-Items#conditionsdontstarveisup) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.DownedAllMechBosses](API-Items#conditionsdownedallmechbosses) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.DownedPlantera](API-Items#conditionsdownedplantera) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.DropExtraGel](API-Items#conditionsdropextragel) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.Easymode](API-Items#conditionseasymode) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.EmpressOfLightIsGenuinelyEnraged](API-Items#conditionsempressoflightisgenuinelyenraged) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.EyeOfCthulhuDefeatedAndNoAltarsInWorld](API-Items#conditionseyeofcthulhudefeatedandnoaltarsinworld) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.FirstTimeKillingPlantera](API-Items#conditionsfirsttimekillingplantera) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.FromCertainWaveAndAbove](API-Items#conditionsfromcertainwaveandabove) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.FrostMoonDropGateForTrophies](API-Items#conditionsfrostmoondropgatefortrophies) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.FrostMoonDropGatingChance](API-Items#conditionsfrostmoondropgatingchance) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.FrozenKeyCondition](API-Items#conditionsfrozenkeycondition) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.HallowKeyCondition](API-Items#conditionshallowkeycondition) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.HalloweenGoodieBagDrop](API-Items#conditionshalloweengoodiebagdrop) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.HalloweenWeapons](API-Items#conditionshalloweenweapons) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.IsBloodMoonAndNotFromStatue](API-Items#conditionsisbloodmoonandnotfromstatue) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.IsChristmas](API-Items#conditionsischristmas) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.IsCorruption](API-Items#conditionsiscorruption) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.IsCorruptionAndNotExpert](API-Items#conditionsiscorruptionandnotexpert) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.IsCrimson](API-Items#conditionsiscrimson) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.IsCrimsonAndNotExpert](API-Items#conditionsiscrimsonandnotexpert) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.IsExpert](API-Items#conditionsisexpert) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.IsHardmode](API-Items#conditionsishardmode) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.IsMasterMode](API-Items#conditionsismastermode) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.IsPumpkinMoon](API-Items#conditionsispumpkinmoon) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.IsUsingSpecificAIValues](API-Items#conditionsisusingspecificaivalues) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.JungleKeyCondition](API-Items#conditionsjunglekeycondition) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.LegacyHack_IsABoss](API-Items#conditionslegacyhack_isaboss) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.LegacyHack_IsBossAndExpert](API-Items#conditionslegacyhack_isbossandexpert) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.LegacyHack_IsBossAndNotExpert](API-Items#conditionslegacyhack_isbossandnotexpert) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.LivingFlames](API-Items#conditionslivingflames) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.MechanicalBossesDummyCondition](API-Items#conditionsmechanicalbossesdummycondition) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.MechdusaKill](API-Items#conditionsmechdusakill) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.MissingTwin](API-Items#conditionsmissingtwin) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.NamedNPC](API-Items#conditionsnamednpc) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.NeverTrue](API-Items#conditionsnevertrue) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.NotDropExtraGel](API-Items#conditionsnotdropextragel) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.NotExpert](API-Items#conditionsnotexpert) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.NotFromStatue](API-Items#conditionsnotfromstatue) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.NotMasterMode](API-Items#conditionsnotmastermode) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.NotRemixSeed](API-Items#conditionsnotremixseed) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.NotRemixSeedEasymode](API-Items#conditionsnotremixseedeasymode) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.NotRemixSeedHardmode](API-Items#conditionsnotremixseedhardmode) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.PirateMap](API-Items#conditionspiratemap) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.PlayerNeedsHealing](API-Items#conditionsplayerneedshealing) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.PumpkinMoonDropGateForTrophies](API-Items#conditionspumpkinmoondropgatefortrophies) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.PumpkinMoonDropGatingChance](API-Items#conditionspumpkinmoondropgatingchance) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.RedHatSkeletron](API-Items#conditionsredhatskeletron) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.RemixSeed](API-Items#conditionsremixseed) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.RemixSeedEasymode](API-Items#conditionsremixseedeasymode) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.RemixSeedHardmode](API-Items#conditionsremixseedhardmode) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.SkyblockIsNotUp](API-Items#conditionsskyblockisnotup) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.SkyblockIsUp](API-Items#conditionsskyblockisup) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.SkyblockIsUpNoSickle](API-Items#conditionsskyblockisupnosickle) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.SoulOfLight](API-Items#conditionssouloflight) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.SoulOfNight](API-Items#conditionssoulofnight) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.TenthAnniversaryIsNotUp](API-Items#conditionstenthanniversaryisnotup) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.TenthAnniversaryIsUp](API-Items#conditionstenthanniversaryisup) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.WindyEnoughForKiteDrops](API-Items#conditionswindyenoughforkitedrops) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.XmasPresentDrop](API-Items#conditionsxmaspresentdrop) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.YoyoCascade](API-Items#conditionsyoyocascade) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.YoyosAmarok](API-Items#conditionsyoyosamarok) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.YoyosHelFire](API-Items#conditionsyoyoshelfire) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.YoyosKraken](API-Items#conditionsyoyoskraken) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [Conditions.YoyosYelets](API-Items#conditionsyoyosyelets) | class | yes | A condition from the game for `ItemDropRule.ByCondition`. |
| [DamageClass](API-Items#damageclass) | abstract class | yes | `DamageClass` is used to determine the application of item effects, damage/stat scaling, and class bonuses. |
| [DamageClassData](API-Items#damageclassdata) | class | yes | The stats a player keeps per damage class: damage, crit, knockback, attack speed, armor penetration. |
| [DamageClassLoader](API-Items#damageclassloader) | static class | yes | Registers damage classes and reads their stats. |
| [DrawableTooltipLine](API-Items#drawabletooltipline) | class | yes | This class serves as a way to store information about a line that will be drawn of tooltip for an item. |
| [EquipLoader](API-Items#equiploader) | static class | yes | This serves as a central place to store equipment slots and their corresponding textures. |
| [GlobalItem](API-Items#globalitem) | abstract class | yes | This class allows you to modify and use hooks for all items, both vanilla and modded. |
| [Item](API-Items#item) | struct | yes | What Bunny Loader adds to the game's item. |
| [Item.NewItemModifier](API-Items#itemnewitemmodifier) | struct | **no** | Options for how a new item is created in the world, as the phone's `Item.NewItem` expects them. |
| [ItemCreationContext](API-Items#itemcreationcontext) | abstract class | yes | Why an item was created. |
| [ItemDefinition](API-Items#itemdefinition) | class | yes | ItemDefinition represents an Item identity. |
| [ItemDropAttemptResult](API-Items#itemdropattemptresult) | struct | yes | The outcome of one attempt to run a drop rule. |
| [ItemDropAttemptResultState](API-Items#itemdropattemptresultstate) | enum | yes | How a drop attempt ended. |
| [ItemDropDatabase](API-Items#itemdropdatabase) | struct | yes | The game's table of rules for each NPC and bag. |
| [ItemDropResolver](API-Items#itemdropresolver) | struct | yes | Runs the rules when something dies or a bag opens. |
| [ItemDropRule](API-Items#itemdroprule) | static class | yes | Shortcuts that build the common rules, such as `ItemDropRule.Common(type, 3)`. |
| [ItemDropRuleResolveAction](API-Items#itemdropruleresolveaction) | delegate | yes | The method a rule chain uses to run the next rule. |
| [ItemDropWithConditionRule](API-Items#itemdropwithconditionrule) | class | yes | A `CommonDrop` that also needs a condition. |
| [ItemHoldStyleID](API-Items#itemholdstyleid) | struct | yes | Values of `Item.holdStyle`. |
| [ItemID](API-Items#itemid) | struct | yes | Item types. |
| [ItemID.Sets](API-Items#itemidsets) | struct | yes | Tables indexed by item type. |
| [ItemID.Sets.SandgunAmmoInfo](API-Items#itemidsetssandgunammoinfo) | class | yes | Used in `SandgunAmmoProjectileData`. |
| [ItemIO](API-Items#itemio) | static class | yes | Writes and reads items: `Save` and `Load` for a `TagCompound`, `Send` and `Receive` for packets. |
| [ItemLoader](API-Items#itemloader) | static class | yes | This serves as the central class from which item-related functions are carried out. |
| [ItemLoot](API-Items#itemloot) | struct | yes | Provides access to `ItemDropDatabase`'s methods specific to this item type. |
| [ItemRarityID](API-Items#itemrarityid) | static class | yes | Enumerates the values used with Item.rare |
| [ItemSlot](API-Items#itemslot) | struct | yes |  |
| [ItemSlot.Context](API-Items#itemslotcontext) | struct | yes |  |
| [ItemUseStyleID](API-Items#itemusestyleid) | struct | yes | Values of `Item.useStyle`. |
| [ModItem](API-Items#moditem) | abstract class | yes | This class serves as a place for you to place all your properties and hooks for each item. |
| [ModPrefix](API-Items#modprefix) | abstract class | yes | Represents a modded prefix (or modifier). |
| [ModRarity](API-Items#modrarity) | abstract class | yes | A rarity of your own: its color and where it sits in the order. |
| [PrefixID](API-Items#prefixid) | struct | yes | The game's prefixes. |
| [PrefixLoader](API-Items#prefixloader) | static class | yes | Finds mod prefixes and runs their hooks. |
| [RarityLoader](API-Items#rarityloader) | static class | yes | Finds mod rarities. |
| [Recipe](API-Items#recipe) | struct | yes | A Recipe is a collection of ingredients, tiles, and a resulting Item. |
| [Recipe.IngredientQuantityRules](API-Items#recipeingredientquantityrules) | static class | yes | Reduces how many ingredients a recipe consumes, for `AddConsumeIngredientCallback`. |
| [RecipeException](API-Items#recipeexception) | class | yes | Thrown when a recipe is built wrongly, such as an ingredient added twice. |
| [RecipeGroup](API-Items#recipegroup) | struct | yes | An ingredient that accepts any item in the group, such as any wood. |
| [RecipeItemCreationContext](API-Items#recipeitemcreationcontext) | class | yes | The items used and the recipe, passed to `OnCreated` when an item is crafted. |
| [RecipeLoader](API-Items#recipeloader) | static class | yes | This is where all Recipe hooks are gathered and called. |
| [StatModifier](API-Items#statmodifier) | struct | yes | A stat change made of an additive part, a multiplier and flat amounts, as in `player.GetDamage(DamageClass.Melee) += 0.1f`. |
| [TooltipLine](API-Items#tooltipline) | class | yes | This class serves as a way to store information about a line of tooltip for an item. |

## [NPCs](API-NPCs)

| Class | Kind | In tModLoader | What it is |
|---|---|---|---|
| [AbstractNPCShop](API-NPCs#abstractnpcshop) | abstract class | yes | A shop of any shape. |
| [AbstractNPCShop.Entry](API-NPCs#abstractnpcshopentry) | class | yes | One line of a shop: the item and its conditions. |
| [AutoloadBossHead](API-NPCs#autoloadbosshead) | class | yes | This attribute annotates a `ModNPC` class to indicate that the game should autoload the boss head texture found at `BossHeadTexture`. |
| [AutoloadHead](API-NPCs#autoloadhead) | class | yes | This attribute annotates a `ModNPC` class to indicate that the game should autoload the head texture found at `HeadTexture`. |
| [BestiaryEntry](API-NPCs#bestiaryentry) | struct | yes | An NPC's page in the bestiary. |
| [BestiaryInfoList](API-NPCs#bestiaryinfolist) | struct | **no** | The list behind `BestiaryEntry.Info`, with `Add` and `AddRange`. |
| [BossBarDrawParams](API-NPCs#bossbardrawparams) | struct | yes | Holds data required for boss bar drawing. |
| [BossBarLoader](API-NPCs#bossbarloader) | static class | yes | Runs the hooks of mod boss bars. |
| [EmoteBubble](API-NPCs#emotebubble) | struct | yes | The emote bubble above a player or NPC. |
| [EmoteBubbleLoader](API-NPCs#emotebubbleloader) | static class | yes | Registers emotes and runs their hooks. |
| [EmoteID](API-NPCs#emoteid) | static class | yes | Emote types, and the categories of the emote menu in `EmoteID.Category`. |
| [EmoteID.Category](API-NPCs#emoteidcategory) | static class | yes | This class is added by TML for easily adding mod emotes to a specific category. |
| [GlobalBossBar](API-NPCs#globalbossbar) | abstract class | yes | A class that is used to modify existing boss health bars. |
| [GlobalEmoteBubble](API-NPCs#globalemotebubble) | abstract class | yes | Changes emote bubbles of the game and of every mod. |
| [GlobalNPC](API-NPCs#globalnpc) | abstract class | yes | This class allows you to modify and use hooks for all NPCs, both vanilla and modded. |
| [IItemDropRule](API-NPCs#iitemdroprule) | interface | yes | A drop rule. |
| [IItemDropRuleChainAttempt](API-NPCs#iitemdroprulechainattempt) | interface | yes | A rule chained to another, run only if the first one meets its test. |
| [IItemDropRuleCondition](API-NPCs#iitemdroprulecondition) | interface | yes | A condition for a drop rule. |
| [ITownNPCProfile](API-NPCs#itownnpcprofile) | interface | yes | Chooses a town NPC's texture, head, name and variant. |
| [InvasionEnemy](API-NPCs#invasionenemy) | record | **no** | An enemy of an invasion wave: its NPC type, how often it spawns and the points it gives. |
| [InvasionLoader](API-NPCs#invasionloader) | static class | **no** | Runs invasions: `Start`, `Stop`, `AddPoints`, and reads the wave and progress. |
| [InvasionWave](API-NPCs#invasionwave) | record | **no** | One wave of an invasion: the points to clear it and its enemies. |
| [ModBossBar](API-NPCs#modbossbar) | abstract class | yes | A class that is used to create custom boss health bars for modded and vanilla NPCs. |
| [ModBossBarStyle](API-NPCs#modbossbarstyle) | abstract class | yes | A class that is used to swap out the entire boss bar display system with your own implementation |
| [ModEmoteBubble](API-NPCs#modemotebubble) | abstract class | yes | Represents an emote. |
| [ModInvasion](API-NPCs#modinvasion) | abstract class | **no** | A wave-based event that uses the game's progress bar. |
| [ModNPC](API-NPCs#modnpc) | abstract class | yes | This class serves as a place for you to place all your properties and hooks for each NPC. |
| [NPC](API-NPCs#npc) | struct | yes | What Bunny Loader adds to the game's NPC. |
| [NPC.HitInfo](API-NPCs#npchitinfo) | struct | yes | Represents a finalized damage calculation for damage about to be applied to an NPC. |
| [NPC.HitModifiers](API-NPCs#npchitmodifiers) | struct | yes | Represents a damage calculation in the process of being calculated for damage to be applied to an NPC. |
| [NPC.Spawner](API-NPCs#npcspawner) | struct | yes | Spawns a boss or event the way the game does, through the phone's `NPC.Spawner`. |
| [NPCAIStyleID](API-NPCs#npcaistyleid) | class | yes | Values of `NPC.aiStyle`. |
| [NPCDefinition](API-NPCs#npcdefinition) | class | yes | NPCDefinition represents an NPC identity. |
| [NPCHappiness](API-NPCs#npchappiness) | struct | yes | This struct provides access to an NPC type's NPC & Biome relationships. |
| [NPCHeadLoader](API-NPCs#npcheadloader) | static class | yes | This class serves as a central place from which NPC head slots are stored and NPC head textures are assigned. |
| [NPCID](API-NPCs#npcid) | struct | yes | NPC types. |
| [NPCID.BestiaryDrawOffsets](API-NPCs#npcidbestiarydrawoffsets) | class | **no** | `NPCID.Sets.NPCBestiaryDrawOffset`: how an NPC is drawn in the bestiary. |
| [NPCID.PortraitOffsetTable](API-NPCs#npcidportraitoffsettable) | class | **no** | `NPCID.Sets.NPCPortraitsCloseUpOffsets`: the position of a portrait in chat. |
| [NPCID.PortraitTable](API-NPCs#npcidportraittable) | class | **no** | `NPCID.Sets.NPCPortraits`: the portrait shown in chat, per NPC. |
| [NPCID.Sets](API-NPCs#npcidsets) | static class | yes | Tables indexed by NPC type. |
| [NPCID.Sets.NPCBestiaryDrawModifiers](API-NPCs#npcidsetsnpcbestiarydrawmodifiers) | struct | yes | How to draw an NPC in the bestiary: position, velocity, scale, frame. |
| [NPCInteraction](API-NPCs#npcinteraction) | abstract class | yes | A button of a town NPC's chat. |
| [NPCInteractionDatabase](API-NPCs#npcinteractiondatabase) | class | yes | This holds and registers the `NPCInteractionList` data for each NPC. |
| [NPCInteractionDatabase.DedicatedButton](API-NPCs#npcinteractiondatabasededicatedbutton) | class | **no** | A chat button with a fixed place: Close, Happiness, Housing. |
| [NPCInteractionList](API-NPCs#npcinteractionlist) | class | yes | Allows for `NPCInteraction` chat buttons to be assigned to an NPC. |
| [NPCInteractionList.Entry](API-NPCs#npcinteractionlistentry) | class | yes | This contains the NPCInteraction as well as if the interaction is enabled. |
| [NPCInteractions](API-NPCs#npcinteractions) | static class | yes | Ready-made chat buttons. |
| [NPCInteractions.Actions](API-NPCs#npcinteractionsactions) | static class | yes | The game's chat buttons as `NPCInteraction` objects. |
| [NPCInteractions.Actions.CloseChat](API-NPCs#npcinteractionsactionsclosechat) | class | yes | The Close button. |
| [NPCInteractions.Actions.GuideReverseCrafting](API-NPCs#npcinteractionsactionsguidereversecrafting) | class | yes | The Guide's crafting button. |
| [NPCInteractions.Actions.GuideTip](API-NPCs#npcinteractionsactionsguidetip) | class | yes | The Guide's help button. |
| [NPCInteractions.Actions.OpenShop](API-NPCs#npcinteractionsactionsopenshop) | class | yes | A button that opens a shop by name. |
| [NPCInteractions.Actions.VanillaOption](API-NPCs#npcinteractionsactionsvanillaoption) | abstract class | **no** | One of the two buttons the game gives an NPC. |
| [NPCLoader](API-NPCs#npcloader) | static class | yes | This serves as the central class from which NPC-related functions are carried out. |
| [NPCLoot](API-NPCs#npcloot) | struct | yes | Provides access to `ItemDropDatabase`'s methods specific to this NPC type. |
| [NPCShop](API-NPCs#npcshop) | class | yes | A town NPC's shop: `new NPCShop(Type).Add<MyItem>().Register()`. |
| [NPCShop.Entry](API-NPCs#npcshopentry) | class | yes | One line of an `NPCShop`. |
| [NPCShopDatabase](API-NPCs#npcshopdatabase) | static class | yes | Every shop by name. |
| [NPCSpawnInfo](API-NPCs#npcspawninfo) | struct | **no** | Where and how an NPC would spawn, passed to `SpawnChance`. |
| [Profiles](API-NPCs#profiles) | class | yes | Ready-made `ITownNPCProfile` classes. |
| [Profiles.DefaultNPCProfile](API-NPCs#profilesdefaultnpcprofile) | class | yes | Class that is some-what identical to that allows for modded texture usage. |
| [Profiles.StackedNPCProfile](API-NPCs#profilesstackednpcprofile) | class | yes | A profile that picks from others, usually normal and shimmered. |
| [SpawnCondition](API-NPCs#spawncondition) | class | yes | This serves as a central class to help modders spawn their NPCs. |

## [Projectiles](API-Projectiles)

| Class | Kind | In tModLoader | What it is |
|---|---|---|---|
| [GlobalProjectile](API-Projectiles#globalprojectile) | abstract class | yes | This class allows you to modify and use hooks for all projectiles, both vanilla and modded. |
| [ModProjectile](API-Projectiles#modprojectile) | abstract class | yes | This class serves as a place for you to place all your properties and hooks for each projectile. |
| [Projectile](API-Projectiles#projectile) | struct | yes | What Bunny Loader adds to the game's projectile. |
| [ProjectileDefinition](API-Projectiles#projectiledefinition) | class | yes | ProjectileDefinition represents a Projectile identity. |
| [ProjectileID](API-Projectiles#projectileid) | struct | yes | Projectile types. |
| [ProjectileID.Sets](API-Projectiles#projectileidsets) | static class | yes | Tables indexed by projectile type. |
| [ProjectileID.Sets.FallingBlockTileItemInfo](API-Projectiles#projectileidsetsfallingblocktileiteminfo) | class | yes | Used in `FallingBlockTileItem`. |
| [ProjectileLoader](API-Projectiles#projectileloader) | static class | yes | This serves as the central class from which projectile-related functions are carried out. |

## [Players, buffs, hair and mounts](API-Players)

| Class | Kind | In tModLoader | What it is |
|---|---|---|---|
| [BuffLoader](API-Players#buffloader) | static class | yes | This serves as the central class from which buff-related functions are supported and carried out. |
| [EquipTexture](API-Players#equiptexture) | class | yes | This serves as a place for you to program behaviors of equipment textures. |
| [Gender](API-Players#gender) | enum | yes | The gender a mod hair picks when the player randomizes. |
| [GlobalBuff](API-Players#globalbuff) | abstract class | yes | This class allows you to modify the behavior of any buff in the game. |
| [HairLoader](API-Players#hairloader) | static class | yes | Registers mod hairs. |
| [ModAccessorySlot](API-Players#modaccessoryslot) | abstract class | yes | A ModAccessorySlot instance represents a net new accessory slot instance. |
| [ModAccessorySlotPlayer](API-Players#modaccessoryslotplayer) | class | yes |  |
| [ModBuff](API-Players#modbuff) | abstract class | yes | This class serves as a place for you to define a new buff and how that buff behaves. |
| [ModHair](API-Players#modhair) | abstract class | yes | This class allows you to define custom hair styles for a player, controlling the associated gender and unlock conditions. |
| [ModMount](API-Players#modmount) | abstract class | yes | This class serves as a place for you to place all your properties and hooks for each mount. |
| [ModPlayer](API-Players#modplayer) | abstract class | yes | A ModPlayer instance represents an extension of a Player instance. |
| [ModResourceOverlay](API-Players#modresourceoverlay) | abstract class | yes | This class serves as a place for you to customize how the vanilla resource displays (Classic, Fancy and Bars) are drawn. |
| [Mount](API-Players#mount) | struct | yes | What Bunny Loader adds to the game's mount. |
| [Mount.MountData](API-Players#mountmountdata) | struct | yes | What Bunny Loader adds to a mount's data. |
| [Mount.MountDelegatesData](API-Players#mountmountdelegatesdata) | struct | yes | Replaceable methods of a mount, such as `MinecartDust`. |
| [MountLoader](API-Players#mountloader) | static class | yes | This serves as the central place from which mounts are stored and mount-related functions are carried out. |
| [MountTextureType](API-Players#mounttexturetype) | enum | yes | This is an enum of all possible types of extra mount textures for custom mounts. |
| [Player](API-Players#player) | struct | yes | What Bunny Loader adds to the game's player. |
| [Player.HurtInfo](API-Players#playerhurtinfo) | struct | yes | Represents a finalized damage calculation for damage about to be applied to a Player. |
| [Player.HurtModifiers](API-Players#playerhurtmodifiers) | struct | yes | Represents a damage calculation in the process of being calculated for damage to be applied to a Player. |
| [PlayerDrawLayer](API-Players#playerdrawlayer) | abstract class | yes | This class represents a DrawLayer for the player. |
| [PlayerDrawLayer.AfterParent](API-Players#playerdrawlayerafterparent) | class | yes | Places this layer immediately after (over) the provided parent layer. |
| [PlayerDrawLayer.BeforeParent](API-Players#playerdrawlayerbeforeparent) | class | yes | Places this layer immediately before (under) the provided parent layer. |
| [PlayerDrawLayer.Between](API-Players#playerdrawlayerbetween) | class | yes | Places this layer between the two provided layers. |
| [PlayerDrawLayer.Multiple](API-Players#playerdrawlayermultiple) | class | yes | Places this layer into multiple `Position`s. |
| [PlayerDrawLayer.Position](API-Players#playerdrawlayerposition) | abstract class | yes | A PlayerDrawLayer's position in the player rendering draw order. |
| [PlayerDrawLayer.Transformation](API-Players#playerdrawlayertransformation) | abstract class | yes | A change applied to every layer in a group, as `PlayerDrawLayer` positions it. |
| [PlayerDrawLayerLoader](API-Players#playerdrawlayerloader) | static class | yes | Orders the layers and draws them. |
| [PlayerDrawLayerSlot](API-Players#playerdrawlayerslot) | class | yes | A layer that stands for a slot where another is drawn. |
| [PlayerDrawLayers](API-Players#playerdrawlayers) | struct | yes | The game's layers by name, as `PlayerDrawLayers.Head`, to position yours against. |
| [PlayerDrawSet](API-Players#playerdrawset) | struct | yes | Contains all the parameters defining how a particular player will be rendered in the current lighting, copied from the `drawPlayer`. |
| [PlayerEyeHelper](API-Players#playereyehelper) | struct | yes | The blink state of the player's eyes. |
| [PlayerLoader](API-Players#playerloader) | static class | yes | This is where all ModPlayer hooks are gathered and called. |
| [PlayerStatsSnapshot](API-Players#playerstatssnapshot) | struct | yes | The player's life and mana at the moment the resource bars are drawn. |
| [ResourceOverlayDrawContext](API-Players#resourceoverlaydrawcontext) | struct | yes | What a `ModResourceOverlay` is drawing now: texture, position, color. |
| [ResourceOverlayLoader](API-Players#resourceoverlayloader) | static class | yes | Runs the hooks of mod resource overlays. |

## [Tiles, walls and world content](API-Tiles)

| Class | Kind | In tModLoader | What it is |
|---|---|---|---|
| [BackgroundColorAttribute](API-Tiles#backgroundcolorattribute) | class | yes | Specifies a background color to be used for the property, field, or class in the ModConfig UI. |
| [BackgroundTextureLoader](API-Tiles#backgroundtextureloader) | static class | yes | This is the class that keeps track of all modded background textures and their slots/IDs. |
| [BiomeConversionLoader](API-Tiles#biomeconversionloader) | static class | yes | Registers conversion types and runs the conversions of tiles and walls. |
| [BiomeLoader](API-Tiles#biomeloader) | static class | yes | Runs the hooks of mod biomes. |
| [Chest](API-Tiles#chest) | struct | yes | What Bunny Loader adds to the game's chest. |
| [CloudInABottleJump](API-Tiles#cloudinabottlejump) | class | yes | One of the game's extra jumps, as an `ExtraJump` you can position against or read from `Player.GetJumpState`. |
| [CloudLoader](API-Tiles#cloudloader) | static class | yes | Registers mod clouds. |
| [ContentBoolTable](API-Tiles#contentbooltable) | class | **no** | A yes-or-no table by content type. |
| [ContentIntTable](API-Tiles#contentinttable) | class | **no** | A number table by content type. |
| [ContentTable](API-Tiles#contenttable) | class | **no** | A table by content type that holds objects. |
| [DustID](API-Tiles#dustid) | static class | yes | The game's dust types. |
| [DustLoader](API-Tiles#dustloader) | static class | yes | Registers mod dusts. |
| [FlexibleTileWand](API-Tiles#flexibletilewand) | struct | yes | Lets an item place several tile styles, as the Rubble Maker does. |
| [GlobalPylon](API-Tiles#globalpylon) | abstract class | yes | Global Type that exists for pylons that allows for modification of teleportation steps, map drawing, and other functionality for any pylon that exists, whether it be vanilla or modded. |
| [GlobalTile](API-Tiles#globaltile) | abstract class | yes | This class allows you to modify the behavior of any tile in the game, both vanilla and modded. |
| [GlobalWall](API-Tiles#globalwall) | abstract class | yes | This class allows you to modify the behavior of any wall in the game (although admittedly walls don't have much behavior). |
| [Gore](API-Tiles#gore) | struct | yes | What Bunny Loader adds to the game's gore. |
| [GoreLoader](API-Tiles#goreloader) | static class | yes | Registers mod gores. |
| [MapLayerLoader](API-Tiles#maplayerloader) | static class | yes | Runs the mod map layers. |
| [ModBannerTile](API-Tiles#modbannertile) | abstract class | yes | Extension to that streamlines the process of creating an enemy banner tile. |
| [ModBiome](API-Tiles#modbiome) | abstract class | yes | This class represents a biome added by a mod. |
| [ModBiomeBestiaryInfoElement](API-Tiles#modbiomebestiaryinfoelement) | struct | yes | The icon and name of a mod biome in a bestiary page. |
| [ModBiomeConversion](API-Tiles#modbiomeconversion) | abstract class | yes | This class allows you to define a modded conversion to work with `Convert` and `RegisterConversion` / `RegisterConversion` For the moment, this class does not provide any functional hooks, but it can still be used by mods in combination with the aforementioned hooks to create custom conversion behavior |
| [ModBlockType](API-Tiles#modblocktype) | abstract class | yes | This is the superclass for ModTile and ModWall, combining common code |
| [ModCactus](API-Tiles#modcactus) | abstract class | yes | This class represents a type of modded cactus. |
| [ModCloud](API-Tiles#modcloud) | abstract class | yes | This class allows you to customize the behavior of a custom cloud. |
| [ModDust](API-Tiles#moddust) | abstract class | yes | This class represents a type of dust that is added by a mod. |
| [ModGore](API-Tiles#modgore) | abstract class | yes | This class allows you to customize the behavior of a custom gore. |
| [ModMapLayer](API-Tiles#modmaplayer) | abstract class | yes | This class is used to facilitate easily drawing icons and other things over the map. |
| [ModMapLayer.After](API-Tiles#modmaplayerafter) | class | yes | Draws a map layer after another one. |
| [ModMapLayer.Before](API-Tiles#modmaplayerbefore) | class | yes | Draws a map layer before another one. |
| [ModMapLayer.Position](API-Tiles#modmaplayerposition) | abstract class | yes | Where a map layer goes in the draw order. |
| [ModPylon](API-Tiles#modpylon) | abstract class | yes | Extension to that streamlines the process of creating a modded Pylon. |
| [ModSceneEffect](API-Tiles#modsceneeffect) | abstract class | yes | ModSceneEffect is an abstract class that your classes can derive from. |
| [ModSubworld](API-Tiles#modsubworld) | abstract class | **no** | A dimension: a separate world the player travels to, with its own size, generation and save file. |
| [ModSurfaceBackgroundStyle](API-Tiles#modsurfacebackgroundstyle) | abstract class | yes | Each background style determines in its own way how exactly the background is drawn. |
| [ModTile](API-Tiles#modtile) | abstract class | yes | This class represents a type of tile that can be added by a mod. |
| [ModTileEntity](API-Tiles#modtileentity) | abstract class | yes | Tile Entities are Entities tightly coupled with tiles, allowing the possibility of tiles to exhibit cool behavior. |
| [ModTree](API-Tiles#modtree) | abstract class | yes | This class represents a type of modded tree. |
| [ModUndergroundBackgroundStyle](API-Tiles#modundergroundbackgroundstyle) | abstract class | yes | Each background style determines in its own way how exactly the background is drawn. |
| [ModWall](API-Tiles#modwall) | abstract class | yes | This class represents a type of wall that can be added by a mod. |
| [ModWaterStyle](API-Tiles#modwaterstyle) | abstract class | yes | Represents a style of water that gets drawn, based on factors such as the background. |
| [ModWaterfallStyle](API-Tiles#modwaterfallstyle) | abstract class | yes | Represents a style of waterfalls that gets drawn. |
| [PlantLoader](API-Tiles#plantloader) | static class | yes | Finds which tree, palm tree or cactus of a mod grows on a ground. |
| [PressurePlateHelper](API-Tiles#pressureplatehelper) | struct | yes | Tells which pressure plates are being stepped on. |
| [PylonLoader](API-Tiles#pylonloader) | static class | yes | Runs the hooks of `GlobalPylon` and of mod pylons. |
| [SceneEffectLoader](API-Tiles#sceneeffectloader) | static class | yes | This serves as the central class from which SceneEffect functions are supported and carried out. |
| [SceneEffectLoader.SceneEffectInstance](API-Tiles#sceneeffectloadersceneeffectinstance) | class | yes | The scene the player is in now: music, water, backgrounds, each with a priority. |
| [SceneEffectLoader.SceneEffectInstance.PrioritizedPair](API-Tiles#sceneeffectloadersceneeffectinstanceprioritizedpair) | struct | yes | A value and the priority that chose it. |
| [SceneEffectPriority](API-Tiles#sceneeffectpriority) | enum | yes | This enum dictates from low to high which SceneEffect selections take priority. |
| [SubworldLoader](API-Tiles#subworldloader) | static class | **no** | Travels between the main world and the dimensions: `Enter`, `Exit`, `Current`. |
| [TEModdedPylon](API-Tiles#temoddedpylon) | abstract class | yes | This is a TML provided Tile Entity that acts extremely similar to vanilla's pylon TEs by default. |
| [TeleportPylonInfo](API-Tiles#teleportpyloninfo) | struct | yes | A pylon in the world: its position and type. |
| [Tile](API-Tiles#tile) | struct | yes | A data structure used for accessing information about tiles, walls, wires, and liquids at a single position in the world. |
| [TileData](API-Tiles#tiledata) | struct | **no** | The tile data of the world. |
| [TileDefinition](API-Tiles#tiledefinition) | class | yes | TileDefinition represents a Tile identity. |
| [TileDrawing](API-Tiles#tiledrawing) | struct | yes | What Bunny Loader adds to the game's tile drawing. |
| [TileEntity](API-Tiles#tileentity) | struct | yes | A tile with its own data. |
| [TileID](API-Tiles#tileid) | struct | yes | Tile types. |
| [TileID.Sets](API-Tiles#tileidsets) | static class | yes | Tables indexed by tile type. |
| [TileID.Sets.FallingBlockProjectileInfo](API-Tiles#tileidsetsfallingblockprojectileinfo) | class | yes | Used in `FallingBlockProjectile`. |
| [TileLoader](API-Tiles#tileloader) | static class | yes | This serves as the central class from which tile-related functions are supported and carried out. |
| [TileObjectData](API-Tiles#tileobjectdata) | struct | yes | The layout of a multi-tile object: size, anchors, styles. |
| [TileRestingInfo](API-Tiles#tilerestinginfo) | struct | yes | Holds data required for offsetting an entity when it rests on a tile (sitting/sleeping). |
| [WallLoader](API-Tiles#wallloader) | static class | yes | This serves as the central class from which wall-related functions are supported and carried out. |
| [WaterFallStylesLoader](API-Tiles#waterfallstylesloader) | static class | yes | Registers mod waterfall styles. |
| [WaterStylesLoader](API-Tiles#waterstylesloader) | static class | yes | Registers mod water styles. |
| [WorldGen](API-Tiles#worldgen) | struct | yes | What Bunny Loader adds to the game's world generation. |
| [WorldGenLegacyMethod](API-Tiles#worldgenlegacymethod) | delegate | yes | The body of a `PassLegacy`. |

## [Mods, systems and network](API-Systems)

| Class | Kind | In tModLoader | What it is |
|---|---|---|---|
| [Asset](API-Systems#asset) | class | **no** | A texture, sound or effect that may still be loading. |
| [AssetArray](API-Systems#assetarray) | struct | **no** | A game table of assets, such as `TextureAssets.Item`. |
| [AssetRequestMode](API-Systems#assetrequestmode) | enum | **no** | Whether a request loads in the background or now. |
| [AssetRequestModes](API-Systems#assetrequestmodes) | static class | **no** |  |
| [AssetState](API-Systems#assetstate) | enum | **no** | Where an asset is in its loading. |
| [AutoloadAttribute](API-Systems#autoloadattribute) | class | yes | Allows for customizing if the annotated Type should be automatically loaded. |
| [AutoloadEquip](API-Systems#autoloadequip) | class | yes | This attribute annotates a `ModItem` class to indicate that the game should autoload the specified equipment texture or textures and assign it to this item. |
| [BinaryIO](API-Systems#binaryio) | static class | yes | Reads and writes colors, vectors, items and compact numbers in a packet. |
| [BitReader](API-Systems#bitreader) | class | yes | Reads back what a `BitWriter` wrote. |
| [BitWriter](API-Systems#bitwriter) | class | yes | Packs many `bool` into a few bytes. |
| [CommandCaller](API-Systems#commandcaller) | interface | yes | Who ran a chat command: the player and where to reply. |
| [CommandType](API-Systems#commandtype) | enum | yes | A flag enum representing context where this command operates. |
| [ILoadable](API-Systems#iloadable) | interface | yes | Works with `AddContent` to provide Load and Unload callbacks. |
| [ILocalizedModType](API-Systems#ilocalizedmodtype) | interface | yes | Content with a place in the localization files. |
| [ILocalizedModTypeExtensions](API-Systems#ilocalizedmodtypeextensions) | static class | yes | Finds the key and the text of a content's localization. |
| [Lang](API-Systems#lang) | struct | yes | What Bunny Loader adds to the game's language tables. |
| [Language](API-Systems#language) | static class | yes | Contains methods to access or retrieve localization values. |
| [LocalizedText](API-Systems#localizedtext) | struct | yes | Contains the localization value corresponding to a key for the current game language. |
| [Mod](API-Systems#mod) | abstract class | yes | Mod is an abstract class that you will override. |
| [ModCommand](API-Systems#modcommand) | abstract class | yes | This class represents a chat or console command. |
| [ModContent](API-Systems#modcontent) | static class | yes | Manages content added by mods. |
| [ModLoader](API-Systems#modloader) | static class | yes | This serves as the central class which loads mods. |
| [ModPacket](API-Systems#modpacket) | class | yes | Used to send data between the server and client. |
| [ModSystem](API-Systems#modsystem) | abstract class | yes | ModSystem is an abstract class that your classes can derive from. |
| [ModTexturedType](API-Systems#modtexturedtype) | abstract class | yes | The base type for most modded things with textures. |
| [ModType](API-Systems#modtype) | abstract class | yes | The base type for most modded things. |
| [ModTypeLookup](API-Systems#modtypelookup) | static class | yes | Enables content instances to register with `Register` towards retrieval via and similar methods. |
| [NetworkText](API-Systems#networktext) | struct | yes | Text sent over the network, translated on each client. |
| [SystemLoader](API-Systems#systemloader) | static class | yes | This is where all `ModSystem` hooks are gathered and called. |
| [TagCompound](API-Systems#tagcompound) | class | yes | Tag compounds contained named values, serializable as per the NBT spec: NBT spec wiki page All primitive data types are supported as well as byte[], int[] and Lists of other supported data types Lists of Lists are internally stored as IList<IList> Modification of lists stored in a TagCompound will only work if there were no type conversions involved and is not advised bool is supported using TagConverter, serialized as a byte. |
| [TagIO](API-Systems#tagio) | static class | yes | Writes and reads a `TagCompound` in binary. |
| [TagSerializable](API-Systems#tagserializable) | interface | yes | An object that saves itself to a `TagCompound`. |
| [UsageException](API-Systems#usageexception) | class | yes | Throw it in a command to show the player how to use the command. |

## [Interface, input and config](API-Interface)

| Class | Kind | In tModLoader | What it is |
|---|---|---|---|
| [AchievementLoader](API-Interface#achievementloader) | static class | **no** | Registers mod achievements. |
| [AchievementsHelper](API-Interface#achievementshelper) | struct | yes | Reports achievement progress. |
| [ArmorShaderData](API-Interface#armorshaderdata) | struct | yes | A shader for a dye. |
| [ArmorShaderDataSet](API-Interface#armorshaderdataset) | struct | yes | `GameShaders.Armor`: binds a dye item to its shader. |
| [Color](API-Interface#color) | struct | **no** | What Bunny Loader adds to the color. |
| [ColorConverter](API-Interface#colorconverter) | class | **no** |  |
| [ColorHSLSliderAttribute](API-Interface#colorhslsliderattribute) | class | yes | Add this attribute to a Color item and the UI will present a Hue, Saturation, and Lightness sliders rather than Red, Green, and Blue sliders. |
| [ColorNoAlphaAttribute](API-Interface#colornoalphaattribute) | class | yes | Add this attribute to a Color item and Alpha will not be presented in the UI and will remain as 255 unless manually edited. |
| [Colors](API-Interface#colors) | static class | yes | The game's named colors. |
| [ConfigArgsAttribute](API-Interface#configargsattribute) | abstract class | yes | Base of config attributes with arguments. |
| [ConfigKeyAttribute](API-Interface#configkeyattribute) | abstract class | yes | Base of config attributes that take a localization key. |
| [ConfigManager](API-Interface#configmanager) | static class | yes | Finds configs by type. |
| [ConfigSaveResult](API-Interface#configsaveresult) | enum | yes | Contains potential results for `SaveChanges`. |
| [ConfigScope](API-Interface#configscope) | enum | yes | Each ModConfig class has a different scope. |
| [DefaultDamageClass](API-Interface#defaultdamageclass) | class | yes | One of the game's damage classes. |
| [DefaultDictionaryKeyValueAttribute](API-Interface#defaultdictionarykeyvalueattribute) | class | yes | Defines the default key value to be added when using the ModConfig UI to add elements to a Dictionary. |
| [DefaultListValueAttribute](API-Interface#defaultlistvalueattribute) | class | yes | Defines the default value to be added when using the ModConfig UI to add elements to a Collection (List, Set, or Dictionary value). |
| [DrawTicksAttribute](API-Interface#drawticksattribute) | class | yes | Add this attribute and the sliders will show white tick marks at each increment. |
| [GameInterfaceDrawMethod](API-Interface#gameinterfacedrawmethod) | delegate | yes | The body of a `LegacyGameInterfaceLayer`. |
| [GameInterfaceLayer](API-Interface#gameinterfacelayer) | class | yes | One layer of the game's interface, from `ModSystem.ModifyInterfaceLayers`. |
| [HairColorMethod](API-Interface#haircolormethod) | delegate | **no** | The color a hair dye gives. |
| [HairID](API-Interface#hairid) | class | yes | Hair types. |
| [HairID.Sets](API-Interface#hairidsets) | static class | yes | Tables indexed by hair type. |
| [HairShaderDataSet](API-Interface#hairshaderdataset) | struct | yes | `GameShaders.Hair`: binds a hair dye to its shader. |
| [HeaderAttribute](API-Interface#headerattribute) | class | yes | This attribute adds a label above this property or field in the ModConfig UI that acts as a header. |
| [IncrementAttribute](API-Interface#incrementattribute) | class | yes | Use this to set an increment for sliders (if using `SliderAttribute`) or the +/- buttons. |
| [JsonDefaultDictionaryKeyValueAttribute](API-Interface#jsondefaultdictionarykeyvalueattribute) | class | yes | Similar to JsonDefaultListValueAttribute, but for assigning to the Dictionary Key rather than the Value. |
| [JsonDefaultListValueAttribute](API-Interface#jsondefaultlistvalueattribute) | class | yes | Similar to DefaultListValueAttribute but for reference types. |
| [JsonDefaultValueAttribute](API-Interface#jsondefaultvalueattribute) | class | yes | Similar to DefaultValueAttribute but for reference types. |
| [KeybindLoader](API-Interface#keybindloader) | static class | yes | Registers a `ModKeybind`. |
| [LabelArgsAttribute](API-Interface#labelargsattribute) | class | yes | Use to provide values to be interpolated into the label of the annotated property or field. |
| [LabelKeyAttribute](API-Interface#labelkeyattribute) | class | yes | A label is the text shown to the user in the ModConfig UI. |
| [LegacyGameInterfaceLayer](API-Interface#legacygameinterfacelayer) | class | yes | A layer that draws with a method of yours. |
| [MenuLoader](API-Interface#menuloader) | static class | yes | Runs the mod title menus. |
| [ModAchievement](API-Interface#modachievement) | abstract class | yes | Defines a custom achievement and implements how it should act upon completion. |
| [ModAchievement.After](API-Interface#modachievementafter) | class | yes | Places an achievement after another one. |
| [ModAchievement.Before](API-Interface#modachievementbefore) | class | yes | Places an achievement before another one. |
| [ModAchievement.Default](API-Interface#modachievementdefault) | class | yes | Places an achievement in its default spot, at the end. |
| [ModAchievement.Position](API-Interface#modachievementposition) | abstract class | yes | Where an achievement goes in the list. |
| [ModConfig](API-Interface#modconfig) | abstract class | yes | ModConfig provides a way for mods to be configurable. |
| [ModKeybind](API-Interface#modkeybind) | class | yes | Represents a loaded input binding. |
| [ModMenu](API-Interface#modmenu) | abstract class | yes | A class that is used to customize aesthetic features of the main menu, such as the logo, background and music. |
| [ModTouchButton](API-Interface#modtouchbutton) | class | **no** | A button on the screen, placed by the player in the game's controls editor. |
| [ModTouchJoystick](API-Interface#modtouchjoystick) | class | **no** | A button the player drags to aim. |
| [MusicLoader](API-Interface#musicloader) | static class | yes | Registers mod music and music boxes. |
| [OptionStringsAttribute](API-Interface#optionstringsattribute) | class | yes | By default, string fields will provide the user with a text input field. |
| [RangeAttribute](API-Interface#rangeattribute) | class | yes | Specifies a range for primitive data values. |
| [RangedDamageClass](API-Interface#rangeddamageclass) | class | yes | One of the game's damage classes. |
| [ReloadRequiredAttribute](API-Interface#reloadrequiredattribute) | class | yes | This attribute hints that changing the value of the annotated property or field will put the config in a state that requires a reload. |
| [SeparatePageAttribute](API-Interface#separatepageattribute) | class | yes | This specifies that the annotated item will appear as a button that leads to a separate page in the UI. |
| [ShowDespiteJsonIgnoreAttribute](API-Interface#showdespitejsonignoreattribute) | class | yes | This attribute indicates that the field or property should be shown in the ModConfig UI despite having a `JsonIgnoreAttribute` annotation. |
| [ShowItemDropInUI](API-Interface#showitemdropinui) | enum | yes | Whether a drop shows in the bestiary. |
| [SliderAttribute](API-Interface#sliderattribute) | class | yes | Affects whether this data will be presented as a slider or an input field. |
| [SliderColorAttribute](API-Interface#slidercolorattribute) | class | yes | Specifies a slider color for ModConfig elements that use a slider. |
| [SoundEngine](API-Interface#soundengine) | static class | yes | Plays sounds. |
| [SoundID](API-Interface#soundid) | struct | yes |  |
| [SoundLimitBehavior](API-Interface#soundlimitbehavior) | enum | yes | What happens when too many of a sound play together. |
| [SoundStyle](API-Interface#soundstyle) | struct | yes | This data type describes in detail how a sound should be played. |
| [SoundUpdateCallback](API-Interface#soundupdatecallback) | delegate | **no** | Runs each frame for a playing sound, to change it or stop it. |
| [TooltipArgsAttribute](API-Interface#tooltipargsattribute) | class | yes | Use to provide values to be interpolated into the tooltip of the annotated property or field. |
| [TooltipKeyAttribute](API-Interface#tooltipkeyattribute) | class | yes | A tooltip is the text shown to the user in the ModConfig UI next to the cursor when they hover over the annotated member (property, field, or class). |
| [TouchButtonLoader](API-Interface#touchbuttonloader) | static class | **no** | Registers touch buttons and joysticks: `RegisterButton`, `RegisterJoystick`. |
| [UICommon](API-Interface#uicommon) | static class | yes | Common colors and text of the mod menus. |
| [UIElement](API-Interface#uielement) | class | yes | The base of every UI piece: position and size in `StyleDimension`, children, events, drawing. |
| [UIEvent](API-Interface#uievent) | class | yes | An event of an element. |
| [UIImage](API-Interface#uiimage) | class | yes | Shows a texture. |
| [UIImageButton](API-Interface#uiimagebutton) | class | yes | A texture that responds to a touch. |
| [UIImageFramed](API-Interface#uiimageframed) | class | yes | Shows one frame of a texture. |
| [UIList](API-Interface#uilist) | class | yes | A scrollable list element. |
| [UIMouseEvent](API-Interface#uimouseevent) | class | yes | A touch on an element. |
| [UIPanel](API-Interface#uipanel) | class | yes | The game's blue panel. |
| [UIScrollWheelEvent](API-Interface#uiscrollwheelevent) | class | yes | A scroll on an element. |
| [UIScrollbar](API-Interface#uiscrollbar) | class | yes | The game's scrollbar. |
| [UIState](API-Interface#uistate) | class | yes | A full screen of UI: the root element you give a `UserInterface`. |
| [UIText](API-Interface#uitext) | class | yes | Text. |
| [UITextPanel](API-Interface#uitextpanel) | class | yes | A panel with text in it. |
| [UserInterface](API-Interface#userinterface) | class | yes | Runs one `UIState`: update, draw and touch. |

## [Talking to the game](API-Interop)

| Class | Kind | In tModLoader | What it is |
|---|---|---|---|
| [GameArray](API-Interop#gamearray) | struct | **no** | An array of the game, such as `Main.npc`. |
| [GameArray2D](API-Interop#gamearray2d) | struct | **no** | A two-dimensional array of the game. |
| [GameClass](API-Interop#gameclass) | class | **no** | A class of the game by namespace and name, to create arrays of it. |
| [GameConfiguration](API-Interop#gameconfiguration) | struct | yes | What Bunny Loader adds to the game's settings file. |
| [GameDictionary](API-Interop#gamedictionary) | struct | **no** | A `Dictionary` of the game. |
| [GameException](API-Interop#gameexception) | class | **no** | An exception thrown by the game's code, carried into C#. |
| [GameGeneric](API-Interop#gamegeneric) | static class | **no** |  |
| [GameHandle](API-Interop#gamehandle) | class | **no** | Holds a game object so the game's garbage collector keeps it. |
| [GameList](API-Interop#gamelist) | struct | **no** | A `List` of the game. |
| [GameListExtensions](API-Interop#gamelistextensions) | static class | **no** | Helper for `List<int>` fields of the game, through `GameObject`. |
| [GameNullable](API-Interop#gamenullable) | struct | **no** | `int?` and friends of the game. |
| [GameObject](API-Interop#gameobject) | struct | **no** | Any object of the game, as a pointer. |
| [GameShaders](API-Interop#gameshaders) | struct | yes | The game's shader tables: `Armor`, `Hair` and `Misc`. |
| [GameSlot](API-Interop#gameslot) | static class | **no** |  |
| [GameString](API-Interop#gamestring) | struct | **no** | A string of the game. |
| [GameTime](API-Interop#gametime) | struct | **no** |  |
| [GameTipData](API-Interop#gametipdata) | class | yes | Wrapper class for a LocalizedText and visibility field that has intended use with modification of Game Tips. |
| [GameTipID](API-Interop#gametipid) | static class | yes | Numbers of the game's tips. |
| [IGameObject](API-Interop#igameobject) | interface | **no** | Every type that wraps a game object, with its `Pointer`. |

## [Everything else](API-Other)

| Class | Kind | In tModLoader | What it is |
|---|---|---|---|
| [AccessorySlotLoader](API-Other#accessoryslotloader) | class | yes | This serves as a central place to store equipment slots and their corresponding textures. |
| [AccessorySlotType](API-Other#accessoryslottype) | enum | yes |  |
| [AddableFloat](API-Other#addablefloat) | struct | yes | A value that only adds, as in `StatModifier.Base`. |
| [AnchorData](API-Other#anchordata) | struct | yes | How a tile object attaches to what is around it. |
| [Animation](API-Other#animation) | struct | yes | What Bunny Loader adds to the game's tile animations. |
| [BasicEffect](API-Other#basiceffect) | class | **no** |  |
| [BasiliskMountJump](API-Other#basiliskmountjump) | class | yes | One of the game's extra jumps, as an `ExtraJump` you can position against or read from `Player.GetJumpState`. |
| [BigEndianReader](API-Other#bigendianreader) | class | yes | A `BinaryReader` that reads big-endian numbers, for NBT files. |
| [BigEndianWriter](API-Other#bigendianwriter) | class | yes | A `BinaryWriter` that writes big-endian numbers, for NBT files. |
| [BigProgressBarSystem](API-Other#bigprogressbarsystem) | struct | yes |  |
| [BiomeConversionID](API-Other#biomeconversionid) | static class | yes | The game's conversion types, as `WorldGen.Convert` takes them. |
| [BlizzardInABottleJump](API-Other#blizzardinabottlejump) | class | yes | One of the game's extra jumps, as an `ExtraJump` you can position against or read from `Player.GetJumpState`. |
| [BlockType](API-Other#blocktype) | enum | yes | The shape of a tile: solid, half brick, slopes. |
| [BoundingBox](API-Other#boundingbox) | struct | **no** |  |
| [BoundingFrustum](API-Other#boundingfrustum) | class | **no** |  |
| [BoundingSphere](API-Other#boundingsphere) | struct | **no** |  |
| [BuffDefinition](API-Other#buffdefinition) | class | yes | BuffDefinition represents an Buff identity. |
| [BuffDrawParams](API-Other#buffdrawparams) | struct | yes | Holds data required for buff drawing. |
| [BuffID](API-Other#buffid) | struct | yes | Buff types. |
| [BuffID.Sets](API-Other#buffidsets) | struct | yes | Tables indexed by buff type. |
| [BuffID.Sets.BuffTextHandlerTable](API-Other#buffidsetsbufftexthandlertable) | class | **no** | Custom buff time text, per buff. |
| [BufferUsage](API-Other#bufferusage) | enum | **no** |  |
| [BuilderToggle](API-Other#buildertoggle) | abstract class | yes | Represents a builder toggle button shown in the top left corner of the screen while the inventory is shown. |
| [BuilderToggle.After](API-Other#buildertoggleafter) | class | yes | Places a builder toggle after another one. |
| [BuilderToggle.Before](API-Other#buildertogglebefore) | class | yes | Places a builder toggle before another one. |
| [BuilderToggle.Default](API-Other#buildertoggledefault) | class | yes | Places a builder toggle in its default spot. |
| [BuilderToggle.Position](API-Other#buildertoggleposition) | abstract class | yes | Where a builder toggle goes in the row. |
| [BuilderToggleDrawParams](API-Other#buildertoggledrawparams) | struct | yes | Holds data required for builder toggle drawing. |
| [BuyItemCreationContext](API-Other#buyitemcreationcontext) | class | yes | Created in the context of a player buying an item from a shop. |
| [CachedProjectileCounterBuffTextHandler](API-Other#cachedprojectilecounterbufftexthandler) | struct | yes | A buff text that counts a projectile, as minion buffs do. |
| [CalculatedStyle](API-Other#calculatedstyle) | struct | yes | The final position and size of an element, in pixels. |
| [CameraModifierStack](API-Other#cameramodifierstack) | struct | yes | `Main.instance.CameraModifiers`: adds a screen shake or camera move. |
| [Chains](API-Other#chains) | static class | yes | Chains one rule to another with `OnSuccess`, `OnFailedRoll`, `OnFailedConditions`. |
| [Chains.TryIfDoesntFillConditions](API-Other#chainstryifdoesntfillconditions) | class | yes | Runs the next rule when the conditions fail. |
| [Chains.TryIfFailedRandomRoll](API-Other#chainstryiffailedrandomroll) | class | yes | Runs the next rule when the roll fails. |
| [Chains.TryIfSucceeded](API-Other#chainstryifsucceeded) | class | yes | Runs the next rule when this one drops. |
| [Collision](API-Other#collision) | struct | yes | What Bunny Loader adds to the game's collision. |
| [CommandLoader](API-Other#commandloader) | static class | yes | This serves as the central class from which ModCommand functions are supported and carried out. |
| [CommonCode](API-Other#commoncode) | static class | yes | Helpers that drop items, used by rules. |
| [CommonDrop](API-Other#commondrop) | class | yes | Drops an item with a chance. |
| [CommonDropNotScalingWithLuck](API-Other#commondropnotscalingwithluck) | class | yes | A `CommonDrop` that ignores luck. |
| [CommonDropScalingWithOnlyBadLuck](API-Other#commondropscalingwithonlybadluck) | class | yes | A `CommonDrop` that only bad luck changes. |
| [CommonDropWithRerolls](API-Other#commondropwithrerolls) | class | yes | A `CommonDrop` with more tries. |
| [ContentSamples](API-Other#contentsamples) | static class | yes | A ready sample of each item, NPC and projectile, set up with defaults. |
| [ContentSamples.BestiaryRarityStars](API-Other#contentsamplesbestiaryraritystars) | class | **no** | Stars each NPC gets in the bestiary. |
| [ContentSamples.ItemSamples](API-Other#contentsamplesitemsamples) | class | **no** | `ContentSamples.ItemsByType`. |
| [ContentSamples.ProjectileSamples](API-Other#contentsamplesprojectilesamples) | class | **no** | `ContentSamples.ProjectilesByType`. |
| [CursorOverrideID](API-Other#cursoroverrideid) | class | yes | Cursor icons in the inventory. |
| [Curve](API-Other#curve) | class | **no** |  |
| [CurveKey](API-Other#curvekey) | class | **no** |  |
| [CurveKeyCollection](API-Other#curvekeycollection) | class | **no** |  |
| [CustomModConfigItemAttribute](API-Other#custommodconfigitemattribute) | class | yes | Use this attribute to specify a custom UI element to be used for the annotated property, field, or class in the ModConfig UI. |
| [CycleAttribute](API-Other#cycleattribute) | class | yes | If present, this data will be presented as a cylc button. |
| [DashID](API-Other#dashid) | static class | yes | Corresponds to values assigned to `dashType`. |
| [DirectionalLight](API-Other#directionallight) | class | **no** |  |
| [DrawAnimationVertical](API-Other#drawanimationvertical) | struct | yes | An animation for `Main.RegisterItemAnimation`: frames stacked vertically. |
| [DrawData](API-Other#drawdata) | struct | yes | A sprite waiting to be drawn, as the player draw layers use it. |
| [DrawDataList](API-Other#drawdatalist) | struct | **no** | The list a player draw layer adds its `DrawData` to. |
| [DropAttemptInfo](API-Other#dropattemptinfo) | struct | yes | What is happening when a rule runs: the NPC, player, item and the random source. |
| [DropBasedOnExpertMode](API-Other#dropbasedonexpertmode) | class | yes | Runs one rule in Expert and another in Normal. |
| [DropBasedOnExtraGel](API-Other#dropbasedonextragel) | class | yes | Runs a rule by the extra gel of a slime. |
| [DropBasedOnMasterAndExpertMode](API-Other#dropbasedonmasterandexpertmode) | class | yes | Runs one of three rules by difficulty. |
| [DropBasedOnMasterMode](API-Other#dropbasedonmastermode) | class | yes | Runs one rule in Master and another below it. |
| [DropLocalPerClientAndResetsNPCMoneyTo0](API-Other#droplocalperclientandresetsnpcmoneyto0) | class | yes | Drops for each client, and takes the NPC's money away. |
| [DropNothing](API-Other#dropnothing) | class | yes | Drops nothing. |
| [DropOneByOne](API-Other#droponebyone) | class | yes | Drops items one at a time, each with its chance. |
| [DropOneByOne.Parameters](API-Other#droponebyoneparameters) | struct | yes | The amounts and chances of a `DropOneByOne`. |
| [DropPerPlayerOnThePlayer](API-Other#dropperplayerontheplayer) | class | yes | Drops one for each player, at the player. |
| [DropRateInfo](API-Other#droprateinfo) | struct | yes | What the bestiary shows for a drop. |
| [DropRateInfoChainFeed](API-Other#droprateinfochainfeed) | struct | yes | The chance carried along a rule chain, for the bestiary. |
| [DropdownAttribute](API-Other#dropdownattribute) | class | yes | If present, this data will be presented as a drop down. |
| [DynamicIndexBuffer](API-Other#dynamicindexbuffer) | class | **no** |  |
| [DynamicVertexBuffer](API-Other#dynamicvertexbuffer) | class | **no** |  |
| [Effect](API-Other#effect) | struct | **no** | What Bunny Loader adds to the game's effect. |
| [EffectAnnotation](API-Other#effectannotation) | class | **no** |  |
| [EffectAnnotationCollection](API-Other#effectannotationcollection) | class | **no** |  |
| [EffectParameter](API-Other#effectparameter) | struct | **no** | What Bunny Loader adds to the game's effect parameter. |
| [EffectParameterClass](API-Other#effectparameterclass) | enum | **no** |  |
| [EffectParameterCollection](API-Other#effectparametercollection) | struct | **no** | An effect's parameters, by index or by name. |
| [EffectParameterType](API-Other#effectparametertype) | enum | **no** |  |
| [EffectPass](API-Other#effectpass) | struct | **no** |  |
| [EffectPassCollection](API-Other#effectpasscollection) | struct | **no** | An effect's passes, by index or by name. |
| [EffectTechnique](API-Other#effecttechnique) | struct | **no** |  |
| [EffectTechniqueCollection](API-Other#effecttechniquecollection) | struct | **no** | An effect's techniques, by index or by name. |
| [Entity](API-Other#entity) | struct | yes | What Bunny Loader adds to the game's entity. |
| [EntityDefinition](API-Other#entitydefinition) | abstract class | yes | Classes implementing EntityDefinition serve to function as a way to save and load the identities of various Terraria objects. |
| [EntitySource_ShakeTree](API-Other#entitysource_shaketree) | struct | yes | The source of what falls from a shaken tree. |
| [EntitySource_TileBreak](API-Other#entitysource_tilebreak) | struct | yes | The source of what a broken tile drops. |
| [EntitySource_TileUpdate](API-Other#entitysource_tileupdate) | struct | yes | Intended for mods to use when a tile spawns an entity due to periodic/random updating, rather than in response to a specific trigger. |
| [EquipType](API-Other#equiptype) | enum | yes | This is an enum of all the types of equipment that exist. |
| [ExpandAttribute](API-Other#expandattribute) | class | yes | Affects whether this data will be expanded by default. |
| [Extensions](API-Other#extensions) | static class | yes | Chain methods as extensions of a rule. |
| [ExtraJump](API-Other#extrajump) | abstract class | yes | `ExtraJump` is a singleton, defining the properties and behaviour of midair extra jumps. |
| [ExtraJump.After](API-Other#extrajumpafter) | class | yes | Places an extra jump after another one. |
| [ExtraJump.Before](API-Other#extrajumpbefore) | class | yes | Places an extra jump before another one. |
| [ExtraJump.Position](API-Other#extrajumpposition) | abstract class | yes | Where an extra jump goes in the order the game tries them. |
| [ExtraJumpLoader](API-Other#extrajumploader) | static class | yes | Runs the extra jumps. |
| [ExtraJumpState](API-Other#extrajumpstate) | struct | yes | A structure containing fields used to manage extra jumps Valid states for an extra jump are as follows: Enabled = `false` \| The extra jump cannot be used. |
| [FartInAJarJump](API-Other#fartinajarjump) | class | yes | One of the game's extra jumps, as an `ExtraJump` you can position against or read from `Player.GetJumpState`. |
| [FilterManager](API-Other#filtermanager) | struct | yes | `Filters.Scene`: the full-screen filters. |
| [FlavorTextBestiaryInfoElement](API-Other#flavortextbestiaryinfoelement) | struct | yes | The description of a bestiary page, by localization key. |
| [FlipperJump](API-Other#flipperjump) | class | yes | One of the game's extra jumps, as an `ExtraJump` you can position against or read from `Player.GetJumpState`. |
| [FromOptionsWithoutRepeatsDropRule](API-Other#fromoptionswithoutrepeatsdroprule) | class | yes | Drops some items from a list, with no repeats. |
| [GenBase](API-Other#genbase) | abstract class | yes | The base of a world generation step. |
| [GenPass](API-Other#genpass) | abstract class | yes | One step of world generation, added in `ModSystem.ModifyWorldGenTasks`. |
| [GenerationProgress](API-Other#generationprogress) | struct | yes | The progress text and value of a step. |
| [GenericDamageClass](API-Other#genericdamageclass) | class | yes | One of the game's damage classes. |
| [GlobalBackgroundStyle](API-Other#globalbackgroundstyle) | abstract class | yes | This class serves to collect functions that operate on any kind of background style, without being specific to one single background style. |
| [GlobalLoot](API-Other#globalloot) | struct | yes | This readonly struct is a simple shortcut for modifying global drop rules in an `ItemDropDatabase`. |
| [GlobalType](API-Other#globaltype) | abstract class | yes | The base of every `GlobalX`. |
| [GoatMountJump](API-Other#goatmountjump) | class | yes | One of the game's extra jumps, as an `ExtraJump` you can position against or read from `Player.GetJumpState`. |
| [GraphicsDevice](API-Other#graphicsdevice) | struct | **no** |  |
| [ICustomAutoload](API-Other#icustomautoload) | interface | yes | Provides a static abstract `Autoload` method for mods to implement their own autoloading for types where `ILoadable` does not suffice. |
| [IEffectFog](API-Other#ieffectfog) | interface | **no** |  |
| [IEffectLights](API-Other#ieffectlights) | interface | **no** |  |
| [IEffectMatrices](API-Other#ieffectmatrices) | interface | **no** |  |
| [IEntityWithGlobals](API-Other#ientitywithglobals) | interface | yes | An entity with `GlobalX` instances. |
| [ILoot](API-Other#iloot) | interface | yes | A list of drop rules: `npcLoot` and `itemLoot` in `ModifyNPCLoot` and `ModifyItemLoot`. |
| [IMapLayer](API-Other#imaplayer) | struct | yes | A layer of the full map. |
| [IModCameraModifier](API-Other#imodcameramodifier) | interface | **no** | A change to the camera, per frame. |
| [IModParticle](API-Other#imodparticle) | interface | **no** | A particle you draw yourself. |
| [IModType](API-Other#imodtype) | interface | yes | Content with a mod and a name. |
| [INestedItemDropRule](API-Other#inesteditemdroprule) | interface | yes | A rule that runs another rule. |
| [IPlant](API-Other#iplant) | interface | yes | Common to mod trees, palm trees and cactus. |
| [IProvideItemConditionDescription](API-Other#iprovideitemconditiondescription) | interface | yes | A condition with text for the bestiary. |
| [ITree](API-Other#itree) | interface | yes | Common to mod trees and palm trees. |
| [IVertexType](API-Other#ivertextype) | interface | **no** |  |
| [ImmunityCooldownID](API-Other#immunitycooldownid) | static class | yes | The kinds of immunity after a hit. |
| [IndexBuffer](API-Other#indexbuffer) | class | **no** |  |
| [IndexElementSize](API-Other#indexelementsize) | enum | **no** |  |
| [InfoDisplay](API-Other#infodisplay) | abstract class | yes | Represents an informational display toggle typically provided by informational accessories. |
| [JITWhenModsEnabledAttribute](API-Other#jitwhenmodsenabledattribute) | class | yes | Compiles a member ahead only when all the named mods are enabled. |
| [KeyboardState](API-Other#keyboardstate) | struct | **no** |  |
| [LeadingConditionRule](API-Other#leadingconditionrule) | class | yes | A condition with no drop, that leads a chain. |
| [LegacyHairShaderData](API-Other#legacyhairshaderdata) | struct | yes | A hair dye made of a color method. |
| [LegacyNameAttribute](API-Other#legacynameattribute) | class | yes | Allows for types to be registered with legacy/alias names for lookup via and similar methods. |
| [LegacySoundStyle](API-Other#legacysoundstyle) | struct | yes | The game's sound by number. |
| [LoaderManager](API-Other#loadermanager) | static class | yes |  |
| [MagicDamageClass](API-Other#magicdamageclass) | class | yes | One of the game's damage classes. |
| [MagicSummonHybridDamageClass](API-Other#magicsummonhybriddamageclass) | class | yes | One of the game's damage classes. |
| [Main](API-Other#main) | struct | yes | What Bunny Loader adds to the game's main class. |
| [MathHelper](API-Other#mathhelper) | static class | **no** |  |
| [Matrix](API-Other#matrix) | struct | **no** |  |
| [MechBossSpawnersDropRule](API-Other#mechbossspawnersdroprule) | class | yes | The spawners of the mechanical bosses. |
| [MeleeDamageClass](API-Other#meleedamageclass) | class | yes | One of the game's damage classes. |
| [MeleeNoSpeedDamageClass](API-Other#meleenospeeddamageclass) | class | yes | One of the game's damage classes. |
| [MemberJitAttribute](API-Other#memberjitattribute) | abstract class | yes | Base of the attributes that keep a member out of the compilation ahead of use. |
| [MiscShaderData](API-Other#miscshaderdata) | struct | yes | A named shader for any sprite: `GameShaders.Misc[name].Apply()` in an `Immediate` batch. |
| [MiscShaderDictionary](API-Other#miscshaderdictionary) | class | **no** | `GameShaders.Misc`: the named shaders, with the indexer, `ContainsKey` and `TryGetValue` of tModLoader's `Dictionary<string, MiscShaderData>`. |
| [ModBackgroundStyle](API-Other#modbackgroundstyle) | abstract class | yes | Base of the mod backgrounds. |
| [ModSide](API-Other#modside) | enum | yes | A ModSide enum defines how mods are synced between clients and servers. |
| [MouseState](API-Other#mousestate) | struct | **no** |  |
| [MultipliableFloat](API-Other#multipliablefloat) | struct | yes | A value that only multiplies, as in `StatModifier`. |
| [NativeDropCondition](API-Other#nativedropcondition) | class | **no** | A condition of the mobile game, with a C# face. |
| [NativeDropRule](API-Other#nativedroprule) | class | **no** | A rule of the mobile game, with a C# face. |
| [NetmodeID](API-Other#netmodeid) | static class | yes | Correspond to `netMode` values. |
| [NoJITAttribute](API-Other#nojitattribute) | class | yes | Leaves a class, method or property to be compiled at its first call. |
| [NullAllowedAttribute](API-Other#nullallowedattribute) | class | yes | This attribute means the annotated item can possibly be null. |
| [OneFromOptionsDropRule](API-Other#onefromoptionsdroprule) | class | yes | Drops one item from a list. |
| [OneFromOptionsNotScaledWithLuckDropRule](API-Other#onefromoptionsnotscaledwithluckdroprule) | class | yes | Drops one item from a list, ignoring luck. |
| [OneFromRulesRule](API-Other#onefromrulesrule) | class | yes | Runs one rule from a list. |
| [OverlayManager](API-Other#overlaymanager) | struct | yes | `Overlays.Scene`: the screen overlays. |
| [ParticleRenderer](API-Other#particlerenderer) | struct | yes | Draws `IParticle` objects. |
| [PassLegacy](API-Other#passlegacy) | class | yes | A `GenPass` from a method. |
| [PlacementHook](API-Other#placementhook) | struct | yes | A method called when a tile object is placed, for `TileObjectData.newTile`. |
| [Plane](API-Other#plane) | struct | **no** |  |
| [Point](API-Other#point) | struct | **no** | What Bunny Loader adds to the point. |
| [Point16](API-Other#point16) | struct | yes | A tile position in two `short`. |
| [PosData](API-Other#posdata) | struct | yes | A value at a position, in a sorted array, for sparse data by tile. |
| [PosData.OrderedSparseLookupBuilder](API-Other#posdataorderedsparselookupbuilder) | class | yes | Efficient builder for [] lookups covering the whole world. |
| [PosData.OrderedSparseLookupReader](API-Other#posdataorderedsparselookupreader) | class | yes | Reads a `PosData` array walking forward. |
| [PreJITFilter](API-Other#prejitfilter) | class | yes | Decides which members of a mod are compiled before their first call. |
| [PrefixCategory](API-Other#prefixcategory) | enum | yes | The kind of item a prefix fits. |
| [PrefixDefinition](API-Other#prefixdefinition) | class | yes | PrefixDefinition represents a Prefix identity. |
| [PrimitiveType](API-Other#primitivetype) | enum | **no** |  |
| [ProjAIStyleID](API-Other#projaistyleid) | static class | yes | Values of `Projectile.aiStyle`. |
| [Quaternion](API-Other#quaternion) | struct | **no** |  |
| [Ray](API-Other#ray) | struct | **no** |  |
| [Rectangle](API-Other#rectangle) | struct | **no** | What Bunny Loader adds to the rectangle. |
| [ReinitializeDuringResizeArraysAttribute](API-Other#reinitializeduringresizearraysattribute) | class | yes | Classes annotated with this attribute will have their static constructor called again during the ResizeArrays stage of mod loading. |
| [SandstormInABottleJump](API-Other#sandstorminabottlejump) | class | yes | One of the game's extra jumps, as an `ExtraJump` you can position against or read from `Player.GetJumpState`. |
| [SantankMountJump](API-Other#santankmountjump) | class | yes | One of the game's extra jumps, as an `ExtraJump` you can position against or read from `Player.GetJumpState`. |
| [SetDataOptions](API-Other#setdataoptions) | enum | **no** |  |
| [SetFactory](API-Other#setfactory) | struct | yes | SetFactory is responsible for creating "custom ID sets" for content. |
| [SetFactory.NamedSetKey](API-Other#setfactorynamedsetkey) | class | yes | Used to construct the key for this "named ID set". |
| [SimpleItemDropRuleCondition](API-Other#simpleitemdroprulecondition) | record | yes | A condition made of a method and a text. |
| [SimpleModCloud](API-Other#simplemodcloud) | class | yes | A `ModCloud` made by `Autoload` from a texture in `Clouds/`. |
| [SimpleModGore](API-Other#simplemodgore) | class | yes | A `ModGore` made by `Autoload` from a texture in `Gores/`. |
| [SkyManager](API-Other#skymanager) | struct | yes | `SkyManager.Instance`: the custom skies. |
| [SlimeBodyItemDropRule](API-Other#slimebodyitemdroprule) | class | yes | What a slime carries inside. |
| [SlopeType](API-Other#slopetype) | enum | yes | The slope of a tile. |
| [SpriteBatch](API-Other#spritebatch) | struct | **no** | What Bunny Loader adds to the sprite batch. |
| [SpriteFont](API-Other#spritefont) | struct | **no** |  |
| [SpriteFrame](API-Other#spriteframe) | struct | yes | One frame of a sprite sheet. |
| [SpriteViewMatrix](API-Other#spriteviewmatrix) | struct | yes |  |
| [StatInheritanceData](API-Other#statinheritancedata) | struct | yes | How much one damage class takes from another. |
| [StatueMimicItemDropRule](API-Other#statuemimicitemdroprule) | class | yes | The drop of a statue mimic. |
| [StyleDimension](API-Other#styledimension) | struct | yes | A position or size made of pixels plus a share of the parent. |
| [SummonDamageClass](API-Other#summondamageclass) | class | yes | One of the game's damage classes. |
| [SummonMeleeSpeedDamageClass](API-Other#summonmeleespeeddamageclass) | class | yes | One of the game's damage classes. |
| [SurfaceBackgroundStylesLoader](API-Other#surfacebackgroundstylesloader) | static class | yes | Registers the mod surface backgrounds. |
| [Texture2D](API-Other#texture2d) | struct | **no** |  |
| [TextureAssetArray](API-Other#textureassetarray) | class | **no** | A table of the game's textures by type. |
| [TextureAssets](API-Other#textureassets) | static class | yes | The game's textures by type: `TextureAssets.Item[type]`. |
| [ThrowingDamageClass](API-Other#throwingdamageclass) | class | yes | One of the game's damage classes. |
| [ToFromStringConverter](API-Other#tofromstringconverter) | class | yes | This TypeConverter facilitates converting to and from the string Type. |
| [TreePaintingSettings](API-Other#treepaintingsettings) | struct | yes | How a tree takes paint. |
| [TsunamiInABottleJump](API-Other#tsunamiinabottlejump) | class | yes | One of the game's extra jumps, as an `ExtraJump` you can position against or read from `Player.GetJumpState`. |
| [UndergroundBackgroundStylesLoader](API-Other#undergroundbackgroundstylesloader) | static class | yes | This serves as the central class from which ModUndergroundBackgroundStyle functions are supported and carried out. |
| [UnicornMountJump](API-Other#unicornmountjump) | class | yes | One of the game's extra jumps, as an `ExtraJump` you can position against or read from `Player.GetJumpState`. |
| [UnloadedAccessorySlot](API-Other#unloadedaccessoryslot) | class | yes |  |
| [Utils](API-Other#utils) | static class | yes | What Bunny Loader adds to the game's helpers. |
| [UtilsExtensions](API-Other#utilsextensions) | static class | yes | The extension methods tModLoader has in `Utils`, written here as extensions of the mobile game's types. |
| [VanillaDamageClass](API-Other#vanilladamageclass) | abstract class | yes | One of the game's damage classes. |
| [VanillaExtraJump](API-Other#vanillaextrajump) | abstract class | yes | One of the game's extra jumps, as an `ExtraJump` you can position against or read from `Player.GetJumpState`. |
| [Vector2](API-Other#vector2) | struct | **no** | A 2D vector of the game: position, velocity, scale. |
| [Vector3](API-Other#vector3) | struct | **no** | A 3D vector, also used for light and color values. |
| [Vector4](API-Other#vector4) | struct | **no** | A 4D vector, used for shader values and colors. |
| [VertexBuffer](API-Other#vertexbuffer) | class | **no** |  |
| [VertexBufferBinding](API-Other#vertexbufferbinding) | struct | **no** |  |
| [VertexDeclaration](API-Other#vertexdeclaration) | class | **no** |  |
| [VertexElement](API-Other#vertexelement) | struct | **no** |  |
| [VertexElementFormat](API-Other#vertexelementformat) | enum | **no** |  |
| [VertexElementUsage](API-Other#vertexelementusage) | enum | **no** |  |
| [VertexPositionColor](API-Other#vertexpositioncolor) | struct | **no** |  |
| [VertexPositionColorTexture](API-Other#vertexpositioncolortexture) | struct | **no** |  |
| [VertexPositionNormalTexture](API-Other#vertexpositionnormaltexture) | struct | **no** |  |
| [VertexPositionTexture](API-Other#vertexpositiontexture) | struct | **no** |  |
| [Viewport](API-Other#viewport) | struct | **no** |  |
| [WallDefinition](API-Other#walldefinition) | class | yes | WallDefinition represents a Wall identity. |
| [WeightedRandom](API-Other#weightedrandom) | class | yes | Picks an item by weight. |
| [WhipSettings](API-Other#whipsettings) | struct | yes | What Bunny Loader adds to the whip settings. |
| [WhipTagEffect](API-Other#whiptageffect) | struct | yes | What a whip's tag does to the minions' hits. |
| [WingStats](API-Other#wingstats) | struct | yes | The flight time and speed of a pair of wings. |
| [Wiring](API-Other#wiring) | static class | yes | What Bunny Loader adds to the game's wiring. |
| [WorldFileData](API-Other#worldfiledata) | struct | yes | What Bunny Loader adds to the file data of a world. |

## In tModLoader, not here

Public classes of tModLoader's mod API that Bunny Loader does not have. Names are under `Terraria.ModLoader`.

| Classes | Why |
|---|---|
| `ActiveItemIterator`, `ActiveItemIterator.Enumerator`, `ActiveNPCIterator`, `ActiveNPCIterator.Enumerator`, `ActivePlayerIterator`, `ActivePlayerIterator.Enumerator`, `ActiveProjectileIterator`, `ActiveProjectileIterator.Enumerator` | `Main.ActiveItems`, `ActiveNPCs`, `ActivePlayers` and `ActiveProjectiles` exist and return a plain `IEnumerable`. |
| `ActuatorsVisibilityBuilderToggle`, `AutoActuateBuilderToggle`, `AutoPaintBuilderToggle`, `BlockSwapBuilderToggle`, `BlueWireVisibilityBuilderToggle`, `GreenWireVisibilityBuilderToggle`, `HideAllWiresBuilderToggle`, `RedWireVisibilityBuilderToggle`, `RulerGridBuilderToggle`, `RulerLineBuilderToggle`, `TorchBiomeBuilderToggle`, `VanillaBuilderToggle`, `WireVisibilityBuilderToggle`, `YellowWireVisibilityBuilderToggle` | The game's own toggles are not classes here. `BuilderToggle.TorchBiome` is the one exposed, and mods add theirs with `BuilderToggle`. |
| `Assets.AssemblyResourcesContentSource`, `Assets.FxcReader`, `Assets.MP3Reader`, `Assets.OggReader`, `Assets.RawImgReader`, `Assets.TModContentSource`, `Assets.WavReader` | File readers of tModLoader's asset system. Here assets go through `ModContent.Request` and Bunny Loader's own readers. |
| `AsyncProvider`, `AsyncProviderState`, `AsyncProviderStateExtensions`, `ICustomAutoload.AutoloadImpl`, `ILoadable.AutoloadImpl`, `ILoader`, `Loader`, `ModContent.TrackCurrentlyLoadingMod` | Internal to tModLoader's loading. |
| `BuildInfo`, `BuildInfo.BuildPurpose`, `Framework`, `FrameworkVersion` | Describes tModLoader's own build. |
| `BuilderToggleLoader` | Internal here. Mods subclass `BuilderToggle`. |
| `CloneByReference`, `DamageClass.Sets`, `InitializationItemCreationContext` | Not implemented. |
| `CombinedHooks` | Internal here. It runs the `ModPlayer` and `GlobalItem` hooks of a use together, and those hooks exist. |
| `CompassInfoDisplay`, `DPSMeterInfoDisplay`, `DepthMeterInfoDisplay`, `DummyInfoDisplay`, `FishFinderInfoDisplay`, `LifeformAnalyzerInfoDisplay`, `MetalDetectorInfoDisplay`, `RadarInfoDisplay`, `SextantInfoDisplay`, `StopwatchInfoDisplay`, `TallyCounterInfoDisplay`, `VanillaInfoDisplay`, `WatchesInfoDisplay`, `WeatherRadioInfoDisplay` | The game's own displays are not classes here. Mods add theirs with `InfoDisplay`. |
| `Config.LabelAttribute` | Old in tModLoader too. Labels come from the localization files. |
| `Config.TooltipAttribute` | Old in tModLoader too. Tooltips come from the localization files. |
| `ContentInstance` | Internal to tModLoader. Use `ModContent.GetInstance<T>()`. |
| `Default.ModLoaderModItem` | Base of tModLoader's own items. |
| `Default.PylonShopNPC` | tModLoader's rule for selling pylons in shops. Here the same rule is internal, and `NPCShopDatabase.NoPylons` lists the exceptions. |
| `Default.StartBag` | tModLoader's bag of starting items. `ModPlayer.AddStartingItems` puts them straight in the inventory. |
| `Default.UnloadedChest`, `Default.UnloadedDresser`, `Default.UnloadedGlobalItem`, `Default.UnloadedGlobalNPC`, `Default.UnloadedItem`, `Default.UnloadedNonSolidTile`, `Default.UnloadedPlayer`, `Default.UnloadedPrefix`, `Default.UnloadedSemiSolidTile`, `Default.UnloadedSolidTile`, `Default.UnloadedSupremeFurniture`, `Default.UnloadedSystem`, `Default.UnloadedTile`, `Default.UnloadedTileEntity`, `Default.UnloadedWall` | tModLoader keeps content of a removed mod as a placeholder. There are no placeholders here: such an item loads empty. |
| `ExtendsFromModAttribute` | Weak references to other mods are not part of Bunny Loader. |
| `GlobalBlockType` | `GlobalTile` and `GlobalWall` derive directly from `ModType` here. |
| `GlobalInfoDisplay` | Not implemented: mods cannot change the displays of other mods or of the game. |
| `GlobalList` | Internal to tModLoader. Here the lists of globals live in `Terraria.ModLoader.Core`. |
| `GlobalRecipe` | Not implemented. Change recipes with `ModSystem.PostAddRecipes`. |
| `IAutoload`, `IAutoloader` | Internal to tModLoader's loading. `ILoadable` and `ICustomAutoload` are the ones that exist. |
| `IEntityWithInstances` | Internal to tModLoader. Instances live in `Terraria.ModLoader.Core`. |
| `IIndexed`, `ModSideExtensions`, `RefReadOnlyArray`, `TopoSort`, `TopoSort.SortingException` | Internal to tModLoader. |
| `ILPatchFailureException`, `MonoModHooks` | IL editing cannot exist here: the game is compiled to machine code. Use the `On_X` hooks. |
| `IO.BoolTagSerializer`, `IO.ColorSerializer`, `IO.MultiDimArraySerializer`, `IO.Point16Serializer`, `IO.PointSerializer`, `IO.RectangleSerializer`, `IO.TagSerializer`, `IO.UIntTagSerializer`, `IO.ULongTagSerializer`, `IO.UShortTagSerializer`, `IO.Vector2TagSerializer`, `IO.Vector3TagSerializer`, `IO.VersionSerializer` | Not implemented. `TagCompound` takes numbers, `bool`, strings, lists, enums, `Item` and `TagSerializable`. A `Vector2` or `Color` must be saved as its own fields. |
| `IO.ImageIO` | tModLoader's `.rawimg` format. Mods here ship PNG. |
| `IO.TagPrinter` | Debug helper of tModLoader. |
| `IO.TileIO.IOImpl`, `IO.TileIO.TileIOImpl`, `IO.TileIO.WallIOImpl` | tModLoader's save of tiles. Here tiles and walls go to Bunny Loader's own `.bl` files. |
| `IO.UploadFile` | Part of tModLoader's mod browser. |
| `IPylonTileEntity` | Mod pylons use `TEModdedPylon` directly. |
| `InfoDisplayLoader` | Internal here. Mods subclass `InfoDisplay`. |
| `LocalizationLoader`, `LocalizationLoader.CommentedWscJsonObject`, `LocalizationLoader.LocalizationEntry`, `LocalizationLoader.LocalizationFile` | Internal here. Localization files load by themselves. |
| `Logging`, `Logging.LogFile`, `Logging.QuietExceptionHandle` | tModLoader's log. Use `Mod.Logger`. |
| `MapLegend` | Not implemented. Use `ModTile.AddMapEntry`. |
| `ModNet` | Internal here. Use `Mod.GetPacket` and `Mod.HandlePacket`. |
| `ModPalmTree` | Not implemented. `ModTree` and `ModCactus` exist. |
| `ModResourceDisplaySet`, `ResourceDisplaySetLoader` | Not implemented. `ModResourceOverlay` exists. |
| `TravelingMerchantShop`, `TravelingMerchantShop.InfoEntry` | Not implemented as a shop class. The game's merchant still works, and `GlobalNPC.SetupTravelShop` runs. |

<!-- nav -->

---

<p align="center"><a href="API-Items">Items →</a></p>
<!-- /nav -->
