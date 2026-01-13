
# AdFree Music (Flutter APK projekt)

Modern, reklámmentes „YouTube Music-szerű” UI demo:
- Deezer public API: keresés + borítók + metaadatok
- Lejátszás: preview (jellemzően 30 mp) `just_audio`-val
- Kedvencek: helyben (memóriában) mentve a futás idejére

## Indítás (Android / APK)
1. Telepítsd a Flutter SDK-t: https://docs.flutter.dev/get-started/install
2. Ha még nincs Android projektmappa (android/), akkor először:

```bash
flutter create .
```

3. Ezután:

```bash
flutter pub get
flutter run
```

## APK build
```bash
flutter build apk --release
```

Az APK itt lesz:
`build/app/outputs/flutter-apk/app-release.apk`

## Fontos
A Deezer public API általában csak preview URL-t ad (kb. 30 mp). Teljes katalógus/offline letöltés csak hivatalos licencelt integrációval lehetséges.
