# DoğalBazar HTML — hata ayıklanmış sürüm

Bu sürüm tek dosyalık HTML/CSS/JavaScript arayüzü ve yerel görsellerden oluşur. Sunucu tarafı kod veya veritabanı gerektirmez.

## Dahil edilenler
- Mobil uyumlu ürün kataloğu ve kategori filtreleri
- Ürün arama, sıralama ve URL parametresiyle ürün detay sayfası (`?urun=...`)
- Sepet, adet artırma/azaltma ve WhatsApp sipariş mesajı
- Admin panelinde fiyatı tablodan güncelleme
- Ürün ekleme, düzenleme, silme, stok/yayın durumu kontrolü
- Ürün görselini dosyadan yükleme veya HTTPS görsel URL'si kullanma
- Mağaza telefonu, WhatsApp numarası, duyuru ve adres düzenleme
- JSON yedeği dışa aktarma/içe aktarma
- Ürün detayları için dinamik Product yapılandırılmış verisi, canonical ve Open Graph meta etiketleri
- `robots.txt` ve `sitemap.xml`

## Başlangıç kataloğu ve fiyatlar
Ürün adları, paket/gramaj ve fiyat değerleri arama dizininde görünen eski DoğalBazar fiyat listesinden taşınmıştır. Canlı sitede inceleme sırasında ürün bölümü `0 ürün` gösterdiği için bu fiyatların bugün geçerli olduğu doğrulanamamıştır. Bu yüzden ana sayfada fiyatların sipariş öncesi teyit edilmesi gerektiği belirtilir. Yayına almadan önce admin panelinden gerçek fiyatları güncelleyin.

## Görseller
Canlı sitede tarama sırasında ürün görseli alanları yüklenmiyordu. `assets/` klasöründeki fotoğraflar bu proje için özgün oluşturulan bir doğal ürün fotoğrafından hazırlanmış kategori görselleridir; tek tek SKU ambalaj fotoğrafı oldukları iddia edilmez. Admin panelinden gerçek ürün fotoğraflarını yükleyerek değiştirebilirsiniz.

## Admin paneli
Sayfanın en altındaki **Yönetici girişi** bağlantısı. Demo parola: `admin12345`.

**Güvenlik sınırı:** Bu panel yalnızca demo / yerel prototiptir. Ürünler, ayarlar ve sepet `localStorage` içinde saklanır ve yalnızca aynı tarayıcıda görünür. Parola HTML/JavaScript kaynak kodunda bulunabileceğinden gerçek kimlik doğrulama sayılmaz. Fiyatların tüm ziyaretçilerde ortak güncellenmesi ve gerçek güvenlik için Firebase/Supabase veya PHP/MySQL gibi sunucu tarafı veritabanı ve oturum doğrulaması eklenmelidir.

## Yayınlama
`index.html`, `assets/`, `robots.txt` ve `sitemap.xml` dosyalarını hostinginizin `public_html` klasörüne birlikte yükleyin. Alan adınız farklıysa HTML içindeki canonical / Open Graph URL'lerini ve `sitemap.xml` adreslerini güncelleyin.
