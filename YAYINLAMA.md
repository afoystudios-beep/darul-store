# Dârü'l-Store yayınlama adımları

## 1. Hesap ve depo
1. github.com adresinden hesap aç, iki adımlı doğrulamayı etkinleştir.
2. Sağ üstten + > New repository. Ad: `store`. Public seç, "Add a README file" kutusunu işaretle, Create repository.

## 2. Siteyi ayarla
`index.html` dosyasını bir metin düzenleyiciyle aç, `const REPO="";` satırını bul ve doldur:

    const REPO="kullaniciadin/store";

## 3. Siteyi yükle
1. Depoda Add file > Upload files. `index.html` dosyasını sürükle, Commit changes.
2. Settings > Pages > Source: Deploy from a branch. Branch: main, klasör: / (root). Save.
3. Birkaç dakika sonra adresin: https://kullaniciadin.github.io/store/

## 4. APK'ları yükle
1. Depo ana sayfasında Releases > Create a new release.
2. Choose a tag alanına `apps` yazıp yeni etiket oluştur. Başlık: Uygulamalar.
3. APK dosyalarını sürükle, Publish release.
4. Dosya adlarında boşluk ve Türkçe harf kullanma: `notlar.apk`, `vakit.apk`.
5. `index.html` içinde her uygulamaya dosya adını yaz: `apk:"notlar.apk"`. Dosyayı depoya tekrar yükle.

## Güncelleme
apps sürümünü düzenle (Edit), eski APK'yı sil, yenisini aynı adla yükle. Link değişmez.
`index.html` içinde sürüm, boyut, sürüm notu ve SHA-256 değerini de güncelle.

SHA-256 almak (Windows): `certutil -hashfile notlar.apk SHA256`

## Dikkat
- İmzalama anahtarını (.jks / .keystore) ve şifreleri depoya asla yükleme.
- Android geliştirici doğrulaması 2027'de dünya geneline yayılacak. Kayıtsız geliştiricinin uygulamasını kurmak zorlaşacak.
  https://developer.android.com/developer-verification
