[English](FAQ)

### MetaLens dosyalarımı bir yere yüklüyor mu?
Hayır. Tüm ayrıştırma tarayıcının içinde yapılır. Tek ağ isteği, incelediğin dosyanın zaten bulunduğu siteden indirilmesidir. Görüntüleyiciye bıraktığın dosyalar bilgisayarından çıkmaz.

### Instagram / X / WhatsApp'tan aldığım fotoğrafta neden konum yok?
Bu platformlar yüklenen resimlerin EXIF bilgisini siler; okunacak bir şey kalmaz. Bu bir hata değil, beklenen durumdur. Orijinal dosyalar (e-posta ekleri, bulut sürücüler, kişisel siteler, PDF ve Office belgeleri) çoğunlukla metadata'larını korur.

### Bir sekmede panel görünmüyor.
Panel yalnızca sekme doğrudan bir dosya gösterdiğinde (resim, PDF, video veya ses adresi) açılır; normal web sayfalarında açılmaz. Normal sayfalar için açılır penceredeki sayfa taramasını kullan. Açılır pencerede "Otomatik panel"in açık olduğunu da kontrol et.

### Bir site "HTTP 403" veriyor.
Bazı siteler kendi sayfalarından gelmeyen indirmeleri engeller. MetaLens kaynak sayfayı Referer olarak ekleyip arka planda bir kez daha dener. O da başarısız olursa dosyayı kaydedip görüntüleyiciye bırak.

### Bu PDF / Office dosyası neden okunamıyor?
Açmak için parola isteyen PDF'ler ve parolalı Office dosyaları şifrelidir; MetaLens yalnızca şifreleme bilgilerini gösterir. Parolasız açılan ama yazdırma veya kopyalamayı kısıtlayan PDF'lerin şifresi çözülür ve tamamen analiz edilir.

### Hangi dosyalar temizlenebilir?
JPEG, PNG, WebP, GIF, SVG, PDF, DOCX/XLSX/PPTX, ODT/ODS/ODP, MP4/MOV/M4A, HEIC/AVIF, MP3, FLAC ve WAV. Şifreli PDF, MKV, OGG, AVI ve eski DOC/XLS/PPT dosyaları analiz edilir ama temizlenmez. Sonuç, geride kalanları her zaman listeler.

### Temizlenen PDF tamamen temiz mi?
Belge bilgisi ve XMP metadata'sı silinir. PDF'in içine yerleştirilmiş resimler kendi EXIF'lerini taşıyabilir, düzenlenmiş bir PDF'in eski revizyonları dosyada kalabilir; ikisi de sonuçta belirtilir. En güvenlisi, paylaşmadan önce PDF'i yeni bir PDF olarak yazdırmaktır.

### Dosya ne kadar büyük olabilir?
512 MB'a kadar. Sunucu HTTP Range destekliyorsa büyük PDF, video ve fotoğraflarda yalnızca metadata içeren bölümler indirilir.

---

Geri: [Ana sayfa](Home) · [Özellik Turu](Özellik-Turu)
