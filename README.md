# Hamamböceği: Hayatta Kal – Android (AAB) projesi

## Yol A – Android Studio (en kolay)
1. Android Studio'yu kur → File > Open → bu klasörü seç (ilk açılışta SDK/Gradle'ı kendisi indirir).
2. Build > Generate Signed App Bundle / APK > Android App Bundle.
3. "Create new" ile keystore oluştur (YEDEKLE, kaybetme!). Release seç → Finish.
4. Çıktı: app/release/app-release.aab → Play Console'a yükle.

## Yol B – GitHub Actions (bilgisayara kurulum yok)
1. Klasörü bir GitHub deposuna yükle.
2. Keystore üret:  keytool -genkeypair -v -keystore upload.jks -alias upload -keyalg RSA -keysize 2048 -validity 10000
3. base64 al:  base64 -w0 upload.jks
4. Repo > Settings > Secrets > Actions: KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_ALIAS, KEY_PASSWORD
5. Actions sekmesi > Build AAB > Run workflow → "aab" artifact'ını indir.

Not: applicationId (com.hamambocegi.hayattakal) app/build.gradle içinde; kendi paket adınla değiştir.
Oyun dosyası: app/src/main/assets/index.html (güncelleyince versionCode'u artır).
