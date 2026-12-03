# مدثر كار — Modather Car Launcher

تطبيق لانشر سيارة أندرويد كامل، عربي (RTL)، بالعرض، لشاشة سيارة 9 بوصة.
Android car launcher, Arabic-only, landscape, for a 9-inch Android car head unit.

- **Package:** `com.modather.car`
- **App name:** مدثر كار
- **Language / UI:** Kotlin, Jetpack Compose, Material 3
- **Architecture:** MVVM with StateFlow, clean modular structure
- **Theme:** Dark `#0A0E14`, primary accent Turquoise/Cyan `#00E5FF`, glassmorphic cards
- **Orientation:** `sensorLandscape`

هذا المشروع مبني من الصفر بكود وأصول جديدة. لا يحتوي على أي كود أو أصول من تطبيق آخر.

---

## Folder Structure — Complete Project (All Phases)

Files marked **[Phase 1 — done]**, **[Phase 2 — done]** and **[Phase 3 — done]** exist now.
Files marked **[Phase 4 — planned]** are in the outline only; they are
not created yet and are not claimed as done.

```
modather-car-launcher/
├── README.md                                        [Phase 1 — done]
├── settings.gradle.kts                              [Phase 1 — done]
├── build.gradle.kts                                 [Phase 1 — done]
├── gradle.properties                                [Phase 1 — done]
├── .gitignore                                       [Phase 1 — done]
├── gradle/
│   ├── libs.versions.toml                           [Phase 1 — done]
│   └── wrapper/
│       └── gradle-wrapper.properties                [Phase 1 — done]
│       # gradlew / gradlew.bat / gradle-wrapper.jar are NOT in the repo.
│       # Android Studio generates them on first open (see Build below).
└── app/
    ├── build.gradle.kts                             [Phase 1 — done]
    ├── proguard-rules.pro                           [Phase 1 — done]
    └── src/main/
        ├── AndroidManifest.xml                      [Phase 1 — done]
        ├── java/com/modather/car/
        │   ├── MainActivity.kt                      [Phase 1 — done]
        │   ├── ModatherCarApp.kt                    [Phase 2 — done]
        │   │   # Application class: DataStore init, notification channels.
        │   ├── data/
        │   │   ├── datastore/
        │   │   │   ├── SettingsDataStore.kt         [Phase 2 — done]
        │   │   │   └── DockDataStore.kt             [Phase 3 — done]
        │   │   ├── repository/
        │   │   │   ├── SettingsRepository.kt        [Phase 2 — done]
        │   │   │   ├── TripRepository.kt            [Phase 2 — done]
        │   │   │   └── PrayerRepository.kt          [Phase 2 — done]
        │   │   └── model/
        │   │       ├── AccentColor.kt               [Phase 1 — done, in ui/theme/Color.kt]
        │   │       ├── TripState.kt                 [Phase 2 — done]
        │   │       ├── PrayerTime.kt                [Phase 2 — done]
        │   │       └── DockApp.kt                   [Phase 3 — done]
        │   ├── service/
        │   │   ├── LocationService.kt               [Phase 2 — done]
        │   │   │   # Foreground service: FusedLocationProviderClient,
        │   │   │   # speedFlow, trip tracking. Declared in manifest in Phase 2.
        │   │   ├── MediaPlaybackService.kt          [Phase 2 — done]
        │   │   │   # MediaSession + local MediaStore player + FM radio switch.
        │   │   │   # Declared in manifest in Phase 2.
        │   │   ├── BootReceiver.kt                  [Phase 4 — planned]
        │   │   └── PrayerNotificationReceiver.kt    [Phase 2 — done]
        │   ├── domain/
        │   │   ├── prayer/
        │   │   │   ├── PrayerCalculator.kt          [Phase 2 — done]
        │   │   │   # Egyptian General Authority of Survey method,
        │   │   │   # GPS coordinates, Hijri date conversion.
        │   │   │   └── PrayerMethod.kt              [Phase 2 — done]
        │   │   ├── trip/
        │   │   │   └── TripCalculator.kt            [Phase 2 — done]
        │   │   │   # Distance, duration, avg/max speed, fuel L/100km.
        │   │   └── weather/
        │   │       └── WeatherRepository.kt         [Phase 2 — done]
        │   ├── ui/
        │   │   ├── theme/
        │   │   │   ├── Color.kt                     [Phase 1 — done]
        │   │   │   ├── Theme.kt                     [Phase 1 — done]
        │   │   │   ├── Type.kt                      [Phase 1 — done]
        │   │   │   └── TimeFormat.kt                  [Phase 3 — done]
        │   │   │       # Central 12-hour formatting (see Phase 3).
        │   │   ├── background/
        │   │   │   ├── BackgroundScene.kt           [Phase 3 — done]
        │   │   │   # Scene enum: Cairo / Countryside / RingRoad / Auto.
        │   │   │   ├── CairoScene.kt                [Phase 3 — done]
        │   │   │   ├── CountrysideScene.kt          [Phase 3 — done]
        │   │   │   ├── RingRoadScene.kt             [Phase 3 — done]
        │   │   │   └── DynamicBackground.kt         [Phase 3 — done]
        │   │   │       # Parallax Canvas (DrawScope), speed-coupled:
        │   │   │       # 0.5x at 0 km/h → 3x at 120 km/h, from speedFlow.
        │   │   ├── dashboard/
        │   │   │   ├── DashboardScreen.kt           [Phase 3 — done]
        │   │   │   ├── ClockCard.kt                 [Phase 3 — done]
        │   │   │   │   # Stylish clock widget, top left above TripCard.
        │   │   │   ├── GlassCard.kt                 [Phase 3 — done]
        │   │   │   │   # Shared glassmorphic card for dashboard widgets.
        │   │   │   ├── DashboardViewModel.kt        [Phase 3 — done]
        │   │   │   ├── StatusBar.kt                 [Phase 3 — done]
        │   │   │   # Brand logo, clock, Hijri+Gregorian date, temperature,
        │   │   │   # Home button, Wi-Fi/Bluetooth/GPS/Day-Night.
        │   │   │   # (Settings button arrives in Phase 4.)
        │   │   │   ├── Speedometer.kt               [Phase 3 — done]
        │   │   │   # Analog gauge + digital km/h, turquoise → orange/red
        │   │   │   # over the user speed limit, GPS-driven.
        │   │   │   ├── CompassCard.kt               [Phase 3 — done]
        │   │   │   ├── PrayerCard.kt                [Phase 3 — done]
        │   │   │   # Next prayer + countdown, all 5 prayers,
        │   │   │   # swipeable to WeatherCard.
        │   │   │   ├── WeatherCard.kt               [Phase 3 — done]
        │   │   │   ├── TripCard.kt                  [Phase 3 — done]
        │   │   │   # Distance, duration, avg/max speed, fuel, reset.
        │   │   │   ├── MediaCard.kt                 [Phase 3 — done]
        │   │   │   # Track title/artist, prev/play/next, FM switch.
        │   │   │   └── AppDock.kt                   [Phase 3 — done]
        │   │   │       # LazyRow, long-press remove/reorder,
        │   │   │       # "+" opens the app picker, persisted in DataStore.
        │   │   ├── drawer/
        │   │   │   ├── AppDrawerScreen.kt           [Phase 4 — planned]
        │   │   │   └── AppDrawerViewModel.kt        [Phase 4 — planned]
        │   │   │       # Searchable landscape grid, hide system apps.
        │   │   └── settings/
        │   │       ├── SettingsScreen.kt            [Phase 4 — planned]
        │   │       └── SettingsViewModel.kt         [Phase 4 — planned]
        │   │           # Brand/logo/image, accent colours, speed limit,
        │   │           # fuel calibration, auto day/night after Maghrib,
        │   │           # backup/restore.
        │   └── navigation/
        │       └── NavGraph.kt                      [Phase 3 — done]
        └── res/
            ├── values/
            │   ├── strings.xml                      [Phase 1 — done]
            │   ├── themes.xml                       [Phase 1 — done]
            │   └── colors.xml                       [Phase 1 — done]
            ├── drawable/
            │   └── ic_launcher_foreground.xml       [Phase 1 — done]
            ├── mipmap-anydpi-v26/
            │   ├── ic_launcher.xml                  [Phase 1 — done]
            │   └── ic_launcher_round.xml            [Phase 1 — done]
            └── xml/
                ├── backup_rules.xml                 [Phase 1 — done]
                └── data_extraction_rules.xml        [Phase 1 — done]
```

---

## Phase 1 — What Is Done (This Delivery)

Project setup, manifest, Gradle, theme, and a real entry point. Nothing else is
claimed as done.

| File | What it contains |
|---|---|
| `settings.gradle.kts` | Repositories (Google, Maven Central), `rootProject.name = "modather-car"`, `include(":app")` |
| `build.gradle.kts` (project) | AGP / Kotlin / Compose plugins, `apply false` |
| `gradle/libs.versions.toml` | Single source of versions (see table below) |
| `gradle.properties` | JVM args, AndroidX, `kotlin.code.style=official` |
| `gradle/wrapper/gradle-wrapper.properties` | Gradle 8.5 distribution |
| `app/build.gradle.kts` | `com.modather.car`, minSdk 24, targetSdk 34, compileSdk 34, v1.0, Compose, DataStore, Play Services Location |
| `app/proguard-rules.pro` | Standard keep-rules header, no custom rules |
| `app/src/main/AndroidManifest.xml` | Label مدثر كار, RTL, `sensorLandscape` MainActivity with `CATEGORY_HOME` + `CATEGORY_DEFAULT` + `CATEGORY_LAUNCHER`, 18 permissions each justified in a comment, GPS/Bluetooth/Wi-Fi features `required="false"` |
| `app/src/main/java/com/modather/car/MainActivity.kt` | Real `ComponentActivity`, `enableEdgeToEdge()`, `setContent { ModatherCarTheme { PhaseOneScreen() } }` |
| `ui/theme/Color.kt` | `#0A0E14`, `#00E5FF`, accent model (Turquoise / Sport Red / Electric Blue / Neon Green) |
| `ui/theme/Theme.kt` | Dark-only Material 3 theme |
| `ui/theme/Type.kt` | Large, driving-readable typography (system Arabic font in Phase 1) |
| `res/values/strings.xml` | Arabic strings only |
| `res/values/themes.xml` | `Theme.ModatherCar` (`Theme.Material3.Dark.NoActionBar`) |
| `res/values/colors.xml` | Dark background, launcher background, turquoise accent |
| `res/drawable/ic_launcher_foreground.xml` | Original vector launcher foreground (turquoise circle + speedometer needle) |
| `res/mipmap-anydpi-v26/ic_launcher.xml` + `ic_launcher_round.xml` | Adaptive launcher icons |
| `res/xml/backup_rules.xml`, `data_extraction_rules.xml` | Backup / data-extraction rules used by the manifest |
| `.gitignore` | Standard Android ignores |

No `// TODO` placeholders anywhere in Phase 1. No service is declared in the
manifest yet — the Phase 2 foreground services (`LocationService`,
`MediaPlaybackService`) will be declared in the manifest in Phase 2, when their
code exists. The manifest already declares the foreground-service permissions
those services will need.

---

## Phase 2 — What Is Done (This Delivery)

Data and services: GPS, prayer times, trip telemetry, media playback and
weather. No UI is claimed as done — the dashboard that consumes these
`StateFlow`s arrives in Phase 3.

| File | What it contains |
|---|---|
| `ModatherCarApp.kt` | `Application` subclass; creates the three notification channels (location / prayer / media, Arabic names); lazy singletons `settingsRepository`, `tripRepository`, `prayerRepository` |
| `data/datastore/SettingsDataStore.kt` | DataStore Preferences (`modather_settings`); `BackgroundScene` enum (CAIRO / COUNTRYSIDE / RING_ROAD / AUTO); flows + suspend updates for accent, speed limit (clamped 30..240), speed alert, fuel L/100km (clamped 3.0..30.0), auto day/night, background scene, car brand/image, km/mile |
| `data/repository/SettingsRepository.kt` | `SettingsState` data class (defaults: turquoise, 120 km/h, alert on, 8.0 L/100km, auto day/night on, AUTO scene); hot `StateFlow<SettingsState>`; `accentColor()` resolver with turquoise fallback |
| `data/model/TripState.kt` | `TripState` (distanceKm, durationMillis, averageSpeedKmh, maxSpeedKmh, fuelUsedLitres, isRunning) + `empty()` |
| `data/model/PrayerTime.kt` | `PrayerTime` (Arabic name, `LocalTime`, `isNext`) and `PrayerDay` (fajr, sunrise, dhuhr, asr, maghrib, isha) with `all()` and `nextPrayer(now)` |
| `data/repository/TripRepository.kt` | Own DataStore (`trip_prefs`); `tripState: StateFlow<TripState>`; `startTrip()` / `stopTrip()` / `resetTrip()` / `updateWithLocation(...)` (haversine segments, duration from trip start, max speed, fuel); survives process death |
| `data/repository/PrayerRepository.kt` | Own DataStore (`prayer_prefs`, last lat/lon, Cairo default 30.0444 / 31.2357); `prayerDay`, `nextPrayer`, `countdownMillis` (recomputed every second); `refresh(...)` / `refreshForToday(...)`; rolls over to tomorrow's Fajr after Isha; `scheduleNextNotification(context)` |
| `domain/prayer/PrayerMethod.kt` | `EGYPTIAN(19.5, 17.5, 1.0)` — Fajr 19.5°, Isha 17.5°, Asr factor 1 (Shafi) |
| `domain/prayer/PrayerCalculator.kt` | Real solar-position math from first principles (Julian day, declination, equation of time, hour angle; no external prayer library); `calculate(date, lat, lon)`, `nextPrayer(day, now)`, `hijriDate(date)` (HijrahDate on API 26+ only, Gregorian fallback on API 24–25, never crashes), `gregorianDateAr(date)` |
| `domain/trip/TripCalculator.kt` | Pure functions: `haversineKm`, `fuelUsedLitres`, `averageSpeedKmh`, `formatDistanceKm`, `formatDuration`, `formatSpeedKmh` |
| `domain/weather/WeatherRepository.kt` | `WeatherRepository` interface + `OpenMeteoWeatherRepository` (Open-Meteo, no API key, `HttpURLConnection`, 8 s timeouts, `org.json`); WMO code → Arabic; any error returns the previous state with `isStale=true`, never throws, never fakes live data |
| `service/LocationService.kt` | Foreground service; Fused Location (high accuracy, 1000 ms / fastest 500 ms) with `LocationManager` GPS fallback for head units without Play Services; companion `speedKmh`, `location`, `error` `StateFlow`s; forwards fixes to `TripRepository`; missing permission → Arabic error state, never crashes |
| `service/MediaPlaybackService.kt` | Foreground service; `MediaPlayer` + framework `MediaSession` (steering-wheel / headset keys); MediaStore audio playlist (IS_MUSIC=1, title order); `MediaState` flow (title, artist, isPlaying, position, duration, source); FM radio: launches an installed FM app if one exists, otherwise reports `fmAvailable=false` — no fake FM tuning |
| `service/PrayerNotificationReceiver.kt` | `BroadcastReceiver`; `schedule(context, name, dateTime)` with exact alarms when `canScheduleExactAlarms()` (API 31+), otherwise `setAndAllowWhileIdle` fallback; chains the next prayer via `PrayerRepository` |

### Phase 2 — manifest and build changes

- `AndroidManifest.xml`: `android:name=".ModatherCarApp"` on `<application>`;
  `LocationService` (`foregroundServiceType="location"`) and
  `MediaPlaybackService` (`foregroundServiceType="mediaPlayback"`) declared;
  `PrayerNotificationReceiver` declared (`exported=false`); new permissions
  `SCHEDULE_EXACT_ALARM` and `READ_EXTERNAL_STORAGE` (`maxSdkVersion="32"`,
  the pre-33 equivalent of `READ_MEDIA_AUDIO`); `<queries>` entries for the
  six known FM radio packages so Android 11+ package visibility does not
  hide them from `MediaPlaybackService`. `USE_EXACT_ALARM` is deliberately
  NOT declared: it is a system-app permission a normal launcher app cannot
  hold; the code falls back to `setAndAllowWhileIdle` instead.
- `app/build.gradle.kts` / `gradle/libs.versions.toml`: added
  `kotlinx-coroutines-android 1.8.1` (services and repositories use
  `StateFlow` / coroutines) and `desugar_jdk_libs 2.0.4` with
  `isCoreLibraryDesugaringEnabled = true`, so `java.time` (`LocalDate`,
  `LocalTime`, `HijrahDate`) works on the minSdk 24 head units.
- `MainActivity.kt`: real runtime-permission flow with
  `ActivityResultContracts.RequestMultiplePermissions` (no Accompanist —
  it is not a dependency): fine/coarse location, `POST_NOTIFICATIONS` and
  `READ_MEDIA_AUDIO` on API 33+, `READ_EXTERNAL_STORAGE` below API 33.
  The result is shown as a status line on the Phase 1 screen; the services
  also refuse to run without their permission and report an error state
  instead of crashing.
- `res/values/strings.xml`: three new strings, all used by `MainActivity`
  (`permission_rationale`, `permission_granted`, `permission_missing`).

### How Phase 3 will consume these flows

- `DashboardViewModel` (Phase 3) collects `LocationService.speedKmh` and
  `LocationService.location` for the speedometer and compass, `TripRepository.tripState`
  for the trip card, `PrayerRepository.nextPrayer` + `countdownMillis` + `prayerDay`
  for the prayer card, `MediaPlaybackService.mediaState` for the media card,
  `SettingsRepository.settings` for the accent colour, speed limit and
  background scene, and `OpenMeteoWeatherRepository.weather` for the weather
  card. `LocationService.start(context)` / `stop(context)` and
  `MediaPlaybackService.start(context)` are called from the dashboard
  lifecycle; `PrayerRepository.scheduleNextNotification(context)` is called
  after a location refresh so the next prayer notification is always armed.
- Known Phase 3 consideration, carried over from Phase 2: `PrayerDay.nextPrayer()`
  searches `all()`, so الشروق (sunrise) can be returned as the "next" entry.
  The prayer widget in Phase 3 must filter to the five prayers when it
  displays the next prayer; the repository behaviour itself is unchanged.

No `// TODO` placeholders anywhere in Phase 2 either. No code was copied
from any other app, no fake API keys, no fake FM tuning, no fake weather
data presented as real.

---


---

## Phase 3 — What Is Done (This Delivery)

UI components and the main dashboard, plus the dynamic Egyptian background
engine. The app now opens on a real dashboard instead of the Phase 1
placeholder screen.

### 12-hour times — a hard rule from مدثر (voice note, 2026-12-01)

**Every clock time in the app is 12-hour, never 24-hour, with صباحًا / مساءً**
(e.g. `07:30 مساءً`, `05:02 صباحًا`). This applies to the status-bar clock,
the clock widget, prayer times, weather times and trip times — everywhere a
clock time is shown. The rule lives in one central utility,
`ui/theme/TimeFormat.kt` (`object TimeFormat`): `format12h(LocalTime)` /
`format12h(LocalDateTime)`, `format12hWithSeconds`, `periodAr`,
`countdown(millis)` (`"01:24:10"`). It uses manual arithmetic
(`hour % 12`, 0 → 12) with `Locale.US` digits, so times look like the
examples even on an Arabic-locale device. No `"HH"` pattern exists anywhere
in the Phase 3 code (verified by grep).

### Clock widget

`ui/dashboard/ClockCard.kt` — a stylish glassmorphic clock at the **top left
of the dashboard, above the trip summary card**: large 12-hour digital time
(~44.sp, turquoise, seconds ticking) with صباحًا/مساءً, Hijri date and
Gregorian date underneath. The small digital clock in the top status bar is
also 12-hour.

| File | What it contains |
|---|---|
| `ui/theme/TimeFormat.kt` | Central 12-hour formatting (above) |
| `ui/dashboard/GlassCard.kt` | Shared glassmorphic card (dark surface, 72% alpha, 20.dp corners, accent border) used by all dashboard widgets |
| `ui/dashboard/DashboardViewModel.kt` | `DashboardViewModel(application)` + `DashboardUiState`: combines `LocationService.speedKmh/location/error`, `TripRepository.tripState`, `PrayerRepository.prayerDay/nextPrayer/countdownMillis`, `MediaPlaybackService.mediaState`, `SettingsRepository.settings` (with derived accent), `OpenMeteoWeatherRepository.weather`, plus `isDimmed` and a 1-second `now` tick. Starts both services + the trip when location permission is granted; refreshes prayer + weather on a real location fix (>0.5 km from the last refresh) and re-arms the next prayer notification. `toggleDim()`, `resetTrip()`, `onSceneSelected()`, `resetHome()` (clears dimming) |
| `navigation/NavGraph.kt` | NavHost with the Dashboard as the only destination in Phase 3. No Settings/Drawer routes yet — they arrive in Phase 4, and no dead buttons were added for them |
| `ui/dashboard/DashboardScreen.kt` | Three-column landscape layout: `DynamicBackground` behind everything, dim overlay when night-dimming is on, `StatusBar` on top, left column (ClockCard above TripCard, then MediaCard), centre (Speedometer above CompassCard), right column (prayer/weather swipeable pager with two-dot indicator), `AppDock` at the bottom |
| `ui/dashboard/StatusBar.kt` | Right: brand logo (from settings), 12-hour clock, Hijri + Gregorian date, outdoor temperature. Centre: large Home button (56.dp, clears dimming). Left: real toggles — Wi-Fi state read live (click opens the Wi-Fi settings panel, Android 10+ forbids direct toggling), Bluetooth state read live (click calls `enable()`/`disable()` with permission check, settings fallback), GPS status read live (click opens location settings), Day/Night dimming toggle. **No Settings button in Phase 3** — the Settings screen arrives in Phase 4 |
| `ui/dashboard/Speedometer.kt` | Dual speedometer: Canvas analog gauge 0–240 km/h (270° arc, ticks every 20, numbers every 40, needle) + large digital km/h in the centre. Colour: turquoise normally, orange over the user speed limit, red over limit + 20. GPS status line |
| `ui/dashboard/CompassCard.kt` | Canvas compass rose (ش / ق / ج / غ), heading from GPS bearing, honest GPS signal label (no invented dBm), and the car silhouette below (`res/drawable/car_silhouette.xml`, an original vector drawn for this project) |
| `ui/dashboard/PrayerCard.kt` | Next prayer prominent + live countdown ("باقي 01:24:10"), list of **all 5 prayers only** with 12-hour times. The five-prayer list is built explicitly from fajr/dhuhr/asr/maghrib/isha — `PrayerDay.all()` (which includes sunrise) is never used, so الشروق is never shown as the next prayer; after Isha the next prayer shown is tomorrow's Fajr (labelled "غدًا") |
| `ui/dashboard/WeatherCard.kt` | Compact weather: temperature, Arabic condition, humidity, wind, stale-data warning when the last fetch failed |
| `ui/dashboard/TripCard.kt` | Distance (km or miles), duration, average/max speed, estimated fuel, real "إعادة تعيين" button calling `TripRepository.resetTrip()` |
| `ui/dashboard/MediaCard.kt` | Track title/artist from `MediaPlaybackService.mediaState`, large Previous / Play-Pause / Next buttons (56.dp), FM radio button (disabled + "غير متاح" when no FM app is installed), progress bar when a track has a duration |
| `ui/dashboard/ClockCard.kt` | Stylish clock widget (above) |
| `ui/dashboard/AppDock.kt` | Horizontally scrollable LazyRow dock (72.dp items, real app icons, tap to launch). Long-press enters edit mode: red ✕ removes an app, ◀ / ▶ buttons reorder it (honest button reorder — true drag-reorder needs a reorderable library not in the project). "+" opens a real app picker dialog (installed launchable apps, sorted by label) to add any installed app. Persisted in DataStore (`dock_prefs`) via `DockDataStore` + `DockRepository`, so the dock survives restarts. Every entry is filtered to apps actually installed — no dead icons |
| `data/datastore/DockDataStore.kt` | Dock persistence (moved forward from Phase 4 — the dock needs it now): package names joined by `"|"` in `dock_prefs` |
| `data/repository/DockRepository.kt` | Hot `StateFlow<List<DockApp>>`, default dock (Maps, YouTube, Spotify, Chrome, Dialer, Messages) filtered to installed apps, `launchApp()` |
| `data/model/DockApp.kt` | `DockApp(packageName, label)` |
| `ui/background/BackgroundScene.kt` | `resolveScene` (AUTO rule below), `speedScale`, `sceneNameAr`, shared tile width 1600f |
| `ui/background/CairoScene.kt` | "قلب القاهرة": dusk sky, minarets/domes, neoclassical buildings with balconies and storefront awnings, sidewalks, streetlights, bridge trusses, other Egyptian cars |
| `ui/background/CountrysideScene.kt` | "الريف المصري": green Delta fields, palm trees, winding irrigation canal, red-brick rural houses, dirt path, tractor, birds |
| `ui/background/RingRoadScene.kt` | "الدائري المصري": apartment towers, highway billboards, pedestrian overpass, fast traffic (buses, microbuses, trucks) in both directions, safety barriers, lampposts |
| `ui/background/DynamicBackground.kt` | Parallax Canvas engine: `withFrameNanos` loop, frame-rate independent, dark scrim (0.45) so cards stay readable, scene selector chips (القاهرة / الريف / الدائري / تلقائي) at the top-end corner |
| `MainActivity.kt` (updated) | Hosts the NavGraph with the DashboardViewModel, keeps the Phase 2 permission flow, handles steering-wheel media keys (`KEYCODE_MEDIA_NEXT` / `PREVIOUS` / `PLAY_PAUSE`; `KEYCODE_HOME` is left to the system). The Phase 1 placeholder screen was deleted |
| `res/drawable/car_silhouette.xml` | Original vector car silhouette (turquoise) |

### Dynamic background engine — speed coupling and AUTO rule

- **Speed coupling:** `speedScale(speedKmh) = 0.5 + (speedKmh clamped to 0–120 / 120) × 2.5` — **0.5x at 0 km/h (slow idle drift) up to 3x at 120 km/h**, driven by the GPS `speedFlow` (`LocationService.speedKmh`). The scroll offset advances from real frame deltas (`withFrameNanos`), so speed is frame-rate independent.
- **Parallax:** each scene draws far (×0.2), mid (×0.5) and near (×1.0) layers with different scroll factors, tiled seamlessly on a 1600 px tile (`wrapX`), so the loop has no visible jump.
- **AUTO rule** (`resolveScene`): 06:00–12:00 → الريف المصري, 12:00–18:00 → قلب القاهرة, 18:00–06:00 → الدائري المصري. The choice is stored in `SettingsDataStore` (persisted); the selector chips show the stored choice, the engine renders the resolved scene.
- **Build change:** `androidx.compose.foundation` (for `HorizontalPager`) and `androidx.compose.material:material-icons-core` (for the core Filled icons) were added to the version catalog and `app/build.gradle.kts`. No other versions changed. No new manifest permissions.

### What Phase 3 deliberately does NOT include

- **No Settings button and no App Drawer button** on the dashboard: those screens arrive in Phase 4, and dead buttons were not added.
- **No drag-reorder** in the dock: reorder uses explicit ◀ / ▶ buttons in edit mode (see AppDock above).
- The user-selected accent colour flows through `DashboardUiState.accent`; applying it at the Activity theme level is a Phase 4 follow-up (the Activity still uses the default turquoise theme).

No `// TODO` placeholders anywhere in Phase 3 either.


## Versions

| Tool / Library | Version |
|---|---|
| Gradle | 8.5 |
| Android Gradle Plugin | 8.5.2 |
| Kotlin | 2.0.20 |
| Compose compiler extension | 2.0.20 |
| Compose BOM | 2024.09.00 (Material 3 1.3.0) |
| compileSdk / targetSdk | 34 |
| minSdk | 24 (Android 7.0) |
| Java / JVM target | 17 |
| core-ktx | 1.13.1 |
| lifecycle-runtime-ktx | 2.8.5 |
| activity-compose | 1.9.2 |
| lifecycle-viewmodel-compose | 2.8.5 |
| navigation-compose | 2.8.0 |
| datastore-preferences | 1.1.1 |
| play-services-location | 21.3.0 |

Kotlin 2.0.20 + AGP 8.5.2 + Compose compiler 2.0.20 + BOM 2024.09.00 is a
matched, supported set.

---

## Build Instructions (Android Studio)

Requirements: Android Studio Ladybug (2024.2) or newer, JDK 17, Android SDK
API 34 (platform + build-tools 34.0.0), an Android 9-inch head unit or an
emulator with API 34 in landscape.

1. Open Android Studio → **Open** → select the `modather-car-launcher/` folder.
2. Android Studio generates `gradlew`, `gradlew.bat`, and
   `gradle-wrapper.jar` on first open (they are intentionally not in the repo).
   Let Gradle sync finish; it downloads the dependencies from the version
   catalog.
3. Connect the head unit (USB debugging) or start a landscape emulator.
4. Run the `app` configuration. The Phase 1 screen shows **مدثر كار** on the
   dark `#0A0E14` background.
5. To set it as the launcher on the head unit: press Home → choose
   **مدثر كار** → **Always**. The manifest already declares
   `CATEGORY_HOME` + `CATEGORY_DEFAULT`.
6. Grant location permission when asked (Phase 2 features depend on it).

Command line (after first Android Studio open, so `gradlew` exists):

```sh
./gradlew assembleDebug
# APK: app/build/outputs/apk/debug/app-debug.apk
```

---

## Phases 2–4 — How They Fit In

### Phase 2 — Data / Services — done

See **"Phase 2 — What Is Done"** above: `ModatherCarApp`, settings/trip/prayer
repositories, prayer calculation (Egyptian method), trip math, weather
(Open-Meteo), `LocationService`, `MediaPlaybackService`, prayer notifications,
and the runtime permission flow in `MainActivity`. The manifest now declares
both foreground services and the prayer receiver. Next is Phase 3.

### Phase 3 — UI Components & Main Dashboard — done

See **"Phase 3 — What Is Done"** above: the full dashboard (status bar,
speedometer, compass, prayer + weather pager, trip, media, clock widget,
app dock), the dynamic Egyptian background engine (Cairo / countryside /
Ring Road, speed-coupled parallax), the central 12-hour time rule, and the
steering-wheel media keys in `MainActivity`. Next is Phase 4.

### Phase 4 — Settings & App Drawer
- `ui/settings/*`: brand logo / car image (presets or gallery), accent picker
  (uses `AccentColor` from Phase 1 `Color.kt`), speed-limit threshold + warning
  toggle, fuel calibration, auto day/night after Maghrib, backup/restore
  (uses the Phase 1 `backup_rules.xml` / `data_extraction_rules.xml`).
- `ui/drawer/*`: searchable landscape app grid, hide system apps.
- `service/BootReceiver.kt`: restore the launcher after reboot
  (`RECEIVE_BOOT_COMPLETED` is already declared in the Phase 1 manifest).
- Dock persistence (`DockDataStore` / `DockRepository` / `DockApp`) already
  landed in Phase 3, when the dock was built.

---

## Risks & Honest Notes

- **Not compiled in this environment.** There is no Android Studio here and
  the Gradle daemon's localhost TCP is blocked in this VM, so no Gradle sync
  or build was run. All files were verified here by inspection: all XML
  files parse as well-formed, no `TODO` strings, no references to any other
  app, and the version-catalog aliases referenced in `app/build.gradle.kts`
  all exist in `gradle/libs.versions.toml`. The first Gradle sync in Android
  Studio is the real compilation check.
- **Phase 2 verification (same limits):** the prayer math was validated by
  porting the exact formulas to Python — Cairo, 2026-12-01: Fajr 05:02,
  Sunrise 06:33, Dhuhr 11:44, Asr 14:36, Maghrib 16:55, Isha 18:17 — plausible
  real Cairo times. That check caught and fixed a real Asr sign bug in the
  first draft. Cross-file references were checked by reading every Phase 2
  file: `ModatherCarApp` channels, repository/service APIs and the
  `PrayerNotificationReceiver.schedule` signature all line up; the three
  strings `MainActivity` uses exist in `strings.xml`; the manifest
  references (`Theme.ModatherCar`, `backup_rules`, `data_extraction_rules`,
  launcher icons, `.ModatherCarApp`, both services, the receiver) all exist.
  No Kotlin compiler is available here, so a full compile still awaits
  Android Studio.
- **Play Services absence:** `LocationService` tries Fused first and falls
  back to `LocationManager` GPS when Play Services are missing or the Fused
  request is rejected, but that fallback has not been run on a real head
  unit — test it on the target device.
- **Hijri date on API 24–25:** `HijrahDate` is used only on API 26+ inside
  try/catch; older devices get the Gregorian date instead, never a crash.
  `java.time` itself works on API 24+ only because core library desugaring
  was enabled in Phase 2.
- **Exact prayer alarms:** on API 31+ the receiver uses exact alarms only
  when `canScheduleExactAlarms()`; otherwise it falls back to
  `setAndAllowWhileIdle`, which may fire a few minutes late under Doze.
  `USE_EXACT_ALARM` is not declared (system-app permission only).
- **FM radio:** detection relies on the `<queries>` entries and on an FM
  app being installed on the head unit; if none is installed, the UI must
  show FM as unavailable — the service reports that, it does not fake it.
- **Timezone:** prayer times derive the time-zone offset as
  `round(longitude/15)` — correct for Egypt (UTC+2), approximate near zone
  borders or under daylight saving.
- **Sunrise as "next":** `PrayerDay.nextPrayer()` can return الشروق; Phase 3
  must filter to the five prayers for the widget (see the Phase 2 section).
- **Phase 3 verification (same limits):** 59 files in total (23 new in
  Phase 3). Verified by inspection: all XML files parse as well-formed, no
  `TODO` strings, no `"HH"` 24-hour pattern anywhere, the sunrise literal
  appears nowhere in `PrayerCard`, brace balance is 0 in every Kotlin file,
  no duplicate top-level class names, and every composable signature the
  dashboard calls (`Speedometer`, `CompassCard`, `PrayerCard`, `WeatherCard`,
  `TripCard`, `MediaCard`, `AppDock`, `ClockCard`, `StatusBar`,
  `DynamicBackground`) matches its call site. No Kotlin compiler is
  available here, so a full compile still awaits the first Gradle sync in
  Android Studio.
- **Background tile width:** scenes tile on a 1600 px tile; a head unit wider
  than 1600 px in landscape could show a gap at the right edge — unlikely
  for a 9-inch unit (typically 1024–1280 px), but worth a glance on the
  real screen.
- **Dock icons:** app icons are rasterized at 144×144; an unusual adaptive
  icon may look stretched — visual check on the real screen recommended.
- **Toggles:** `WifiManager.isWifiEnabled` and `BluetoothAdapter.enable()` /
  `disable()` are deprecated APIs (suppressed); they still work for reading
  state on head units, with settings-screen fallbacks. Wi-Fi cannot be
  toggled directly on Android 10+ by a normal app — the button opens the
  Wi-Fi settings panel instead, which is a real action, not a fake toggle.
- **`gradlew` scripts are not included.** Android Studio generates them on
first open; command-line builds need that step first.
- **`kotlinOptions { jvmTarget = "17" }`** is valid in Kotlin 2.0.20 but
  deprecated in newer Kotlin releases; a future Kotlin upgrade should move it
  to `kotlin { compilerOptions { jvmTarget = JvmTarget.JVM_17 } }`.
- **Play Services Location:** `play-services-location 21.3.0` needs Google Play
  services on the head unit for fused location. On a head unit without Play
  services, Phase 2 needs a `LocationManager` (GPS provider) fallback — a
  runtime consideration, not a build issue.
- **Arabic font:** Phase 1 uses the system Arabic font. A bundled Arabic font
  (e.g. in `res/font/`) can be added in Phase 3 if the head unit's system font
  is not good enough.
- **Permissions:** all 18 manifest permissions are declared with a justification
  comment; runtime permission requests are a Phase 2 task, not Phase 1.

---

## النسخة 3.1 والبناء على GitHub (ديسمبر 2026)

- **النسخة الحالية: 3.1** (versionCode 31) — كل ميزات الجزء 1 والجزء 2 والجزء 3،
  وداش كام USB معزول مؤقتًا (الكود الأصلي محفوظ في `disabled-dashcam-usb/`).
- **البناء السحابي:** ملف `.github/workflows/android.yml` يبني `assembleDebug`
  على كل push لـ `main` (JDK 17 + SDK 34 + NDK) ويرفع الـ APK كـ artifact
  باسم `ModatherCar-debug`.
- **ملاحظة عن الـ wrapper:** سكربتا `gradlew` و`gradlew.bat` موجودان في الريبو،
  لكن ملف `gradle/wrapper/gradle-wrapper.jar` غير مرفوع (ملف ثنائي)؛ البناء
  السحابي يثبّت Gradle 8.7 بنفسه ولا يحتاج الـ jar.
- **صور الخلفيات:** الصور العشرون في `app/src/main/res/drawable-nodpi/` ملفات
  ثنائية (JPG) ولا يمكن رفعها عبر واجهة GitHub البرمجية المستخدمة هنا؛ يجب
  إضافتها يدويًا لنفس المجلد من واجهة GitHub (رفع ملفات) قبل أن ينجح البناء
  السحابي، لأن الكود يشير إليها (`R.drawable.*`).
