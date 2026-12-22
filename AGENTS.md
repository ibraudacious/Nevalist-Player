# Nevalist — project memory

Fork of **BitChord** (upstream `TeamBitChord/BitChord`), rebranded to **Nevalist**.
Base: upstream tag `v1.11.1` (`99f43f42`), synced by hard reset — histories are unrelated, never plain-merge `main` into upstream.

Everything below was verified on-device. Trust it instead of re-deriving.

## Identity

| What | Value |
|---|---|
| Phone app | `com.nevalist.music` |
| TV app | `com.nevalist.music.tv` |
| Watch | `com.nevalist.music.wear` |
| Debug/dev flavor | `com.dev.nevalist` |
| Upstream BitChord (must stay installable alongside) | `com.music.bitchord` |
| Launcher activity | `com.nevalist.music/.LauncherDefault` (not `.MainActivity`) |

The whole point of the package rename is **coexistence with the original BitChord**.
Never reintroduce `com.music.bitchord` as our `applicationId`.

## Version

Single source for phone + bundled watch: `build.gradle.kts`

```kotlin
extra["nevalistVersionCode"] = 1
extra["nevalistVersionName"] = "0.1.0"
```

`tv/build.gradle.kts` hardcodes its own `versionCode` / `versionName` — bump both places or TV drifts.

`nevalistBetaSuffix` in `build.gradle.kts` non-empty marks a prerelease; leave `""` for a real release.
No `v` prefix in `versionName` — the in-app updater parses it as a number.

**Bumping the code upward is required** for an in-place update. Going down needs `pm install -r -d`.

## Build: CI only

No Android SDK or Gradle locally on this device. GitHub Actions is the only build path.

- Workflow: `.github/workflows/nevalist-arm64.yml`, triggers on push to `main`.
- **Do not** disable wear tasks with `-x`; it breaks `mergeProdReleaseAssets`. Use `-Pnevalist.bundleWear=false`.
- Artifact: `nevalist-arm64-v8a`, containing `app-prod-arm64-v8a-release-unsigned.apk`.

## Signing

The keystore is deliberately **not** in the repo, so CI emits `-unsigned` APKs.
Signing is done locally with the `apksig` harness — keystore path and passwords live in
`~/nevalist-work/LOCAL-NOTES.md`, never in this file (this repo is public).

## Installing on the device

`/sdcard` is refused by SELinux for `pm install` (`system server has no access to file context u:o...:fuse`).
Always stage through `/data/local/tmp`:

```sh
su -c 'cp <apk> /data/local/tmp/nevalist.apk && chmod 644 /data/local/tmp/nevalist.apk'
su -c 'pm install -r -d /data/local/tmp/nevalist.apk'
```

## Connect port — do not "unify" with BitChord

`ConnectProtocol.DEFAULT_PORT = 47232`. BitChord uses `47231`.

These must differ: both apps can run on the same phone, and the original BitChord holds
47231. The bind failure surfaces **inside Ktor's async accept loop**, outside the
`runCatching` that guards the bind attempt, so it killed the whole app on launch instead
of falling back. `LanConnect`'s scope therefore carries a `CoroutineExceptionHandler`.
Both changes are load-bearing — keep them.

## Brand invariants — these must keep the name `BitChord`

Not leftovers. Renaming them breaks real behaviour:

- Download folder `Music/BitChord`
- Hosts `*.bitchord.kushagrasingh.in`, `bitchord-listen-together.onrender.com`
- `github.com/bitchord`, `TeamBitChord` reference links

The connect service type is ours: `_nevalist._tcp`.

## Logo / wordmark

`ic_logo.xml` is a vector lockup: the launcher's **N mark beside the "Nevalist" wordmark**.
Viewport `2861 x 598`, aspect `2861f / 598f`. Three copies must stay byte-identical:

- `app/src/main/res/drawable/ic_logo.xml`
- `sharedUi/src/commonMain/composeResources/drawable/ic_logo.xml`
- `wearos/src/main/res/drawable/ic_logo.xml`

Aspect constants to update together if the viewport ever changes: `HomeScreen.kt`,
`MixesScreen.kt`, `TopPicksShelf.kt` (two places), `TvApp.kt`, `wearos/.../Ambient.kt`.

Legacy launcher PNGs (`ic_launcher.webp`) are intentionally untouched.

## In-app updater

`AppUpdateChecker.RELEASE_REPOS` = **only** `ibraudacious/Nevalist-Player`.
Upstream repos were deliberately removed: their `1.11.x` releases would read as a permanent
"update available" over our `0.1.x` line.

Release asset naming the updater depends on:

- Picked APKs must start with `Nevalist-` (`UPDATE_APK_PREFIX`) and end in `.apk`.
- The device's ABI split is preferred: name must end `_arm64-v8a` before the extension.
- A file with no `_<abi>` suffix is the universal fallback.

So a phone build goes up as e.g. `Nevalist-v0.1.0_arm64-v8a.apk`. Lightweight tags are `nevalist-*`.

## Git

- `main` is the only branch on the remote.
- `legacy-fork` (old fork history) is **local only — never push it**.
- Work happens by pushing to `main`; the CI workflow only fires there.

## Keeping this file honest

When you change the version, the port, the workflow name, the logo viewport, or the
release-asset naming, update this file in the same commit. Stale memory is worse than none.
