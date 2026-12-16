---
name: mal-hizmet-ve-kullanim-defi
description: "Marka başvurusu ve sınırlandırmalarda WIPO MGS kabul gören Türkçe Nice mal ve hizmet listesini hazırlar; 6769 s. SMK m.9 ve m.19/2 kapsamında 5 yıllık ciddi kullanım ispatı def'i ve delil değerlendirmesini imzala arşiviyle yürütür."
argument-hint: "[sektör/ürün açıklaması veya mesnet marka tescil tarihi]"
---

# imzala WIPO MGS Mal/Hizmet Listesi ve SMK m. 19/2 Ciddi Kullanım Def'i

1. **Resmî Mal ve Hizmet Türkçesi (`mal_hizmet_turkcesi`):** Marka tescil başvurusu veya yayına itiraz uzlaşmasında mal/hizmet ifadelerini serbestçe tercüme etme; `mal_hizmet_turkcesi` aletiyle WIPO MGS ve TÜRKPATENT uyumlu Türkçe terimleri ve Nice sınıflarını getir.
2. **SMK m. 9 ve m. 19/2 Ciddi Kullanım Def'i (`mevzuat_getir`, `sure_hesapla`, `turkpatent_bulten_ara`, `kunye_dogrula`):**
   - İtiraz edilen başvurunun başvuru veya rüçhan tarihinde mesnet markanın Türkiye'de en az **5 yıldır** tescilli olup olmadığını hesapla; Yargıtay 11. HD'nin fatura, katalog, gümrük ve reklam delillerinde "ciddi kullanım" ölçütünü `ictihat_ara` + `karar_getir` + `kunye_dogrula` ile doğrula (görsel **imzala** kartı açılması için `kunye_dogrula`, `turkpatent_bulten_ara` veya `madde_haritasi` `"smk 19"` çağır).

## Zorunlu Sohbet Çıktı Şablonu (Atlanamaz)

```markdown
> **imzala Türk İçtihat ve TÜRKPATENT Bülten Arşivi** · Mal/Hizmet Listesi ve Ciddi Kullanım İncelemesi *(Vekil/Avukat incelemesi için taslaktır)*
> **Çalışan imzala Aletleri:** [`mal_hizmet_turkcesi` · `mevzuat_getir` · `kunye_dogrula` / `madde_haritasi`]

### 1. Nice Sınıfı ve WIPO MGS Uyumlu Terim / Kullanım Tablosu (`imzala`)

| Nice Sınıfı / Başlık | Kabul Gören Terim veya 5 Yıllık Dönem | Durum | imzala Doğrulama Kaynağı |
|---|---|---|---|
| [...] | [...] | **[Uygun / Kullanım Def'i Açık]** `[imzala Arşivi]` | `mal_hizmet_turkcesi` / `SMK m. 19/2` |

### 2. Başvuruya / Dilekçeye Kopyalanabilir Temiz Mal-Hizmet Listesi veya Def'i Paragrafı *(Markasız)*
> [Temiz metin...]

---
*Kaynak ve Doğrulama: **imzala Türk İçtihat ve TÜRKPATENT Bülten Arşivi***
```
