<!-- crumb --><sub>Playing</sub><!-- /crumb -->

Bunny Loader is an Android app that opens Terraria with mods. It does not
replace the game and does not change it: it starts the copy of Terraria you
bought from Google Play inside its own app, loads the mods you chose, and lets
you play. This page takes you from nothing to the Bunny Loader home screen.

## What you need

You need an Android phone or tablet with **Android 7.0 or newer** and a
64-bit processor, which almost every phone from the last several years has.
You also need **Terraria from Google Play** installed on the same phone, since
Bunny Loader only opens the game you own; if it is missing, Bunny Loader tells
you so when you press **Play** and offers a button that opens the Play Store.
Finally, keep about 300 MB free: the app is around 240 MB, and mods and saves
take a little more.

## Downloading and installing

The official builds of Bunny Loader are shared on the Bunny Loader
[Discord](https://discord.gg/eunzRDSvuj). Download the APK file on your phone,
then open it from your notifications or your file manager.

The first time you install an app from a file, Android asks you to allow it:
tap **Settings**, turn on **Allow from this source** for the app you opened the
file with, and go back. Android then shows the install screen; tap **Install**.
Bunny Loader appears in your app list like any other app.

> [!WARNING]
> Only install Bunny Loader from the official builds. A modified APK can do
> anything a mod can, and more, with your phone, and it cannot update the
> official app later.

## The first launch

The first time it opens, Bunny Loader asks which language to use. It suggests
your phone's language; tap another one if you prefer, and then **Confirm**.
You can change it later in **Settings**, and the choice also applies to the Mod
Menu inside the game.

<p align="center"><img src="images/app/first-language.webp" alt="Bunny Loader's first screen, asking which language to use" width="520"></p>

After that you are on the **Home** screen, and the big green **Play** button
at the bottom opens the game. The [Launcher tour](Launcher-Tour) explains the
rest of the app, and [Installing mods](Installing-Mods) shows how to add your
first mod. Your characters and worlds from Terraria are not shared with Bunny
Loader automatically; [Saves and backups](Saves-and-Backups) explains how to
bring them over.

## Updating Bunny Loader

To update, download the new APK and install it over the one you have. Android
keeps everything: your mods, your settings, your characters and your worlds.
The first time the game opens after an update, Bunny Loader may take a little
longer, because mods that ship their source code are compiled again for the
new version.

If Android refuses with **App not installed**, the new file was signed by
someone else than the one you have: one of the two is not an official build,
or comes from a different developer. Android only updates an app with a file
signed by the same key. In that case, back up your saves first (see [Saves and
backups](Saves-and-Backups)), uninstall the old app, and install the new one.

## Bunny Loader and Bunny Loader Beta

Test versions are published as a separate app, **Bunny Loader Beta**. It
installs next to Bunny Loader instead of replacing it, with its own mods, its
own settings and its own saves, so you can try a new version without touching
the one you play with. Each of them also has its own copy of BL Editor if you
make mods: see [Setup on your phone](Setup-on-Your-Phone).

Android tells the two apart by their package names, which are also the names
of their folders in `Android/data` ([Saves and
backups](Saves-and-Backups#where-your-saves-are)):

| App | Package |
|---|---|
| Bunny Loader Beta | `com.bunnyloader.potatolabs` |
| Bunny Loader | `com.bunnyloader` |

## Coming from an older Bunny Loader Beta

Older versions of Bunny Loader Beta were the package `com.bunnyloader.beta`.
Since the package changed, Android does not update that app: the new Beta
installs next to it as another app, and it opens without your mods,
characters and worlds. Nothing is lost, because they are still in the old
app's folder, `Android/data/com.bunnyloader.beta`.

The easiest way to bring everything over is with a computer, because file
managers on the phone often cannot open `Android/data`. Open the new Beta once
and close it, so that its folder exists. Then connect the phone with a USB
cable and copy the `Players`, `Worlds` and `bunny_packs` folders from
`Android/data/com.bunnyloader.beta` into
`Android/data/com.bunnyloader.potatolabs`. They hold your characters, your
worlds and your mods. The launcher's own settings do not come along, so check
in **Packages** that the mods you play with are turned on.

A file manager on the phone that can open `Android/data` does the same job
without a computer: copy the same three folders. Mods can also be installed
again from the catalog instead of copied.

Uninstall the old Beta only after that: uninstalling an app deletes its
folder in `Android/data`.

<!-- nav -->

---

<p align="center"><a href="Launcher-Tour">Launcher tour →</a></p>
<!-- /nav -->
