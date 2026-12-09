# Ganzo.cz – Android

Android aplikace e-shopu [Ganzo.cz](https://ganzo.cz/) s WebView. Verze 1.0.0 vychází ze [Zlepšováku.cz 1.3.14](https://github.com/carbik007/Zlepsovak-Android/tree/v1.3.14). Identifikátor `cz.ganzo.webapp` umožňuje instalaci vedle Zlepšováku.

Verze 1.0.1 používá novou ikonu a fotografickou úvodní obrazovku. Při spuštění se ikona plynule zvětší a natočí do své výchozí polohy.

## Sestavení

Otevřete kořen projektu v Android Studiu s JDK 17 a Android SDK 36. Repozitář obsahuje Gradle Wrapper 8.14.3. Aplikace podporuje Android 6.0 a novější.

```sh
./gradlew :app:lintDebug :app:assembleDebug
```

Na Windows použijte `gradlew.bat`. Debug APK najdete v `app/build/outputs/apk/debug/app-debug.apk`.

## Funkce

Plnoobrazovkový režim, navigace v e-shopu, sdílení, oblíbené, skenování EAN, obnovení tažením dolů a stahování HTTPS souborů. Nabídka aplikace a e-shop podporují češtinu, slovenštinu, polštinu, němčinu a angličtinu. Skenování EAN využívá Google Play Services a hledání v katalogu Ganzo.cz.

## Vydávání a aktualizace

Workflow **Android APK** spouští lint a sestavuje debug APK při změnách na větvi `main` a v pull requestech. Tag `v1.0.1` sestaví podepsané `Ganzo.apk`, ověří shodu verze s tagem a zveřejní GitHub Release. Před odesláním tagu přidejte do **Settings → Secrets and variables → Actions** hodnoty `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` a `KEY_PASSWORD`. Pro každé další vydání zvyšte `versionCode` a používejte stejný podpisový klíč Ganzo.cz.

Aplikace kontroluje veřejné vydání `carbik007/Ganzo-Android` při spuštění a ručně z menu. Při nalezení novější verze nabídne soubor `Ganzo.apk` z daného vydání. Android potvrdí instalaci běžným systémovým postupem.

Workflow **Gradle dependency graph** odesílá graf závislostí na GitHub a ukládá diagnostiku. Dependabot kontroluje Gradle a GitHub Actions týdně. Pravidla pro bezpečnostní verze závislostí vycházejí ze Zlepšováku 1.3.14, včetně Apache Commons Lang 3.18.0.
