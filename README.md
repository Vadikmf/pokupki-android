# Покупки (Android)

Список покупок: позиции с весом/количеством, ценой и категорией; вкладки
«Купить»/«Куплено», поиск, сортировка, «Предполагаемая сумма», напоминания
(WorkManager), Undo-удаление, тёмная тема. Русский интерфейс.

- Kotlin + Jetpack Compose, «голый» SQLite (без Room/GMS), minSdk 26, target 34
- Package: `com.vadikmf.pokupki`
- iOS-версия (SwiftUI + StoreKit Pro): https://github.com/Vadikmf/pokupki-ios

## Сборка

```
gradle assembleDebug   # APK: app/build/outputs/apk/debug/app-debug.apk
```

CI: `.github/workflows/android-apk.yml` (debug APK как артефакт) и
`android-smoke.yml` (эмулятор-планшет, сценарий тапов + скриншоты в
`scripts/smoke.py`).
