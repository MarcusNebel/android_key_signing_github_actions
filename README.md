## **Klare Schritt-für-Schritt-Anleitung von 0 → funktionierender Android-Release-Build mit GitHub Actions**

---

## Ziel

* Android-APK wird **immer mit demselben Sign-Key** gebaut
* Build läuft **automatisch über GitHub Actions**
* APK ist **installier- und updatefähig**
* **Kein Keystore im Repository**

---

## Schritt 1: Android-Keystore lokal erstellen (einmalig)

Auf deinem Rechner:

```bash
keytool -genkey -v -keystore release-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias release
```

Notieren:

* Keystore-Passwort
* Key-Passwort
* Alias (`release`)

Diese Datei **nie verlieren**.

---

## Schritt 2: Keystore Base64 encodieren
> Auf Windows WSL verwenden

```bash
base64 release-key.jks > keystore.txt
```

Den kompletten Inhalt von `keystore.txt` kopieren.

---

## Schritt 3: GitHub Secrets anlegen

Repository → **Settings → Secrets and variables → Actions**

| Name                      | Wert                      |
| ------------------------- | ------------------------- |
| ANDROID_KEYSTORE_BASE64   | Inhalt aus `keystore.txt` |
| ANDROID_KEYSTORE_PASSWORD | Keystore-Passwort         |
| ANDROID_KEY_PASSWORD      | Key-Passwort              |
| ANDROID_KEY_ALIAS         | `release`                 |

---

## Schritt 4: Android Signing in Flutter aktivieren

Datei:
`android/app/build.gradle.kts`

```kotlin
signingConfigs {
    create("release")
}

buildTypes {
    getByName("debug") {
        applicationIdSuffix = ".debug"
    }

    getByName("release") {
        val isReleaseTask = gradle.startParameter.taskNames.any {
            it.contains("release", ignoreCase = true)
        }

        if (isReleaseTask) {
            val keystoreFile = System.getenv("KEYSTORE_FILE")
            val keystorePassword = System.getenv("KEYSTORE_PASSWORD")
            val keyAlias = System.getenv("KEY_ALIAS")
            val keyPassword = System.getenv("KEY_PASSWORD")

            if (
                keystoreFile.isNullOrBlank() ||
                keystorePassword.isNullOrBlank() ||
                keyAlias.isNullOrBlank() ||
                keyPassword.isNullOrBlank()
            ) {
                throw GradleException(
                    "Release-Build abgebrochen: Signing-ENV-Variablen fehlen."
                )
            }

            signingConfig = signingConfigs.getByName("release").apply {
                storeFile = file(keystoreFile)
                storePassword = keystorePassword
                this.keyAlias = keyAlias
                this.keyPassword = keyPassword
            }
        }
    }
}
```

Wichtig:

* **Kotlin-DSL**, keine Groovy-Syntax
* Keine festen Pfade
* Alles über ENV-Variablen

---

## Schritt 5: GitHub Actions Workflow erstellen

Datei:
`.github/workflows/build.yml`

```yaml
name: Flutter Build

on:
  push:
    branches: [ main ]

jobs:
  build-android:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: subosito/flutter-action@v2
        with:
          channel: stable

      - name: Decode Keystore
        run: |
          echo "${{ secrets.ANDROID_KEYSTORE_BASE64 }}" | base64 -d > android/app/keystore.jks

      - name: Build APK
        env:
          KEYSTORE_FILE: keystore.jks
          KEYSTORE_PASSWORD: ${{ secrets.ANDROID_KEYSTORE_PASSWORD }}
          KEY_PASSWORD: ${{ secrets.ANDROID_KEY_PASSWORD }}
          KEY_ALIAS: ${{ secrets.ANDROID_KEY_ALIAS }}
        run: |
          flutter pub get
          flutter build apk --release

      - uses: actions/upload-artifact@v4
        with:
          name: android-apk
          path: build/app/outputs/flutter-apk/app-release.apk
```

---

## Schritt 6: Warum das exakt so funktioniert

* Keystore liegt zur Buildzeit in
  `android/app/keystore.jks`
* `KEYSTORE_FILE=keystore.jks`
* Gradle arbeitet relativ zu `android/app`
* Pfad stimmt **ohne Duplikation**
* APK wird mit **konstanter Signatur** gebaut

---

## Schritt 7: Build auslösen

```bash
git add .
git commit -m "Add Android release signing via GitHub Actions"
git push
```

GitHub → Actions → Workflow läuft.

---

## Ergebnis

* Signierte Datei:

  ```
  app-release.apk
  ```
* Direkt installierbar
* Updates funktionieren
* Play-Store-fähig
* Keystore bleibt geheim

---

## Wichtige Regeln

* Keystore **niemals löschen**
* Keystore **niemals ändern**
* Passwort ändern = neue App-Signatur = Update kaputt
