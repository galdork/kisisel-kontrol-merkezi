# Kişisel Kontrol Merkezi – 2. Tasarım

Bu depo, ilk uygulamadan bağımsız yeni uygulamanın başlangıç arayüzüdür.

## Dosyalar
- `index.html`: Mobil uyumlu arayüz ve alt menü.
- `sw.js`: İlk aşama servis çalışanı ve önbellek yönetimi.

## Önemli
Bu sürüm yalnızca arayüz prototipidir. Finans, takvim, kişi kayıtları ve diğer modüller henüz gerçek veri kaydetmez. Kişisel veri, parola, şifreleme anahtarı veya yedek dosyası bu depoya eklenmemelidir.

## Telefon yakınlaştırma davranışı
Sayfa ölçeklendirme başlangıçta 1 olarak ayarlanmıştır. Çift dokunma kaynaklı büyütme engellenmiştir. Form alanları eklendiğinde iOS otomatik yakınlaştırmasını önlemek için yazı boyutları en az 16px tutulmalıdır.
