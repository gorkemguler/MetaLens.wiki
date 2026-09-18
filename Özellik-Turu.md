[English](Feature-Tour)

## 1. Her resim, PDF ve video sekmesinde canlı panel

![Canlı panel](images/tr-1-live-panel.png)

Bir sekme doğrudan resim, PDF, video veya ses dosyası gösterdiğinde MetaLens sağ üst köşeye küçük bir şerit ekler: dosya türü, uyarı sayısı ve en önemli bilgiler (GPS koordinatları, kamera, çekim tarihi, dosyayı üreten yazılım). Şeride tıklayınca tüm rapor açılır; <kbd>Esc</kbd> kapatır.

- Araç çubuğundaki rozet dosya türünü gösterir. Kırmızı veya turuncu zeminde `!` hassas bir şey bulunduğu anlamına gelir.
- Panel Chrome'un kendi PDF görüntüleyicisinde de çalışır.
- GPS koordinatları doğrudan OpenStreetMap ve Google Maps'e bağlanır.
- Herhangi bir satıra tıklayınca değer kopyalanır; arama kutusuyla alanlar süzülebilir (`gps`, `author`, `software`…).
- Otomatik panel açılır pencereden ("Otomatik panel") kapatılabilir.

## 2. Sayfadaki bütün dosyaları tek seferde tarayın

![Sayfa taraması](images/tr-2-page-scan.png)

Normal bir web sayfasında MetaLens açılır penceresini aç ve **Sayfadaki resim, belge ve medyaları tara**'yı seç. Sayfadaki her resim, bağlantılı belge ve medya dosyası analiz edilir ve en riskliden başlayarak listelenir.

- Özet satırı GPS, kişi adı ve aktif içerik (JavaScript, makro, betik) bulunan dosyaları sayar.
- **Yalnızca bulgular** dikkat çekici bir şey olmayan dosyaları gizler.
- **CSV** tüm listeyi rapor veya tablo için dışa aktarır.
- Bir öğeye tıklayınca tam görüntüleyicide açılır.
- Büyük dosyalar HTTP Range ile kısmen okunur; video içeren sayfalar da hızlı taranır.

## 3. Metadata'yı temizleyin, temiz kopyayı indirin

![Temizle ve indir](images/tr-3-clean.png)

Görüntüleyicideki **Temizle ve indir** metadata'yı siler ve yeni bir kopya indirir (`ad-temiz.uzantı`). Sonuç kutusu nelerin silindiğini kalem kalem gösterir; temiz dosya yeniden analiz edildiği için nelerin kaldığı da görülür.

- Resim, ses ve SVG dosyaları metadata blokları olmadan yeniden kurulur; piksel ve sese dokunulmaz. JPEG yönlendirmesi korunur.
- PDF, MP4/MOV ve HEIC/AVIF dosyalarında veri yerinde silinir; dosya çalışmaya ve aynı boyutta kalmaya devam eder.
- Office belgelerinin özellikleri silinir, yorum ve değişiklik yazarları anonimleştirilir, içindeki resimler de temizlenir.
- Diğer resim biçimleri için **Yeniden kodla → PNG/JPEG** pikselleri yeniden çizer.
- Kaldırılamayanlar (ör. VBA projesi) ayrıca listelenir.

## 4. Office belgelerindeki gizli izler

![Office belgeleri](images/tr-4-office.png)

DOCX, XLSX, PPTX ve OpenDocument dosyaları bir yazar adından çok daha fazlasını taşır. MetaLens dosyayı kimin oluşturduğunu ve en son kimin düzenlediğini, şirketi, toplam düzenleme süresini, yorum ve izlenen değişiklik yazarlarını, kullanıcı kimliklerini, gizli sayfaları ve bir Excel dosyasının ilk nereye kaydedildiğini gösterir.

- **Uzak şablon enjeksiyonu**: şablonunu bir web adresinden yükleyen belge kırmızıyla işaretlenir.
- **UNC / NTLM sızıntısı**: `\\sunucu\paylaşım` yollarına verilen bağlantılar Windows kimlik bilgilerini ve kullanıcı adlarını sızdırabilir.
- Makrolar, ActiveX denetimleri ve gömülü OLE nesneleri işaretlenir.
- Belgenin içindeki resimler de analiz edilir; rapora konmuş bir fotoğrafın GPS konumu gözden kaçmaz.
- Eski DOC/XLS/PPT dosyaları ve Outlook `.msg` e-postaları da desteklenir.

## 5. Videoların içindeki konum verisi

![Video konumu](images/tr-5-video-location.png)

Telefonlar çekim konumunu yalnızca fotoğraflara değil videolara da yazar. MetaLens MP4, MOV ve M4A dosyalarındaki ISO 6709 konumunu, cihaz marka ve modelini, yazılım sürümünü, oluşturma zamanını ve izleri okur.

- Video sekmelerinde, video bağlantılarında sağ tıkla ve görüntüleyiciye bırakılan yerel dosyalarda çalışır.
- Büyük videolarda yalnızca metadata kutusu indirilir (100 MB'lık dosyadan yaklaşık 1 KB).
- **Temizle ve indir** video akışına dokunmadan konumu, cihaz anahtarlarını ve oluşturma zamanını siler.

---

Sonraki: [Kurulum](Kurulum) · [SSS](SSS)
