# Dolapta Ne Var? — Ücretsiz ve Limitsiz Android APK Rehberi

Bu proje **Expo EAS gibi aylık build sınırı olmadan**, tamamen ücretsiz ve sınırsız şekilde Android APK üretmek için **Capacitor + GitHub Actions** ile hazırlandı. Bilgisayarına Android Studio kurmana bile gerek yok!

## Adım Adım APK Alma (Yaklaşık 3 Dakika)
1. Ücretsiz bir [GitHub](https://github.com) hesabı aç (varsa giriş yap) ve **New Repository** diyerek yeni bir depo oluştur (ör. `dolapta-ne-var`).
2. Bu zip içindeki **tüm dosya ve klasörleri** (gizli `.github` klasörü dahil!) repoya yükle ve `main` dalına kaydet.
3. GitHub'da üst menüden **Actions** sekmesine gir. **"Ücretsiz Android APK Oluştur"** işleminin yeşil tık olmasını bekle (~2–4 dakika).
4. İşleme tıkla, en alttaki **Artifacts → DolaptaNeVar-APK** dosyasını indir. İçinden çıkan `app-debug.apk` dosyasını telefonuna atıp doğrudan kurabilirsin!

## Güncelleme Nasıl Yapılır?
- Uygulamada değişiklik yapmak istediğinde sadece `www/index.html` dosyasını değiştirip GitHub'a yüklemen yeterli — yeni APK otomatik olarak üretilir.

## Bilgisayarda (İnternetsiz) Derlemek İstersen
Android Studio ve Node.js kuruluysa:
```bash
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```
Çıktı: `android/app/build/outputs/apk/debug/app-debug.apk`
