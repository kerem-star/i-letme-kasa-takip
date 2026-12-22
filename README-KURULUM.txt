# İşletmem – Kasa Takip (PWA)

Bu paket mevcut kasa takip arayüzünü koruyarak kurulabilir web uygulaması (PWA) haline getirir.

## Ücretsiz yayınlama
1. GitHub hesabında yeni bir **Public** repository oluştur.
2. Bu ZIP içindeki tüm dosyaları (index.html, manifest.webmanifest, sw.js, icons klasörü) repository ana dizinine yükle.
3. Repository → Settings → Pages → Build and deployment bölümünde **Deploy from a branch**, branch **main**, folder **/(root)** seç ve Save'e bas.
4. GitHub Pages bir HTTPS adresi oluşturduğunda uygulamayı bu adresten aç.

## Cihaza kurma
- Windows: Chrome veya Edge ile siteyi aç → adres çubuğundaki yükle simgesi veya menü → Uygulamayı yükle.
- Android: Chrome ile aç → menü → Uygulamayı yükle / Ana ekrana ekle.
- iPhone: Safari ile aç → Paylaş → Ana Ekrana Ekle.

## Önemli veri notu
Bu sürüm verileri her cihazın kendi tarayıcı depolamasında tutar. Cihazlar arası otomatik senkronizasyon henüz etkin değildir. Yayına almadan önce mevcut kayıtlarını uygulamadaki **Yedekleme → JSON yedeği indir** ile koru. Bulut eşitleme için ayrıca bir veritabanı ve erişim ayarları gerekir; ücretsiz katmanla kurulabilir, ancak hesap/anahtar yapılandırması yapılmadan aktif sayılmaz.

## Yerel test
PWA özellikleri file:// üzerinden tam çalışmaz; HTTPS yayın veya localhost gerekir.
