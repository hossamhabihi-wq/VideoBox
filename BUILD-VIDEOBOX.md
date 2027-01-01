# VideoBox — build notes

VideoBox is a rebranded build of [NewPipe](https://github.com/TeamNewPipe/NewPipe) (GPL-3.0-or-later).
This repository is a fork of `TeamNewPipe/NewPipe` at tag `v0.29.4`, branch `dev`, with a small
patch applied (listed below) and one GitHub Actions workflow added.

Everything needed to rebuild is in this repo plus the signing key (kept out of the repo, see
"Signing"). No local Android SDK is required: the build runs on GitHub's runners.

## Rebuild

1. Open the **Actions** tab of this repository → workflow **build** → **Run workflow** → branch `dev`.
   (A push to `dev` triggers the same workflow.)
2. The workflow runs `./gradlew :app:assembleRelease --no-daemon -x lint` and uploads the result as
   the artifact **videobox-apk**.
3. Download the artifact zip from the run page. It contains `app-release-unsigned.apk`.
4. Sign it (see below) — the CI output is deliberately unsigned so the key never enters the repo.

Build takes roughly 10–18 minutes. Public-repo Actions minutes are free.

## Signing

The APK must be signed with the VideoBox release key, or Android will refuse to install it over an
existing install (`INSTALL_FAILED_UPDATE_INCOMPATIBLE`). The key is **not** in this repo.

- Keystore file: `videobox.jks` (RSA 4096, validity 10000 days)
- Alias: `videobox`
- Store password and key password are the same value
- Certificate: `CN=VideoBox, O=VideoBox, C=EG`
- SHA-256 fingerprint: `00:35:76:89:10:73:EA:93:21:04:58:C2:DD:1F:FB:F1:C2:9C:59:DF:D1:17:FD:A6:CE:7D:34:2E:62:91:BE:8D`

Where the key and password live:

Both the key file and its passwords are on the owner's Google Drive, in his own account and not
shared with anyone. That is the copy to retrieve:

- `videobox-release.jks` — file id `1Y83jw2k5zIuKT2Bpb65yIu9WLo0mCB0X`
  SHA-256 of the file: `54db0929607402b7f3f084ef03cad7a7b23d0f2491a8398e070f5066638bbdf5`
- `videobox-keystore-NOTES.txt` — file id `1P3ThWXd--Ti1EX4aMEhqjcVFM0tFojBW`
  The alias, the store password and the key password (same value for both) are written inside it.

The passwords are also in the Instinct vault as the login entry **VideoBox release keystore**
(password field = the store/key password; username field = a note pointing back here). The vault is
the user-facing copy; the Drive notes file is the one a build needs to read, because the vault does
not hand its secrets back to an automated build.

Signing command (Android build-tools `apksigner`):

```sh
apksigner sign --ks videobox.jks --ks-key-alias videobox \
  --ks-pass "pass:$STORE_PASSWORD" --key-pass "pass:$STORE_PASSWORD" \
  --out VideoBox-<version>.apk app-release-unsigned.apk
apksigner verify --print-certs VideoBox-<version>.apk
```

Then zip-align check (`zipalign -c 4 <apk>`), and check the identity:

```sh
aapt2 dump badging VideoBox-<version>.apk | head -5
# expect: package: name='app.videobox' ... versionName='0.29.4'
#         application-label:'VideoBox'
#         launchable-activity: name='org.schabi.newpipe.MainActivity'
```

## The patch (what differs from upstream NewPipe v0.29.4)

1. `app/build.gradle.kts`
   - `applicationId = "app.videobox"` (was `NEWPIPE_APPLICATION_ID_OLD`).
     This is what makes VideoBox install *alongside* the official NewPipe instead of replacing it.
   - `resValue("string", "app_name", "VideoBox")` in `defaultConfig`.
   - Release build keeps `isMinifyEnabled = true` and `isShrinkResources = true` (upstream values);
     turning them off produces a ~31 MB APK, with them the APK is ~17.6 MB.
2. `app/src/main/res/values/settings_keys.xml`
   - `default_theme_value` → `@string/dark_theme_key` (upstream: follow the device theme).
3. `app/src/main/res/values/colors.xml`
   - `ic_launcher_background` → `#0E1726` (navy).
4. `app/src/main/res/mipmap-*/ic_launcher.png` and `ic_launcher_foreground.png` (all five densities)
   - replaced with the generated VideoBox icon: navy field, sky-blue ring, white play mark, download
     arrow. Replacing his logo later is these ten PNG files and nothing else.
5. `.github/workflows/build.yml`
   - added; builds the release APK and uploads it as an artifact.

Nothing else is changed: package/namespace stays `org.schabi.newpipe`, so the source layout and
upstream code are untouched.

## What must stay identical for updates to work

- **`applicationId` = `app.videobox`** — change it and Android treats the new APK as a different app.
- **The signing key** — a different key cannot update an installed VideoBox.
- **`versionCode` must go up** on every release. It comes from
  `buildSrc/src/main/kotlin/ProjectConfig.kt` (`NEWPIPE_VERSION_CODE`, currently `1018`). When
  syncing upstream this usually bumps by itself; verify before publishing an update.

## Getting upstream fixes (important)

YouTube changes break every third-party client regularly; the fix always comes from upstream
NewPipe, not from us. To pick it up:

1. On this repo: **Sync fork** → **Update branch**.
2. Re-apply the five changes above if the sync touched those files (it usually does not).
3. Run the **build** workflow, sign with the same key, bump `versionCode` if upstream did not.

As of the v0.29.4 build (December 2026) the project's own release notes state that YouTube playback
problems are not yet fixed upstream: some videos fail with HTTP 403 or "sign in to confirm you're
not a bot", for playback *and* download. A rebuild does not change that; only an upstream extractor
fix does.

## Known limits of the shipped app

- Not distributed through Google Play, so Play Protect shows the usual sideload warning.
- No Google account support (NewPipe cannot sign in to YouTube).
- Browsing, download at any quality, audio-only, background playback and the popup player come from
  NewPipe and work as they do there.
- Arabic UI comes from NewPipe's existing translation and follows the phone language; it is not a
  custom Arabic UI.
