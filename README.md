# Çorap eşleştirici

Çorapları fotoğraftan ya da canlı kameradan ayırıp çiftlerini bulan, tarayıcıda çalışan bir uygulama.

- **Görüntü işleme:** zemin rengi modeli (k-ortalamalar + Otsu), morfolojik temizleme, bağlı bileşen etiketleme.
- **Klasik özellikler:** renk tonu histogramı, ortalama Lab rengi, LBP doku histogramı, kenar yoğunluğu, boyut.
- **Sinir ağı:** MobileNet v2 (ImageNet) ile her çorap için 1280 boyutlu görsel parmak izi.
- **Öğrenen model:** ölçüleri birleştiren lojistik regresyon; onaylanan, ayrılan ve elle eşlenen çiftlerden yeniden eğitilir. Öğrenilenler tarayıcıda saklanır.
- **Canlı kamera:** "Kamerayı aç" ile görüntü üzerinde çiftler anlık gösterilir; "Dondur ve ekle" o kareyi listeye ekler.

Fotoğraflar cihazdan çıkmaz; tüm hesaplama tarayıcıda yapılır.

## Çalıştırma

Kamera yalnızca https ya da `localhost` üzerinde açılır.

- **GitHub Pages:** Settings → Pages → Source: "Deploy from a branch", Branch: `main` / `(root)`.
- **Yerel:** bu klasörde `python3 -m http.server` çalıştırıp `http://localhost:8000` adresini açın.

## Dosyalar

- `index.html` — uygulamanın tamamı
- `model/net.json`, `model/weights*.txt` — MobileNet v2 grafiği ve float16'ya sıkıştırılmış, base64 kodlu ağırlıkları (~9 MB). TensorFlow.js jsDelivr üzerinden yüklenir.
