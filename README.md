# Study Focus

Native Android study planner and focus app (Kotlin, Jetpack Compose, Room, WorkManager)
with a small Node backend for the AI tutor. Design: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## What has been tested

| Part | Status |
|---|---|
| Schedule, breaks, timer, pause, distraction accounting, reboot gap, statistics | 17 JVM unit tests, passing |
| AI backend: auth, validation, quiz parsing, rate limit | 5 tests with a fake AI provider, passing |
| Android code (UI, services, permissions, database) | **Not yet compiled or run.** Written without an Android SDK |
| Blocking, notifications, restart behaviour on a phone | **Not tested.** Use the checklist below |
| Calls to the real AI provider | **Not tested** (no API key) |

Expect that the first build may report compile errors. Copy the error text back to be fixed.

## Build the APK

### Option A: in the cloud with GitHub (nothing to install)
1. Create a **private** GitHub repository.
2. Upload the *contents* of this folder, so `settings.gradle.kts` is at the top level.
   Make sure `.github/workflows/build.yml` is included (hidden folders are easy to miss;
   if so, use "Add file > Create new file", type that path and paste the content).
3. Open **Actions > Build APK**, wait for it to finish, and download `StudyFocus-debug-apk`.
4. Unzip it, copy `app-debug.apk` to the phone and open it. Allow installation from that source.

### Option B: Android Studio
1. Install a current Android Studio and open this folder. Install SDK 36 if asked.
2. Press Run with a phone connected (USB debugging on), or
   **Build > Build APK(s)**.
3. Command line (JDK 17+ and Android SDK): `./gradlew testDebugUnitTest assembleDebug`.
   Output: `app/build/outputs/apk/debug/app-debug.apk`.

### Release build for distribution
In Android Studio use **Build > Generate Signed App Bundle / APK**, create a keystore and
keep it safe and out of Git. Use an App Bundle (`.aab`) for Google Play.

## AI backend

The API key lives only on the server. Never put it in the app.

```
cd backend
export ANTHROPIC_API_KEY=your-key
export APP_TOKEN=$(openssl rand -hex 24)   # your access code
echo $APP_TOKEN
node server.js
```

In the app: **Settings > AI server**, enter the address and access code.
- Emulator, debug build: `http://10.0.2.2:8787`
- Phone on the same Wi-Fi, debug build: `http://<computer-ip>:8787` (unencrypted; testing only)
- Otherwise: deploy to any Node host and use its `https://` address. Release builds require HTTPS.

Set `MODEL` to change the model. AI use is billed by the provider; set a spending limit.
The single shared access code suits personal use. Before giving the app to others, add
per-user sign-in (or Firebase App Check) and per-user limits. Behind a reverse proxy the
built-in rate limit sees one address for everyone, so limit at the proxy.

## Permissions on the phone
1. Notifications, then Alarms & reminders.
2. Usage access (detection).
3. Accessibility (blocking). For an APK installed by hand, Android 13+ may say
   **Restricted setting**: App info > ⋮ > Allow restricted settings, then enable it.
4. If your phone maker kills background apps, set battery use to Unrestricted.

Advanced Protection or device-management settings may disallow accessibility services.

## Device test checklist
Use **Focus > Quick focus > 2 min** for fast checks.

- [ ] Timer counts down; the "Focus Mode is ON" notification appears; a record shows in Stats.
- [ ] Add a slot starting 3 minutes from now, close the app: reminder and automatic start arrive.
- [ ] With Accessibility on, opening Instagram and YouTube returns to home and shows the block screen.
- [ ] With only Usage access, opening them gives a warning and counts a distraction, without blocking.
- [ ] Emergency pause allows the apps for 5 minutes, then blocking resumes, even if the app is still open.
- [ ] 50-minute quick focus: break notification at 25 minutes, apps allowed for 5 minutes.
- [ ] Lock the phone for 10 minutes: time is still counted.
- [ ] Reboot during a session: it resumes; powered-off time is not counted.
- [ ] Deny each permission in turn: no crash, and the Focus screen shows the real protection level.
- [ ] Skip a session with the phone off: it appears under Missed.
- [ ] Light and dark theme, rotation, large font size, tablet width.
- [ ] AI: text question, photo question, MCQs, revision plan, wrong access code.

## Known limits
- Blocks whole apps only. **Individual Reels or Shorts are not blocked.**
- Websites (for example youtube.com in a browser) are not blocked unless you select the whole browser.
  Picture-in-picture video and split screen may slip through.
- Students can always turn off permissions, force-stop or uninstall the app. This is self-discipline
  support, not parental control.
- Force-stopping the app cancels its alarms until it is opened again.
- Without the exact-alarm permission, starts and reminders can be several minutes late, and Android
  may require opening the app to show Focus Mode.
- Android 8-9 may not rotate photos taken sideways before upload.
- Records are only on the phone (cloud backup is off); uninstalling deletes them.

## Publishing on Google Play
Play reviews Accessibility and special-use foreground service declarations closely and may
refuse them. You need a privacy policy, the in-app disclosure (included), a declaration form and
a demo video. Check the current policies before submitting.
