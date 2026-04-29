# kisiseltufe.com — Hesaplayıcı Teknik Spesifikasyonu

*Versiyon: 0.6 — Nisan 2026*

---

## 1. Proje Bağlamı

kisiseltufe.com, hanehalkının kendi harcama dağılımını girerek kişiselleştirilmiş enflasyon oranını hesaplayabildiği bir web aracıdır. MVP kapsamında yalnızca TÜİK kullanılır. İTO (İstanbul'a özgü) sonraki aşamaya bırakıldı — bölge seçimi Türkiye geneli üzerine kurulu MVP tasarımıyla çelişmektedir.

WebTÜFE kapsam dışı bırakıldı — yıllık değişim oranları ürün grubu bazında yayımlanmadığından hesaplayıcı metodolojisiyle uyumsuz.

MVP kapsamında yalnızca yıllık değişim oranları kullanılır. Aylık değişim iktisadi okuryazarlığı düşük kullanıcı için anlamlı bir referans noktası oluşturmadığından ilk aşamada kapsam dışıdır.

**Akademik bağlam:** Ceteris Research — Türkiye'de hanehalkı enflasyon beklentileri ve iktisadi okuryazarlık araştırma programı.

**Metodolojik referans:** ONS (UK) Personal Inflation Calculator ile aynı temel mantığı paylaşır: kullanıcının harcama dağılımı kişisel ağırlık olarak kullanılır, resmi fiyat endeksleri bu ağırlıklara uygulanır. ONS'tan farkı: (a) ONS gelir dilimi bazında ortalama harcamayı imputation için kullanırken bu araç bölge × gelir dilimi matrisini kullanır; (b) ONS Living Costs and Food Survey verisine dayanırken bu araç TÜİK Hanehalkı Tüketim Harcaması Anketi (HBA) 2024 bölgesel verisine dayanır — Türkiye'ye özgü daha güçlü bir pozisyon.

**Phase 2 RCT mekanizması:** Araç D'Acunto et al. (2021) referans çerçevesi müdahalesi olarak kullanılacaktır. Mekanizma: kullanıcı kendi harcama sepetini girer → kişisel TÜFE hesaplanır → algılanan enflasyon ile hesaplanan enflasyon arasındaki fark referans çerçevesi etkisini ölçer. Bu tasarım, anket katılımcısının "kaç yaşandı?" sorusuna vereceği cevabın kendi harcama yapısıyla ne ölçüde örtüştüğünü deneysel olarak test etmeye olanak tanır.

---

## 2. Kullanıcı Arayüzü — Giriş Mantığı

### 2.1 Giriş Tipi

Kullanıcı iki moddan birini seçer:

- **Yüzde modu:** Her kategori için harcama payını % olarak girer (toplam 100 olması şart değil — sistem normalize eder)
- **TL modu:** Her kategori için aylık TL harcama miktarını girer (sistem otomatik yüzdeye çevirir)

İki mod arasında toggle butonu bulunur. Girişler sıfırlanmaz, mod değişince mevcut değerler korunur.

### 2.2 Normalizasyon Kuralı

```
w_i = girilen_i / Σ(girilen_j)   for all j
```

Toplam 100'ü geçse de geçmese de normalize edilir. Sıfır giriş o kategoriyi dışlar.

### 2.3 Veri Kaynağı Seçimi

MVP'de veri kaynağı seçimi yoktur. Kaynak: **TÜİK** (Mart 2026). İTO toggle'ı sonraki aşamaya bırakıldı.

### 2.4 Bölge ve Gelir Dilimi Seçimi (İmputation Girdisi)

Kullanıcı boş bıraktığı kategoriler için imputation uygulanır. İmputation'ın hanehalkına özgü olabilmesi için iki ek girdi alınır:

**Bölge seçimi:** 12 İBBS-1 bölgesinden biri (dropdown). Kullanıcıya "İliniz hangi bölgede?" şeklinde sorulur.

| Kod | Bölge |
|---|---|
| TR1 | İstanbul |
| TR2 | Batı Marmara |
| TR3 | Ege |
| TR4 | Doğu Marmara |
| TR5 | Batı Anadolu |
| TR6 | Akdeniz |
| TR7 | Orta Anadolu |
| TR8 | Batı Karadeniz |
| TR9 | Doğu Karadeniz |
| TRA | Kuzeydoğu Anadolu |
| TRB | Ortadoğu Anadolu |
| TRC | Güneydoğu Anadolu |

**Gelir dilimi seçimi:** Kullanıcıya "Aylık hanehalkı net geliriniz aşağıdakilerden hangisine yakın?" sorusu sorulur. Beş bracket sunulur; bunlar HGYKA 2022 lognormal eşiklerinin TÜFE (×5.56) ile 2026 Mart'a endekslenmesiyle türetilmiştir (bkz. §10).

| Dilim | Aylık HH geliri (yaklaşık, 2026 Mar) |
|---|---|
| 1. %20 | 45.000 TL ve altı |
| 2. %20 | 45.000 – 71.000 TL |
| 3. %20 | 71.000 – 105.000 TL |
| 4. %20 | 105.000 – 164.000 TL |
| 5. %20 | 164.000 TL ve üzeri |

Bölge "Türkiye Geneli" seçilirse veya hiç seçilmezse: imputation için HBA bölgesel matrisi yerine **TÜİK resmi sepet ağırlıkları** (§4.1) kullanılır. Bu ağırlıklar zaten ulusal ortalamayı temsil etmektedir.

Gelir dilimi seçilmezse: imputation uygulanmaz — boş kategoriler sıfır ağırlık alır, kalan kategoriler normalize edilir.

**Not — bracket güncelleme tarihi:** HGYKA 2025 anketi (2024 gelir referanslı), Aralık 2025. TÜFE kümülatifi ×2.080 (Oca 2024 → Mar 2026). Bkz. §10.

---

## 3. Kullanıcı Kategorileri (9 Grup)

| # | Kullanıcı Etiketi | Kullanıcıya Gösterilen Açıklama |
|---|---|---|
| 1 | Gıda ve İçecek | Market, manav, kasap, içecek |
| 2 | Konut ve Faturalar | Kira, elektrik, doğalgaz, su, mobilya |
| 3 | Ulaşım | Akaryakıt, toplu taşıma, araç bakımı |
| 4 | Giyim ve Ayakkabı | Giysi, ayakkabı, aksesuar |
| 5 | Sağlık | İlaç, doktor, hastane, diş |
| 6 | Kişisel Bakım | Kozmetik, bakım ürünleri, kuaför |
| 7 | Eğitim | Okul, kurs, dershane, kitap |
| 8 | Lokanta ve Otel | Restoran, kafe, otel, tatil |
| 9 | Diğer | Eğlence, elektronik, internet, sigorta, çeşitli |

---

## 4. Kaynak Eşleştirmesi ve Sepet Ağırlıkları

### 4.1 TÜİK

Veri dönemi: Mart 2026. Baz yıl: 2023=100.

| KişiselTÜFE Kategorisi | TÜİK Alt Grubu | Alt Grup Ağırlığı (%) | Göreli Pay | Yıllık Değişim (%) |
|---|---|---|---|---|
| **Gıda ve İçecek** | Gıda ve alkolsüz içecekler | 24.4444 | %89.9 | 32.36 |
| | Alkollü içecekler, tütün ve tütün ürünleri | 2.7549 | %10.1 | 29.59 |
| | *Kategori toplamı* | *27.1993* | — | — |
| **Konut ve Faturalar** | Konut, su, elektrik, gaz ve diğer yakıtlar | 11.4020 | %59.0 | 42.06 |
| | Mobilya, mefruşat ve ev bakım/onarımı | 7.9201 | %41.0 | 20.52 |
| | *Kategori toplamı* | *19.3221* | — | — |
| **Ulaşım** | Ulaştırma | 16.6169 | %100 | 34.35 |
| **Giyim ve Ayakkabı** | Giyim ve ayakkabı | 7.9038 | %100 | 7.20 |
| **Sağlık** | Sağlık | 2.7923 | %100 | 29.98 |
| **Kişisel Bakım** | Kişisel bakım, sosyal koruma ve çeşitli | 4.4935 | %100 | 25.61 |
| **Eğitim** | Eğitim hizmetleri | 2.0215 | %100 | 51.97 |
| **Lokanta ve Otel** | Lokantalar ve konaklama hizmetleri | 11.1349 | %100 | 31.66 |
| **Diğer** | Bilgi ve iletişim | 3.1035 | %36.4 | 24.12 |
| | Eğlence, dinlence, spor ve kültür | 4.3382 | %50.9 | 27.40 |
| | Sigorta ve finansal hizmetler | 1.0740 | %12.6 | 32.93 |
| | *Kategori toplamı* | *8.5157* | — | — |
| **GENEL TOPLAM** | | **100.00** | — | — |

### 4.2 İTO

Veri dönemi: Mart 2026. Kapsam: İstanbul.

| KişiselTÜFE Kategorisi | İTO Alt Grubu | Alt Grup Ağırlığı (%) | Göreli Pay | Yıllık Değişim (%) |
|---|---|---|---|---|
| **Gıda ve İçecek** | Gıda ve Alkolsüz İçecekler | 30.70 | %88.3 | 39.67 |
| | Alkollü İçecekler ve Tütün | 4.06 | %11.7 | 32.52 |
| | *Kategori toplamı* | *34.76* | — | — |
| **Konut ve Faturalar** | Konut | 19.46 | %70.8 | 44.54 |
| | Ev Eşyası | 8.01 | %29.2 | 30.01 |
| | *Kategori toplamı* | *27.47* | — | — |
| **Ulaşım** | Ulaştırma | 13.81 | %100 | 36.02 |
| **Giyim ve Ayakkabı** | Giyim ve Ayakkabı | 5.60 | %100 | 26.44 |
| **Sağlık** | Sağlık | 1.71 | %100 | 42.23 |
| **Kişisel Bakım** | — | — | — | — |
| **Eğitim** | Eğitim | 2.24 | %100 | 53.18 |
| **Lokanta ve Otel** | Lokanta ve Oteller | 2.06 | %100 | 34.12 |
| **Diğer** | Haberleşme | 4.44 | %35.9 | 26.54 |
| | Eğlence ve Kültür | 2.06 | %16.7 | 26.29 |
| | Çeşitli Mal ve Hizmetler | 5.85 | %47.4 | 35.09 |
| | *Kategori toplamı* | *12.35* | — | — |
| **GENEL TOPLAM** | | **100.00** | — | — |

**İTO'da Kişisel Bakım kuralı:** İTO sepetinde Kişisel Bakım ayrı grup olarak yer almaz. Kullanıcının Kişisel Bakım girdisi (`w_kisisel`) Diğer havuzuna eklenir:

```
w_diger_efektif = w_diger + w_kisisel
```

Bu birleşik ağırlık Diğer'in 3 alt grubuna Seçenek A oranlarıyla (%35.9 / %16.7 / %47.4) dağıtılır.

---

## 5. Hesaplama Motoru

### 5.1 Kişisel Enflasyon Formülü (Laspeyres)

```
KişiselTÜFE = Σ_i [ w_i × Σ_k (split_ik × π_k) ]
```

- `w_i` = kullanıcının i. kategoriye atadığı normalize edilmiş ağırlık
- `split_ik` = i. kategorinin k. alt gruba göreli payı (Seçenek A)
- `π_k` = k. alt grubun yıllık değişim oranı (seçilen kaynağa göre)

Tek alt gruplu kategorilerde `split_ik = 1`, formül `w_i × π_i`'ye indirger.

### 5.2 Adım Adım

1. Kullanıcı girdilerini normalize et → `w_i`
2. İTO seçiliyse: `w_diger = w_diger + w_kisisel`, `w_kisisel = 0`, yeniden normalize et
3. Her `w_i`'yi Seçenek A oranlarıyla alt gruplara dağıt → `w_ik`
4. Her alt grup: `w_ik × π_k`
5. Topla → KişiselTÜFE (%)

### 5.3 Bölgesel Kıyaslama Endeksi

Kullanıcı hem bölge hem gelir dilimi seçmişse, sonuç ekranında üçüncü bir enflasyon rakamı gösterilir: **bölge × gelir dilimi ortalaması**.

**Formül:** Aynı TÜİK fiyat değişimleri, HBA 2024 bölge × dilim ağırlıklarıyla uygulanır.

```
BölgeTÜFE = Σ_i [ hba[bolge][dilim][i] × Σ_k (split_ik × π_k) ]
```

- `hba[bolge][dilim][i]` = §9.2 matrisinden normalize edilmiş bölge × dilim × kategori payı
- Aynı alt grup dağılımı (`split_ik`) ve fiyat değişimleri (`π_k`) kullanılır

**Örnek — TR1 (İstanbul), Q2:**
```javascript
// HBA ağırlıkları (normalize edilmiş):
// gida: 23.61, konut: 37.39, ulasim: 14.48, giyim: 5.42,
// saglik: 2.70, kisisel: 3.35, egitim: 1.27, lokanta: 6.50, diger: 5.28

// BölgeTÜFE = Σ (hba_agirlik_i × tuik_fiyat_degisimi_i)
```

**Koşul:** Bölge veya gelir dilimi seçilmemişse bu değer hesaplanmaz ve gösterilmez.

### 5.4 Çıktılar

| Çıktı | Açıklama |
|---|---|
| Kişisel enflasyon oranı (%) | Ağırlıklı Laspeyres sonucu |
| Bölgesel kıyaslama (%) | HBA bölge × dilim ağırlıklarıyla hesaplanan — yalnızca her ikisi seçilmişse |
| Resmi ana endeks (%) | TÜİK yıllık ana TÜFE |
| Yıllık maliyet artışı (TL) | Sadece TL modunda — kullanıcının bugünkü aylık harcaması ÷ (1 + kişisel_oran) = geçen yıl tahmini; fark = bugünkü − geçen yıl tahmini |

### 5.5 İmputation Motoru

Kullanıcı bir kategoriyi boş bırakırsa ve bölge + gelir dilimi seçilmişse:

```
w_i_imputed = HBA[bolge][dilim][kategori_i]
```

HBA = TÜİK Hanehalkı Tüketim Harcaması Anketi 2024, bölge × gelir dilimi × kategori payları (bkz. §9).

İmputation sonrası tüm ağırlıklar (kullanıcı girdisi + imputed) yeniden normalize edilir:

```
w_i_final = w_i_raw / Σ(w_j_raw)   for all j (girilen + imputed)
```

Bölge veya gelir dilimi seçilmemişse imputation uygulanmaz — boş kategori 0 ağırlık alır.

---

## 6. Veri Katmanı (JSON)

```json
{
  "tuik": {
    "donem": "2026-03",
    "ana_endeks_yillik": 30.87,
    "kategoriler": {
      "gida": {
        "alt_gruplar": [
          { "ad": "Gıda ve alkolsüz içecekler", "agirlik": 24.4444, "yillik": 32.36 },
          { "ad": "Alkollü içecekler, tütün ve tütün ürünleri", "agirlik": 2.7549, "yillik": 29.59 }
        ]
      },
      "konut": {
        "alt_gruplar": [
          { "ad": "Konut, su, elektrik, gaz ve diğer yakıtlar", "agirlik": 11.4020, "yillik": 42.06 },
          { "ad": "Mobilya, mefruşat ve ev bakım/onarımı", "agirlik": 7.9201, "yillik": 20.52 }
        ]
      },
      "ulasim": {
        "alt_gruplar": [
          { "ad": "Ulaştırma", "agirlik": 16.6169, "yillik": 34.35 }
        ]
      },
      "giyim": {
        "alt_gruplar": [
          { "ad": "Giyim ve ayakkabı", "agirlik": 7.9038, "yillik": 7.20 }
        ]
      },
      "saglik": {
        "alt_gruplar": [
          { "ad": "Sağlık", "agirlik": 2.7923, "yillik": 29.98 }
        ]
      },
      "kisisel": {
        "alt_gruplar": [
          { "ad": "Kişisel bakım, sosyal koruma ve çeşitli", "agirlik": 4.4935, "yillik": 25.61 }
        ]
      },
      "egitim": {
        "alt_gruplar": [
          { "ad": "Eğitim hizmetleri", "agirlik": 2.0215, "yillik": 51.97 }
        ]
      },
      "lokanta": {
        "alt_gruplar": [
          { "ad": "Lokantalar ve konaklama hizmetleri", "agirlik": 11.1349, "yillik": 31.66 }
        ]
      },
      "diger": {
        "alt_gruplar": [
          { "ad": "Bilgi ve iletişim", "agirlik": 3.1035, "yillik": 24.12 },
          { "ad": "Eğlence, dinlence, spor ve kültür", "agirlik": 4.3382, "yillik": 27.40 },
          { "ad": "Sigorta ve finansal hizmetler", "agirlik": 1.0740, "yillik": 32.93 }
        ]
      }
    }
  },
  "ito": {
    "donem": "2026-03",
    "ana_endeks_yillik": 37.68,
    "kategoriler": {
      "gida": {
        "alt_gruplar": [
          { "ad": "Gıda ve Alkolsüz İçecekler", "agirlik": 30.70, "yillik": 39.67 },
          { "ad": "Alkollü İçecekler ve Tütün", "agirlik": 4.06, "yillik": 32.52 }
        ]
      },
      "konut": {
        "alt_gruplar": [
          { "ad": "Konut", "agirlik": 19.46, "yillik": 44.54 },
          { "ad": "Ev Eşyası", "agirlik": 8.01, "yillik": 30.01 }
        ]
      },
      "ulasim": {
        "alt_gruplar": [
          { "ad": "Ulaştırma", "agirlik": 13.81, "yillik": 36.02 }
        ]
      },
      "giyim": {
        "alt_gruplar": [
          { "ad": "Giyim ve Ayakkabı", "agirlik": 5.60, "yillik": 26.44 }
        ]
      },
      "saglik": {
        "alt_gruplar": [
          { "ad": "Sağlık", "agirlik": 1.71, "yillik": 42.23 }
        ]
      },
      "kisisel": null,
      "egitim": {
        "alt_gruplar": [
          { "ad": "Eğitim", "agirlik": 2.24, "yillik": 53.18 }
        ]
      },
      "lokanta": {
        "alt_gruplar": [
          { "ad": "Lokanta ve Oteller", "agirlik": 2.06, "yillik": 34.12 }
        ]
      },
      "diger": {
        "alt_gruplar": [
          { "ad": "Haberleşme", "agirlik": 4.44, "yillik": 26.54 },
          { "ad": "Eğlence ve Kültür", "agirlik": 2.06, "yillik": 26.29 },
          { "ad": "Çeşitli Mal ve Hizmetler", "agirlik": 5.85, "yillik": 35.09 }
        ]
      }
    }
  }
}
```

---

## 7. Limitler ve Metodolojik Uyarılar

*(Metodoloji sayfasında kamuoyuna açıklanacak)*

1. **Baz yılı:** TÜİK 2023=100 bazı kullanır. Baz yılı öncesi karşılaştırma yapılamaz.
2. **Sabit ağırlık varsayımı:** Laspeyres endeksi harcama kalıplarının değişmediğini varsayar. Yüksek enflasyon döneminde substitüsyon etkisi bu varsayımı zayıflatır.
3. **Veri güncelleme:** Statik HTML sürümünde veriler aylık elle güncellenir. Son güncelleme tarihi sitede gösterilir.
4. **Kategori eşleştirme:** Kullanıcının 9 kategorisi kaynak gruplarıyla tam örtüşmez. Seçenek A dağılımı TÜİK/İTO sepet ağırlıklarının göreli oranına dayanır.
5. **Plutokratik ağırlıklandırma:** TÜİK endeksi harcama başına fiyat değişimini ölçer, hane başına değil. Bu araç kullanıcının kendi dağılımını girmesine izin vererek demokratik ağırlıklandırmaya yaklaşır.
6. **İTO kapsamı:** İTO İstanbul'a özgüdür, Türkiye genelini temsil etmez.
7. **İTO'da Kişisel Bakım:** Bu kategori İTO'da ayrı ölçülmemektedir. Kullanıcı girdisi Diğer grubuna aktarılır.
8. **WebTÜFE:** Grup bazında yıllık değişim verisi yayımlanmadığından kapsam dışıdır.
9. **Aylık değişim:** MVP kapsamında yalnızca yıllık değişim oranları sunulmaktadır.
10. **Kullanıcı girdisi zorunluluğu:** En az bir kategori girilmeden hesaplama yapılamaz. Tüm kategoriler boş bırakılırsa araç sonuç üretmez. İmputation tek başına yeterli değildir — kullanıcının kendi harcama yapısını onaylaması beklenir.
11. **ONS ile metodolojik fark:** ONS hesaplayıcısı, kullanıcının girmediği kategoriler için gelir dilimine göre UK ortalamasını impute eder ve bunu görünür biçimde gösterir. Bu araç aynı mantığı Türkiye HBA verisiyle uygular; ancak ONS'tan farklı olarak bölge × dilim matrisini kullanır. Imputation'ın hangi kategorilere uygulandığı çıktıda kullanıcıya gösterilmelidir (şeffaflık).

---

## 8. Açık Kararlar

| Karar | Durum | Not |
|---|---|---|
| WebTÜFE dahil mi? | ✅ Kapsam dışı | Grup bazında yıllık veri yok |
| İTO MVP'de var mı? | ✅ Kapsam dışı | Bölge seçimi Türkiye geneli — İTO İstanbul'a özgü, çelişiyor |
| Aylık değişim MVP'de var mı? | ✅ Yok | Sonraki aşamaya bırakıldı |
| Alkol/tütün Gıda'ya dahil mi? | ✅ Dahil | Her iki kaynakta da |
| Mobilya Konut'a mı? | ✅ Konut | TÜİK ve İTO her ikisinde |
| Lokanta ayrı kategori mi? | ✅ Ayrı (Kategori 8) | Her iki kaynakta doğrudan eşleşme |
| İTO Kişisel Bakım işleme | ✅ Diğer'e aktarılır | Form değişmez, arka planda |
| TÜİK ana endeks yıllık oranı | ✅ %30.87 | Mart 2026 |
| İTO ana endeks yıllık oranı | ✅ %37.68 | Mart 2026 — MVP kapsamı dışı |
| Ankete harcama soruları ekleme | ✅ Sonraki aşama | Mevcut soru bütçesiyle uyumsuz |
| Bölge × gelir dilimi imputation | ✅ Dahil | HBA 2024 bölgesel verisi (bkz. §9) |
| Gelir dilimi eşik endeksleme | ✅ TÜFE ×5.56 | HGYKA 2022 → Mart 2026 (bkz. §10) |
| Bölge/dilim seçimi zorunlu mu? | ✅ Opsiyonel | Seçilmezse boş kategori = 0 ağırlık |
| UX — bölge/dilim sorusu tasarımı | ✅ Karara bağlandı | Bkz. §11 |

---

*Ceteris Research | kisiseltufe.com | Nisan 2026*

---

## 9. HBA Veri Katmanı — Bölge × Gelir Dilimi İmputation Matrisi

**Kaynak:** TÜİK Hanehalkı Tüketim Harcaması Anketi (HBA) 2024, İBBS 1. Düzey.
**Kapsam:** 12 bölge × 5 gelir dilimi (%20'lik gruplar) × 13 COICOP kategorisi.
**Birim:** Toplam tüketim harcaması içindeki pay (%).

Imputation'da kullanılan kategori eşleştirme (HBA → KişiselTÜFE):

| HBA Kategorisi | KişiselTÜFE Kategorisi |
|---|---|
| Gıda ve alkolsüz içecekler + Alkollü içecekler/tütün | Gıda ve İçecek |
| Konut ve kira + Mobilya ve ev aletleri | Konut ve Faturalar |
| Ulaştırma | Ulaşım |
| Giyim ve ayakkabı | Giyim ve Ayakkabı |
| Sağlık | Sağlık |
| Kişisel bakım, sosyal koruma ve çeşitli | Kişisel Bakım |
| Eğitim hizmetleri | Eğitim |
| Lokantalar ve konaklama hizmetleri | Lokanta ve Otel |
| Bilgi/iletişim + Eğlence/spor/kültür + Sigorta/finansal | Diğer |

### 9.1 Bölgesel Ortalama Harcama Payları (HBA 2024 — Tüm Gelir Grupları)

| Bölge | Gıda+Alkol | Konut+Mobilya | Ulaşım | Giyim | Sağlık | Kişisel | Eğitim | Lokanta | Diğer |
|---|---|---|---|---|---|---|---|---|---|
| TR1 İstanbul | 18.37 | 32.44 | 21.78 | 4.99 | 2.31 | 3.80 | 2.05 | 7.77 | 6.49 |
| TR2 Batı Marmara | 22.76 | 28.68 | 24.26 | 4.75 | 1.91 | 3.46 | 1.01 | 5.99 | 7.18 |
| TR3 Ege | 22.78 | 31.04 | 21.50 | 4.92 | 2.36 | 3.37 | 1.14 | 6.39 | 6.50 |
| TR4 Doğu Marmara | 22.46 | 28.98 | 22.85 | 5.34 | 2.13 | 3.75 | 0.95 | 6.70 | 6.84 |
| TR5 Batı Anadolu | 20.71 | 31.90 | 23.26 | 4.81 | 2.03 | 3.39 | 1.70 | 5.69 | 6.51 |
| TR6 Akdeniz | 24.10 | 29.61 | 21.80 | 4.86 | 2.79 | 3.47 | 1.29 | 5.69 | 6.39 |
| TR7 Orta Anadolu | 27.04 | 29.44 | 20.91 | 5.29 | 2.86 | 2.84 | 1.20 | 4.17 | 6.25 |
| TR8 Batı Karadeniz | 28.87 | 28.78 | 20.64 | 4.83 | 1.69 | 3.07 | 0.79 | 5.05 | 6.28 |
| TR9 Doğu Karadeniz | 24.52 | 30.01 | 23.06 | 4.96 | 1.45 | 3.51 | 0.71 | 5.37 | 6.41 |
| TRA Kuzeydoğu Anadolu | 32.07 | 25.86 | 20.34 | 6.23 | 1.35 | 4.04 | 0.48 | 3.99 | 5.64 |
| TRB Ortadoğu Anadolu | 33.00 | 28.05 | 16.43 | 7.41 | 1.37 | 3.45 | 0.59 | 3.39 | 6.31 |
| TRC Güneydoğu Anadolu | 31.77 | 30.92 | 14.56 | 6.69 | 2.34 | 2.70 | 0.77 | 3.46 | 6.79 |

### 9.2 Bölge × Gelir Dilimi Matrisi — Tam Matris

**Kaynak:** `docs/Gelire göre sıralı %20'lik gruplarda tüketim harcamasının türlerine göre dağılımı, İBBS 1. Düzey.xls` — TÜİK HBA 2024, doğrudan türetilmiştir.

Kategori sırası: `["gida_alkol", "konut_mobilya", "ulasim", "giyim", "saglik", "kisisel", "egitim", "lokanta", "diger"]`

Eşleme: gida_alkol = Gıda + Alkol/tütün; konut_mobilya = Konut/kira + Mobilya; diger = Bilgi/iletişim + Eğlence/spor/kültür + Sigorta/finansal. Kaynak tabloda "-" olan hücreler 0 olarak işlendi.

**Not — TRA Q1 kisisel anomalisi:** TRA bölgesi 1. %20 dilimi için kişisel bakım/sosyal koruma kalemi %12.33 görünmektedir. Bu değer kaynak tabloda olduğu gibi kullanılmıştır; sosyal koruma transferlerinin bu dilimde yüksek olmasından kaynaklanıyor olabilir.

```json
{
  "hba_imputation": {
    "kaynak": "TÜİK HBA 2024, İBBS 1. Düzey — tam matris",
    "kaynak_dosya": "docs/Gelire göre sıralı %20'lik gruplarda tüketim harcamasının türlerine göre dağılımı, İBBS 1. Düzey.xls",
    "kategoriler": ["gida_alkol", "konut_mobilya", "ulasim", "giyim", "saglik", "kisisel", "egitim", "lokanta", "diger"],
    "bolge_dilim": {
      "TR1": {
        "Q1": [27.09, 41.89, 9.04, 4.31, 2.44, 2.51, 2.09, 5.67, 4.95],
        "Q2": [23.61, 37.39, 14.48, 5.42, 2.70, 3.35, 1.27, 6.50, 5.30],
        "Q3": [21.32, 34.93, 18.29, 5.43, 2.06, 3.80, 1.31, 7.27, 5.58],
        "Q4": [19.39, 31.60, 22.18, 5.11, 2.00, 3.58, 1.65, 8.00, 6.49],
        "Q5": [12.54, 27.90, 28.63, 4.71, 2.45, 4.39, 2.90, 8.80, 7.68]
      },
      "TR2": {
        "Q1": [40.44, 37.12, 5.81, 3.34, 2.35, 2.03, 0.02, 5.50, 3.40],
        "Q2": [29.26, 31.12, 16.08, 3.72, 2.57, 2.03, 0.22, 5.17, 9.83],
        "Q3": [27.56, 30.82, 18.61, 5.81, 1.55, 3.15, 0.44, 5.76, 6.29],
        "Q4": [21.71, 29.59, 24.61, 4.71, 1.95, 3.61, 0.79, 6.40, 6.65],
        "Q5": [16.30, 25.08, 32.15, 4.87, 1.77, 4.21, 1.81, 6.20, 7.59]
      },
      "TR3": {
        "Q1": [36.14, 35.68, 11.46, 3.61, 2.52, 2.57, 0.33, 3.50, 4.19],
        "Q2": [29.47, 35.66, 13.91, 4.38, 2.59, 2.43, 0.35, 4.91, 6.31],
        "Q3": [24.32, 31.30, 21.74, 5.03, 2.01, 3.05, 0.57, 5.68, 6.29],
        "Q4": [22.60, 31.85, 22.58, 4.73, 2.17, 2.74, 0.97, 6.23, 6.15],
        "Q5": [17.26, 27.97, 25.26, 5.44, 2.55, 4.37, 1.94, 7.90, 7.32]
      },
      "TR4": {
        "Q1": [35.70, 36.96, 9.18, 3.40, 2.03, 2.55, 0.20, 4.58, 5.41],
        "Q2": [28.73, 32.42, 15.57, 4.82, 2.87, 2.89, 0.46, 5.95, 6.30],
        "Q3": [25.42, 29.74, 20.68, 5.80, 2.13, 3.36, 0.60, 5.87, 6.42],
        "Q4": [21.59, 29.19, 24.04, 5.47, 1.83, 3.28, 0.73, 7.52, 6.35],
        "Q5": [17.20, 25.93, 27.99, 5.60, 2.09, 4.70, 1.55, 7.20, 7.74]
      },
      "TR5": {
        "Q1": [31.75, 38.90, 11.81, 3.51, 1.46, 3.07, 0.62, 3.87, 5.03],
        "Q2": [27.08, 36.13, 14.29, 4.60, 1.76, 3.03, 1.05, 4.87, 7.18],
        "Q3": [22.72, 35.49, 19.98, 4.59, 1.86, 3.08, 0.89, 5.05, 6.37],
        "Q4": [19.75, 31.03, 25.15, 4.81, 1.78, 3.30, 1.17, 5.83, 7.18],
        "Q5": [15.71, 27.73, 29.26, 5.27, 2.49, 3.79, 2.88, 6.59, 6.27]
      },
      "TR6": {
        "Q1": [38.82, 34.84, 9.27, 3.58, 2.97, 3.32, 0.21, 2.94, 4.04],
        "Q2": [34.91, 31.47, 13.98, 4.70, 2.08, 3.12, 0.35, 4.47, 4.92],
        "Q3": [27.94, 31.22, 17.73, 4.67, 3.03, 3.22, 0.77, 5.43, 5.99],
        "Q4": [23.32, 30.54, 21.80, 4.86, 2.75, 2.93, 1.04, 5.90, 6.86],
        "Q5": [17.41, 27.03, 27.80, 5.19, 2.90, 3.99, 2.08, 6.48, 7.14]
      },
      "TR7": {
        "Q1": [34.50, 36.88, 14.62, 3.90, 1.42, 2.30, 0.04, 1.81, 4.53],
        "Q2": [36.98, 31.68, 11.72, 5.18, 2.26, 2.82, 0.25, 3.51, 5.59],
        "Q3": [29.26, 29.88, 20.73, 5.30, 1.58, 2.57, 0.64, 4.49, 5.55],
        "Q4": [27.34, 28.59, 23.03, 5.64, 1.52, 2.22, 0.92, 4.36, 6.38],
        "Q5": [20.47, 27.14, 24.44, 5.46, 4.88, 3.49, 2.26, 4.71, 7.14]
      },
      "TR8": {
        "Q1": [47.76, 33.10, 7.14, 2.45, 1.30, 2.45, 0.03, 1.96, 3.82],
        "Q2": [35.37, 30.01, 16.80, 4.30, 1.48, 3.55, 0.11, 3.50, 4.88],
        "Q3": [31.20, 29.97, 18.49, 4.54, 1.02, 2.82, 0.45, 4.23, 7.27],
        "Q4": [28.98, 28.53, 20.54, 5.44, 2.42, 2.73, 0.60, 4.83, 5.93],
        "Q5": [21.52, 27.04, 25.85, 5.27, 1.73, 3.35, 1.46, 6.74, 7.04]
      },
      "TR9": {
        "Q1": [41.00, 34.93, 9.93, 3.25, 1.27, 2.26, 0.13, 3.12, 4.11],
        "Q2": [33.32, 28.93, 19.73, 4.27, 2.09, 2.33, 0.21, 4.11, 5.00],
        "Q3": [27.60, 30.39, 20.42, 4.43, 1.74, 3.09, 0.37, 5.46, 6.51],
        "Q4": [25.49, 26.81, 23.05, 5.09, 1.66, 4.58, 0.46, 5.72, 7.13],
        "Q5": [16.70, 31.11, 27.77, 5.65, 1.03, 3.66, 1.26, 5.96, 6.85]
      },
      "TRA": {
        "Q1": [38.36, 26.66, 9.17, 5.21, 1.23, 12.33, 0.51, 2.35, 4.19],
        "Q2": [40.93, 28.45, 14.68, 4.74, 1.52, 2.04, 0.11, 2.15, 5.38],
        "Q3": [35.62, 30.64, 13.79, 5.96, 0.78, 3.25, 0.17, 4.78, 5.02],
        "Q4": [29.99, 25.64, 26.02, 5.30, 1.11, 2.34, 0.35, 3.98, 5.27],
        "Q5": [26.51, 22.43, 24.90, 7.90, 1.75, 4.11, 0.87, 4.82, 6.70]
      },
      "TRB": {
        "Q1": [46.51, 30.30, 8.34, 5.57, 0.70, 2.63, 0.16, 1.10, 4.70],
        "Q2": [42.68, 31.31, 6.93, 6.76, 2.17, 3.00, 0.24, 2.51, 4.40],
        "Q3": [39.15, 28.95, 11.05, 8.44, 1.43, 2.78, 0.28, 2.84, 5.07],
        "Q4": [31.06, 29.65, 16.52, 7.78, 0.85, 4.68, 0.37, 3.45, 5.63],
        "Q5": [25.20, 24.90, 23.95, 7.25, 1.57, 3.24, 1.10, 4.41, 8.36]
      },
      "TRC": {
        "Q1": [45.85, 33.23, 3.38, 6.69, 3.01, 2.43, 0.05, 1.47, 3.90],
        "Q2": [39.84, 29.86, 12.36, 5.37, 0.93, 3.35, 0.12, 3.11, 5.05],
        "Q3": [38.97, 30.27, 10.68, 7.19, 1.97, 2.83, 0.50, 2.95, 4.62],
        "Q4": [34.55, 30.29, 13.42, 7.05, 3.39, 2.57, 0.48, 3.11, 5.14],
        "Q5": [22.03, 31.39, 19.65, 6.72, 2.26, 2.56, 1.37, 4.36, 9.67]
      }
    }
  }
}
```

---

## 10. Gelir Dilimi Eşikleri — Metodoloji ve Türetim

### 10.1 Veri Kaynağı

**HGYKA 2025 anketi** — 2024 takvim yılı gelir referanslı. TÜİK tarafından Aralık 2025'te yayımlandı (Sayı: 53993).

Kullanılan parametreler:
- Yıllık ortalama eşdeğer HH kullanılabilir fert geliri: **332.882 TL**
- Yıllık ortalama HH kullanılabilir geliri: **662.414 TL**
- Gini katsayısı: **0.410** (2022'de 0.415 — hafif iyileşme)
- P80/P20 oranı: **7.5** (2022'de 8.4 — belirgin iyileşme)
- 1. %20 gelir payı: **%6.4**, 5. %20 gelir payı: **%48.0**
- Bölgesel: en yüksek Ankara (449.618 TL), en düşük Van-Muş-Bitlis-Hakkari (172.552 TL)

### 10.2 Eşik Türetim Yöntemi

TÜİK P20/P40/P60/P80 mutlak eşik değerlerini bülten metninde yayımlamamaktadır. Eşikler lognormal dağılım varsayımıyla türetilmiştir:

```
ln(x) ~ N(μ, σ)
Gini = erf(σ/√2)  →  σ = √2 × Φ⁻¹((Gini+1)/2) = 0.7620
μ = ln(332.882) - σ²/2 = 12.425
P_k eşiği = exp(μ + σ × Φ⁻¹(k/100))
```

**Hassasiyet uyarısı:** Bu değerler yaklaşık olup ±%10–15 sapma içerebilir. TÜİK ilerleyen dönemde eşik değerlerini yayımlarsa güncellenmelidir. P80/P20=7.5 kısıtı ile model tutarlıdır.

### 10.3 Eşik Değerleri

**2024 referansı (HGYKA 2025):**

| Eşik | Yıllık eşd. fert geliri | Aylık eşd. fert geliri |
|---|---|---|
| P20 | 131.119 TL | 10.927 TL |
| P40 | 205.282 TL | 17.107 TL |
| P60 | 302.023 TL | 25.169 TL |
| P80 | 472.853 TL | 39.404 TL |

**Dilim ortalamaları (kontrol):**

| Dilim | Pay | Yıllık ort. eşd. fert | Aylık ort. eşd. fert |
|---|---|---|---|
| 1. %20 | %6.4 | 106.522 TL | 8.877 TL |
| 2. %20 | %11.2 | 186.414 TL | 15.534 TL |
| 3. %20 | %15.5 | 257.984 TL | 21.499 TL |
| 4. %20 | %18.9 | 314.573 TL | 26.214 TL |
| 5. %20 | %48.0 | 798.917 TL | 66.576 TL |

### 10.4 TÜFE Endeksleme

**Kümülatif çarpan:** Ocak 2024 → Mart 2026 = **×2.080**
Kaynak: TÜİK aylık TÜFE verileri (KPMG Vergi), her ay zinciriyle hesaplandı.

**2026 Mart eşikleri:**

| Eşik | 2024 ref (eşd. fert/ay) | 2026 Mar (eşd. fert/ay) | ~HH geliri/ay (×2.0) | Yuvarlanmış bracket |
|---|---|---|---|---|
| P20 | 10.927 TL | 22.722 TL | 45.444 TL | **45.000 TL** |
| P40 | 17.107 TL | 35.574 TL | 71.148 TL | **71.000 TL** |
| P60 | 25.169 TL | 52.338 TL | 104.677 TL | **105.000 TL** |
| P80 | 39.404 TL | 81.942 TL | 163.884 TL | **164.000 TL** |

**Not — kavram katmanları:** HGYKA dilim sıralaması *eşdeğer hanehalkı kullanılabilir fert geliri* üzerinden yapılmaktadır. Bu, hanenin toplam gelirini OECD eşdeğerlik ölçeğiyle normalize eder (ilk yetişkin ×1.0, ek yetişkin ×0.5, çocuk ×0.3). Tablodaki ~HH geliri sütunu bu eşdeğer fert gelirini ×2.0 ile geri çevirerek üretilmiştir — 4 kişilik çekirdek aile için yaklaşık doğru, tek kişilik veya kalabalık haneler için sapma oluşur. Kullanıcıya "aylık hanehalkı net geliri" sorulacağından bu kaba dönüşüm kabul edilebilir. Bireysel asgari ücret (~28.000 TL) ile dilim eşikleri arasındaki görünen fark bu katmanlı kavramdan kaynaklanmaktadır: asgari ücretli iki kişilik çalışan hane zaten Q3 sınırına yakın; asgari ücretli tek kişilik hane ise eşdeğer fert geliri bazında Q2-Q3 arasına düşmektedir.

### 10.5 Eski Değerlerle Karşılaştırma

2022 referansından 2024 referansına geçişte bracket'lar yaklaşık ×5 büyüdü — bu enflasyonun boyutunu yansıtıyor.

| Eşik | Eski (2022 ref, Mar 2026) | Yeni (2024 ref, Mar 2026) | Çarpan |
|---|---|---|---|
| P20 | ~8.700 TL | ~45.000 TL | ×5.2 |
| P40 | ~13.800 TL | ~71.000 TL | ×5.1 |
| P60 | ~20.300 TL | ~105.000 TL | ×5.2 |
| P80 | ~32.000 TL | ~164.000 TL | ×5.1 |

### 10.6 Güncelleme Prosedürü

HGYKA yeni yıl verisi yayımlandığında: (1) yeni ortalama ve Gini ile μ ve σ yeniden hesaplanır, (2) kümülatif TÜFE çarpanı (Ocak [ref yılı] → güncel ay) güncellenir, (3) §2.4 ve §11.2 bracket'ları revize edilir.

---

*Ceteris Research | kisiseltufe.com | Nisan 2026*

---

## 11. UX Tasarımı — Karşılama Adımı ve Akış

### 11.1 Genel Akış

```
[Karşılama Adımı]  →  [Harcama Formu]  →  [Sonuç]
  Harita + Dilim      9 kategori          Kişisel TÜFE
```

### 11.2 Karşılama Adımı

**Tasarım kararları:**
- Minimal — başlık yok, açıklama yok. Sadece iki girdi ve "Devam" butonu.
- Bölge seçimi: dropdown (13 seçenek: "Türkiye Geneli" + 12 İBBS-1 bölgesi). Varsayılan: "Türkiye Geneli".
- Gelir girişi: serbest sayı alanı ("Hanehalkı geliriniz ne kadar?"). Kutunun hemen altında küçük açıklama metni:
  *"Hanehalkı geliri: evinizdeki tüm bireylerin aylık net gelirlerinin toplamı (maaş, emekli aylığı, kira geliri vb.)"*
- Gelir girilmezse veya 0 girilirse: sistem girilen geliri dilime çevirmez, 3. %20 (orta dilim) varsayılan olarak arka planda uygulanır.
- Gelir → dilim eşleme mantığı (§10.4 bracket'larına göre):
  - ≤ 45.000 TL → 1. %20
  - 45.001 – 71.000 TL → 2. %20
  - 71.001 – 105.000 TL → 3. %20
  - 105.001 – 164.000 TL → 4. %20
  - > 164.000 TL → 5. %20
- "Devam" butonundan sonra seçimler formun üstünde küçük özet olarak gösterilir (örn. "İstanbul · Orta gelir") — tıklanınca karşılama adımına geri dönülür.

### 11.3 Harcama Formu

Mevcut §2 tasarımı korunur. Değişiklik yok.

### 11.4 Sonuç Ekranı

**Ana rakamlar — üç sütun (bölge + dilim seçilmişse):**

```
Kişisel enflasyonunuz          Bölgenizin ortalaması          TÜİK resmi
       %38.4                          %34.7                     %30.9
                          İstanbul · Orta gelir hanesi
```

Bölge veya gelir dilimi seçilmemişse bölgesel sütun gösterilmez, yalnızca iki rakam yan yana görünür:

```
Kişisel enflasyonunuz          TÜİK resmi
       %38.4                     %30.9
```

**Bölgesel etiket formatı:** `"[Bölge adı] · [Dilim adı] hanesi ortalaması"`

Dilim etiketleri:
| Dilim | Etiket |
|---|---|
| Q1 | Düşük gelir hanesi |
| Q2 | Orta-alt gelir hanesi |
| Q3 | Orta gelir hanesi |
| Q4 | Orta-üst gelir hanesi |
| Q5 | Yüksek gelir hanesi |

**Kategori dökümü — imputation şeffaflığı:**

Kullanıcının boş bıraktığı ve imputation uygulanan kategoriler çıktıda **"tahmini"** etiketi ile işaretlenir.

```
Gıda ve İçecek       %18.37  [tahmini]      → %32.36
Konut ve Faturalar   %45.00  [girdiniz]     → %33.21
Ulaşım               %21.78  [tahmini]      → %34.35
...
```

"Tahmini" kategoriler için bilgi notu: *"Bu kategori için harcama girmediniz. Bölgeniz ve gelir grubunuz için TÜİK ortalaması kullanıldı."*

### 11.5 Açık Kalan UX Detayları

| Konu | Durum |
|---|---|
| Bölge seçimi (harita) | ✅ Dropdown'a dönüştürüldü |
| Karşılama adımı mobil uyumu | 🔲 Açık |
| "Türkiye Geneli" imputation kaynağı | ✅ TÜİK resmi sepet ağırlıkları (§4.1) — HBA ulusal ortalama yok |
| Sonuç ekranı görsel tasarımı | ✅ Karara bağlandı | Bkz. §11.4 |
| Bölgesel kıyaslama rakamı | ✅ Dahil | §5.3 — yalnızca bölge + dilim seçilmişse |
