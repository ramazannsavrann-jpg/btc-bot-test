# VM-A Canlı Kâğıt Test (oynaklık hedefli BTC)

_SANAL paradır; gerçek emir verilmez. Yatırım tavsiyesi değildir. Kurallar: ön kayıt v2/v2.1 VM-A._

- Başlangıç: 05.11 16:20, BTC 80,390$ · son çalıştırma 02.01 04:35
- Bakiye: **63.22$** (-36.78%) · aynı sürede BTC al-tut -41.06% · BTC ağırlığı %66.9
- İşlem sayısı: 5 · bekleyen emir: yok
- Veri: Binance (data-api.binance.vision)

Son gün sonu kararı (02.01 03:00): σ %59.5, hedef %67.2, mevcut ağırlık %66.9 → bant içinde, işlem yok

## ENS ile karşılaştırma (aynı zaman damgaları)

Canlı ENS botu (Kırılım Ansamblı) 05.11 12:55 başladı; 7 günlük testi 12.11 12:55 tarihinde biter (mevcut bot değiştirilmedi). ENS'de canlı %10 düşüş freni açık, VM-A'da yok (v2.1). Asıl ileri karşılaştırma, aynı kurallarla hesaplanan ön kayıt v2 hesabıdır.

Ortak dönem 05.11 16:20 → 12.11 13:46 (173 eşleşen kayıt, en fazla 20 dk fark):

| Bot | Başlangıç | Son | Getiri |
|---|---|---|---|
| VM-A | 100.00$ | 96.37$ | -3.63% |
| ENS | 100.00$ | 100.00$ | +0.00% |
| BTC | 80,390$ | 73,661$ | -8.37% |

## İşlemler (son 20)

| Yön | Sinyal | Dolum mumu | Mum açılışı | 1 dk referans | Fark | Dolum (kayma dahil) | Adet | Hedef |
|---|---|---|---|---|---|---|---|---|
| ALIM | 06.11 03:00 | 06.11 03:00 | 76,088.01 | 76,234.60 | +0.193% | 76,272.72 | 0.001297 | %99 |
| SATIŞ | 04.12 03:00 | 04.12 03:00 | 52,853.16 | 52,385.98 | -0.884% | 52,359.79 | 0.000165 | %86 |
| SATIŞ | 07.12 03:00 | 07.12 03:00 | 46,428.48 | 46,525.13 | +0.208% | 46,501.87 | 0.000096 | %77 |
| SATIŞ | 18.12 03:00 | 18.12 03:00 | 44,843.36 | 45,355.63 | +1.142% | 45,332.95 | 0.000067 | %72 |
| SATIŞ | 31.12 03:00 | 31.12 03:00 | 49,999.99 | 50,895.38 | +1.791% | 50,869.93 | 0.000075 | %68 |

## Dolum kayıtları (gerçekçi dolum, son 10)

| Olay | Sinyal | Karar anı | Kayıt anı | Gecikme (dk) | 1 dk mum | Mum fiyatı | Referans | Fark % |
|---|---|---|---|---|---|---|---|---|
| vm_al | 06.11 03:00 | 06.11 03:31 | 06.11 07:31 | 31.9 | 06.11 03:31 | 76088.01 | 76234.6 | 0.1927 |
| vm_sat | 04.12 03:00 | 04.12 05:13 | 04.12 13:13 | 133.7 | 04.12 05:13 | 52853.16 | 52385.98 | -0.8839 |
| vm_sat | 07.12 03:00 | 07.12 03:20 | 07.12 07:20 | 20.9 | 07.12 03:20 | 46428.48 | 46525.13 | 0.2082 |
| vm_sat | 18.12 03:00 | 18.12 03:29 | 18.12 11:29 | 29.0 | 18.12 03:29 | 44843.36 | 45355.63 | 1.1424 |
| vm_sat | 31.12 03:00 | 31.12 05:40 | 31.12 13:40 | 160.2 | 31.12 05:40 | 49999.99 | 50895.38 | 1.7908 |

1 dakikalık mum kapanışı gerçek işlem fiyatı değildir; bu bir simülasyondur.

## Günlük

- 31.12 03:00 SATIŞ 0.000075 BTC @ 50,870$ (hedef ağırlık %68, sinyal 31.12 03:00)
- 18.12 03:00 SATIŞ 0.000067 BTC @ 45,333$ (hedef ağırlık %72, sinyal 18.12 03:00)
- 07.12 03:00 SATIŞ 0.000096 BTC @ 46,502$ (hedef ağırlık %77, sinyal 07.12 03:00)
- 04.12 03:00 SATIŞ 0.000165 BTC @ 52,360$ (hedef ağırlık %86, sinyal 04.12 03:00)
- 06.11 03:00 ALIM 0.001297 BTC @ 76,273$ (hedef ağırlık %99, sinyal 06.11 03:00)
- 05.11 16:20 Test başladı. BTC 80,390$, sanal bakiye 100$. Geçmişte işlem yapılmaz.

## Günlük karşılaştırma (aynı başlangıç: ortak ilk kayıtta ikisi de 100)

İkisi de ortak ilk kayıtta 100'e eşitlenir; her gün, iki botun en fazla 20 dk arayla eşleşen son kaydı kullanılır. Değerler piyasa değeri esasındadır (nakit + adet × fiyat). Eşleşen kayıt olmayan gün tahmin edilmez, 'eksik' yazılır.

| Gün | Kayıt | VM-A | ENS | BTC |
|---|---|---|---|---|
| 2026-11-05 | 05.11 23:53 | 100.00 | 100.00 | 95.00 |
| 2026-11-06 | 06.11 23:22 | 99.40 | 100.00 | 94.40 |
| 2026-11-07 | 07.11 23:57 | 99.29 | 100.00 | 94.30 |
| 2026-11-08 | 08.11 23:56 | 99.46 | 100.00 | 94.45 |
| 2026-11-09 | 09.11 23:11 | 98.09 | 100.00 | 93.14 |
| 2026-11-10 | 10.11 23:24 | 96.27 | 100.00 | 91.40 |
| 2026-11-11 | 11.11 22:59 | 96.94 | 100.00 | 92.04 |
| 2026-11-12 | 12.11 13:46 | 96.51 | 100.00 | 91.63 |
