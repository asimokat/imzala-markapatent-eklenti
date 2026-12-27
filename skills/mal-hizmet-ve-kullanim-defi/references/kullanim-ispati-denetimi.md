# Kullanım İspatı: Beş Yıl Hesabı, Delil Listesi ve Kısmi Kullanım

Madde numaralarını ve süreleri teslimden önce `mevzuat_getir` ile bir kez daha oku (6769 sayılı SMK madde 9, 19, 25, 26, 29 ve Yönetmelik madde 29, 30).

## 1. Hangi beş yıl

Beş yılın hangi tarihten geriye sayıldığı, uyuşmazlığın bulunduğu yere göre değişir. Önce doğru satırı seç.

| Uyuşmazlık | Ön şart | Kullanımın aranacağı beş yıl | Dayanak |
|---|---|---|---|
| Yayıma itirazda kullanım ispatı | Dayanak marka, itiraz edilen başvurunun başvuru veya rüçhan tarihinde Türkiye'de en az 5 yıldır tescilli | O başvuru veya rüçhan tarihinden **önceki** 5 yıl | SMK madde 19/2 |
| Hükümsüzlük davasında def'i | Dava madde 6/1'e dayanıyor | **Dava tarihinden** önceki 5 yıl | SMK madde 25/7 |
| Hükümsüzlük davasında ek ispat | Davacının markası, hükümsüzlüğü istenen markanın başvuru veya rüçhan tarihinde de en az 5 yıldır tescilli | Ayrıca o başvuru veya rüçhan tarihinden önceki 5 yıl | SMK madde 25/7 |
| Tecavüz davasında def'i | Davacı markasına dayanıyor | **Dava tarihinden** önceki 5 yıl | SMK madde 29/2 |
| Kurumdan iptal talebi | Tescilden itibaren 5 yıl içinde ciddi kullanım yok ya da kullanıma 5 yıl kesintisiz ara verilmiş | Kesintisiz 5 yıl | SMK madde 9/1 ve 26/1-a |

"Bugünden geriye son beş yıl" hesabı bu tablodaki hiçbir satırın karşılığı değildir.

**İptal talebinde son üç ay.** Beş yıl dolduktan sonra ama talepten önce başlayan ciddi kullanım talebi düşürür. Talep beklenerek yapılan ve talepten önceki üç ay içinde kalan kullanım ise dikkate alınmaz (SMK madde 26/4).

## 2. Hesap adımları

1. Dayanak markanın **tescil** tarihini `turkpatent_bulten_ara` (`basvuruNo` süzgeci) ya da kullanıcının sicil belgesinden al. Başvuru tarihini tescil tarihi yerine kullanma. Tescil tarihi bulunamıyorsa kullanıcıdan sicil suretini iste.
2. İtiraz edilen başvurunun başvuru tarihini, varsa rüçhan tarihini yaz.
3. Beş yılın dolduğu günü `sure_hesapla` ile bul: `teblig_tarihi` alanına tescil tarihini, `sure` alanına `5 yıl`, `usuli_rejim` alanına `idari` yaz. Araç tatil gününü ileri kaydırabilir; burada bir işlem süresi değil dönem hesabı yapıldığı için kaydırılmamış günü esas al.
4. Çıkan gün, itiraz edilen başvurunun başvuru veya rüçhan tarihinden önceyse kullanım ispatı istenebilir.
5. Kullanım dönemini başlangıç ve bitiş tarihiyle yaz: başvuru veya rüçhan tarihinden geriye beş yıl.

**Örnek (uydurma veri).** Dayanak marka 12/03/2018'de tescil edilmiş, itiraz edilen başvuru 20/05/2024'te yapılmış, rüçhan yok. Beş yıl 12/03/2023'te dolmuştur; bu tarih başvurudan önce olduğundan kullanım ispatı istenebilir. Aranacak dönem 20/05/2019 ile 20/05/2024 arasıdır. 2025 tarihli bir fatura bu dönemi kanıtlamaz.

## 3. Delil kontrol listesi

Yönetmelik madde 30 delilin kullanımın **niteliğini, yerini, zamanını, kapsamını ve markanın kullanım şeklini** göstermesini ister. Her delili bu tabloyla denetle.

| Delil | Tarih dönem içinde mi | Türkiye'de kullanım mı | Marka görünüyor mu | Hangi mal veya hizmet | Miktar ya da ciro | Eksik |
|---|---|---|---|---|---|---|
| Fatura | [...] | [...] | [Fatura üzerinde ya da ürün koduyla katalogdan] | [...] | [...] | [...] |
| Katalog, fiyat listesi | [Basım tarihi] | [Dağıtım yeri] | [...] | [...] | [Dağıtım adedi] | [...] |
| Ambalaj, etiket, fotoğraf | [Tarih nasıl kanıtlanıyor] | [...] | [...] | [...] | [...] | [...] |
| Gümrük beyannamesi | [...] | [İthalat ya da ihracat] | [...] | [...] | [...] | [...] |
| Reklam, ilan, fuar | [...] | [...] | [...] | [...] | [Harcama, erişim] | [...] |
| Çevrim içi satış kaydı | [Arşiv tarihi] | [Türkçe satış sayfası, Türkiye'ye teslimat] | [...] | [...] | [Sipariş sayısı] | [...] |

- Fatura ürün koduyla kesilmişse kodu markaya bağlayan kataloğu yanına koy.
- Belgede markanın geçtiği yeri işaretle ve her belgenin hangi olguyu kanıtladığını gösteren ayrıntılı bir delil listesi hazırla (Yönetmelik madde 30/2 ve 30/3).
- Kurumun verdiği bir aylık süre geçtikten sonra sunulan delil dikkate alınmaz (Yönetmelik madde 30/4). Delil daha itiraz formuyla birlikte de sunulabilir (Yönetmelik madde 29/6).
- Yabancı dildeki belgenin yeminli tercüman onaylı Türkçe tercümesini baştan ekle; Kurum isterse verdiği sürede sunulmayan tercümenin belgesi dikkate alınmaz (Yönetmelik madde 30/4).

**Kullanım sayılan hâller (SMK madde 9/2 ve 9/3):** markanın ayırt edici karakteri değişmeden farklı unsurlarla kullanılması, markanın yalnız ihracat amacıyla mal veya ambalajda kullanılması, marka sahibinin izniyle üçüncü kişinin kullanması. İzinli kullanımda lisans ya da distribütörlük belgesini ekle.

**Haklı sebep.** Kullanılmamaya haklı sebep gösteriliyorsa sebebi, süresini ve belgesini ayrı başlıkta yaz; ölçütü güncel Yargıtay 11. Hukuk Dairesi kararından `karar_getir` ile oku.

## 4. Kısmi kullanım tablosu

Kullanım, tescil kapsamındaki mal ve hizmetlerin yalnız bir kısmı için ispatlanırsa itiraz yalnız o kısım esas alınarak incelenir (SMK madde 19/2). Sonucu sınıf sınıf değil **mal ve hizmet düzeyinde** çıkar.

| Sınıf | Tescildeki mal veya hizmet | Dönem içinde delil | Sonuç (ispatlı, ispatsız, haklı sebep) | İtirazda dayanılabilir mi |
|---|---|---|---|---|
| [...] | [...] | [EK no] | [...] | [Evet / Hayır] |

Bir maldaki kullanımın aynı sınıftaki diğer mallara etkisini genelleme; tartışmalıysa güncel kararı bul ve iki sonucu da kullanıcıya göster.

## 5. Kullanım ispatı talebi paragrafı (başvuru sahibi için)

> 6769 sayılı SMK madde 19/2 uyarınca itiraz sahibinin, itiraza dayanak gösterdiği [tescil no] sayılı markayı, başvurumuzun [başvuru / rüçhan] tarihi olan [GG/AA/YYYY] tarihinden önceki beş yıllık süre içinde, itiraza dayanak gösterdiği mal ve hizmetler bakımından Türkiye'de ciddi biçimde kullandığını ispatlamasını talep ediyoruz.

Talep açık, net ve koşulsuz olmalı, tescil numaralarını saymalı ve itiraza karşı görüş için verilen süre içinde yapılmalıdır (Yönetmelik madde 29/1 ve 29/2).

## 6. Delil sunma paragrafı (itiraz sahibi için)

> İtirazımıza dayanak [tescil no] sayılı marka, [GG/AA/YYYY] ile [GG/AA/YYYY] arasındaki dönemde [mal ve hizmetler] bakımından Türkiye'de kullanılmıştır. Kullanımın yeri, zamanı, kapsamı ve şekli ekteki delil listesinde her belge için ayrı ayrı gösterilmiştir (EK-1).
