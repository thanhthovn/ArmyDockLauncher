# Army Launcher — handoff

Updated: 2026-11-06 (Asia/Bangkok)

## Project location and state

- Android Studio project: `outputs/ArmyDockLauncher3` in the workspace.
- Package/application ID: `com.xin.armydock`.
- Java entry point: `app/src/main/java/com/xin/armydock/MainActivity.java`.
- Current Git branch: `master`, tracking `github/master`; at handoff time the working tree was clean. Recent code/assets have already been committed and pushed.
- Current app config: `minSdk 26` (Android 8.0+), `targetSdk 35`, `compileSdk 35`, Android Gradle Plugin 8.7.3, Gradle wrapper 9.6.0, versionCode 47 / versionName 1.46.

## Product summary

Army Launcher is a landscape Android TV home launcher controlled by a remote. It has an olive/army green theme, an app dock, a full-screen app drawer, weather/calendar widgets, and launcher display settings.

Current key behavior in `MainActivity.java`:

- Lists TV/Leanback apps and regular launcher APKs. Package install/remove/change events reload the drawer and app picker. The dock uses a saved package snapshot so newly installed apps do not silently join it; users add apps through the dock editor.
- Dock shows up to five tiles at once, scrolls across longer lists, and stops at the first/last app when navigating left/right. On startup, `onWindowFocusChanged` retries focus on the first dock tile so focus should not initially land on Wi-Fi.
- Long-pressing an app in the full-screen drawer opens “Thêm vào dock” and “Gỡ cài đặt”; uninstall launches Android’s package uninstall confirmation directly.
- The top controls are Wi-Fi, input, apps, settings. Settings opens Android settings on click and Army Launcher settings on long press.
- Clock uses Asia/Bangkok time, solar/lunar date, and holidays. Current clock has a red outline, size 5% larger than the prior 69sp setting, and bold lunar-year line. Clock card scale is configurable 70–130%, default 100%, scaling from top-left.
- A missing saved location is initialized to Phường Phan Thiết from the bundled `vietnam_locations.json`, so the location appears immediately and weather fetch begins. Existing saved user location is preserved. Weather uses Open-Meteo; `WEATHER_REFRESH_INTERVAL_MS` is currently 3 hours and RAM/ROM display refreshes every 30 seconds.
- Default wallpaper asset is `app/src/main/res/drawable-nodpi/vietnampt.webp`; it was replaced with the user-provided `vietnam.webp`. A downloaded HTTPS wallpaper is kept in app-private storage and remains active until reset.
- Current location-selection dialog has compact side-by-side OK/Đóng buttons with transparent idle state and pale green fill + gold outline on focus.

## Recent completed changes

- Added the clock size slider and persisted `clock_scale`; reset defaults sets it to 100%.
- Replaced bundled default wallpaper image.
- Clock outline changed to red, clock text raised by 5%, lunar year bolded.
- Initialized default weather location from bundled location data.
- Moved startup focus handling to `onWindowFocusChanged` after finding that an early focus request still left Wi-Fi focused.
- Compact OK/Đóng buttons in the location selector.

## Current open issue: Release build fails in lint

User provided an `:app:assembleRelease` log. `:app:compileReleaseJavaWithJavac` completes with warnings, but `:app:lintVitalAnalyzeRelease` fails inside Android Lint with the opaque message `25.0.3`; Gradle then also reports failure stopping `LintClassLoaderBuildService`. Other release tasks, including dexing and `:app:packageRelease`, appear to run, but overall build status is **failed**. No successful release APK is confirmed.

The excerpt lacks the cause/stacktrace beneath the Lint work action. Do not assume the message is the Android Build Tools version without evidence. Re-run with `--stacktrace` (or inspect `build/reports/problems/problems-report.html` and Gradle `--info`) to find the first underlying exception. The user’s pasted build log reports Java compiler version 25; the Codex workspace shell reported JDK 17, so these may be different build environments. Local Android SDK build-tools folders observed were `34.0.0` and `36.0.0`.

## Follow-up checks

1. Inspect stacktrace for `lintVitalAnalyzeRelease` before changing Gradle or lint configuration.
2. After any change, ask/run the user’s desired release build and verify `:app:assembleRelease` succeeds.
3. If startup focus still lands on Wi-Fi on a particular TV, check whether a dialog/window or focus restoration path overrides `onWindowFocusChanged`; reproduce on that device.
4. Update `README.md`: it contains stale claims (e.g. 10-second stats refresh, 30-minute weather refresh, a prior wallpaper description and older clock/dock details). `HANDOFF.md` is intended as the current state guide.

## Useful build commands

From the project root:

```powershell
.\gradlew.bat :app:assembleDebug
.\gradlew.bat :app:assembleRelease --stacktrace
```

Android Studio may use a different JDK/SDK from the shell; compare Gradle JDK setting, `JAVA_HOME`, SDK path, and installed Build Tools when reproducing the lint error.

## Conversation update — 2026-12-01

### Package identity and app uninstall

- Verified `app/build.gradle`: `applicationId` and `namespace` are both `com.xin.armydock`. Installing the APK does not rename this ID. Changing `applicationId` in this same project is possible, but Android would treat it as a separate app; updates to the existing install need the same ID and signing key.
- In the app drawer, long-pressing an app shows “Thêm vào dock” and “Gỡ cài đặt”. The uninstall callback passes the selected `AppItem.pkg` into `requestAndroidUninstall()`.
- `requestAndroidUninstall()` currently starts `Intent.ACTION_UNINSTALL_PACKAGE` with `package:<pkg>` and falls back to `Intent.ACTION_DELETE`. Android’s own package installer handles the confirmation and uninstall. This is a real uninstall request, not merely hiding the app from Army Dock.
- For protected/preinstalled system apps, Android or the TV manufacturer may refuse full removal or offer only uninstalling updates/disabling the app.
- The launcher does **not** currently run `adb shell pm uninstall`. That command requires shell/ADB privileges; a normal launcher process cannot invoke it directly. If considering ADB uninstall later, first design an explicit authorized ADB connection and safeguards; keep Android’s system uninstall flow as the current behavior.

### Cache-cleaning discussion

- No cache-cleaning feature was requested or implemented; user said to leave it alone.
- Android’s `CLEAR_APP_CACHE` permission is signature/privileged, so ordinary sideloaded apps cannot silently clear every other app’s cache. Options discussed were a user-confirmed system storage flow, or a previously authorized ADB shell command. Accessibility-driven Settings automation is UI-dependent and can break across TV vendors.

### Repository inspection caveat

- Git commands could not be used during this handoff because Git rejected the checkout with “dubious ownership” (checkout owner is `THANHTHOTQC/sky86`, current process is `THANHTHOTQC/CodexSandboxOffline`). No global `safe.directory` setting was changed. Check `git status` after opening under the normal user or after explicitly resolving that ownership policy.

