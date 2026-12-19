# Pixly – Görüntü İşleme Uygulaması

Temel görüntü işleme tekniklerini tarayıcı üzerinden denemeyi sağlayan bir **Flask** web uygulaması. Algoritmaların büyük bölümü OpenCV gibi hazır fonksiyonlar yerine piksel düzeyinde **sıfırdan** yazılmıştır. Bu yüzden proje, görüntü işleme işlemlerinin nasıl çalıştığını öğrenmek için de bir kaynaktır.

## Desteklenen işlemler

| Grup | İşlemler |
|---|---|
| **Temel araçlar** | Gri tonlamaya çevirme, yeniden boyutlandırma, kırpma, döndürme, kontrast artırma, tek eşikleme |
| **Filtreler** | Gauss bulanıklaştırma, medyan bulanıklaştırma, ortalama filtresi, medyan filtresi, ortalama (mean) konvolüsyon, keskinleştirme (unsharp mask), tuz-biber gürültüsü ekleme |
| **Kenar tespiti** | Prewitt, Sobel, Laplace |
| **Histogram** | Histogram hesaplama, histogram germe, histogram eşitleme (orijinal ve sonuç histogramlarıyla birlikte) |
| **Morfolojik işlemler** | Genişletme (dilation), aşındırma (erosion), açma, kapama. Kare veya farklı şekilli yapı elemanı seçilebilir. |
| **Renk uzayları** | RGB → HSV, RGB → Lab, RGB → YCbCr |
| **Görüntü aritmetiği** | İki görüntüyü toplama, bölme, ağırlıklı toplama (alfa karışımı) |

## Nasıl çalışır?

Arayüzden bir görüntü yüklenir ve bir işlem seçilir. Görüntü `/islem` uç noktasına gönderilir, sunucuda `goruntu_isleme` paketindeki ilgili fonksiyonla işlenir. Sonuç base64 kodlu JPEG olarak tarayıcıya döner. Histogram işlemlerinde orijinal ve işlenmiş görüntünün histogram verileri de gönderilir.

## Proje yapısı

```
uygulama.py                     # Flask uygulaması ve işlem yönlendirmesi
templates/index.html            # Web arayüzü
goruntu_isleme/
├── goruntu_araclar.py          # Okuma/kaydetme, gri ton, boyutlandırma, kırpma, döndürme, eşikleme
├── filtreler.py                # Konvolüsyon, bulanıklaştırma, gürültü, Sobel, Laplace, unsharp mask
├── kenar_tespiti.py            # Prewitt
├── histogram_islemleri.py      # Histogram hesaplama, germe, eşitleme
├── morfolojik_islemler.py      # Genişletme, aşındırma, açma, kapama
├── renk_uzayi_donusumleri.py   # HSV, Lab, YCbCr dönüşümleri
└── goruntu_aritmetigi.py       # Toplama, bölme, ağırlıklı toplama
```

## Kurulum ve çalıştırma

```bash
pip install -r requirements.txt
python uygulama.py
```

Ardından tarayıcıda `http://127.0.0.1:5000` adresini açın.

**Gereksinimler:** Python 3, Flask, Pillow, NumPy, opencv-python
