# Nuvio Lineup 3.1 for Fire TV (pre-release)

**Already using 3.0?** Open **Settings → App updates → Update now**. Confirm the installation on your TV. Keep your current app and data.

[Direct 3.1 APK](https://github.com/samuelwendt/Nuvio-Lineup/releases/download/v3.1/Lineup3.apk) · [Full 3.1 source, notes and checksums](https://github.com/samuelwendt/Nuvio-Lineup/releases/tag/v3.1)

Networks includes a searchable TVmaze index of 7,439 series. Open a network and select **Search here** to search across pages. Use **All credits** to filter related networks. Find *A Knight of the Seven Kingdoms* under HBO, *Solar Opposites* under Hulu and *Yellowstone* under Paramount+ with its Paramount Network credit. The dashboard checks for newly indexed series on daily launch. The index needs no TMDB token. Credits can be incomplete and do not establish current US streaming rights or playback. Films remain curated. The [TVmaze](https://www.tvmaze.com/api) series index and schedule are adapted under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

## Installing through Downloader

Code **3231508** installs the original 3.0 build. After installation, use **Settings → App updates** for 3.1. Version 2.1 and its code remain separate.

### Version 3.0 setup

**Downloader code [3231508](https://aftv.news/3231508+)** · [Lineup3.apk](https://github.com/samuelwendt/Nuvio-Lineup/releases/download/v3.0/Lineup3.apk) · [Full 3.0 source, notes and checksums](https://github.com/samuelwendt/Nuvio-Lineup/releases/tag/v3.0)

Version 3 adds a customizable Home screen, Live Now, network collections, search filters and a personal library. This unofficial build requires Android API 24 or later and 32-bit ARM support. Physical Fire TV testing is pending.

1. In Downloader, enter **3231508**, select **Go**, then select **Install**. Keep 2.1 installed. Select **Nuvio Lineup 3**.
2. To try your existing 2.1 player, go to **Settings → Player** and switch **Built-in** to **Lineup 2.1**. Select a familiar title. The 3.0 dashboard can ask 2.1 to open a title or a matching channel. It cannot read 2.1 credentials, history or schedules.
3. To use the built-in player, select **Settings → Open player**. Set up your authorized sources on the first profile. Version 3 uses separate storage, a separate update feed and a new signing certificate.
4. Use **Settings → Customize on phone** to change rows and filters. Use **Settings → Channel settings** to import channels.

Use this build on a single-user TV. The dashboard does not enforce the player's profile locks. The app includes curated lists of originals and co-productions. Additional US service catalogs require a personal TMDB read access token. The app includes no movies or episodes.

---

# Nuvio Lineup 2.1 for Fire TV

Unofficial Nuvio One fork for Android-based Fire TV devices. Create 24/7 channels, import channel lists from a phone and check for app updates on your TV.

**Downloader code [4043679](https://aftv.news/4043679+)** · [Latest APK](https://github.com/samuelwendt/Nuvio-Lineup/releases/latest/download/Lineup.apk) · [Full 2.1 source](https://github.com/samuelwendt/Nuvio-Lineup/releases/download/v2.1/Lineup-2.1-source.zip) · [Release notes and checksums](https://github.com/samuelwendt/Nuvio-Lineup/releases/tag/v2.1)

Unofficial test build, 29 December 2026. The package is `tv.lineup.studio`, version code 108162, for API 24+ devices that support 32-bit ARM. No physical Fire TV or iPhone test has been performed.

## Install on an Android-based Fire TV

1. Open Downloader on your TV, enter **4043679** and select **Go**. You can also download [Lineup.apk](https://github.com/samuelwendt/Nuvio-Lineup/releases/latest/download/Lineup.apk) on your TV. The full matching source is the Lineup-2.1-source.zip release asset for v2.1.
2. If Android requests permission to install from your chosen installer, review the request. Only use trusted sources. Fire TV devices running Vega OS cannot install this Android APK.
3. Confirm Nuvio Lineup. If updating a previous Lineup build, choose Update. Keep your app data. Cancel if asked to remove another app.
4. Start Nuvio Lineup in Projectivy. Wait for the nine counts. Open Nuvio One from the Lineup screen. Use profile 1 and select Live TV. The phone import and setup controls are on the Lineup screen.
5. If the guide was already open, close the player and restart Lineup. If the guide stays out of date, force stop Nuvio Lineup and open it again. Do not clear storage.
6. Use Add 6 comedy channels to create The Office (US), Rick and Morty, Parks and Recreation, Curb Your Enthusiasm, Community and 30 Rock. Look at the preview first. Existing names are skipped. These are new schedules with 779 programs, without old play positions.

The separate standard Nuvio One package is `app.onetube.tv`. On a first install, use your own add-ons and authorized sources. Do not share accounts, keys or login codes. No media or account credentials come with this build. Use a matching Lineup release for upgrades. The normal Nuvio updater targets the upstream package.

## Update in Lineup

On the Lineup home screen, select **App updates**. The app also checks GitHub on launch or resume if the last successful check was at least 24 hours ago. Select **Update now** to download. Allow installation from Lineup if prompted and approve the Fire TV installer. Use the Lineup screen for this. The separate upstream Nuvio player may show its own update notices. The GitHub APK link above also works for manual updates.

The client reads lineup.json from the latest public release. It retrieves the version-specific APK via HTTPS. It checks the size, SHA-256, package, higher version code, ARM libraries and signer against the installed app. The updater never asks for GitHub credentials. The TV sends ordinary web requests to GitHub and its release servers. Updates are optional. Checks do not install anything silently.

## Add channels from an iPhone

On a trusted private network, select Import from phone. Scan the QR code with the camera on the phone. Both devices need access to each other on the same local network. Accept local network access if requested. Leave the QR code open. The temporary HTTP page is unencrypted and has no user login. Anyone with the live QR code and network access can submit a request. Check it on the TV. Close the dialog if anything looks unexpected. Do not send passwords or tokens.

- Enter a channel name. Select TV series or Movie. Search by title or IMDb ID. Tap a result to add it. Tap a selected title to remove it. Choose a play order, then send and approve the preview on the TV.
- Alternatively, open Import a channel file. Select a JSON file from Files or paste JSON, then send it. One submission ends the session. If a title fails to resolve, a new scan may be necessary. The page also expires after 15 minutes or when closed. No other phone app is required.
- The phone page sends searches to the TV. The TV queries Cinemeta. A channel file contains title identifiers and settings only. A pack accepts 1 to 10 channels, 40 titles total, 32 KiB, and up to 6,000 dated programs. Split larger sets into separate imports with distinct names. Reusing a name skips that channel. Each series includes its available dated episodes, excluding specials.
- Example file in studio/assets/comedy.json. The accepted order settings are mix, shuffle and sequence. Sequence plays series in listed order, then movies. Mix rotates shuffled title lists in a fixed loop. Shuffle uses the player's shuffle mode.

## Program guide

Seven new channels include 398 selections, 397 distinct titles and 4,347 initial programs. One movie belongs to two channels. All three movie lists are fixed. The four new documentary channels follow selected series for new dated episodes. The two original channels retain their starter programs and automatic subject search. Select a documentary channel to toggle updates. Add older episodes expands the two original active channels. The new seven already use the full dated snapshot. Enabled channels can restore missing starter entries.

The app requests a daily job. Fire OS can delay it. Checks have a time limit. Use Check for episodes for a manual scan. Imported series are checked while their channels exist. New programs merge when the Lineup screen next starts or resumes. Keys are per-profile. Local edits are in profile 1 and can be affected by upstream setup sync. Lineup saves the last guide before writing a new one in the app's private directory. It does not edit playback credentials.

Titles, dates and durations come from catalog data. Some film dates use the catalog year only. Some schedules use estimated episode lengths. Metadata can be wrong, missing or late. No availability or continuous playback is guaranteed. Episode listings for Secrets of the Lost are adapted from [TVmaze](https://www.tvmaze.com/shows/35069/secrets-of-the-lost) under [CC BY-SA](https://www.tvmaze.com/api#licensing). Other initial title data comes from Cinemeta. QR code generation uses Project Nayuki (MIT, included).

## Building and verification

Download and extract [Lineup-2.1-source.zip](https://github.com/samuelwendt/Nuvio-Lineup/releases/download/v2.1/Lineup-2.1-source.zip) for the complete build files. The paths below start in this archive.

This package contains the extension's Java source, artwork, metadata fixtures, build scripts and verification reports. The source/ directory contains the developer's tagged GPLv3 source, excluding key stores. This project adds a first screen and scheduler to the pinned ARM distribution. Its player, native libraries and seven original DEX files remain unchanged. The new code is compiled as a separate DEX. The Android manifest combines the launcher, isolated package and provider names, and a network job. The extension uses no additional Android permissions. The original player and its network features retain their own permissions and policies. Automatic catalog requests go to v3-cinemeta.strem.io with title IDs and no account credentials.

To reproduce the package on Linux use Python 3, curl, JDK 21, Android SDK platform 35 and Build Tools 35.0.0. For tests, place Kotlin 2.3.0 on PATH. Set JAVA_HOME and ANDROID_HOME. From the project folder run the following.

```sh
bash studio/tools.sh
bash studio/tests/test.sh
bash studio/package.sh
python3 studio/tests/verify.py
bash studio/tests/release.sh
```

The packaging script validates the public ARM release hash, uses pre-rendered tiles and creates a new personal signing key on the first run. Keep your local signing key and password private for subsequent updates. Independently signed rebuilds cannot replace this test build without removing the test build first. The developer's key and the personal signing key are excluded. Regenerating the tile artwork is optional and uses Pillow plus Inter Bold. The rendered results are included.

The compatibility test compiles Nuvio's original channel parser, schedule, episode, source and planning classes against minimal stream and EPG data stubs. The offline fixtures contain only metadata fields used for building the schedule. For an optional mobile viewport test use Python Playwright with CHROME set to your Chromium binary and run python3 studio/tests/phone.py. The test uses a local server and simulated search results. The reports confirm scheduling and APK structure, not device installation or playback.

## Releasing a new version

Update the version, build code, notes, test fixtures and repository in studio/src/tv/lineup/studio/Release.java, studio/assemble.py, studio/notes.txt and tests as applicable. Retain the signing identity for upgrades. For independent forks change the feed URL to your own project. Attach Lineup.apk, lineup.json, matching source and checksums to a stable GitHub release tagged vX.Y. The version in lineup.json must match the tag without the v. Keep the APK and manifest names stable.

## Credits and source

- Upstream source and release https://github.com/zoga2o3-ops/Nuvio-One/releases/tag/1.2.0-beta.8.2
- Android installation https://developer.amazon.com/docs/fire-tv/installing-and-running-your-app
- Program metadata https://v3-cinemeta.strem.io/manifest.json
- Application code is distributed under the GNU GPL version 3. See studio/LICENSE, the upstream notices, and the included third-party licenses. The extension is independent of the Nuvio One developers.
