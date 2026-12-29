# 🎁 Katlanır Fotoğraf Küpü (Folding Photo Cube) — 3B Baskı Projesi

Katlandığında kurdeleli bir hediye kutusu görünümünde olan, açıldığında ise 5 ana panel ve akordeon şeklinde uzayan bir fotoğraf çerçevesi zincirine dönüşen mekanik bir anı kutusu projesi.

| Kapalı Hediye Kutusu Formu | Açık / Akordeon Zincir Formu |
| :---: | :---: |
| ![Kapalı Küp](resimler/kapali_kup.jpeg) | ![Açık Küp](resimler/acik_kup.jpeg) |

---

## 🛠️ Teknik Özellikler ve Parça Dağılımı

- **Malzeme:** PETG (Menteşe esnekliği, dayanıklılık ve tırnak mukavemeti için önerilir)
- **Katman Yüksekliği:** 0.20 mm
- **Toplam Parça Sayısı:** 44 Parça
- **Montaj Mantığı:** Geçme menteşeler, kilitli pimler (Uzun & Kısa) ve tırnaklı çerçeve yuvaları.

---

## ⚙️ Baskı Ayarları Tablosu (PETG)

> **⚠️ Önemli Not:** STL dosyaları doğru baskı oryantasyonunda hazırlanmıştır, dilimleyicide yönlerini değiştirmeyin. Dosya adlarının başındaki `x` çarpanları basılacak adetleri belirtir.

| Parça Grubu / Adı | Duvar Sayısı | Dolgu Oranı (%) | Destek (Support) | Brim / Özel Not |
| :--- | :---: | :---: | :---: | :--- |
| **Kutu Parçaları** (`Taban`, `Yan`, `Ön`, `Arka Duvar`) | 5 | %35 | Desteksiz | Yön değiştirmeyin |
| **Kapak** (`Kapak`) | 5 | %60 | Desteksiz | — |
| **Çerçeveler** (`Fotograf_cercevesi_1`, `_2`, `Son_cerceve`) | 4 | %40 | **AÇIK** | Yalnızca menteşe altlarına; fotoğraf yuvası içine DESTEK KOYMAYIN. Brim açık. |
| **Pimler & Fiyonk Kaması** (`Kisa_pim`, `Uzun_pim`, `Fiyonk_kamasi`) | 4 | %100 | Desteksiz | — |
| **Kurdeleler** (`Kapak_on_kurdelesi`, `Kapak_yan_kurdelesi`, `Duvar_kurdelesi`) | 3 | %100 | Desteksiz | — |
| **Fiyonk** (`Fiyonk`) | 5 | %40 | Desteksiz | — |

---

## 🧩 Montaj ve Kurulum Kılavuzu

### 1. İlk Deneme (Tolerans Testi)
Tüm parçaları basmadan önce mutlaka **1 x Fotograf_cercevesi_1 + 1 x Fotograf_cercevesi_2 + 1 x Kisa_pim** basarak menteşe geçişini, pim sıkılığını ve fotoğraf yuvası boşluğunu test edin.

### 2. Akordeon Zincir Sıralaması
Zincirin doğru katlanması ve kilitlenmesi için sıralama kritik önemdedir:
```text
[Ön Duvar] ──► [Çerçeve 1] ──► [Çerçeve 2] ──► [Çerçeve 1] ──► [Çerçeve 2] ... ──► [Çerçeve 1] ──► [Son Çerçeve]
