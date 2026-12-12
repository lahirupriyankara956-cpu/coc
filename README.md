# CoC Super Tracker

An unofficial Android app (Kotlin · Jetpack Compose · Material 3 · Room · WorkManager · Glance · DataStore · Coil) that tracks your Clash of Clans villages — upgrades, timers, history, widgets and a Time-to-Max calculator — without opening the game.

> **Honest scope.** The app does **not** log in to your account and cannot read the game live. It works from the game's own **Data Export** JSON (which you paste or pick as a file) plus manual entries. The export contains no player name, player level or trophies, so you enter those by hand.

## Build status — read this first

| Part | Status |
|---|---|
| Core engine (JSON parser, sync, timers, notification planner, Time to Max, backup codec) | **Written and unit-tested** — 60 JUnit tests passing (run outside Android with the Kotlin 2.0.21 compiler). |
| Room database, repository, WorkManager notifications, Glance widgets, shortcuts, Compose UI | **Written but NOT compiled or run.** The environment this was authored in had no Android SDK/Maven access, so no APK was built and nothing was run on a device or emulator. Expect to fix a few compile errors on first build. |
| Instrumented tests (`app/src/androidTest`) | Written, **not run**. |
| Android 12–15 / low-memory testing | **Not done.** The design choices for a 4 GB Oppo A18 are listed below, but they are unverified on hardware. |

## Build the APK

**Option A – Android Studio:** open this folder (Ladybug 2024.2+ / JDK 17), let Gradle sync, then *Build › Build APK(s)* or run `./gradlew assembleDebug`. Output: `app/build/outputs/apk/debug/app-debug.apk`.

**Option B – command line:** install the Android SDK (platform 35, build-tools 35) and set `ANDROID_HOME`, then

```
./gradlew testDebugUnitTest      # unit tests
./gradlew assembleRelease        # app/build/outputs/apk/release/app-release.apk
```
The release build is signed with the **debug key** so it installs for sideloading. Use your own keystore before distributing.

**Option C – GitHub Actions:** push this folder to a GitHub repo; `.github/workflows/build-apk.yml` runs the tests and uploads both APKs as a build artifact.

Install on the phone: copy the APK over and allow "install unknown apps" for your file manager.

## Using the app

1. **Home › QUICK UPDATE** → *Paste from clipboard* (or *Choose file*). In the game: *Settings › More Settings › Data Export* (wording may vary) → copy.
2. Review the **preview** (what is new / updated / finished / stopped, plus any limitations) → *Confirm import*.
3. Re-import whenever upgrades finish or start. Finished upgrades move to History; new ones appear; manual timers are kept unless the export proves they finished.
4. No timers in the export? Add them in **Timers › Add timer**.

### Verified export structure (used by the parser)
`tag` (string), `timestamp` (unix seconds), arrays such as `buildings`, `traps`, `units`, `siege_machines`, `heroes`, `spells`, `pets`, `equipment`, `guardians`, and `…2` variants for the Builder Base; rows `{data, lvl, cnt?, timer?, helper_timer?, helper_recurrent?}`; `boosts` object. A row with `timer` is an active upgrade (`lvl` = current finished level, seconds remaining). Anything else is reported, never guessed.
Sources: public exports shared in the open-source `clash-planer` repo issues and the parsing logic of community trackers. Supercell does not publish a schema, so treat this as community-verified.

## Architecture
```
core/      pure Kotlin (no Android): MiniJson, Catalog, ExportParser, SyncEngine, TimerMath,
           NotificationPlanner, TimeToMax, BackupCodec          <- unit-tested
data/      Room entities/DAOs/database, AppRepository (every write in one transaction), DataStore settings
notify/    Notifier, NotificationScheduler (WorkManager), BootReceiver
widget/    Glance widgets 2x2 / 4x2 / 4x4, config activity (per-widget account)
shortcuts/ dynamic + pinned launcher shortcuts
ui/        Compose theme, components, screens, MVVM view models (StateFlow)
tools/     build_catalog.py – regenerates assets/catalog.json + icons from the dataset
```

## Key behaviours
* **Timers are timestamps.** Countdowns are computed from stored end times, so closing the app or rebooting never resets them. Finished timers are completed automatically (on open, every 15 min by background work, after boot).
* **Smart sync.** Same item + same starting level = same upgrade (updated in place, closest finish time wins when two identical items upgrade at once). Missing from a newer export → completed (level rose / time passed) or cancelled. Level-ups with no tracked timer are recorded as "detected". Duplicate/older exports and exports from a different village tag are blocked.
* **Notifications** (WorkManager, one-time jobs per upgrade, rebuilt after any change/boot): per-category switches, optional reminder, de-duplicated with a "notified" flag in the database. Android may delay background work a few minutes in Doze; exact-alarm permission is deliberately not requested.
* **Widgets** read only saved data. Text is minute-resolution and refreshed on data change and ~every 15 min — Android does not allow second-by-second widget refresh.
* **Shortcuts vs widgets:** shortcuts open a screen; widgets show live saved timers. Settings › *Add to Home Screen* offers both.
* **Images.** 251 icons bundled offline (WebP ≤128 px, aspect ratio kept), one asset mapping per catalog item, per-level Town/Builder Hall images, placeholder when missing, Coil with RGB_565 and a 10 % memory cache. No internet permission and no downloads.
* **Time to Max.** All costs/durations/hall caps come from the dataset. Priority-list scheduling per worker (builders / lab / pet house / heroes). Assumptions are listed on screen. Hero upgrades are *assumed not to use a builder* (toggle) — verify against your game version.
* **Backup.** Local backups (`files/backups`, newest 15), JSON export via the system file picker, strict validating restore that first saves a safety backup. No destructive migration fallback: a failed DB open shows an error and leaves the file untouched.

## Known limitations
* Super Troops are temporary boosts, not upgrades, so they have no timer.
* Boosts/potions/helpers may shorten real timers; the export's `timer` is used as-is and boosts are reported as a warning. Use *Correct time* if needed.
* Start dates are derived (end − dataset duration).
* Builder count is derived from Builder's Hut rows (+ B.O.B's Hut) and is editable; Builder Base builders default to 2.
* A timer finished by the clock is shown as completed until an import confirms it.
* New game content not yet in `catalog.json` is tracked with a placeholder image; regenerate the catalog with `tools/build_catalog.py` after updating the dataset.
* Artwork and names belong to Supercell. The dataset code is MIT; the game art is bundled as unofficial fan content for personal use — check Supercell's Fan Content Policy before distributing the APK publicly.

## Tests
`./gradlew testDebugUnitTest` → `app/src/test/.../core` (60 tests: JSON, parser, timers, sync, duplicates, notification planning, Time to Max, backup, catalog/icon mapping). `./gradlew connectedDebugAndroidTest` → Room tests (in-memory DB).
