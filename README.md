# Bel MR Görüntülerinde Derin Öğrenme ile Bel Fıtığı ve Anatomik Yapıların Tespiti

**Proje Sahibi:** Ahmet Sefa Sekmen

**Proje Alanı:** Yapay Zekâ, Derin Öğrenme ve Tıbbi Görüntü İşleme

**Kullanılan Model:** Mask R-CNN (ResNet-50 + FPN)

**Model Altyapısı:** Detectron2

**Görüntüleme Yöntemi:** İlk çalışan sürümde sagittal bel MR görüntüleri

**Veri Etiketleme:** LabelMe – Poligon anotasyonları

**Anotasyon Formatı:** COCO JSON

---

## 1. Proje Hakkında

Bu projenin amacı, bel MR görüntülerinde bulunan anatomik yapıların ve ilgili bölgelerin derin öğrenme yöntemleri kullanılarak otomatik olarak tespit edilmesi ve segmentasyonunun gerçekleştirilmesidir.

Proje kapsamında Mask R-CNN tabanlı bir derin öğrenme modeli kullanılmıştır. Model, MR görüntülerindeki etiketlenmiş bölgeleri tespit ederek sınırlayıcı kutular ve segmentasyon maskeleri oluşturmaktadır.

Çalışmada öncelikle sagittal bel MR görüntüleri üzerinde bir model geliştirilmiş ve eğitilen modelin test görüntülerindeki performansı değerlendirilmiştir.

Proje, tıbbi görüntülerin yapay zekâ destekli analizine yönelik akademik bir araştırma ve prototip geliştirme çalışmasıdır. Klinik tanı veya tedavi amacı taşımamaktadır.

## 2. Projenin Amacı ve Hedefleri

Projenin temel amacı, bel MR görüntülerinde anatomik yapıların ve ilgili bölgelerin otomatik tespitini ve segmentasyonunu gerçekleştirebilen bir derin öğrenme sistemi geliştirmektir.

Bu doğrultuda belirlenen hedefler:

- Bel MR görüntülerinin derin öğrenme yöntemleriyle analiz edilmesi.
- Görüntülerdeki ilgili bölgelerin poligonlarla etiketlenmesi.
- Etiketlerin COCO formatına dönüştürülmesi.
- Mask R-CNN modelinin etiketlenmiş görüntülerle eğitilmesi.
- Eğitilen modelin bağımsız test görüntülerinde değerlendirilmesi.
- Tahmin edilen bölgelerin kutu ve maskelerle görselleştirilmesi.
- Model performansının uygun değerlendirme metrikleriyle ölçülmesi.
- Elde edilen sonuçların sayısal ve görsel olarak raporlanması.

## 3. Projenin Kapsamı

### 3.1. Sagittal MR Görüntüleri

Sagittal kesit, omurganın yandan görüntülendiği MR düzlemidir. Bu görüntüler üzerinden omurların dizilimi, disklerin yapısı ve anatomik bölgeler incelenebilir.

İlk çalışan sürümde modelin eğitimi ve değerlendirilmesi sagittal görüntüler üzerinden gerçekleştirilmiştir.

### 3.2. Aksiyel MR Görüntüleri

Aksiyel kesit, omurganın enine kesit şeklinde görüntülendiği MR düzlemidir. Bu görüntüler fıtık bölgelerinin çevre anatomik yapılarla ilişkisinin incelenmesini sağlar.

Aksiyel görüntülerin modele dahil edilmesi sonraki geliştirme aşamalarında değerlendirilecektir.

### 3.3. Çalışmanın Sınırları

- İlk çalışan sürümde sagittal MR görüntüleri kullanılmıştır.
- Model olarak Mask R-CNN tercih edilmiştir.
- Görüntülerdeki bölgeler poligon anotasyonlarıyla etiketlenmiştir.
- Model hem nesne tespiti hem de örnek düzeyinde segmentasyon gerçekleştirmektedir.
- Aksiyel görüntülerle kapsamın genişletilmesi sonraki aşamalara bırakılmıştır.
- Klinik tanı veya tedavi önerisi verilmemektedir.

## 4. Kullanılan Yöntem ve Teknikler

### 4.1. Veri Setinin Hazırlanması

Projede bel MR görüntüleri ve bu görüntülere ait LabelMe JSON anotasyonları kullanılmıştır.

Veriler eğitim ve test kümelerine ayrılmıştır. İlk çalışan sürümün COCO veri seti, sagittal görüntüler filtrelenerek hazırlanmıştır.

**Veri seti bilgileri:**

| Özellik | Eğitim | Test |
|---|---:|---:|
| Görüntü sayısı | 319 | 95 |
| Anotasyon sayısı | 2521 | 661 |

Toplam 414 görüntü ve 3182 anotasyon üzerinden ilk çalışan sürümün veri seti oluşturulmuştur.

### 4.2. Veri Ön İşleme

Model eğitiminden önce görüntüler ve anotasyonlar uygun formata dönüştürülmüştür.

Bu aşamada:

- Görüntü dosyaları kontrol edilmiştir.
- LabelMe JSON dosyaları okunmuştur.
- Poligon anotasyonları işlenmiştir.
- Görüntü ve anotasyon bilgileri COCO JSON formatına dönüştürülmüştür.
- Eğitim ve test veri kümeleri hazırlanmıştır.

### 4.3. Görüntülerin Etiketlenmesi

Görüntüler LabelMe aracı kullanılarak poligon şeklinde etiketlenmiştir.

Poligon anotasyonları, görüntü üzerindeki ilgili bölgelerin sınırlarını belirlemek amacıyla kullanılmıştır. Bu anotasyonlar COCO formatına dönüştürülerek Mask R-CNN modelinin eğitiminde kullanılmıştır.

### 4.4. Model Mimarisi

Projede Mask R-CNN modeli kullanılmıştır.

Modelin temel mimari özellikleri:

| Özellik | Kullanılan yapı |
|---|---|
| Model | Mask R-CNN |
| Backbone | ResNet-50 |
| Özellik çıkarımı | Feature Pyramid Network (FPN) |
| Model altyapısı | Detectron2 |
| Anotasyon formatı | COCO JSON |
| Sınıf sayısı | 14 |
| Eğitim iterasyonu | 3000 |

Mask R-CNN, nesne tespitinin yanı sıra görüntüdeki nesnelerin piksel seviyesinde segmentasyonunu da gerçekleştirebilmektedir.

### 4.5. Modelin Eğitilmesi

Model, hazırlanan COCO formatındaki eğitim veri seti kullanılarak Detectron2 altyapısında eğitilmiştir.

Eğitim sürecinde:

- ResNet-50 + FPN tabanlı Mask R-CNN mimarisi kullanılmıştır.
- Eğitim 3000 iterasyon üzerinden gerçekleştirilmiştir.
- Model 14 sınıf üzerinde eğitilmiştir.
- Eğitim tamamlandığında model ağırlıkları kaydedilmiştir.

Eğitim sonucunda elde edilen model ağırlıkları `model_final.pth` dosyasında saklanmıştır.

### 4.6. Modelin Test Edilmesi

Eğitilen model, eğitim sürecinde kullanılmayan sagittal test görüntüleri üzerinde çalıştırılmıştır.

Modelin tahminleri görüntüler üzerinde sınırlayıcı kutular ve segmentasyon maskeleriyle gösterilmiştir.

Ayrıca tahmin sonuçları CSV ve JSON formatlarında kaydedilmiştir.

## 5. Başarı Ölçütleri ve Performans Değerlendirmesi

Modelin performansını değerlendirmek amacıyla Precision, Recall, F1-score, IoU ve mAP metrikleri kullanılmıştır.

### 5.1. Precision (Kesinlik)

Modelin pozitif olarak tahmin ettiği bölgelerin ne kadarının doğru olduğunu gösterir.

### 5.2. Recall (Duyarlılık)

Gerçekte bulunan pozitif bölgelerin ne kadarının model tarafından tespit edildiğini gösterir.

### 5.3. F1-score

Precision ve Recall değerlerinin harmonik ortalamasıdır. Modelin kesinlik ve duyarlılık performansını birlikte değerlendirmek için kullanılır.

### 5.4. IoU (Intersection over Union)

Tahmin edilen maske veya bölge ile gerçek anotasyon arasındaki örtüşme oranını gösterir. Değer 1'e yaklaştıkça örtüşme artar.

### 5.5. mAP (Mean Average Precision)

Modelin nesne tespit ve segmentasyon performansını değerlendirmek için kullanılan temel ölçütlerden biridir.

- **mAP@0.50:** IoU eşiği 0.50 olarak belirlendiğinde hesaplanan ortalama kesinliktir.
- **mAP@0.50:0.95:** 0.50 ile 0.95 arasındaki farklı IoU eşiklerinde hesaplanan ortalama kesinliktir.

### 5.6. İlk Değerlendirme Sonuçları

İlk çalışan sürümde iki ayrı değerlendirme gerçekleştirilmiştir.

**A. Özel maske eşleştirme değerlendirmesi**

302 test JSON dosyası üzerinde gerçekleştirilen sınıf ayrımı yapılmayan maske eşleştirme değerlendirmesinde elde edilen sonuçlar:

| Metrik | Sonuç |
|---|---:|
| İşlenen test JSON sayısı | 302 |
| True Positive (TP) | 1290 |
| False Positive (FP) | 246 |
| False Negative (FN) | 144 |
| Precision | %83,98 |
| Recall | %89,96 |
| F1-score | %86,87 |
| Ortalama IoU | %85,61 |

Bu değerlendirmede tahmin edilen maskeler ile gerçek maskeler karşılaştırılmıştır. Eşleştirme sınıf ayrımı yapılmadan gerçekleştirilmiştir. Dolayısıyla sonuçlar sınıf bazlı sınıflandırma başarısı olarak yorumlanmamalıdır.

**B. COCOEvaluator ile mAP değerlendirmesi**

95 sagittal test görüntüsü üzerinde Detectron2 COCOEvaluator kullanılarak Bounding Box ve Segmentasyon değerlendirmesi gerçekleştirilmiştir.

| Metrik | Bounding Box | Segmentasyon |
|---|---:|---:|
| mAP@0.50:0.95 | %9,20 | %9,31 |
| mAP@0.50 | %16,41 | %15,75 |
| mAP@0.75 | %9,36 | %10,25 |
| APs | %6,19 | %5,00 |
| APm | %12,67 | %18,08 |
| APl | Hesaplanamadı | Hesaplanamadı |

APl değerinin hesaplanamamasının nedeni test kümesinde ilgili büyük nesne örneklerinin bulunmamasıdır.

**Değerlendirme notu:** Özel maske eşleştirme sonuçları ile COCO mAP sonuçları farklı veri kapsamları ve değerlendirme yöntemleri kullanılarak elde edilmiştir. Bu nedenle doğrudan birbirleriyle karşılaştırılmamalıdır. Recall ve F1-score değerleri sınıf ayrımı yapılmayan özel maske değerlendirmesine, mAP değerleri ise COCOEvaluator değerlendirmesine aittir.

## 6. Veri Seti ve Sınıflar

İlk çalışan sürümde COCO veri seti 14 kategoriden oluşmaktadır.

Kullanılan sınıflar:

1. Bulging
2. Ekstrüzyon
3. Hastalıklı
4. Lumbar 1
5. Lumbar 2
6. Lumbar 3
7. Lumbar 4
8. Lumbar 5
9. Protrüzyon
10. Sacral 1
11. Sağlıklı
12. Torakal 10
13. Torakal 11
14. Torakal 12

**Veri setiyle ilgili sınırlılıklar:**

- Sınıfların anotasyon sayıları birbirinden farklıdır.
- Bazı sınıflar test veri setinde hiç bulunmamaktadır.
- Bu nedenle bütün sınıflar için ayrı ayrı güvenilir AP değerleri hesaplanamamaktadır.
- Hasta bazlı eğitim/test ayrımının doğruluğu henüz kesin olarak doğrulanmamıştır.

## 7. Kullanılan Teknolojiler ve Araçlar

| Teknoloji | Kullanım amacı |
|---|---|
| Python | Model geliştirme ve veri işleme |
| PyTorch | Derin öğrenme altyapısı |
| Detectron2 | Mask R-CNN modelinin uygulanması |
| Mask R-CNN | Nesne tespiti ve segmentasyon |
| ResNet-50 | Özellik çıkarımı |
| FPN | Çok ölçekli özellik çıkarımı |
| LabelMe | Görüntülerin poligonlarla etiketlenmesi |
| COCO JSON | Görüntü ve anotasyon bilgilerinin saklanması |
| OpenCV | Görüntü işleme |
| Pillow | Görüntü okuma ve düzenleme |
| NumPy | Sayısal işlemler |
| Google Colab | Model eğitimi ve deney ortamı |
| Google Drive | Veri ve model dosyalarının saklanması |
| GitHub | Proje kodlarının ve dokümantasyonun paylaşılması |

## 8. Proje Geliştirme Aşamaları

1. Literatür araştırmasının yapılması.
2. Bel MR görüntülerinin ve anotasyonların incelenmesi.
3. Görüntülerin LabelMe ile etiketlenmesi.
4. LabelMe anotasyonlarının COCO formatına dönüştürülmesi.
5. Eğitim ve test veri kümelerinin hazırlanması.
6. Mask R-CNN model mimarisinin oluşturulması.
7. Modelin eğitim veri seti üzerinde eğitilmesi.
8. Model ağırlıklarının kaydedilmesi.
9. Test görüntülerinde tahmin yapılması.
10. Performans metriklerinin hesaplanması.
11. Tahmin sonuçlarının görselleştirilmesi.
12. Sonuçların raporlanması ve projenin geliştirilmesi.

## 9. Projenin Mevcut Durumu

Proje kapsamında bel MR görüntüleri işlenmiş ve LabelMe aracı kullanılarak görüntüler üzerindeki ilgili bölgeler poligonlarla etiketlenmiştir.

Etiketler COCO JSON formatına dönüştürülerek eğitim ve test veri kümeleri hazırlanmıştır.

Detectron2 altyapısı kullanılarak ResNet-50 + FPN mimarisine sahip Mask R-CNN modeli eğitilmiş ve eğitim sonucunda model ağırlıkları kaydedilmiştir.

Eğitilen model test görüntüleri üzerinde çalıştırılmış, tahmin edilen bölgeler sınırlayıcı kutular ve segmentasyon maskeleriyle görselleştirilmiştir.

İlk değerlendirme aşamasında özel maske eşleştirme yöntemiyle Precision, Recall, F1-score ve IoU değerleri; COCOEvaluator ile ise Bounding Box ve Segmentasyon mAP değerleri elde edilmiştir.

## 10. Sistem Blok Şeması

Projenin genel çalışma akışı aşağıdaki aşamalardan oluşmaktadır.

<img width="252" height="1019" alt="68030e88-411c-4074-a9a3-ec8b5f7f7723" src="https://github.com/user-attachments/assets/9dd5bc44-8d09-403b-a938-b387630011b6" />


### 10.1. Blokların Girdi, İşlem ve Çıktıları

| Aşama | Girdi | Yapılan işlem | Çıktı |
|---|---|---|---|
| 1. Görüntülerin alınması | Bel MR görüntüleri | Görüntülerin veri setine aktarılması | Ham MR görüntüleri |
| 2. Ön işleme | Ham MR görüntüleri | Görüntülerin kontrol edilmesi ve hazırlanması | İşlenmeye hazır görüntüler |
| 3. Veri etiketleme | MR görüntüleri | LabelMe ile poligon anotasyonu | JSON anotasyonları |
| 4. Veri seti hazırlama | Görüntüler ve JSON dosyaları | COCO formatına dönüştürme | Eğitim ve test veri setleri |
| 5. Model eğitimi | Eğitim görüntüleri ve anotasyonlar | Mask R-CNN eğitimi | Eğitilmiş model ağırlıkları |
| 6. Test ve değerlendirme | Test görüntüleri ve model | Tahminlerin gerçek anotasyonlarla karşılaştırılması | Performans metrikleri |
| 7. Görselleştirme | Test görüntüleri ve tahminler | Kutu ve maskelerin görüntüye işlenmesi | Tahmin görselleri |

## 11. İlk Çalışan Sürümün Görsel Sonuçları


### 11.1. İlk Tahmin Örneği

<img width="295" height="295" alt="ff45350e-a513-4c63-b923-a6071314a133" src="https://github.com/user-attachments/assets/1897cd28-f384-4750-b128-cda90accc322" />

### 11.2. Farklı Görüntülerde Tahmin Örnekleri

<img width="295" height="295" alt="e71509e7-e80d-4d37-836b-44f1925d6fbe" src="https://github.com/user-attachments/assets/3705f697-8d6c-4055-80e7-ba8f7e7f4624" />
<img width="595" height="291" alt="Resim1" src="https://github.com/user-attachments/assets/a5ba1a8d-1bcc-46f5-a3cf-8ae78eb6e146" />


### 11.3. Model Değerlendirme Sonuçları
<img width="1772" height="888" alt="Mask R-CNN COCO Değerlendirme Sonuçları" src="https://github.com/user-attachments/assets/72508bfe-96a1-49c3-98e5-f23a320f99b1" />
<img width="779" height="404" alt="image" src="https://github.com/user-attachments/assets/cfbaf007-c3a8-418e-829a-e1ab2c1f70ea" />


## 12. Kurulum

### 12.1. Gereksinimler

- Python
- PyTorch
- Detectron2
- OpenCV
- Pillow
- NumPy
- Google Colab veya uyumlu bir Python ortamı

### 12.2. Google Colab Üzerinde Çalıştırma

1. Proje notebook dosyasını Google Colab üzerinden açın.
2. Google Drive bağlantısını gerçekleştirin.
3. Gerekli kütüphaneleri yükleyin.
4. COCO veri setini hazırlama hücrelerini çalıştırın.
5. Eğitilmiş model ağırlıklarını yükleyin.
6. Test görüntüleri üzerinde tahmin işlemini başlatın.

Detectron2 kurulumu:

```bash
python -m pip install 'git+https://github.com/facebookresearch/detectron2.git'
```

### 12.3. İlk Çıktı

Model başarıyla çalıştırıldığında test görüntüleri üzerinde tahminler oluşturulur.

Sistem çıktıları:

- Tahmin edilen sınıflar.
- Tahmin güven skorları.
- Sınırlayıcı kutu koordinatları.
- Segmentasyon maskeleri.
- Görselleştirilmiş MR görüntüleri.
- CSV formatında tahmin sonuçları.
- JSON formatında değerlendirme sonuçları.

<img width="295" height="295" alt="692a727e-be0d-45ef-83ec-2d98f2964a3d" src="https://github.com/user-attachments/assets/99380917-c665-490f-8c31-b49993d87701" />

## 13. Dosya ve Sonuçların Saklanması

Eğitim ve değerlendirme sonucunda elde edilen dosyalar Google Drive üzerinde saklanmıştır.

Önemli dosyalar:

| Dosya | Açıklama |
|---|---|
| `config.yaml` | Model yapılandırma dosyası |
| `model_final.pth` | Eğitilmiş model ağırlıkları |
| `annotations.json` | COCO anotasyon dosyaları |
| `map_sonuclari.json` | COCO değerlendirme sonuçları |
| `tahmin_sonuclari.csv` | Model tahmin sonuçları |
| `tahmin_gorselleri/` | Görselleştirilmiş tahminler |

## 14. Bilinen Sorunlar ve Geliştirme Alanları

İlk çalışan sürümde elde edilen sonuçlar, modelin geliştirilmesi gereken bazı alanları olduğunu göstermektedir.

- Veri setindeki sınıf dağılımı dengeli değildir.
- Test veri setinde bazı sınıflar bulunmamaktadır.
- Bazı sınıflarda yeterli sayıda anotasyon bulunmadığından modelin öğrenme performansı sınırlı olabilir.
- Hasta bazlı veri ayrımı henüz doğrulanmamıştır.
- Özel maske eşleştirme metrikleri sınıf ayrımı yapmamaktadır.
- COCO mAP sonuçları ilk sürümde düşük seviyededir.
- Aksiyel görüntüler henüz ilk çalışan sürümün değerlendirmesine dahil edilmemiştir.

### Gelecekte Yapılması Planlanan İyileştirmeler

- Sınıf dağılımının dengelenmesi.
- Eksik sınıflar için daha fazla anotasyon hazırlanması.
- Hasta bazlı veri ayrımının doğrulanması.
- Model hiperparametrelerinin iyileştirilmesi.
- Daha kapsamlı test ve değerlendirme yapılması.
- Aksiyel MR görüntülerinin sisteme dahil edilmesi.
- Farklı derin öğrenme modellerinin karşılaştırılması.
- Kullanıcıların MR görüntüsü yükleyebileceği basit bir arayüz geliştirilmesi.

## 15. Etik İlkeler ve Kullanım Sınırları

Projede kullanılan MR görüntülerinin gizliliği korunmalıdır. Hasta kimliğini belirleyebilecek kişisel bilgiler paylaşılmamalıdır.

Veri setinin kullanım koşulları ve gerekli izinler gözetilmelidir.

Geliştirilen sistem akademik araştırma ve prototip geliştirme amacı taşımaktadır. Tek başına klinik tanı koymak, tedavi kararı vermek veya sağlık profesyonellerinin değerlendirmesinin yerine geçmek amacıyla kullanılamaz.

## 16. Lisans ve Katkı

Bu proje akademik çalışma ve bitirme projesi kapsamında geliştirilmiştir.

Projeye ilişkin kod, dokümantasyon ve sonuçların paylaşımı veri setinin lisans ve kullanım koşullarına uygun şekilde gerçekleştirilecektir.
