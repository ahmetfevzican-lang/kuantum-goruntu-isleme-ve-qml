# Kuantum Görüntü İşleme ve Kuantum Makine Öğrenmesi: Veri Temsili ve Qiskit Uygulamaları

Bu depo, aynı başlıklı kitap bölümünde kullanılan uygulama kodlarını, Jupyter
defterlerini ve şekilleri içermektedir.

**Yazar:** Ahmet Fevzi CAN, Balıkesir Üniversitesi, Fen Bilimleri Enstitüsü
([ORCID 0009-0002-2977-5259](https://orcid.org/0009-0002-2977-5259))

## İçerik

| Dosya | Açıklama |
|---|---|
| `01_kuantum_goruntu_isleme.ipynb` | FRQI ve NEQR ile 4x4 gri tonlamalı görüntünün kuantum durumuna kodlanması ve ölçümle geri çatılması, iki yöntemin kübit, derinlik ve CX maliyetinin karşılaştırılması, QHED (Quantum Hadamard Edge Detection) ile kuantum kenar algılama filtresi ve klasik doğrulama |
| `02_kuantum_makine_ogrenmesi.ipynb` | Iris veri seti (iki sınıf, PCA ile iki özellik) üzerinde ZZ özellik haritası, kuantum çekirdekli QSVM, EstimatorQNN tabanlı kuantum sinir ağı ve klasik SVM ile karşılaştırma |
| `figures/` | Bölümde kullanılan, 300 DPI ve açık temada üretilmiş tüm şekiller |
| `kitap_bolumu/kitap_bolumu.pdf` | Kitap bölümünün PDF sürümü |
| `requirements.txt` | Sabitlenmiş kütüphane sürümleri |

## Kurulum ve çalıştırma

Python 3.11 veya üzeri önerilir.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Her iki defter de *Kernel > Restart & Run All* ile baştan sona hatasız
çalışacak şekilde hazırlanmıştır. Şekiller çalıştırma sırasında `figures/`
klasörüne yeniden yazılır. Tüm rastgele işlemler `SEED = 42` ile
sabitlendiğinden sonuçlar bölümdeki değerlerle aynıdır.

## Özet sonuçlar

| Deney | Sonuç |
|---|---|
| FRQI (5 kübit, 20 000 atış) | Ortalama mutlak hata 1,00 gri düzey |
| NEQR (12 kübit) | Hatasız geri çatma (MAE = 0) |
| QHED kenar filtresi | Klasik komşu farkıyla makine duyarlılığında örtüşme |
| Klasik SVM / QSVM / QNN (test doğruluğu) | 0,833 / 0,733 / 0,700 |

Tüm deneyler ideal (gürültüsüz) simülatör üzerinde yapılmıştır.

## Temel kaynaklar

- P. Q. Le, F. Dong, K. Hirota, "A flexible representation of quantum images...", *Quantum Inf. Process.*, 10(1), 2011.
- Y. Zhang, K. Lu, Y. Gao, M. Wang, "NEQR: A novel enhanced quantum representation of digital images", *Quantum Inf. Process.*, 12(8), 2013.
- X.-W. Yao vd., "Quantum image processing and its application to edge detection", *Phys. Rev. X*, 7, 031041, 2017.
- V. Havlíček vd., "Supervised learning with quantum-enhanced feature spaces", *Nature*, 567, 2019.
