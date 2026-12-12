# BMM4111 Makine Öğrenmesi Dönem Ödevi

Balıkesir Üniversitesi, Bilgisayar Mühendisliği Bölümü
Öğrenci: Emirhan Toker

Aynı veri kümesi üzerinde üç farklı problem: **sınıflandırma, regresyon ve kümeleme**.

## Veri kümesi

- **Ames Housing** (Ames, Iowa konut satışları), 2930 gözlem, 80 özellik (sayısal ve kategorik).
- Kaynak: De Cock, D. (2011). *Ames, Iowa: Alternative to the Boston Housing Data as an End of Semester Regression Project.* Journal of Statistics Education. http://jse.amstat.org/v19n3/decock.html
- Kullanılan dosya: [`ames_raw.csv`](ames_raw.csv). R paketi `AmesHousing`'in (https://github.com/topepo/AmesHousing) `ames_raw` verisinden CSV'ye çevrildi.

## Problemler

| Görev | Hedef | Modeller |
|---|---|---|
| Sınıflandırma | `Central Air` (klima var/yok) | Baseline, Lojistik Regresyon, MLP (ANN) |
| Regresyon | `SalePrice` (log dönüşümlü, metrikler dolar cinsinden) | Baseline, Ridge, Random Forest |
| Kümeleme | Hedef yok | K-means (k seçimi: dirsek ve silhouette) |

Bir görevin hedefi diğer görevlerde özellik olarak kullanılmadı (`SalePrice` ve `Central Air` X'ten çıkarıldı).

## Çalıştırma

1. Notebook'u Colab'da açın: `Makine_Ogrenmesi_Odevi.ipynb` (üstteki "Open in Colab" düğmesi).
2. **Runtime → Run all** (Çalışma zamanı → Tümünü çalıştır).
3. Veri, notebook içinde bu depodan otomatik okunur, ek bir dosya yüklemeye gerek yoktur.

Gerekli kütüphaneler (Colab'da hazır gelir): `pandas`, `numpy`, `scikit-learn`, `matplotlib`.

## Deney tasarımı ve veri sızıntısı önlemleri

- Eğitim/test bölmesi (%80/%20) ön işlemeden **önce** yapıldı. Sınıflandırmada `stratify` kullanıldı.
- Doldurma, ölçekleme ve kodlama yalnız eğitim verisinden öğrenildi (`Pipeline` / `ColumnTransformer`). Çapraz doğrulamada da ön işleme her parçada ayrıca öğrenildi.
- Model seçimi yalnız eğitim kümesinde 5 parçalı çapraz doğrulama ile yapıldı. Test kümesi yalnız son değerlendirmede kullanıldı.
- Tekrar üretilebilirlik için `random_state=42` sabitlendi.
- Aykırı değer temizliği (`Gr Liv Area` > 4000) ve hatalı `Garage Yr Blt` düzeltmesi yalnız regresyonun eğitim verisinde yapıldı, test satırları silinmedi.

## Özet sonuçlar (test kümesi)

| Görev | Model | Sonuç |
|---|---|---|
| Sınıflandırma (F1 macro) | Baseline / LogReg / MLP | 0.483 / 0.729 / 0.746 |
| Regresyon (RMSE, $) | Baseline / Ridge / Random Forest | 84.788 / 18.351 / 28.176 |
| Kümeleme | K-means, k=3 | silhouette ≈ 0.14 |

Ayrıntılı yorumlar rapordadır.
