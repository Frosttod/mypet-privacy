# MyPet — Klucze podpisywania i certyfikaty

## Dane keystore tej aplikacji

| Pole | Wartość |
|------|---------|
| Plik | `android/mypet-release.jks` |
| Alias | `mypet` |
| Właściciel | CN=Przemyslaw Rolnik, OU=RAIDO Development, O=RAIDO Development, L=Poznan, ST=Wielkopolska, C=PL |
| Ważny do | 2053-10-30 |
| SHA-1 | `AA:05:4B:48:8F:EC:F9:B4:3F:8E:57:C4:44:AD:AD:B2:B3:9A:53:4A` |
| **SHA-256** | `B1:87:9F:1C:A8:7D:0F:A1:FC:F9:C4:F4:D2:4F:3F:5B:2A:F8:26:73:8A:4D:31:AC:EF:46:00:42:4F:90:5E:7A` |

> **UWAGA**: Hasła są w `android/key.properties` (plik jest w .gitignore — NIE commituj go!).
> Zrób kopię `.jks` w bezpiecznym miejscu (np. dysk zewnętrzny, menedżer haseł).
> **Utrata keystore = brak możliwości aktualizacji aplikacji w Play Store.**

---

## SHA-256 potrzebne jest do

- **Google Play Console** → App Signing (jeśli zarządzasz kluczem samodzielnie)
- **Firebase** → Authentication → SHA certificate fingerprints
- **Google Maps API** → ograniczenie klucza API do aplikacji
- **Google Sign-In** → OAuth 2.0 konfiguracja

---

## Sprawdzenie SHA-256 istniejącego keystore

```bash
keytool -list -v \
  -keystore android/mypet-release.jks \
  -alias mypet \
  -storepass TWOJE_HASLO
```

Szukaj linii: `SHA256: XX:XX:XX:...`

### Debug keystore (dla testów / Firebase dev)

```bash
# Windows
keytool -list -v -keystore "%USERPROFILE%\.android\debug.keystore" -alias androiddebugkey -storepass android -keypass android

# macOS / Linux
keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android
```

---

## Tworzenie nowego keystore (jednorazowe)

```bash
keytool -genkey -v \
  -keystore android/mypet-release.jks \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000 \
  -alias mypet
```

Wypełnij dane po kolei (imię, organizacja, miasto, kraj).

---

## Konfiguracja podpisywania w Flutter

### 1. `android/key.properties` (NIE commituj!)

```properties
storePassword=TWOJE_HASLO_KEYSTORE
keyPassword=TWOJE_HASLO_KLUCZA
keyAlias=mypet
storeFile=../mypet-release.jks
```

### 2. `android/app/build.gradle.kts`

```kotlin
import java.util.Properties
import java.io.FileInputStream

val keyPropertiesFile = rootProject.file("key.properties")
val keyProperties = Properties().apply {
    if (keyPropertiesFile.exists()) load(FileInputStream(keyPropertiesFile))
}

android {
    signingConfigs {
        create("release") {
            if (keyPropertiesFile.exists()) {
                keyAlias = keyProperties["keyAlias"] as String
                keyPassword = keyProperties["keyPassword"] as String
                storeFile = file(keyProperties["storeFile"] as String)
                storePassword = keyProperties["storePassword"] as String
            }
        }
    }
    buildTypes {
        release {
            signingConfig = if (keyPropertiesFile.exists())
                signingConfigs.getByName("release")
            else
                signingConfigs.getByName("debug")
        }
    }
}
```

### 3. `android/.gitignore` — upewnij się, że zawiera:

```
key.properties
**/*.keystore
**/*.jks
```

---

## Budowanie release AAB do Google Play

```bash
flutter build appbundle --release
```

Wynik: `build/app/outputs/bundle/release/app-release.aab`

### Weryfikacja podpisania AAB

```bash
# Sprawdź czym jest podpisany AAB
keytool -printcert -jarfile build/app/outputs/bundle/release/app-release.aab
```

---

## Budowanie podpisanego APK (do testów poza Play Store)

```bash
flutter build apk --release
```

Wynik: `build/app/outputs/flutter-apk/app-release.apk`

### Weryfikacja podpisania APK

```bash
# Metoda 1
apksigner verify --print-certs build/app/outputs/flutter-apk/app-release.apk

# Metoda 2
keytool -printcert -jarfile build/app/outputs/flutter-apk/app-release.apk
```

---

## Google Play — pierwsze przesłanie (upload AAB)

1. Wejdź na [play.google.com/console](https://play.google.com/console)
2. Utwórz aplikację → **com.raidodevelopment.mypet**
3. Przejdź do **Production / Internal testing** → **Create new release**
4. Włącz **Google Play App Signing** (zalecane — Google przechowuje klucz produkcyjny)
5. Prześlij `app-release.aab`
6. Po włączeniu App Signing, SHA-256 znajdziesz w:
   Play Console → Setup → App Signing → **App signing key certificate**

> Jeśli włączysz Google Play App Signing, to Play Store będzie używać swojego klucza do podpisywania APK dostarczanych użytkownikom. Twój klucz (`mypet-release.jks`) służy wtedy tylko do weryfikacji tożsamości dewelopera przy uploadzie.

---

## Zwiększanie numeru wersji (przed każdym uploadem)

W `pubspec.yaml`:

```yaml
version: 0.8.0+8
#        ^^^^^  ^
#        nazwa  versionCode (musi rosnąć przy każdym upload do Play)
```

Przykład następnego release:
```yaml
version: 0.9.0+9
```

---

## Szybka ściągawka — polecenia

| Cel | Polecenie |
|-----|-----------|
| SHA-256 z keystore | `keytool -list -v -keystore android/mypet-release.jks -alias mypet` |
| SHA-256 debug | `keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android` |
| Build AAB release | `flutter build appbundle --release` |
| Build APK release | `flutter build apk --release` |
| Build APK debug | `flutter build apk --debug` |
| Weryfikacja APK | `apksigner verify --print-certs app-release.apk` |
| Weryfikacja AAB | `keytool -printcert -jarfile app-release.aab` |

