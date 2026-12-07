<!-- crumb --><sub>Contributing</sub><!-- /crumb -->

This page is for whoever publishes Bunny Loader builds. It explains how the
release APK is signed, why the key matters for players who update the app, and
how to check which key an APK carries.

`assembleRelease` signs with the key from `keystore.properties` in
`~/.bunnyloader` (`%USERPROFILE%\.bunnyloader` on Windows, or the folder in
`BL_SECRETS_DIR`); its `storeFile` is relative to that folder. Copy
[`app/keystore.properties.example`](https://github.com/JonataOliveiraa/Bunny-Loader/blob/main/app/keystore.properties.example), which also
has the `keytool` command to create the key. The variables
`BL_RELEASE_STORE_FILE`, `BL_RELEASE_STORE_PASSWORD`, `BL_RELEASE_KEY_ALIAS` and
`BL_RELEASE_KEY_PASSWORD` work too. The key and the file never sit inside the repository folder.
Without them, the release APK comes out unsigned.

When that key is set, the debug APK is signed with it too. Without it, Gradle
falls back to the debug key of the machine running the build.

Keep the key safe: Android only updates the app in place with the same
signature. The official APKs on the Releases page are signed with this
certificate:

```
SHA-256: DB:68:1B:9C:95:91:58:E8:AF:08:65:EC:2F:F1:A0:A1:B5:EB:6C:41:41:2D:86:FD:29:E6:AA:91:9B:E3:A6:90
```

An APK built on another machine has a different signature: installing it over
the official one (or the other way around) fails with "App not installed".
Back up `Android/data/<package>` (players, worlds, mods; [App
packages](Tools-and-Tests#app-packages) lists the package of each build) and
uninstall first. `apksigner verify --print-certs bunny-loader.apk` shows which key an APK
carries.

`versionCode` is the number of commits on the branch, so each new build can
update the previous one.

What else does a release need? The precompiled code of the catalog mods. It
only works with the exact `BunnyLoader.dll` it was built against, so a build
that changes the C# API leaves every catalog mod compiling on the phone again:
nothing breaks, the game just starts slower. Once the APK is final, build and
publish the new set from that APK (about 12 minutes, most of it compiling the
mods that ship as source):

```bash
python tools/mods/aot_build.py --apk out/bunny-loader.apk --publish
```

[Precompiled mod code](Tools-and-Tests#precompiled-mod-code) explains what
it builds and what it checks.

<!-- nav -->

---

<p align="center"><a href="Tools-and-Tests">← Tools and tests</a></p>
<!-- /nav -->
