# FluentForge

An Android app for practising English in three ways: **speak** everyday phrases and get instant pronunciation feedback, **read** free public-domain e-books, and **listen** to English-language internet radio.

[Get it on Google Play](https://play.google.com/store/apps/details?id=com.identic.fluentforge)

## Features

### Speak

- More than 1,200 everyday English phrases (`app/src/main/assets/en_phrases.txt`), shown one at a time at random.
- Tap to hear the phrase read aloud by the device's text-to-speech engine.
- Tap the microphone and say it yourself. Android's speech recogniser transcribes you, and the app compares your words with the phrase using Levenshtein distance.
- A match of 90 % or more counts as correct (`PERCENT_MATCH` in `Constants.kt`).

### Read

- Browse and search thousands of free public-domain books from Project Gutenberg, with language filters and paging.
- Book detail pages with the cover, author, and a synopsis from Google Books when available.
- Download books as EPUB into the app's library, then read them chapter by chapter in the built-in reader (custom EPUB parser).
- The reader remembers the last chapter and position, and downloaded books can be removed with a swipe.

### Listen

- Up to 200 English-speaking UK internet radio stations from the community [Radio Browser](https://www.radio-browser.info) directory, sorted by votes.
- Playback with Media3 ExoPlayer in a foreground service, with a media notification, so the radio keeps playing in the background.

### Also

- Offline and error screens with Lottie animations, a splash screen, and light and dark themes.

## Tech stack

| Area | Library |
| --- | --- |
| UI | Jetpack Compose, Material 3, Navigation Compose, Lottie, Coil; a RecyclerView-based reader screen |
| Architecture | MVVM with repositories |
| Dependency injection | Hilt |
| Networking | Retrofit, OkHttp, Gson / Moshi / kotlinx.serialization, Jsoup |
| Storage | Room (library and reading progress), DataStore, SharedPreferences |
| Media | Media3 ExoPlayer and MediaSession |
| Speech | Android `TextToSpeech` and `SpeechRecognizer` |
| Downloads | Android DownloadManager |

## Data sources

| Feature | Source |
| --- | --- |
| Books | A Project Gutenberg catalogue API (`myne.pooloftears.xyz`) and Gutenberg EPUB downloads |
| Synopses | Google Books API (`googleapis.com/books/v1/volumes`) |
| Radio | Radio Browser API (`at1.api.radio-browser.info`) |

None of them needs an API key.

## Project structure

```text
app/src/main/java/com/identic/fluentforge/
├── common/            Constants, Resource wrapper, helpers
├── dataRadio/         Radio Browser API, DTOs, mapper, repository
├── dataReader/
│   ├── local/         Room database: library and reader progress
│   └── remote/        Book API, EPUB parser, downloader, paging
├── di/                Hilt modules (app, media)
├── domain/            Radio model and repository
├── service/           Media3 playback service and notification
└── ui/
    ├── navigation/    Nav graph and routes
    └── screens/       home (books), library, reader, speak, radio, detail
```

## Getting started

### Requirements

- Android Studio Hedgehog (2023.1) or newer
- JDK 17
- An Android device or emulator with Android 8.0 (API 26) or newer
- For the Speak screen: a device with Google speech recognition and a text-to-speech voice installed. Emulators often lack speech recognition.

### Build and run

Open the project in Android Studio and press **Run**, or from the command line:

```bash
./gradlew assembleDebug
adb install app/build/outputs/apk/debug/FluentForge-v1.0.1.apk
```

The build names the APK `FluentForge-v<versionName>.apk`.

### Permissions

| Permission | Used for |
| --- | --- |
| Internet, network state | Books, radio, and the offline screen |
| Record audio | Speech recognition on the Speak screen |
| Foreground service (media playback) | Radio playing in the background |

## Notes

- The book and radio sources are free community services. If one of them is down or changes, that tab shows an error until it is back.
- Built with Android Gradle Plugin 8.2, Kotlin 1.9.21, Compose compiler 1.5.6, compile SDK 34.
