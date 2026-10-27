# Bunny Loader documentation

Bunny Loader is a mod loader for **Terraria Mobile**: an Android app that
boots the game and runs mods written in JavaScript inside it, in the
tModLoader style.

The documentation has three parts, for three kinds of readers:

## For mod makers

[**Mod guides**](Criando-mods): from the first hook to a boss with music, in
reading order.

0. [How it works: from TL Pro to Bunny Loader](Como-funciona)
1. [Hooks: changing what the game already has](Hooks-do-zero)
2. [`ref` and `out`](ref-e-out)
3. [Cost and performance](Custo-e-desempenho)
4. [New content: the ideas](Conte%C3%BAdo-novo)
5. [Items](Itens)
6. [Projectiles](Proj%C3%A9teis)
7. [NPCs: enemies, town NPCs and bosses](NPCs)
8. [Player and buffs](Jogador-e-buffs)
9. [Tiles](Blocos)
10. [Sounds and music](Sons-e-m%C3%BAsica)
11. [Talking between mods](Conversa-entre-mods)
12. [Globals and the world](Globais-e-mundo)
13. [The package page](P%C3%A1gina-do-pacote)
14. [Mod options](Op%C3%A7%C3%B5es-do-mod)
15. [Damage classes](Classes-de-dano)
16. [Hits](Golpes)
17. [Screen effects](Efeitos-de-tela)
18. [Touch buttons](Bot%C3%B5es-de-toque)
19. [Dust](Poeiras)
20. [Interface: panels, buttons and resource bars](Interface)

[Texture packs](Pacotes-de-textura): replacing sprites with PNGs, no scripts.

[**Mods in C#**](Mods-em-CSharp): hooks and full access to the game
in typed, compiled C#, with tabs comparing it to JS and tModLoader, measured
performance, and the path to moving Bunny Loader to C#.

1. [Your first C# mod](CSharp-primeiro-mod)
2. [Hooks](CSharp-hooks)
3. [`ref`, `out` and `Nullable`](CSharp-ref-out-e-Nullable)
4. [Values and objects](CSharp-valores-e-objetos)
5. [C# × JS × tModLoader](CSharp-compara%C3%A7%C3%A3o)
6. [Performance](CSharp-desempenho)
7. [Moving to C#](CSharp-migra%C3%A7%C3%A3o)
8. [Under the hood](CSharp-por-baixo-dos-panos)

## Reference

- [Methods by class](M%C3%A9todos-por-classe): the complete generated index of
  the JavaScript API, with signatures, inheritance, the base implementation's
  return value and limits. The [Excel spreadsheet](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/docs/referencia/metodos.xlsx)
  and the [CSV](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/docs/referencia/metodos.csv) let you filter the same records by
  class and method.
- [What each class has today](Refer%C3%AAncia-das-classes): `ModItem`, `ModNPC`,
  `ModProjectile`, `ModPlayer`, `ModBuff`, `ModTile`... field by field, with
  the game method behind each one and what is still missing compared to
  tModLoader.
- [ModPlayer hooks](Hooks-de-ModPlayer): contracts for combat,
  items, jumps, drawing, inventory, saving and networking.
- [PlayerDrawLayer](PlayerDrawLayer): custom layers and inserting into the draw cache.
- [ModSystem hooks](Hooks-de-ModSystem): world generation, GenPass steps, updates, lighting and networking.
- [ModItem use and ammo](ModItem-uso-e-muni%C3%A7%C3%A3o): animation, frames, selection, consumption and how the mobile game differs.
- [ModItem healing](ModItem-cura): normal and quick heal, refs, potion delay and composition with ModPlayer.
- [ModItem combat](ModItem-combate): modifiers, permissions,
  hitbox, PvP, ordering between classes and native filters.
- [The bridge and `bl`](Refer%C3%AAncia-da-ponte-e-bl): the syntax for talking to
  the game and every `bl.*` function.

## For people working on Bunny Loader

[**The native core**](N%C3%BAcleo): the C++ that runs inside the game.

- [Overview and boot](N%C3%BAcleo)
- [Hooks under the hood](N%C3%BAcleo-hooks): ShadowHook, the chain, the slots,
  the dispatcher.
- [Threads and the JS engine](N%C3%BAcleo-threads-e-motor-JS): the engine lock,
  the per-thread stack, `ifBusy`.
- [The JS ↔ game bridge](N%C3%BAcleo-ponte): names, types, structs, objects
  pinned against the garbage collector.
- [New content under the hood](N%C3%BAcleo-conte%C3%BAdo): per-type tables, compiled
  limits, saves.
- [Joining a server](N%C3%BAcleo-multijogador): syncing mods and textures from
  the Host screen, the handshake on join and the automatic return.
- [Shader research](N%C3%BAcleo-pesquisa-de-shaders): internal investigation notes,
  with evidence, limitations and next experiments; support not validated yet.

[**History**](Hist%C3%B3rico): the architecture decisions, the crash
investigations and the optimization rounds, with the measured data.

The PC tools (fast build, game dump, tests, benchmark) are in
[`tools/`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/README.md).

---

<sub>Página gerada de [`docs/README.md`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/docs/README.md). Edite lá: a wiki é regenerada a cada push na `main`.</sub>
