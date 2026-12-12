# sori

Samsung's 2014 **Music** app (Galaxy Grand Prime / Core Prime,
Android 4.4), ported to current Android, so it runs on any phone with Android 7 or newer, Samsung or not.

It is a port, not a remake: the app runs Samsung's original code and resources, deodexed from
the phone's firmware, with targeted patches and a small compatibility layer for everything that
changed in Android since KitKat. [`app/`](app/) holds the ported app itself, ready to build.

> [!IMPORTANT]
> **This repository contains Samsung's app** (its code in `app/smali` and its resources in
> `app/res`). Keep the repository private, and don't redistribute it or the APKs built from it.

## Features

Everything in the original app works on the phones tested so far (Android 15 and 16):

- Library tabs: tracks, albums, artists, genres, folders, composers, with album art
- Playback with notification, lock-screen and headset controls (via a real `MediaSession`)
- Playlists: favourites, most/recently played, recently added; create, add, remove, reorder
- Search, lyrics (ID3v2.3 `USLT`), "Set as" ringtone, Music auto off (sleep timer)
- The original 3×1 home-screen widget
- Full player scaled to today's taller screens

The ported app installs as `com.sori.music`, alongside any current Samsung
Music.

## Requirements

- Linux or macOS with `bash`, `make`, `curl`, Python 3, JDK 11+
- Android SDK with build-tools 36 and a platform (default `android-37.0`), at `$ANDROID_HOME`
  (default `~/Android/Sdk`)
- `adb` to install it

## Building

```sh
make tools                 # download the pinned apktool / baksmali (checksummed)
make build                 # build build/Sori.apk from app/ and shim/
make install SERIAL=<serial-of-phone>
```

`make help` lists every target. The first build creates a signing key in `keys/`. Keep it:
updates install over the existing app only when signed with the same key.

## First launch

The app asks for:

- **Music/storage access:** the library, plus write access, which Android requires for removing
  and reordering playlist tracks
- **Phone state:** to pause for calls
- **Notifications**

Android also shows a one-time notice that the app was built for an older version of Android.
If you reinstall, the app may ask once to take back its own playlists (Android 11+ ties
playlists to the app that created them).

## How it works

- **[`app/`](app/)** is the ported app as apktool source: `AndroidManifest.xml`, `res/` and
  `smali/`. It is Samsung's app with Samsung's music library merged in, already patched for
  current Android: new package name, target SDK 24, framework calls redirected to the shim,
  screen-size resources, a two-pane landscape player, and fixes found on modern Android.
  Change the app by editing these files directly.
- **[`shim/`](shim/)** is our Java compatibility layer (`com.sori.shim`). It covers MediaStore
  differences, playlists, media buttons via a real `MediaSession`, permissions and Samsung
  feature flags.
- **`make build`** compiles the shim, converts it to smali, adds it to a copy of `app/`, then
  assembles, aligns and signs the APK.

`app/` was originally made by decoding and deodexing the stock app from the phone and running
patch scripts over it. Those scripts are in the git history, before `app/` was added.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the design decisions and
[docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) for testing and making changes.

## Known issues

- Lyrics are read only from ID3v2.3 tags. The original app was the same.
- SoundAlive opens the system equalizer: Samsung's effects engine isn't available.
- Years list: untagged tracks are grouped under "0".

## License

Our own work in this repository (`shim/`, `scripts/`, the docs, and our changes to the app) is
licensed under the [GNU GPL v3](LICENSE). Samsung's app in `app/` isn't ours to license: it stays
Samsung's property and isn't covered by the GPL.

## Legal

Samsung, Galaxy and the Music app are trademarks and property of Samsung Electronics. This project
is not affiliated with or endorsed by Samsung. This repository includes Samsung's app for the
owner's personal use: keep it private.
