<!-- crumb --><sub>Contributing</sub><!-- /crumb -->

None of them run by themselves in the build; they are all called by hand.

## Development

| Script | What it does |
|---|---|
| [`ui.sh`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/ui.sh) | A short UI cycle: builds without the game's assets and `.so` files, installs, opens and takes a screenshot (~6 s). |
| [`dump.sh`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/dump.sh) | Regenerates `local/refs/` from the installed game (pull + extraction + Il2CppDumper). |
| [`dumpgrep.sh`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/dumpgrep.sh) | Extracts a class, struct or enum block from `local/refs/dump.cs`. |
| [`gen-cheatdata.py`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/gen-cheatdata.py) | Generates `cheatbridge/bunny/CheatData.java` (the hand-picked NPCs) from `local/refs/dump.cs`. Items do not go through here: the menu sorts them by the game's own fields. |
| [`build-cheatbridge-dex.sh`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/build-cheatbridge-dex.sh) | Compiles the cheat menu to dex and embeds it as a C header. |
| [`bin2header.py`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/bin2header.py) | Binary → C array. Used by the script above. |
| [`ui-sprites.py`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/ui-sprites.py) | Crops the game's UI textures the menu uses (Journey hours, arrows) and the "?" for a missing mod item (`content/items/UnloadedIcon.h`). Receives the game's `Images` folder. |

```bash
tools/ui.sh                                     # iterate on screen
tools/dump.sh                                   # full pipeline
tools/dump.sh --skip-pull                       # reuses local/refs/base.apk
tools/dumpgrep.sh Projectile Terraria           # inspect a class
```

There will be no `.bmod` packer: the package is assembled by hand by the
author, with the documentation as a reference.

## App packages

Android treats each package as a different app, with its own folder in
`Android/data/<package>/` (mods, saves, logs) that no other app can read. The
build flags decide the package:

| Build | Package | Name on the phone |
|---|---|---|
| `:app:assembleDebug`, the APK shared on Discord | `com.bunnyloader.potatolabs` | Bunny Loader |
| [`build-aab.sh`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/play/build-aab.sh), for Google Play | `com.bunnyloader.potatolabs` | Bunny Loader |
| `:app:assembleDebug -Pbl.bench=true`, the hook measurement app | `com.bunnyloader.bench` | Bunny Loader Bench |

The APK and the Play bundle are the same app to Android. A phone holds only
one of them, and one updates the other when both carry the same key: the APK
and a bundle installed with [`install-aab.sh`](#play-store-bundle) do, since
both are signed with the official key, while the copy Google Play delivers is
signed by Play and has to be uninstalled before an APK goes in.

Older versions were `com.bunnyloader` and `com.bunnyloader.beta` (Bunny Loader
Beta). A phone that has one of them gets Bunny Loader as a second app, and
players bring their saves over as [Installing
Bunny Loader](Installing-Bunny-Loader#coming-from-an-older-version) explains.
The test scripts take the package from `BL_PKG`, which defaults to
`com.bunnyloader.potatolabs`; a device with an older app needs a new APK, or
`BL_PKG` set to the old package.

## Wiki

The guides live in the [GitHub wiki](https://github.com/JonataOliveiraa/Bunny-Loader/wiki),
its own Git repository, cloned at `wiki/` (ignored here):

```bash
git clone https://github.com/JonataOliveiraa/Bunny-Loader.wiki.git wiki
```

The plan, the page map and the writing rules are in
[`docs/historico/plano-wiki.md`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/docs/historico/plano-wiki.md).

| Script | What it does |
|---|---|
| [`wiki/build.py`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/wiki/build.py) | Run before every push of the wiki. Turns each `<!-- shot -->` code block into a code cutout (`images/code/`) with the code ready to copy below it, adds the section name and the previous/next links in sidebar order, and checks every page, anchor and image link. `--strict` also fails on links to pages that do not exist. |
| [`wiki/codeshot.py`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/wiki/codeshot.py) | One code cutout: the launcher's palette, stepped corners, Visual Studio colors for C#, `// (1)` at the end of a line becomes a numbered badge, `--hl` highlights lines. |
| [`wiki/gameshot.py`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/wiki/gameshot.py) | One game or app cutout, from a file or straight from a device (`adb:127.0.0.1:16384`): `--crop`, `--width`, and `--mark X,Y,W,H` for each numbered yellow box. |
| [`wiki/preview.py`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/wiki/preview.py) | Renders pages with GitHub's own Markdown renderer into `build/wiki-preview/`, with the sidebar and footer; links to pages that do not exist show dashed. |

```bash
python tools/wiki/build.py
python tools/wiki/preview.py Home Making-Mods
python tools/wiki/gameshot.py adb:127.0.0.1:16384 wiki/images/app/packages.webp --crop 390,0,820,480 --mark 403,80,792,52
```

## Play Store bundle

`tools/play/` builds and checks the `.aab` for Google Play.

| Script | What it does |
|---|---|
| [`init-upload-key.sh`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/play/init-upload-key.sh) | Creates the upload key once: `bunny-upload.keystore` and `keystore-play.properties`, both in `~/.bunnyloader`. Back them up outside the PC. |
| [`build-aab.sh`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/play/build-aab.sh) | Runs `:app:bundleRelease -Pbl.play=true`, writes `out/bunny-loader.aab` (+ `.sha256`) and runs the checks. |
| [`check-aab.sh`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/play/check-aab.sh) | Checks what Play enforces: `bundletool validate`, target SDK, not debuggable, no debug certificate, 16 KB pages, base module download size. Also checks that Unity's files are stored in the base APK. |
| [`install-aab.sh`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/play/install-aab.sh) | Installs the bundle on a connected device as Play would (splits and asset pack). It installs `com.bunnyloader.potatolabs` signed with the official key, so it replaces the APK on that device and keeps the data ([App packages](#app-packages)). |

```bash
tools/play/build-aab.sh
tools/play/install-aab.sh
```

The bundle has the package of the APK, `com.bunnyloader.potatolabs`, the app
on the Play Console. What `-Pbl.play=true` changes, compared with the APK:

- The bundle is signed with the **upload key**, because Play refuses a debug
  certificate and the official key is one (`CN=Android Debug`).
- The **target SDK** is 36, which Play requires. The APK stays on 34.
- `dotnet/`, `mods/` and `sprites/` go to the install-time **asset pack**
  `play_assets` (the `play/` module), because the base module has a 200 MB limit. The app reads them
  through `AssetManager`, which sees the pack. Unity's `bin/Data` has to stay in
  the base APK.

A bundle build is not debuggable, so `run-as` and the scripts that rely on it
do not work on an app installed from it.

## Downloading and extracting tModLoader mods

Double-click [`mods/baixar-tmod.bat`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/mods/baixar-tmod.bat), paste a Workshop
link and wait. It also accepts IDs and several links on the command line:

```powershell
python tools/mods/tmod.py "https://steamcommunity.com/sharedfiles/filedetails/?id=3810452158"
python tools/mods/tmod.py 3810452158 2824688072
python tools/mods/tmod.py --local "C:/Mods/MyMod.tmod"
```

Requires **Windows and Python 3.10+**. The script sets up portable versions of
the [official SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD),
[tModUnpacker 1.3](https://github.com/IVogel/tModUnpacker/releases/tag/1.3) and
[standalone 7-Zip](https://www.7-zip.org/download.html) in `build/tmod-tools/`.
The unpacker uses Windows' .NET Framework 4.6.1 or later; it does not need the
.NET SDK. The unpacker release has its SHA-256 pinned in the script. On first
use, SteamCMD's own update can take a few minutes; the script continues
automatically when the bootstrap finishes updating.

Each run creates a new folder in `out/tmod/<ID>/<date-time>-<suffix>/`:

- `tmod/`: the original `.tmod` files, keeping the Workshop's version folders.
- `extraido/`: one folder per package/version; inside it, the unpacker creates
  the folder with the mod's internal name, resources and DLLs. `.rawimg`
  becomes `.png`.
- `steamcmd.log` and `logs/`: download and extraction diagnostics.

Every `.tmod` of the item is extracted. Earlier results are kept. `--local`
only extracts; `--out FOLDER` changes the output; `--cache FOLDER` changes the
cache; `--steamcmd PATH.exe` and `--unpacker PATH.exe` use already installed
tools. `--timeout 900` is the default limit, in seconds, per call. In batches,
a failure is logged and the other items continue; any failure results in exit
code 1.

The download uses anonymous access, like
[tModLoader's server script](https://github.com/tModLoader/tModLoader/blob/stable/patches/tModLoader/Terraria/release_extras/DedicatedServerUtils/manage-tModLoaderServer.sh).
Private, removed, other-game or restricted items may not download. The script
checks SteamCMD's confirmation, the `.tmod`'s structure and hash, and refuses
internal names that would escape the extraction folder.

Extracting does not decompile the C# DLLs and does not convert the mod to
Bunny Loader. The extracted content depends on what the author put in the
package.

Validation tests, without network:

```powershell
python -m unittest discover -s tools/mods -p test_tmod.py -v
```

## Online catalog

The mods the Explore tab downloads live in a separate repository,
[Bunny-Loader-Mods](https://github.com/JonataOliveiraa/Bunny-Loader-Mods), with
no server. Separate from the app's code on purpose: a takedown request against
a mod only takes down the catalog, and the publishing token cannot write to the
code.

| Where | What |
|---|---|
| `main` | `index.json` (the list), `mods/<uid>/` (each mod's showcase: manifest, icon, cover, `description.md`, the authors' photos) and `ports/` (the sources of the ported texture packs). |
| Releases `mod-<id>-v<version>` | The `.bl` of each version. Never marked as *Latest*. |

The app reads everything without logging in (`raw.githubusercontent.com` and
the Release download link) and checks the index's sha256 before installing
([`RemoteCatalog.kt`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/app/src/main/kotlin/dev/bunnyloader/mods/RemoteCatalog.kt)).
There is no token in the APK. Only publishing needs one, on the PC.

When the launcher opens or comes back, the app checks the catalog. During the
fetch, Home and Explore show the spinning icon and the showcases' progress;
the last downloaded list remains available. On Home and Explore, pull down with
the scroll at the top and release to refresh the store. The showcases are
synced with up to four simultaneous operations.

A newer online version of an installed mod opens a popup with **Update**,
**Update all** and **Not now**. Each UID/version is announced once, when the
popup becomes visible; dismissing it keeps the update button on the page. A
later version produces another notice. Downloads continue after closing the
popup, with up to three simultaneous packages and serialized import. Offline,
new versions already known to the cache can also be announced.

**The easy way:** double-click [`mods/gerenciar.bat`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/mods/gerenciar.bat) (or
`python tools/mods/manager.py`). It opens a page in the browser
(`http://127.0.0.1:8770`) that shows the mods in `samples/` with each one's
status (up to date, new version ready, changed without bumping the version),
publishes with one click, bumps the version, checks and publishes a dragged
`.bl`, and removes mods from the catalog. The GitHub token comes from a local
file or environment variable and is never exposed to the page. The page only
serves this computer and requires a key randomized on every run.

Underneath, it calls the same command-line scripts.
[`mods/publish.py`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/mods/publish.py) checks the package with the app's import
rules, creates the Release, builds the showcase in `build/mods-repo/` (a clone
of the mods repository) and pushes the index:

Only ExampleMod goes inside the APK (`BUNDLED_SAMPLES` in
`app/build.gradle.kts`). The font pack in `samples/` is published here.
[`mods/pack.py`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/mods/pack.py) builds a folder's `.bl`, always with the same
bytes, in `build/mods-packs/`.

[`mods/port_textures.py`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/mods/port_textures.py) copies the images of resource
packs from the local Workshop to `build/mods-repo/ports/textures/`, creates
`manifest.json` with authorship and builds the `.bl` files. Example: `python tools/mods/port_textures.py 2439853873 2796830227`.
Each port has a README in `ports/textures/<name>/` of the mods repository; the
finished `.bl` files sit in `ports/textures/in bl/`.

The token can come from `BL_GITHUB_TOKEN`; without it, the script asks for it
on the spot, without showing it on screen.

```bash
python tools/mods/pack.py samples/FonteComicNeue # -> build/mods-packs/fontecomicneue-1.0.0.bl
python tools/mods/publish.py --dry-run Mod.bl    # checks and builds, no network
python tools/mods/publish.py Mod.bl Other.bl     # publishes
python tools/mods/publish.py --remove <uid>      # removes from the catalog (the Release stays)
python tools/mods/publish.py --feature consolaria # Home's "Featured" (uid or id; several = carousel)
python tools/mods/publish.py --feature           # clears it (back to the built-in mod.json `featured`)
```

The manager page has the same switch (the star on each catalog card).

### Download counts

GitHub counts every download of a Release asset. The `Download stats` Action
in the mods repository ([`mods/download-stats.yml`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/mods/download-stats.yml),
copied to `.github/` by `publish.py`) runs every 6 hours, sums the `.bl`
downloads of all Releases of each mod ([`mods/download_stats.py`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/mods/download_stats.py))
and commits `stats.json` when a number changed. The app reads it to rank the
Home's "Popular" list and shows the count on cards and on the mod page; without
the file, nothing is shown. Each update counts as a download, as on GitHub.
Run it by hand with `python tools/mods/download_stats.py build/mods-repo`, or
from the repository's Actions tab ("Run workflow").

Updating a mod means publishing the `.bl` with a higher `version` in
`manifest.json`: the app compares it with the installed one and shows
"Update". Republishing the same version with different content is refused.
`raw.githubusercontent.com` caches for a few minutes, so the change may take a
moment to show up in the app.

### Discord catalog updates

The PC manager and `publish.py` can announce catalog changes through a Discord
webhook. Set `BL_DISCORD_WEBHOOK_URL`, or put the webhook URL in
`bunnyloaderdiscordwebhook.txt` at the project root. That file is ignored by
Git. The URL is read only by the local Python process; it is not returned to
the browser, stored in packages or embedded in the Android apps.

After a successful GitHub push, each affected package gets one English embed:
**New package published**, **Package updated**, **Catalog listing updated** or
**Package removed**. Embeds contain the package's name, current and previous
versions where relevant, authors, package type, size, icon and release/download
links. Generated text is English; package and author names retain their names.
Emojis are stripped and mentions are disabled. Package descriptions and release
notes remain available through the links rather than being copied in their
original language.

Dry runs, local version bumps, uploads for validation, synchronization without
publication and unchanged republishes do not create announcements. A failed
GitHub push does not announce success; retrying its pending commit announces
the changes after confirmation. Reindexing announces changed listings only.

Discord failures do not turn a completed publication into an error. Pending
embeds and delivery history are saved locally in `build/discord-updates.json`.
They are retried on the next publication, manager synchronization/startup, or
with **Reenviar pendentes**. Discord's rate-limit cooldown is respected, and
each attempt sends at most ten queued embeds. Delivery requires Discord's
message confirmation (`wait=true`). As with other webhook clients, an ambiguous
network failure after Discord accepted a message can result in a duplicate on
retry.

The manager shows connection status and pending deliveries under
**Atualizações no Discord**. **Enviar teste** sends a clearly labeled connection
test without changing the catalog. Restart an already running manager and
refresh its browser tab after installing this feature. The Android catalog
publisher is independent and does not use this local webhook configuration.

The payload format and limits follow the official [Discord webhook
API](https://docs.discord.com/developers/resources/webhook#execute-webhook)
and [embed limits](https://docs.discord.com/developers/resources/message#embed-limits).

### Android catalog app

`catalog/` builds **BL Catálogo**, the same manager page on the phone (the
Kotlin [`Bridge`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/catalog/src/main/kotlin/dev/bunnyloader/catalog/Bridge.kt)
answers in place of `manager.py`). The APK carries no token. Publishing signs in
through a GitHub App with the device flow: the app shows a short code, you
approve it at `github.com/login/device`, and GitHub returns a user token limited
to what the App may do where it is installed.

- **Access:** the GitHub App has only *Contents: Read and write* (plus the
  mandatory *Metadata*) and is installed only on `Bunny-Loader-Mods`. The app
  checks that installation right after signing in.
- **Lifetimes:** the access token lasts 8 hours and lives only in memory. The
  refresh token (6 months, replaced on every use) is encrypted with an Android
  Keystore key that works only for 30 seconds after the fingerprint or the
  device PIN, in `noBackupFilesDir`. A new fingerprint or lock screen deletes
  it, so you sign in again.
- **Confirmation:** each publication and removal asks for the fingerprint or
  PIN, with the mod's name in the dialog. Opening the app asks once when the
  8-hour token has expired; cancelling shows the public catalog.
- **Signing out:** tap your account in the header. To cut access everywhere,
  revoke the App in GitHub (Settings → Applications → Authorized GitHub Apps).
- The phone needs a PIN, password or pattern (Android 11 or newer).

Creating the GitHub App (once): **Settings → Developer settings → GitHub Apps →
New GitHub App**, any homepage URL, no callback URL, *Expire user authorization
tokens* on, *Enable Device Flow* on, webhook off, the permissions above, *Only
on this account*. Then **Install App → Only select repositories →
Bunny-Loader-Mods**. No client secret or private key is needed. Put the
**Client ID** (public, starts with `Iv`) in `local.properties` and build:

```
bl.catalogClientId=Iv23li...
```

```bash
gradle :catalog:testDebugUnitTest :catalog:assembleDebug
```

### Precompiled mod code

Big mods spend most of their start compiling: Mono turns each method into
machine code the first time it runs. The catalog can carry that code already
compiled (Mono AOT for arm64), one file per mod, so the phone skips the work.
[`mods/aot_build.py`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/mods/aot_build.py)
builds those files on the PC and publishes them.

Why one set per release? A precompiled file checks the identity of every
assembly it was compiled against, `BunnyLoader.dll` included. Every APK carries
`assets/dotnet/aot-key.txt`, written by Gradle: the first 16 hex digits of the
SHA-256 of `BunnyLoader.dll` and the Mono version, like
`dc5e6e32d267ee2b-10.0.14`. A build with another `BunnyLoader.dll` has another
key and needs its own set; until it exists, the mods fall back to compiling on
the phone, and nothing breaks.

The script takes `BunnyLoader.dll` and the base library from the APK you pass,
downloads the catalog packages listed in `store/index.json` of the catalog
clone (cached in `build/aot/packages/`), compiles the mods that ship as source
with the same compiler the phone uses (the `.dll` comes out byte for byte the
same), and runs `mono-aot-cross` from the NuGet package
`Microsoft.NETCore.App.Runtime.AOT.win-x64.Cross.android-arm64` (the version
matches the runtime and its SHA-256 is pinned in the script), then the NDK
`clang` and `ld.lld`. The output lands in `build/aot/<key>/`: one
`<Mod>-<dll hash>.dll.so.gz` per mod and `<key>.json`, the list the app reads.

```bash
python tools/mods/aot_build.py --apk out/bunny-loader.apk                  # builds only
python tools/mods/aot_build.py --apk out/bunny-loader.apk --publish --dry-run
python tools/mods/aot_build.py --apk out/bunny-loader.apk --publish        # Release aot-<key> + store/aot/<key>.json
python tools/mods/aot_build.py --apk out/bunny-loader.apk --reuse --publish # publishes what is already built
python tools/mods/aot_build.py --no-store --pack path/to/Mod.bl                 # one local mod, for tests
```

`--publish` uses the catalog clone's own `publish.py` (same token, the noreply
address on the commit, the same checks before pushing) and only ever sends
catalog mods, so it refuses `--pack`. All 52 catalog mods build in about
12 minutes, 6.5 MB packed; most of that time is compiling the source mods.

On the phone, the launcher does the rest on its own, on resume and after
every package scan ([`AotImages.kt`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/app/src/main/kotlin/dev/bunnyloader/game/AotImages.kt)):
it reads `store/aot/<key>.json`, hashes each installed mod's `.dll`, downloads
the file made for that exact hash from the Release, checks its SHA-256 and
keeps it in `files/aot/<key>/`, deleting other keys. The game registers those
files with `mono_aot_register_module` before Mono starts. The log says
`dotnet: N AOT image(s) registered from ...`.

To test without publishing, put the contents of `build/aot/<key>/` in
`Android/data/<package>/files/aotstore/` on the phone: a debug build reads the
list and the files from there instead of the internet. Delete the folder when
you are done.

## Tests

The tests live in [`tests/`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/tests) at the top of the repository.
They are **C# mods**: each folder installs into the game, does what it tests for
real (uses the item, summons the boss, saves and reloads the world) and writes one
log line per check, ending in `<tag> END pass=N fail=M`. The tag is the manifest
`id` in lowercase: `npc/ai` has the id `CsNpcAi` and logs `csnpcai`.

| Folder | What is in it |
|---|---|
| `harness/` | `env` (god mode, no enemies) and `auto` (the autopilot state log), installed with every test; `shared` (stubs compiled into several tests); `wldmake` (builds the Example Mod arena world) |
| `loader/` | Loading, assets, localization, saves, mods that use each other, source-only mods, API gaps, generics, FNA, `On_` hooks, world entry, load order |
| `items/`, `player/`, `projectiles/`, `npc/`, `tiles/`, `world/`, `subworld/`, `net/`, `config/`, `ui/`, `graphics/`, `audio/` | One area of the API each |
| `examplemod/` | Checks that run with the Example Mod; `check` compiles it on the PC |
| `perf/` | Measurements: hook and frame cost, the compiler, the launcher, the sound queue |
| `mp/` | The multiplayer battery: `mp.py`, the suites and their packs ([README](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tests/mp/README.md)) |

A test is named by its path in `tests/` (`npc/ai`), by its manifest id
(`CsNpcAi`) or by its tag (`csnpcai`).
[`run-cs.sh`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tests/run-cs.sh) builds nothing: it installs the test
(with `harness/env` and `harness/auto`), opens the game, enters the test world,
waits for `END` and prints the result lines; `SAMPLE=1` adds the Example Mod.
[`run-mp.sh`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tests/run-mp.sh) does the same on two emulators, host
and client. [`run-taps.sh`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tests/run-taps.sh) also performs the taps
and swipes a test asks for in its log. [`run-suite.sh`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tests/run-suite.sh)
runs a list and writes a table to `tests/out/`. [`run-phone.sh`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tests/run-phone.sh)
runs one test on a phone, keeping a copy of its saves and settings to restore.
[`build-cs.sh`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tests/build-cs.sh) compiles the given packages, or
all of them.

```bash
bash tests/build-cs.sh config/modconfig
bash tests/run-cs.sh config/modconfig
SAMPLE=1 bash tests/run-cs.sh examplemod/items
CLIENT=127.0.0.1:16417 bash tests/run-mp.sh config/mp
```

| Test outside the game | What it checks | Needs the Example Mod |
|---|---|---|
| [`tiles/settled`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/tests/tiles/settled) | Mod tile readiness, including zero registered tiles: keeps quick start from waiting forever without the Example Mod. A standalone binary (`run.sh`), without opening the game or touching saves. | no |
| [`loader/ordersort`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/tests/loader/ordersort) | Sorting by `dependencies` (`mods/LoadOrder.cpp`) and reading the field from the manifest (`mods/ManifestText.cpp`): a dependency before whoever asks for it, the launcher's order for the rest, missing/cycle/ambiguous id disables the mod, an already sorted list does not change (the sync's). Runs on the PC: `wsl bash tests/loader/ordersort/run.sh`. | no |
| [`graphics/texpacknative`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/tests/graphics/texpacknative) | The production `content/textures/TexturePacks.cpp` against IL2CPP/Unity simulations, built with g++ on Linux/WSL: `python3 tests/graphics/texpacknative/run.py`. | no |
| [`perf/soundasync`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/tests/perf/soundasync) | A bounded SFX queue off the game thread: states/failures, cancellation, concurrent pause, retention and an Android A/B with normal and extreme load and bursts; see the [README](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tests/perf/soundasync/README.md). | save copies only |
| [`perf/launcher`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/tests/perf/launcher) | Launcher loading: cache/concurrency, GIFs and per-uid invalidation, with an A/B comparison of Explore, Settings and the page on Android. See the [README](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tests/perf/launcher/README.md) and the [results](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tests/perf/launcher/RESULTADOS.md). | restores preferences/cache; does not start the game |

[`mp-session.sh`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/tools/mp-session.sh) starts a multiplayer session between two
MuMu instances: one hosts, the other joins, with no new enemies and during the
day.

## Measurement and investigation

| Folder | What it is |
|---|---|
| [`bisect/`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/tools/bisect) | `buildat.sh <commit>` builds an old commit's APK in a worktree outside the repository (third-party sources, assets and the game's `.so` files linked through junctions and undone before deleting) and leaves it at `out/bisect/app-<commit>.apk`: the binary search for a regression. One build at a time. Careful: MuMu only has a 60 Hz screen, and another instance running on the PC distorts the measurement. |
| [`crash-trials/`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/tools/crash-trials) | Creates worlds in a row on MuMu, restarting the app on each attempt, and counts crashes ([history](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/docs/historico/AVALIACAO-PONTE-E-CRASH.md)). |
| [`disasm/`](https://github.com/JonataOliveiraa/Bunny-Loader/tree/main/tools/disasm) | Annotated disassembly of `libil2cpp.so` (`prep.sh` generates the caches from `local/refs/`). Compiled limits: `scan_limits.py` (`cmp #N`), `scan_loops.py` (end of a loop in bytes), `scan_movs.py` (`new T[N]`) and `scan_halved.py` (the drop's `0 < x < N` done by halves). See [content under the hood](Native-Content#the-compiled-limits). |

<!-- nav -->

---

<p align="center"><a href="Translating-the-App">← Translating the app</a> &nbsp;·&nbsp; <a href="Releases-and-Signing">Releases and signing →</a></p>
<!-- /nav -->
