# Meme Kanseri Mamografi Sınıflandırma Veri Seti

Bu proje, mamografi görüntülerinden **iyi huylu (0)** ve **kötü huylu (1)** tümörleri sınıflandırmak için derin öğrenme yöntemleri kullanır.

##  Veri Seti

- Toplam Görüntü Sayısı: 3383  
- İyi huylu: 2225  
- Kötü huylu: 1158

##  Ön İşleme

- Görüntüler dizin isimlerine göre etiketlenmiştir.
- Veri seti oranları:
- Eğitim: %72.25
- Doğrulama: %12.75
- Test: %15

##  Görüntü Artırma

`ImageDataGenerator` ile uygulanan işlemler:

- **Eğitim Verisi:** Yeniden ölçekleme, döndürme, yakınlaştırma, kaydırma, yatay çevirme
- **Test ve Doğrulama Verisi:** Sadece yeniden ölçekleme

Örnek:
```python
train_datagen = ImageDataGenerator(
  rescale=1./255,
  rotation_range=20,
  zoom_range=0.15,
  width_shift_range=0.1,
  height_shift_range=0.1,
  horizontal_flip=True
)

