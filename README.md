# Kişisel Kontrol Merkezi – 2. Tasarım

Bu depo, ilk uygulamadan bağımsız yeni uygulamanın başlangıç arayüzüdür.

## Dosyalar
- `index.html`: Mobil uyumlu arayüz ve alt menü.
- `sw.js`: İlk aşama servis çalışanı ve önbellek yönetimi.

## Önemli
Bu sürüm yalnızca arayüz prototipidir. Finans, takvim, kişi kayıtları ve diğer modüller henüz gerçek veri kaydetmez. Kişisel veri, parola, şifreleme anahtarı veya yedek dosyası bu depoya eklenmemelidir.

## Telefon yakınlaştırma davranışı
Sayfa ölçeklendirme başlangıçta 1 olarak ayarlanmıştır. Çift dokunma kaynaklı büyütme engellenmiştir. Form alanları eklendiğinde iOS otomatik yakınlaştırmasını önlemek için yazı boyutları en az 16px tutulmalıdır.


## Güvenlik altyapısı (v2)
- İlk açılışta 6 haneli PIN oluşturulur; sonraki açılışlarda PIN istenir.
- PIN düz metin olarak saklanmaz. PBKDF2 (SHA-256, 250.000 tur) ile anahtar türetilir ve AES-GCM doğrulaması yapılır.
- Kilit düğmesi ve 2 dakikalık hareketsizlik zaman aşımı bulunur; uygulama arka plana alındığında kilitlenir.
- Bu sürüm güvenli giriş temelini kurar. Finans, takvim, kişi ve diğer kayıt modülleri henüz eklenmedi. Gerçek kayıtlar eklendiğinde aynı anahtarla şifreli saklama uygulanmalıdır.
- PIN unutulursa şu an uygulama içinden sıfırlama/hesap kurtarma yoktur. Tarayıcı verilerini silmek PIN ayarını ve ileride kaydedilecek yerel verileri silebilir.


## v3 – Şifreli kayıt altyapısı ve ilk finans ekranı
- Kayıt verileri AES-GCM 256 bit ile şifrelenerek cihazın localStorage alanında tutulur.
- Şifreleme anahtarı, PIN doğrulamasında türetilen oturum anahtarıdır; kilitlenince bellekten bırakılır.
- Finans ekranında gelir, gider, borç ve alacak türünde temel kayıt ekleme/listeleme bulunur.
- Kayıtlar GitHub'a veya bir sunucuya gönderilmez. Tarayıcı/site verileri silinirse kayıtlar kaybolabilir.
- 6 haneli PIN sınırlı entropiye sahiptir; bu sürüm yüksek riskli/saldırgan erişimine karşı profesyonel kasa çözümü olarak değerlendirilmemelidir. PIN unutulursa mevcut şifreli kayıtları kurtarma yöntemi henüz yoktur.
- Gerçek iPhone üzerinde test edilmeden tam uyum garantisi verilmez. Önce örnek kayıtla deneme yapılmalıdır.
