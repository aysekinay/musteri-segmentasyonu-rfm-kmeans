# E-Ticaret Müşteri Segmentasyonu: RFM + K-Means

Online perakende müşterilerini satın alma davranışlarına göre segmentlere ayıran bir makine öğrenmesi (kümeleme) projesi.

**Veri:** [UCI Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail) — 541.909 işlem, 01.12.2010–09.12.2011 (CC BY 4.0)
**Yöntem:** RFM öznitelikleri (Recency, Frequency, Monetary) → log(1+x) + StandardScaler → K-Means (k = 4)

## Sonuçlar

| Segment | Müşteri payı | Ciro payı | Medyan Recency (gün) | Medyan Frequency | Medyan Monetary (£) |
|---|---|---|---|---|---|
| Şampiyonlar | %16,4 | %64,9 | 8 | 10 | 3.723 |
| Potansiyel Sadık | %26,9 | %23,6 | 57 | 4 | 1.345 |
| Yeni Müşteriler | %19,3 | %5,2 | 17 | 2 | 480 |
| Kayıp / Pasif | %37,4 | %6,2 | 175 | 1 | 296 |

- Silhouette: **0,338** · Davies-Bouldin: **1,009** · Calinski-Harabasz: **3.328**
- Kararlılık: 10 farklı random seed ile ortalama ARI **0,965**

![Segmentler](figures/fig5_pca.png)

## Hata analizinden öne çıkan

- 84 müşteri (%1,9) negatif silhouette ile küme sınırında.
- İptal faturaları silinip orijinal siparişler bırakıldığı için bazı müşterilerin harcaması şişik görünüyor (ör. müşteri 12346: 74.215 adetlik sipariş 16 dk sonra iptal edilmiş). Sonraki adım: iptalleri müşteri bazında netleştirmek.

## Çalıştırma

```bash
pip install -r requirements.txt
jupyter notebook Musteri_Segmentasyonu_RFM_KMeans.ipynb
```
Notebook veriyi UCI'den otomatik indirir. Google Colab'da da doğrudan çalışır.

## Dosyalar

- `Musteri_Segmentasyonu_RFM_KMeans.ipynb` — tüm analiz (çıktılarla birlikte)
- `figures/` — rapordaki grafikler

---
Ayşe Kınay · Yapay Zeka ve Veri Bilimi, VIZJA University
