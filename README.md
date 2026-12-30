# imzala Marka, Patent ve Türk İçtihat Arşivi

**GÜNLÜK GÜNCELLENİR, HEP TAZE.** Marka ve patent vekilleri ile fikrî ve sınaî haklar avukatları için **TÜRKPATENT Resmî Bültenleri** (Marka, Tasarım, Patent ve Faydalı Model, Coğrafi İşaret, İlanen Tebligat), WIPO MGS Türkçe mal ve hizmet karşılıkları ve **11,7 milyonluk Türk yargı arşivi** (Yargıtay 11. Hukuk Dairesi, Hukuk Genel Kurulu, Bölge Adliye Mahkemeleri FSHHD ve Fikrî ve Sınaî Haklar Hukuk ve Ceza Mahkemeleri) özeti.

## Kapsam

1. **TÜRKPATENT Resmî Bülten Takvimi ve 6769 Sayılı SMK İtiraz Süresi Hesabı (`turkpatent_bulten_ara`, `veri_getir`):**
   - Resmî bültenlerin yayım tarihini ve 6769 sayılı Sınai Mülkiyet Kanunu'na göre kesin yayına itiraz son gününü (hafta sonu ve resmî tatil kaydırmalarıyla birlikte; idari süreler adli tatile tabi değildir) verir:
     - **Resmî Marka Bülteni:** SMK madde 18/1 uyarınca yayım tarihinden itibaren **2 ay**
     - **Resmî Tasarım Bülteni:** SMK madde 67/2 uyarınca yayım tarihinden itibaren **3 ay**
     - **Resmî Coğrafi İşaret ve Geleneksel Ürün Adı Bülteni:** SMK madde 40/2 uyarınca yayım tarihinden itibaren **3 ay**
     - **Resmî Patent ve Faydalı Model Bülteni:** SMK madde 99/1 uyarınca patentin verilmesi kararının yayımından **6 ay** (faydalı modelde ve önceki mevzuata göre verilmiş patentte bu itiraz yoktur, SMK madde 143/11 ve Geçici madde 1/4). Avrupa patentinin Türkçe çevirisinin ilanı bu süreyi başlatmaz; itiraz Avrupa Patent Ofisine 9 ay içinde yapılır (Avrupa Patent Sözleşmesi madde 99/1). İnceleme talebinin son günü bültenden hesaplanmaz: araştırma raporunun başvuru sahibine bildirildiği tarihten **3 ay** (SMK madde 98/1)
     - **Resmî İlanen Tebligat Bülteni:** SMK madde 160/7 uyarınca Bültenin yayımından **7 gün sonra** tebliğ edilmiş sayılır
2. **Portföy Bülten Çarpıştırması, Tam Metin Araması ve WIPO MGS Terimleri (`turkpatent_bulten_tarama`, `turkpatent_bulten_ara`, `mal_hizmet_turkcesi`):**
   - Müvekkil marka listesini veya sicilde kayıtlı sahip/vekil portföyünü yeni yayımlanan Marka, Coğrafi İşaret ve Tasarım bültenleriyle 6 kriterde (yazılış, görsel ikiz harf, fonetik okunuş, baskın unsur, yabancı dil anlamdaşlığı, Nice/Locarno sınıf geçişkenliği) topluca karşılaştırır, beş yıllık ciddi kullanım def'i ve sicil uyarılarını işaretler.
   - Coğrafi İşaret ve İlanen Tebligat bültenlerinin tamamında ve indekslenen Marka, Tasarım ve Patent bültenlerinde başvuru numarası, ibare, vekil veya başvuru sahibi araması yapar; Nice sınıflarında kabul gören Türkçe mal ve hizmet ifadelerini getirir.
3. **Sınai Mülkiyet İçtihat Arşivi (`ictihat_ara`, `ictihat_semantik`, `karar_getir`, `kunye_dogrula`, `alinti_dogrula`, `metinden_atif_denetle`):**
   - Yargıtay 11. Hukuk Dairesi, HGK, BAM ve FSHHM kararlarında iltibas (SMK madde 6/1), tanınmış marka (SMK madde 6/4-5), kötüniyet (SMK madde 6/9), ciddi kullanım def'i (SMK madde 9 ve madde 19/2), YİDK kararının iptali, hükümsüzlük (SMK madde 25), tecavüz ve tazminat (SMK madde 149-151) emsallerini bulur ve her künyeyi doğrular.
4. **İtiraz ve Dava Metinleri (`mevzuat_getir`, `sure_hesapla`, `hukuk_hesapla`, `hukuk_rehberi`):**
   - Marka, tasarım, patent ve coğrafi işaret için ayrı itiraz iskeletleri; her birinde süre tablosu, kanunda sayılan gerekçeler, karşılaştırma tablosu ve teslim kontrolü bulunur.

## Beceriler

- `marka-patent-arastirma`: TÜRKPATENT bülten takvimi, 6769 sayılı SMK süre hesabı ve Yargıtay 11. Hukuk Dairesi, HGK ve FSHHM içtihat araştırması yöntemi.
- `mal-hizmet-ve-kullanim-defi`: WIPO MGS uyumlu Türkçe Nice mal ve hizmet listesi hazırlığı ile SMK madde 9 ve madde 19/2 ciddi kullanım def'i denetimi: beş yıl hesabı, delil kontrol listesi ve mal/hizmet düzeyinde kısmi kullanım tablosu.
- `yayina-ve-yidka-itiraz`: TÜRKPATENT nezdinde marka, tasarım, patent ve coğrafi işaret itirazı, itiraza karşı görüş, YİDK (Yeniden İnceleme ve Değerlendirme Kurulu) itirazı ve FSHHM'de YİDK kararının iptali ve hükümsüzlük davası dilekçesi yazım kuralları.

## Veri Güvenliği ve Gizlilik

- Uzak imzala MCP sunucusu üzerinden çalışır; yerel sunucu ve çalıştırılabilir program içermez, yalnız Markdown ve JSON dosyalarından oluşur. Her kullanıcı kendi imzala hesabıyla çalışır.
- Arama ve okuma aletleri arşive veri yazmaz; arama sorgularının metni sunucuda saklanmaz.
- Privacy policy / gizlilik bildirimi: [Privacy policy](https://imzala.net/api-gizlilik)

## Lisans

MIT, bkz. [LICENSE](LICENSE).
