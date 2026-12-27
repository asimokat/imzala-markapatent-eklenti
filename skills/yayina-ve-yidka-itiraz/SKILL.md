---
name: yayina-ve-yidka-itiraz
description: "Marka, tasarım, patent ve coğrafi işarette TÜRKPATENT yayımına ya da tescile itiraz, itiraza karşı görüş, YİDK (Yeniden İnceleme ve Değerlendirme Kurulu) karara itiraz ve FSHHM'de YİDK kararının iptali ile hükümsüzlük davası dilekçesi yazarken uygulanır. 'Bu markaya itiraz edelim', 'ret kararına itiraz dilekçesi', 'patente itiraz' dendiğinde çalışır; her tür için hazır iskelet, süre ve gerekçe tablosu içerir."
---

# Yayına İtiraz, YİDK İtirazı ve FSHHM Dava Dilekçesi Yazımı

Bu skill; TÜRKPATENT Markalar, Tasarımlar ve Patent Dairesi Başkanlığına sunulan **yayına itiraz**, **YİDK nezdinde karara itiraz** ve Fikrî ve Sınaî Haklar Hukuk Mahkemesi'nde (**FSHHM**) açılan **YİDK kararının iptali ve hükümsüzlük** dilekçelerinde uygulanır.

**Önce bağlantıyı sına.** Konuşmadaki ilk işte `abonelik_karti` aracını bir kez çağır. Araçlar görünmüyorsa ya da giriş isteniyorsa kullanıcıdan imzala hesabıyla giriş yapmasını iste; bağlantı kurulana kadar ezberden tarih, süre, madde ya da karar künyesi yazma. İlk taslaktan önce `hukuk_rehberi` aracını `konu` alanına `dilekce` ile bir kez çağır.

## 1. Bülten Künyesi ve Süre Denetimi (Zorunlu İlk Adım)

İtiraz dilekçesine başlamadan önce bülten numarasını `turkpatent_bulten_ara` ile sorgula:
- Bültenin **resmî yayım tarihini** (`GG/AA/YYYY`),
- 6769 sayılı SMK uyarınca **itirazın son gününü** (tatil kaydırması dahil) doğrula ve dilekçenin "Süresinde İtiraz" bölümüne bülten sayısı ve yayım tarihiyle birlikte yaz.
- Bülten kaydındaki SMK madde numarasını dilekçeye aktarmadan önce `mevzuat_getir` ile kanun metninden teyit et; ikisi farklıysa kanun metnini esas al.
- Kayıt bir sicil işlemi ilanıysa (devir, yenileme, lisans ve benzeri) itiraz süresi yoktur. Patentte önce bültendeki ilan türünü oku; Avrupa patentinde itiraz Avrupa Patent Ofisine yapılır (`references/patent-itiraz-iskeleti.md`, 1. bölüm). Başvuru 10/01/2017'den önceye dayanıyorsa SMK Geçici madde 1'i `mevzuat_getir` ile oku ve hangi mevzuatın uygulandığını belirlemeden dilekçeyi yazma.

Karara itirazda ve davada süre bildirim tarihinden işler. `sure_hesapla` aracını `sure` alanına `2 ay` ve `usuli_rejim` alanına `idari` ile çağır; `hmk` rejimi adli tatilde süreyi uzatır, bu uzatma TÜRKPATENT itirazında ve YİDK kararının iptali davasında uygulanmaz.

**Kurumun elektronik tebligatı.** Tebligat, kişinin Kurumdaki elektronik posta kutusuna ilk girdiği tarihte, her hâlde belgenin kutuya konulduğu tarihi izleyen onuncu günün sonunda yapılmış sayılır (SMK madde 160/6). Elektronik tebligat (UETS) için geçerli beş günlük kural burada uygulanmaz; `teblig_turu` alanına `normal` yaz ve hesapladığın bildirim tarihini gir. İlk giriş tarihi bilinmiyorsa kullanıcıya sor; belirsiz kalırsa erken olan son günü göster ve belirsizliği yaz.

Dava dilekçesinde harcı ve vekâlet ücretini `hukuk_hesapla` (`harc`, `vekalet`) ile hesapla.

## 2. TÜRKPATENT Yayına İtiraz ve YİDK İtiraz Dilekçesi İskeleti

Hakkın türüne göre ilgili dosyayı aç; süre ve gerekçe tablosu, doldurulacak dilekçe iskeleti ve teslim kontrolü oradadır:

| Hak | Dosya |
|---|---|
| Marka: yayıma itiraz, karşı görüş, karara itiraz, iptal davası | `references/marka-itiraz-iskeleti.md` |
| Tasarım: tescile itiraz, ret kararına itiraz | `references/tasarim-itiraz-iskeleti.md` |
| Patent ve faydalı model: patentin verilmesi kararına itiraz, patent sahibinin cevabı | `references/patent-itiraz-iskeleti.md` |
| Coğrafi işaret ve geleneksel ürün adı | `references/cografi-isaret-itiraz-iskeleti.md` |

Marka itirazında aşağıdaki sıra izlenir:

1. **Başlık:** `TÜRK PATENT VE MARKA KURUMU MARKALAR DAİRESİ BAŞKANLIĞINA` (karara itirazda: `YENİDEN İNCELEME VE DEĞERLENDİRME DAİRESİ BAŞKANLIĞINA`; Kurul bu dairenin bünyesindedir, SMK madde 2/1-f).
2. **Dosya Künyesi:**
   - İtiraz Edilen Başvuru No, Bülten Sayısı ve Yayım Tarihi, İtiraz Edilen Sınıflar
   - İtiraz Eden (Önceki Hak Sahibi) ve Vekili
   - Mesnet (Dayanak) Markaların Tescil Numaraları ve Sınıfları
3. **Hukuki Sebepler ve İnceleme Sırası (6769 sayılı SMK):**
   - **SMK madde 6/1 (İltibas / Karıştırılma İhtimali):**
     - *İşaretlerin Benzerliği:* Görsel, işitsel (fonetik) ve anlamsal (kavramsal) benzerliği ayrı alt başlıklarda karşılaştır; genel izlenim ve ayırt edici (baskın) unsuru ortaya koy.
     - *Mal ve Hizmetlerin Aynı veya Benzer Türde Olması:* Nice sınıflarını ve alt gruplarını somut olarak eşleştir (dağıtım kanalları, hedef tüketici kitlesi, ikame ve tamamlayıcı nitelik).
     - *İlişkilendirilme İhtimali:* Başvurunun müvekkilin seri markalarından biri veya yeni bir ticari uzantısı sanılacağı riskini açıkla.
   - **SMK madde 6/3 (Tescilsiz Marka / Ticaret Unvanı / Önceki Kullanım):** Başvuru tarihinden önce Türkiye'de ciddi ve yoğun ticari kullanım ile ayırt edicilik kazanıldığını fatura, katalog, ticari kayıt ve tanıtım delilleriyle göster.
   - **SMK madde 6/4 ve 6/5 (Tanınmış Marka):** Paris Sözleşmesi 1. Mükerrer 6. madde ve SMK madde 6/5 kapsamında tanınmışlığın haksız avantaj sağlayacağı, itibara zarar vereceği veya ayırt edici karakteri zedeleyeceği (sulandırma) unsurlarını ayrı ayrı tartış.
   - **SMK madde 6/9 (Kötüniyet):** Başvuru sahibinin önceki markadan haberdar olduğunu, sektörel yakınlığı, ticari ilişkiyi veya sistematik taklit kastını somut olgularla ortaya koy.
4. **Ciddi Kullanım Def'i (SMK madde 19/2 ve madde 9) Uyarısı:**
   - İtiraz eden vekiliysen: Mesnet marka, itiraz edilen başvurunun başvuru veya rüçhan tarihinde en az 5 yıldır tescilliyse, karşı tarafın kullanım ispatı talebine karşı **o tarihten önceki 5 yıla** ait fatura, katalog ve ticari kullanım delillerinin hazır bulundurulması gerektiğini kullanıcıya hatırlat.
   - Başvuru sahibi (itiraza cevap veren) vekiliysen: İtiraz edenin mesnet markası itiraz edilen başvurunun başvuru veya rüçhan tarihinde Türkiye'de en az 5 yıldır tescilliyse, **SMK madde 19/2 uyarınca açıkça kullanım ispatı talebini** dilekçenin en başında ileri sür. Talep, itiraza karşı görüş için verilen bir aylık süre içinde, koşulsuz ve tescil numaraları sayılarak yapılır (Yönetmelik madde 29).
   - Beş yıl hesabı ve delil listesi için `mal-hizmet-ve-kullanim-defi` becerisine geç.

## 3. İçtihat Kullanımı ve Alıntı Kuralı

- Gerekçe paragrafı ile içtihat paragrafı ayrı durur. İçtihat cümlenin içine sıkıştırılmaz; hemen altında italik blok olarak verilir:
  > *Yargıtay 11. Hukuk Dairesi'nin GG/AA/YYYY tarihli ve YYYY/NNNN E., YYYY/NNNN K. sayılı kararı: "…kararın kendi metninden birebir alıntı…"*
- `karar_getir` ile okunmamış ve `kunye_dogrula` ile doğrulanmamış hiçbir karar dilekçeye yazılmaz; tırnak içi alıntılar `alinti_dogrula` ve tamamlanan taslak `metinden_atif_denetle` ile denetlenir.
- **Sohbet ile resmî dilekçe ayrımı:** Kullanıcıya sohbette veya araştırma raporunda açıklama yaparken kullanılan kararları **imzala Türk İçtihat Arşivi'nden derlenen karar** etiketiyle (sunucunun döndürdüğü doğrulama kaydı ve resmî kaynak bilgisiyle birlikte) göster; ancak TÜRKPATENT'e veya FSHHM'ye sunulacak resmî dilekçe ve UDF metnine ASLA `imzala` adı, dış kaynak kaydı ya da belge kimliği (`documentId`) yazma.
- FSHHM dava dilekçeleri (YİDK kararının iptali, hükümsüzlük, tecavüzün ref'i) UYAP'a sunulacağından UDF biçiminde de hazırlanabilir.

## Zorunlu Sohbet Çıktı Şablonu (Atlanamaz)

> **imzala Türk İçtihat ve TÜRKPATENT Bülten Arşivi** · Doğrulanmış Sınai Mülkiyet Çalışması *(Vekil/Avukat incelemesi için taslaktır)*
> **Çalışan imzala Aletleri:** [`turkpatent_bulten_ara` · `kunye_dogrula` · `mevzuat_getir`]

### 1. Bülten Süresi, Sınıf ve Emsal Tablosu (`imzala`)

| Başlık | Bülten / Karar / Sınıf | Sonuç veya İtiraz Son Günü | imzala Doğrulama Kaynağı |
|---|---|---|---|
| [...] | [...] | **[GG/AA/YYYY / Değer]** `[imzala Bülten / İçtihat Arşivi]` | [`turkpatent_bulten_ara` / `kunye_dogrula`] |

### 2. Doğrulanmış Dayanaklar ve Resmî Dilekçe / Analiz Metni
*(Not: TÜRKPATENT veya FSHHM'ye sunulacak resmî dilekçe kutusuna hiçbir dış adres kaydı, belge kimliği ve `imzala` adı yazılmaz.)*

> [Temiz resmî itiraz / dava metni veya detaylı iltibas incelemesi...]

---
*Kaynak ve Doğrulama: **imzala Türk İçtihat ve TÜRKPATENT Bülten Arşivi***
