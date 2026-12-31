<p align="center">
  <img src="docs/images/hero.jpg" width="100%" alt="Tuned's home, player and artist screens">
</p>

Tuned is a YouTube Music player for Android. It plays songs, albums, playlists and podcasts with word-by-word lyrics, scrobbles to Last.fm, and sends audio bit-perfect to USB DACs.

### [Download the latest APK](https://github.com/calmerism/Tuned/releases/latest)

Needs Android 10 or newer. You can sign in to bring your YouTube Music library, or use it as a guest.

<br>

<p align="center">
  <img src="docs/images/home.webp" width="24%" alt="Home, with Quick picks and Jump back in">
  <img src="docs/images/player.webp" width="24%" alt="The player">
  <img src="docs/images/album.webp" width="24%" alt="An album page">
  <img src="docs/images/library.webp" width="24%" alt="Library, with smart playlists">
</p>

## What it does

**Lyrics**
- Word-by-word timing where the provider has it, with several providers to switch between.
- Translation, and romanisation for other scripts.
- Share up to five lines as a story card coloured from the cover.

**Sound**
- Bit-perfect output to USB DACs through its own audio engine, with a view of each stage the audio passes through.
- A 15-band equalizer and AutoEQ headphone correction.
- Crossfade, or AutoMix, which beat-matches songs when their tempos are close.
- Skip silence, speed and pitch, and a sleep timer.

**Your music**
- Sign in and your library, likes and history sync.
- Import public playlists from Spotify, Apple Music and YouTube.
- Download songs to a folder you choose, tagged with artwork and `.lrc` lyrics.
- Play songs stored on the phone, and pin favourites to the top of Library.
- Type an idea in Playlist Playground and get a playlist.

**Everywhere else**
- Android Auto, Chromecast, and four home screen widgets coloured from the cover.
- Scrobbling to Last.fm, for Tuned and other music apps on the phone, and listens sent to ListenBrainz.
- A yearly recap of your minutes, top songs and top artists.
- New versions install from Settings.

See what changed in each version in the [changelog](CHANGELOG.md).

## Build it yourself

<details>
<summary><b>Setup, settings and release builds</b></summary>

<br>

### Prerequisites

- Android Studio with JDK 21
- Android SDK with platform 37 and the NDK
- Python 3 (the build generates native secrets with it)
- Git


### 1. Configure the SDK

Point Gradle at the SDK in `local.properties`:

```properties
sdk.dir=/path/to/Android/sdk
```


### 2. Build

```bash
./gradlew assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/`.

#### Optional settings

These go in `.env` (see `.env.example`):

| Key | Description |
|---|---|
| `DISCORD_APPLICATION_ID` | Shows what you're playing on Discord. Off when empty. |
| `JAM_SERVER_URL` | Turns on Jam, listening together, against your own server. Hidden when empty. |
| `UPDATE_GITHUB_REPO` | `owner/repo` to check for new releases. Off when empty. |


### 3. Release builds

Release builds shrink the app with R8 and need a signing key in `local.properties`. To install as an update over the previous app, use the key it was signed with:

```properties
RELEASE_STORE_FILE=/path/to/keystore
RELEASE_STORE_PASSWORD=...
RELEASE_KEY_ALIAS=...
RELEASE_KEY_PASSWORD=...
```

```bash
./gradlew assembleRelease
```

*Keep that key safe. Without it, Tuned can't be installed as that update.*

</details>

## How it's built

<details>
<summary><b>The three layers, and where to find them in the code</b></summary>

<br>

Tuned is one Android app module plus a native USB audio driver module, split into three layers:

```mermaid
graph TD
    UI[Jetpack Compose UI] -->|state flows| Data[Repositories]
    UI -->|commands| Player[Playback service]
    Player -->|streams| Media3[Media3 ExoPlayer]
    Media3 -->|PCM| Native[Native audio engine, C++]
    Native -->|exclusive / bit-perfect| DAC[(USB DAC)]
    Data <-->|InnerTube| YTM[YouTube Music]
    Data <-->|scrobbles| LastFm[Last.fm]
    Data <--> Room[(Room database)]
    Data <--> Store[(DataStore settings)]
```

### 1. Interface (`ui/`)
* **Jetpack Compose**: every screen, with Material 3 components and Tuned's own type, colour and shape tokens in `ui/theme`.
* **Screens by feature**: `home`, `search`, `playlist`, `album`, `artist`, `player` (full player, lyrics, queue, share card), `settings`.
* **Widgets (`widget/`)**: RemoteViews drawn as bitmaps, since launchers can't load the app's fonts.

### 2. Playback (`playback/`, `cpp/`)
* **Media3 ExoPlayer** inside a media session service, so the notification, lock screen, Android Auto and Chromecast all drive the same player.
* **Native engine (`app/src/main/cpp`)**: PCM conversion, the equalizer, a lock-free ring buffer and direct output to the device, built with CMake.
* **USB driver (`audio/decent-usb-audio-driver`)**: talks to USB DACs directly for exclusive, bit-perfect output.

### 3. Data (`data/`)
* **Sources**: YouTube Music through InnerTube, Last.fm, and lyrics providers (`data/lyrics`).
* **Storage**: Room for playlists, play counts, downloads and caches; DataStore for settings. Names of saved data live in `data/StorageNames.kt` and stay fixed so updates never orphan what is on the phone.
* **Dependency injection**: Hilt.

</details>

Want to help? Start with [CONTRIBUTING.md](CONTRIBUTING.md).

## License

GPL-3.0. See [LICENSE](LICENSE).

Tuned is not affiliated with Google, YouTube, Last.fm, Spotify or Apple. It does not host or distribute media.
