# DoğalBazar — HTML sürümü (mobil + debug düzeltmeli)

Bu paket, PHP veya MySQL gerektirmeyen statik HTML/CSS/JavaScript katalog sitesidir. Ana sayfa, ürün kartları, kategori filtreleri, arama, ürün detayları, sepet, WhatsApp sipariş bağlantısı ve tarayıcıda çalışan yönetim panelini içerir.

## Kurulum

1. ZIP dosyasını bilgisayarına indir ve çıkar.
2. ZIP içindeki `index.html`, `assets/`, `robots.txt` ve `sitemap.xml` dosyalarını hostingindeki `public_html` klasörüne birlikte yükle.
3. `https://dogalbazar.com/` adresini aç.
4. Yönetim paneline sayfanın altındaki **Yönetici girişi** bağlantısından gir.

Dosyaların klasör yapısını koru. `assets` klasörünü `index.html` ile aynı seviyede tut.

## Demo yönetim girişi

- Parola: `admin12345`
- Ürün ekleme, düzenleme ve silme
- Masaüstünde ürün tablosu; telefonlarda ayrı ürün kartları
- Fiyatı doğrudan listeden güncelleme
- Stok ve yayında/gizli durumunu değiştirme
- Ürün görselini dosyadan yükleme veya HTTPS görsel adresi ekleme
- Mağaza telefonu, WhatsApp numarası, adres ve duyuru metnini değiştirme
- JSON yedeği indirme ve içeri aktarma

## Önemli: statik HTML sınırları

Bu sürümde ürünler, fiyatlar, sepet ve ayarlar yalnızca yönetim yapılan tarayıcının `localStorage` alanında saklanır. Başka müşteriler veya cihazlar bu değişiklikleri otomatik olarak göremez. Admin parolası da HTML/JavaScript kaynak kodunda bulunduğundan gerçek güvenlik sağlamaz. Bu paket bir demo/katalog arayüzüdür; gerçek müşterilerle ortak fiyat yönetimi için Firebase/Supabase veya PHP/MySQL gibi bir sunucu veritabanı ve sunucu tarafı giriş sistemi gerekir.

Ürün kartları için eklenen görseller kategori temsil görselleridir; tek tek ürün ambalajı oldukları iddia edilmez. Başlangıç ürün/fiyat listesi eski katalog bilgisinden oluşturulmuştur ve güncel fiyat garantisi taşımaz. Yayına almadan önce ürün adlarını, gramajları, fiyatları, stokları, telefonları ve adresleri doğrulayın.

SEO için temel meta etiketleri, ürün yapılandırılmış verisi, `robots.txt` ve `sitemap.xml` eklidir. Ürün bağlantıları `?urun=urun-slug` biçimindedir. Yeni ürün eklendiğinde veya slug değiştiğinde statik `sitemap.xml` dosyasını da güncelleyin. Arama motoru için tam sunucu taraflı SEO ve her ürünün bağımsız HTML sayfası gerekiyorsa bu statik sürümün sunucu destekli sürüme taşınması gerekir.

## Kontrol / test özeti

- Chromium tarayıcı testi: 320, 350, 360, 375, 390, 414, 430, 700, 768, 980, 1280 ve 1440 px genişliklerinde yatay sayfa taşması görülmedi.
- Mobil admin: geniş masaüstü tablo gizlenir; ürünler dokunmaya uygun kartlarla yönetilir.
- Arama, kategori, sepet, adet artırma/azaltma, WhatsApp bağlantısı, ürün detay penceresi, Escape ile modal kapatma ve ürün detay görünümü kontrol edildi.
- Admin girişi, fiyat kaydı, ürün ekleme, durum değiştirme, ürün silme, ayar kaydı, görsel yükleme, JSON dışa/içe aktarma ve depolama hatasında fiyatın geri alınması kontrol edildi.
- Testlerde JavaScript çalışma hatası, bozuk yerel görsel isteği, yinelenen HTML kimliği ve eksik yerel dosya yolu bulunmadı.

Testler bu çalışma ortamındaki Chromium tarayıcısında izole bir test sayfası üzerinde çalıştırıldı. Gerçek alan adı/hosting, farklı telefon modelleri ve gerçek WhatsApp sipariş teslimatı üzerinde canlı kabul testi yapılmış değildir.
