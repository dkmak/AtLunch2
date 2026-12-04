# At Lunch - Darryl Mak

At Lunch is an Android app for finding nearby restaurants using data from the Google Places API.
Browse results as a list or on a map, or search by restaurant name or food. Open a result to
see details such as its address, phone number, rating, and photos.

## Features

- Discover nearby restaurants after granting location access.
- Save favorites and share restaurant addresses or open them in Google Maps.
- Request a short AI-generated “Why Come Here?” summary from the details screen.

| Video | List | Map | Details |
|-------|------|---- |---------|
| <video src="https://github.com/user-attachments/assets/946cea35-c7b6-4828-9bc0-1ec9d00dae66" width="200"></video>      | <img width="200" alt="Screenshot 2026-03-21 at 9 13 52 PM" src="https://github.com/user-attachments/assets/24e04ed4-d15b-4ba6-a181-96c3c28b2425" />  | <img width="200" alt="Screenshot 2026-03-21 at 9 14 18 PM" src="https://github.com/user-attachments/assets/e16ef256-20ec-4d99-81cd-7fdfaf9e5d4a" /> | <img width="200" alt="Screenshot 2026-03-21 at 9 14 41 PM" src="https://github.com/user-attachments/assets/265b05f7-88cb-40d5-bc56-7e3badbc0ded" /> |

## Android Setup

- Android Studio with JDK 17 configured for Gradle
- Android SDK 36 to build, and an emulator or device running Android 7.0 (API 24) or later

Open the project root in Android Studio and let Gradle sync. Add your Google Maps SDK key to
your local, untracked `local.properties` file.

```properties
GOOGLE_MAPS_API_KEY=your_maps_sdk_api_key
```

Live restaurant data and AI summaries require access to a private service.

## Client Architecture

The Android client separates UI, domain models and repository interfaces, and data
implementations. Hilt provides dependency injection.

- **UI** uses Jetpack Compose and Material 3. ViewModels expose screen state with Kotlin Flow,
  Navigation 3 handles navigation between discovery and details, and Maps Compose renders map pins.
- **Domain** defines location, restaurant, and summary repository interfaces and the models used
  by the UI.
- **Data** uses Retrofit and Kotlinx Serialization for network requests and JSON parsing. Room
  caches nearby results for offline viewing and stores favorites locally.

## Testing

Run the Android unit tests with `./gradlew clean testDebugUnitTest`.
