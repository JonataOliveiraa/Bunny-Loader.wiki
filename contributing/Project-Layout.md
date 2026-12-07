<!-- crumb --><sub>Contributing</sub><!-- /crumb -->

This page is the map of the repository: which folder holds what, and the rules
that decide where a new file goes and how it reads. The same rules, in short,
are in [CONTRIBUTING.md](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/CONTRIBUTING.md#project-layout), and a script checks the
ones a machine can check.

## What is in each top-level folder?

| Folder | What it holds |
|---|---|
| [`app/`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/app) | The Bunny Loader app: the launcher in Kotlin and the native core in C++. |
| [`csharp/`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/csharp) | The C# side, in `BunnyLoader.sln`: `BunnyLoader`, the API that mods compile against, `BunnyLoader.Compiler`, which compiles source mods with Roslyn, and `ProxyGen`, which writes the game's API from the dump. |
| [`catalog/`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/catalog) | BL Catalog, the app that publishes mods to the online catalog and compiles their sources. |
| [`play/`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/play) | The asset pack of the Google Play build and the store listing texts. |
| [`samples/`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/samples) | `ExampleMod`, the port of tModLoader's ExampleMod, and `FonteComicNeue`, a font pack. |
| [`tests/`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/tests) | The test mods, grouped by area, and their runners, described in [Tools and tests](Tools-and-Tests#tests). |
| [`tools/`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/tools) | Scripts, described in [Tools and tests](Tools-and-Tests). |
| [`docs/`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/docs) | `legal/`, the licensing scope and the trademark rules; `historico/`, the record of plans and measurements as they were written; and the images the README uses. The guides live in this wiki. |
| [`changelogs/`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/changelogs) | One file per release. |
| [`gradle/`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/gradle) | The Gradle wrapper. |

Inside `app/src/main/`, `kotlin/dev/bunnyloader/` is the Android side (the
launcher, the activity that boots Unity, the package manager), `cpp/` is the
native core, whose folders are mapped in [Native core](Native-Core#the-folders),
and `embed/` holds the PNGs the native core embeds. The Mod Menu's Java is in
`app/src/cheatbridge/java/`: the build compiles it to dex and embeds it in the
native library.

## Where does a C# type live?

In `csharp/BunnyLoader`, folders follow namespaces, so
`Terraria.ModLoader.NPCLoader` is in `Terraria/ModLoader/NPCLoader.cs` and
`Microsoft.Xna.Framework.Vector2` is in `Microsoft/Xna/Framework/Vector2.cs`.

A game type has two halves. ProxyGen writes the half that talks to the game,
`Player.g.cs`, into `csharp/BunnyLoader/obj/generated/` during the build; Git
ignores it. Everything written by hand for `Player` is in one
file, `Terraria/Player.cs`. tModLoader names that half `Player.TML.cs` because
its other half is the game's own decompiled source in the same tree; here the
other half is in `obj/`, so the hand-written file keeps the plain name.

The one type with a third file is the XNA math. FNA's code is under the
Microsoft Public License, so it stays in files of its own in
`Microsoft/Xna/Framework/FNA/<Type>.cs`, and Bunny Loader's constructors and
operators for the same type are in `Microsoft/Xna/Framework/<Type>.cs`.
[THIRD_PARTY_NOTICES.md](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/THIRD_PARTY_NOTICES.md) says which is which.

## Why is every type in a single file?

Because a reader looking for `NPCLoader.CanHitPlayer` opens `NPCLoader.cs` and
finds it, without guessing which of fifteen parts holds it. The rule holds in
every language: a type has one file, with the type's name, and a type that
grows too big is split into other types with names of their own, never into
`NPCLoader.Draw.cs` and `NPCLoader.Town.cs`. A small type that used to hide in
another type's file, like `SlopeType` inside the tile code, gets its own file.

A single file reads in blocks, in a fixed order, with a blank line between
them: the state and registration first, then setup, then the hooks in the
order the game calls them. A loader keeps the order of tModLoader's file of
the same name, so the two can be read side by side. There are no `#region`
markers and no banner comments: tModLoader's `NPCLoader.cs` has none, and the
order alone is enough.

## What goes at the root, and what never enters the repository?

The root holds the build entry points (the Gradle files and `global.json`),
`README`, `LICENSE`, `CONTRIBUTING`, `SECURITY`, `THIRD_PARTY_NOTICES`, the Git
files and the top-level folders. `PRIVACY` stays there too, because Google Play
links to its address. Local data that is not part of the project goes in one
ignored folder, `local/`:

| Folder | What it holds |
|---|---|
| `local/refs/` | The game dumps (`dump.cs`, `DummyDll/`, `script.json`, `libil2cpp.so`), described in [Building from source](Building-From-Source). |
| `local/game-assets/` | The game's assets for the APK build. |
| `local/tModLoader/` | tModLoader's source, read by the API reference generator and the FNA inventory. |
| `local/sprites/`, `local/icons/` | Game sprites by ID and the source art of the launcher icons. |
| `local/sounds/`, `local/ports/`, `local/licensing-classes/` | Test audio, texture ports and the game's licensing classes. |

Secrets never sit inside the repository folder, not even ignored. Keystores,
tokens and webhooks go in `%USERPROFILE%\.bunnyloader\` (`~/.bunnyloader`), or
in the folder `BL_SECRETS_DIR` names, or in environment variables;
`publish.py`, for example, reads `BL_GITHUB_TOKEN` first. The Gradle build reads
`keystore.properties` from that folder, and its `storeFile` is relative to it.

Generated code never sits next to hand-written code: it is generated in the
build, or kept in a folder named `generated/`. Code that leaves the project
leaves the tree, and a tag keeps it, the way `js-final` keeps the JavaScript
runtime.

## How are things named?

Names are in English. C# folders follow namespaces and Kotlin folders follow
packages; every other folder is lowercase-kebab. A C# or Kotlin file has its
type's name, a Python module is snake_case, and scripts and documents are
lowercase-kebab. The record in `docs/historico/` follows the same rule; its
README has a table from the old uppercase names to the new ones.

## How is the layout checked?

[`tools/lint/layout.py`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/lint/layout.py) checks three of the rules: a code file
named like a part of a type (`Player.TML.cs`, or `NPCLoader.Draw.cs` next to
`NPCLoader.cs`), a file at the root that is not on the list above, and a file
whose name or content looks like a secret (keystores, GitHub tokens, Discord
webhooks, private keys). Each problem comes out on one line, with the file,
the rule's number from CONTRIBUTING.md and what to do.

With no arguments it checks every tracked file:

```
python tools/lint/layout.py
```

As a pre-commit hook it checks only what the commit adds, so a commit that
breaks a rule stops before it is made:

```
sh tools/lint/install-hook.sh
```

The hook goes into the repository's `.git/hooks`, shared by every worktree,
and does nothing on a branch that does not have the script.

## What runs on GitHub?

[`.github/workflows/ci.yml`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/.github/workflows/ci.yml) runs on every push to `main` and on
every pull request, in three jobs:

| Job | What it runs |
|---|---|
| `csharp` | Builds `ProxyGen`, `BunnyLoader.Compiler` and `tools/mods/csbuild`. |
| `android` | `./gradlew :app:testDebugUnitTest -Pbl.nativeBuild=false -Pbl.csharp=false`: the Kotlin unit tests, without the native core or the C# runtime. |
| `python` | The layout check above and the `tools/mods` tests. |

`BunnyLoader` itself is not built there: its proxies are generated from the
game's dump in `local/refs/`, which stays on the developer's machine. The APK
and the test packs need the game files too, so they run locally, as in
[Tools and tests](Tools-and-Tests).

<!-- nav -->

---

<p align="center"><a href="Contributing">← Contributing</a> &nbsp;·&nbsp; <a href="Building-From-Source">Building from source →</a></p>
<!-- /nav -->
