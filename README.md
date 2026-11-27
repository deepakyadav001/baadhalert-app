# Baadh Alert

**बाढ अलर्ट** — a flood early warning app for Nepal.

Baadh Alert estimates district-level flood risk from rainfall data and warns people
before water arrives. A machine learning model trained on historical rainfall
classifies risk as **Low**, **Medium** or **High**. The Android app reads live
rainfall for the user's district and can send an SMS to a saved contact when risk
is High — so a warning still arrives when mobile data does not.

Built with free data and free tools only.

---

## Status

Work in progress. This repository currently holds the project structure only;
source files are added as the work lands.

## Planned scope

- Risk model classifying Low / Medium / High from rainfall
- District risk for all 77 districts of Nepal
- Live rainfall from a free weather API
- SMS alert to a saved contact when risk is High
- Bilingual interface — English and Nepali
- Some usefulness without an internet connection

## Tech stack

| Layer | Choice |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose (Material 3) |
| Architecture | MVVM |
| Build | Gradle (Android Gradle Plugin) |
| Minimum Android | API 24 |
| Maps | osmdroid (OpenStreetMap) |
| Networking | Retrofit + OkHttp |
| On-device inference | ONNX Runtime |

## Project structure

```
app/src/main/java/com/baadhalert/app/
├── data/          static and cached data sources
├── ml/            risk model loading and inference
├── model/         data classes and API response types
├── network/       API service definitions
├── notification/  alerts and SMS dispatch
├── repository/    data access, merging live and cached sources
├── ui/
│   ├── components/  reusable composables
│   ├── screens/     app screens
│   └── theme/       colour palette, typography, theme
├── utils/         helpers
└── viewmodel/     state holders for the UI

app/src/main/res/     resources (drawables, icons, strings)
app/src/test/         unit tests
app/src/androidTest/  instrumented tests
docs/                 project documentation
```

## Data sources

Rainfall indicators for Nepal published on HDX by the World Food Programme,
computed from CHIRPS satellite-based estimates, plus a live weather API for
current rainfall.

## Author

**Dipak Kumar Yadav**

Production Project

## Licence

Not yet selected.
