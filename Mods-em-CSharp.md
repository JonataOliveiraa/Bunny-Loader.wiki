# Making mods in C#

> **Overview** · [1. First mod](CSharp-primeiro-mod) · [2. Hooks](CSharp-hooks) · [3. `ref`, `out`, `Nullable`](CSharp-ref-out-e-Nullable) · [4. Values and objects](CSharp-valores-e-objetos) · [5. C# × JS × tModLoader](CSharp-compara%C3%A7%C3%A3o) · [6. Performance](CSharp-desempenho) · [7. Moving to C#](CSharp-migra%C3%A7%C3%A3o) · [8. Under the hood](CSharp-por-baixo-dos-panos) · [9. Content classes](CSharp-classes-de-conte%C3%BAdo) · [10. Tiles](CSharp-tiles) · [11. Systems](CSharp-sistemas) · [12. World generation](CSharp-gera%C3%A7%C3%A3o-de-mundo) · [13. Biomes and scenes](CSharp-biomas) · [14. Title menu](CSharp-temas-do-menu) · [15. Sounds](CSharp-sons) · [16. Mod configs](CSharp-configs)

Bunny Loader runs mods in **two languages**, side by side, inside the same
game:

- **JavaScript** ([the JS guides](Criando-mods)), the original engine. It
  has everything: hooks, `ModItem`, `ModNPC`, tiles, UI, screen effects.
- **C#**, the new one. It is the language of Terraria and of tModLoader, it is
  compiled ahead of time (on your PC, by the catalog when you publish, or by
  the phone itself), and it is **much faster**. Today it
  gives you **hooks** and **full access to the game**: every field, method and
  struct, with real types and autocomplete. Of the content classes, `ModItem`
  is there ([guide 9](CSharp-classes-de-conte%C3%BAdo)); `ModNPC`, `ModSystem` and the others
  are not yet (see [Moving to C#](CSharp-migra%C3%A7%C3%A3o)).

Here is a whole C# mod. If you have ever seen a tModLoader hook, you already
know how to read it:

```csharp
using Terraria;
using Terraria.ID;
using Terraria.ModLoader;

public class MinisharkTurbo : Mod
{
    public override void Load()
    {
        On_Item.SetDefaults += (orig, self, type, variant) =>
        {
            orig(self, type, variant);       // the game fills in the item
            if (type == ItemID.Minishark)
                self.useTime = 4;            // then we make it shoot faster
        };
    }
}
```

## How it works, in one picture

```mermaid
flowchart LR
    subgraph PC["your PC"]
        CS["MyMod.cs"] -- "dotnet build" --> DLL["MyMod.dll"]
        REF["BunnyLoader.dll<br/>(the game's types)"] -. "reference" .-> CS
    end
    DLL -- "zip + import" --> PKG["bunny_packs/(uid)/content/MyMod.dll"]
    subgraph Phone["the phone"]
        PKG --> MONO[".NET runtime (Mono)<br/>inside the game"]
        MONO -- "Load()" --> HOOKS["your hooks"]
        GAME["Terraria"] -- "every call to a<br/>hooked method" --> HOOKS
    end
```

1. On your PC you write C# against `BunnyLoader.dll`, which describes the
   whole game in C#: `Terraria.Player`, `Terraria.Item`,
   `Microsoft.Xna.Framework.Vector2`, the `On_` hooks...
2. `dotnet build` turns it into a `.dll`. That `.dll` **is** your mod.
3. On the phone, when a C# mod is enabled, Bunny Loader starts a .NET runtime
   inside the game, loads your `.dll` and calls your `Load()`.
4. From then on, the game calls your hooks.

## The guides

Read the first four in order, then guide 9 to add content. The other four are
reference "tabs": open them when you need them.

| Guide | What you learn |
|---|---|
| **Learn** | |
| [1. Your first C# mod](CSharp-primeiro-mod) | The tools, the project, the package, installing it and reading the log. |
| [2. Hooks](CSharp-hooks) | Everything about `On_<Type>.<Method>`: before, after, replacing, skipping, overloads, getters, several hooks, errors. |
| [3. `ref`, `out` and `Nullable`](CSharp-ref-out-e-Nullable) | Methods that return through parameters and values that may be missing. |
| [4. Values and objects](CSharp-valores-e-objetos) | `new Vector2`, `Item.New()`, fields, arrays, statics, strings, casts, keeping objects alive. |
| **Content** | |
| [9. Content classes](CSharp-classes-de-conte%C3%BAdo) | `ModItem`, what gets loaded (`[Autoload]`, `IsLoadingEnabled`, `AddContent`), the load order up to `AddRecipes`, templates and instances, `Find`, textures and files, other mods (`ModLoader`, `Call`, dependencies), translations (hjson, `Language`, `GetLocalization`), `Item.ModItem`, `GlobalItem`, saving (`SaveData`, `TagCompound`), multiplayer (`ModPacket`). |
| [10. Tiles](CSharp-tiles) | `ModTile`, `GlobalTile`, object data, mining, drops, touch, drawing and world persistence. |
| [11. Systems](CSharp-sistemas) | `ModSystem`: load, world entry and exit, world data and header, the update hooks and their order, time rate, tile counts. |
| [12. World generation](CSharp-gera%C3%A7%C3%A3o-de-mundo) | `GenPass`, `PassLegacy`, progress, generation and Hardmode task editing, mod chest cleanup. |
| [13. Biomes and scenes](CSharp-biomas) | `ModBiome`, `ModSceneEffect`, music and music boxes, water and waterfalls, backgrounds, map background, clouds, Bestiary. |
| [14. Title menu](CSharp-temas-do-menu) | `ModMenu`: theme choice in the settings, logo, sun and moon, background and music. |
| [15. Sounds](CSharp-sons) | `SoundStyle` (volume, pitch, instances, variants), `SoundEngine.PlaySound`, sounds in items, NPCs and tiles. |
| **Tabs** | |
| [5. C# × JS × tModLoader](CSharp-compara%C3%A7%C3%A3o) | The same mod in the three, and what is equal and different. |
| [6. Performance](CSharp-desempenho) | Measured on a real phone: where C# is 5× to 450× faster, and the one thing that still costs. |
| [7. Moving to C#](CSharp-migra%C3%A7%C3%A3o) | Can Bunny Loader become C# only? What exists, what is missing, what changes for you. |
| [8. Under the hood](CSharp-por-baixo-dos-panos) | The runtime, the generated proxies, the calling convention and the two garbage collectors. |

## C# or JavaScript?

| You want to... | Use |
|---|---|
| Change something the game already has (stats, rules, spawns, drops) | **C#** (faster, typed) or JS |
| Run heavy logic every frame (AI, math over many entities) | **C#** |
| Create new items, or change every item (`GlobalItem`) | **C#** ([guide 9](CSharp-classes-de-conte%C3%BAdo)) or JS |
| Create new NPCs, projectiles, tiles, UI | **JS** for now (C# has only `ModItem` yet) |
| Edit code on the phone, without a PC | **JS** (the in-game editor) |
| Port code from tModLoader | **C#**: the hooks have the same shape |

Both can be installed together, and their hooks on the same method share one
chain.

## What you need

- A PC with the **.NET 10 SDK** (`dotnet --version` prints `10.x`), to build
  the `.dll` yourself. Optional: a mod can ship its `.cs` files instead, and
  the catalog (or the phone) compiles them (see
  [guide 1](CSharp-primeiro-mod#the-other-way-ship-the-cs-files)).
- A Bunny Loader **with C# support** on the phone (the first version after
  0.3.3).
- An editor that understands C#: VS Code with *C# Dev Kit*, Visual Studio or
  Rider. Autocomplete matters here: it is how you discover the game.

---

<sub>Página gerada de [`docs/mods-em-csharp/README.md`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/docs/mods-em-csharp/README.md). Edite lá: a wiki é regenerada a cada push na `main`.</sub>
