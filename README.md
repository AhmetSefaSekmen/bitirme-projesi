#  Bel MR Görüntülerinde Derin Öğrenme ile Bel Fıtığı Tespiti

**Proje Sahibi:** Ahmet Sefa Sekmen

**Proje Alanı:** Yapay Zekâ, Derin Öğrenme ve Tıbbi Görüntü İşleme

**Kullanılacak Model:** YOLO (You Only Look Once)

**Görüntüleme Yöntemleri:** Aksiyel ve Sagital Bel MR Görüntüleri

**Ana Başarı Ölçütü:** mAP@0.5-Recall

---

## 1. Proje Hakkında

Bu projenin amacı, bel MR görüntülerinde bulunan bel fıtığı bölgelerinin derin öğrenme yöntemleri kullanılarak otomatik olarak tespit edilmesidir.

Proje kapsamında, YOLO (You Only Look Once) tabanlı nesne tespit modeli kullanılarak aksiyel ve sagital düzlemde elde edilen bel MR görüntülerinin analiz edilmesi hedeflenmektedir.

Bel fıtığının farklı görüntüleme düzlemlerinde farklı anatomik özellikler gösterebilmesi nedeniyle çalışmada her iki kesit düzlemi de değerlendirilecektir. Böylece fıtık bölgelerinin farklı açılardan incelenmesi ve modelin tespit performansının her iki düzlemde ayrı ayrı analiz edilmesi amaçlanmaktadır.

Model tarafından tespit edilen fıtık bölgeleri, sınırlayıcı kutular (Bounding Box) aracılığıyla görüntüler üzerinde işaretlenecektir.

Proje, tıbbi görüntülerin yapay zekâ destekli analizine yönelik bir araştırma ve prototip geliştirme çalışmasıdır.

## 2. Projenin Amacı ve Hedefleri

Projenin temel amacı, aksiyel ve sagital bel MR görüntülerinde fıtık bölgelerini otomatik olarak tespit edebilen YOLO tabanlı bir derin öğrenme modeli geliştirmektir.

Bu doğrultuda belirlenen hedefler:

- Bel MR görüntülerinde aksiyel ve sagital kesitlerin incelenmesi.
- Projeye uygun, etiketli ve kullanım izni bulunan veri setinin belirlenmesi.
- Fıtık bölgelerinin sınırlayıcı kutular kullanılarak etiketlenmesi.
- Görüntülerin YOLO modelinin kullanabileceği formata dönüştürülmesi.
- YOLO modelinin etiketlenmiş MR görüntüleriyle eğitilmesi.
- Modelin daha önce görmediği görüntüler üzerinde test edilmesi.
- Aksiyel ve sagital görüntülerde elde edilen sonuçların ayrı ayrı değerlendirilmesi.
- Modelin genel tespit performansının ölçülmesi.

## 3. Projenin Kapsamı

Proje kapsamında iki farklı MR kesit düzlemi kullanılacaktır:

### 3.1. Sagital MR Kesitleri

Sagital kesit, omurganın yandan görüntülendiği MR düzlemidir. Bu görüntüler üzerinden omurların dizilimi, disklerin yapısı ve fıtığın omurga boyunca uzanımı incelenebilir.

### 3.2. Aksiyel MR Kesitleri

Aksiyel kesit, omurganın enine kesit şeklinde görüntülendiği MR düzlemidir. Bu görüntüler üzerinden disklerin omurga kanalına doğru uzanımı ve fıtığın çevre anatomik yapılarla ilişkisi incelenebilir.

### 3.3. Çalışmanın Sınırları

- Çalışmada ilk aşamada yalnızca YOLO tabanlı bir nesne tespit modeli kullanılacaktır.
- Aksiyel ve sagital bel MR görüntüleri değerlendirilecektir.
- Fıtık bölgeleri sınırlayıcı kutularla işaretlenecektir.
- Modelin iki farklı kesit düzlemindeki performansı karşılaştırılacaktır.
- Birden fazla derin öğrenme modelinin karşılaştırılması ilk aşamada kapsam dışında tutulacaktır.
- Klinik tanı koyma veya tedavi önerme hedeflenmemektedir.
- Üç boyutlu görselleştirme yalnızca temel model geliştirme ve değerlendirme aşamaları tamamlandıktan sonra, zaman kalması durumunda ele alınacaktır.

## 4. Kullanılacak Yöntem ve Teknikler

Projenin geliştirilmesi birbirini takip eden aşamalardan oluşacaktır.

### 4.1. Veri Setinin Belirlenmesi

Aksiyel ve sagital bel MR görüntülerini içeren, etiketleme ve model eğitimi için uygun, kullanım izni bulunan bir veri seti araştırılacaktır.

Veri setinin görüntü kalitesi, etiket bilgileri ve kullanım koşulları incelenecektir.

**Veri setinin adı:** Henüz belirlenmedi.

### 4.2. Veri Ön İşleme

Belirlenen MR görüntüleri model eğitimine uygun hale getirilecektir.

Bu aşamada:

- Görüntülerin uygun formata dönüştürülmesi,
- Görüntü boyutlarının düzenlenmesi,
- Gerekli ön işleme işlemlerinin uygulanması,
- Görüntü ve etiket dosyalarının hazırlanması gerçekleştirilecektir.

### 4.3. Görüntülerin Etiketlenmesi

Aksiyel ve sagital MR görüntülerinde bulunan fıtık bölgeleri sınırlayıcı kutular (Bounding Box) kullanılarak işaretlenecektir.

Etiketleme işlemi sonucunda görüntülerdeki fıtık bölgelerinin konumlarını belirten koordinat bilgileri oluşturulacaktır.

Etiket dosyaları YOLO modelinin kullanabileceği formata dönüştürülecektir.

### 4.4. YOLO Modelinin Eğitilmesi

Etiketleme ve ön işleme işlemleri tamamlandıktan sonra YOLO tabanlı nesne tespit modeli eğitilecektir.

Modelin hem aksiyel hem de sagital MR görüntülerindeki fıtık bölgelerini öğrenmesi hedeflenmektedir.

Eğitim sürecinde:
- Eğitim veri seti kullanılacaktır.
- Doğrulama veri seti ile modelin öğrenme süreci takip edilecektir.
- Modelin tespit sonuçları incelenecektir.
- Eğitim sürecindeki hata ve performans değerleri değerlendirilecektir.

### 4.5. Modelin Test Edilmesi

Eğitilen model, eğitim ve doğrulama aşamalarında kullanılmamış bağımsız test veri seti üzerinde değerlendirilecektir.

Aksiyel ve sagital görüntülerdeki tespit sonuçları ayrı ayrı incelenecek ve modelin genel performansı analiz edilecektir.

## 5. Başarı Ölçütleri ve Performans Değerlendirmesi

Modelin performansını değerlendirmek için Recall (Duyarlılık), IoU ve mAP@0.5 ölçütleri kullanılacaktır.

**1. Recall (Duyarlılık):** Gerçekte fıtık bulunan bölgelerin model tarafından ne kadarının doğru tespit edildiğini gösterir. Bu ölçüt, modelin fıtıklı bölgeleri gözden kaçırma durumunu değerlendirmek açısından önemlidir.

**2. IoU (Intersection over Union):** Modelin tahmin ettiği fıtık bölgesini gösteren sınırlayıcı kutu ile gerçek etiket kutusunun ne kadar örtüştüğünü ölçer. IoU değeri 1'e yaklaştıkça tahmin edilen kutunun gerçek bölgeyle örtüşmesi artar.

**3. mAP@0.5 (Mean Average Precision):** Modelin nesne tespit başarısını ölçmek için kullanılır. Tahmin edilen kutuların doğru kabul edilmesi için IoU değerinin en az 0.5 olması beklenir. mAP@0.5 değeri yükseldikçe modelin tespit performansı artar.

Bu ölçütler kullanılarak YOLO modelinin aksiyel ve sagital bel MR görüntülerindeki fıtık bölgelerini tespit etme başarısı değerlendirilecektir.

Hedef başarı değeri, ilk deneysel sonuçlar elde edildikten sonra belirlenecektir.

**Veri ayrımı:** Aynı hastaya ait görüntülerin eğitim, doğrulama ve test kümelerine dağıtılmamasına dikkat edilecektir. Böylece modelin daha önce görmediği hastalara ait görüntülerdeki performansı daha güvenilir şekilde değerlendirilebilecektir.

## 6. Veri Seti ve Etik İlkeler

Projede kullanılacak veri setinin aksiyel ve sagital bel MR görüntülerini içermesi, etiketleme işlemine uygun olması ve kullanım izni bulunması gerekmektedir.

- **Veri setinin adı:** Henüz belirlenmedi.
- **Görüntü türü:** Aksiyel ve sagital bel MR görüntüleri.
- **Etiketleme yöntemi:** Sınırlayıcı kutu (Bounding Box).
- **Etiket formatı:** YOLO formatı.
- **Veri kullanım koşulları:** Lisans ve kullanım izinleri kontrol edilecektir.

**Etik ve gizlilik:** Hasta verilerinin kullanılması durumunda gerekli etik kurul onayları ve veri kullanım izinleri alınmalıdır. Kişisel sağlık verilerinin gizliliği korunmalı ve kimlik belirleyici bilgiler kullanılmamalıdır.

## 7. Kullanılacak Teknolojiler ve Araçlar

| Teknoloji | Kullanım Amacı |
|---|---|
| Python | Model geliştirme ve veri işleme |
| YOLO | Fıtık bölgelerinin nesne tespiti |
| OpenCV | Görüntü işleme |
| Labelme | Görüntü etiketleme |
| Google Colab | Model eğitimi ve deneyler |
| GitHub | Proje kodlarının ve ilerlemenin saklanması |

## 8. Proje Geliştirme Aşamaları

Projenin geliştirme süreci aşağıdaki aşamalardan oluşacaktır:

1. Literatür araştırması ve temel kavramların incelenmesi.
2. Aksiyel ve sagital MR veri setlerinin araştırılması.
3. Uygun veri setinin belirlenmesi.
4. Görüntülerin incelenmesi ve fıtık bölgelerinin etiketlenmesi.
5. Etiketlerin YOLO formatına dönüştürülmesi.
6. YOLO modelinin eğitilmesi.
7. Modelin bağımsız test veri setinde değerlendirilmesi.
8. Aksiyel ve sagital sonuçların karşılaştırılması.
9. Sonuçların analiz edilmesi ve proje raporunun hazırlanması.

## 9. Projenin Beklenen Çıktıları

Proje sonunda:

- Aksiyel ve sagital bel MR görüntülerinde fıtık tespiti gerçekleştirebilen bir YOLO modeli geliştirilmesi,
- Fıtık bölgelerinin sınırlayıcı kutularla işaretlenmesi,
- İki farklı görüntüleme düzlemindeki model performansının değerlendirilmesi,
- Modelin test sonuçlarının ve performans metriklerinin raporlanması,
- Tespit sonuçlarının görsel olarak sunulması hedeflenmektedir.

Geliştirilecek sistemin, tıbbi görüntülerin yapay zekâ destekli analizine yönelik akademik çalışmalara katkı sağlaması amaçlanmaktadır.

---

## 10. Sistem Blok Şeması

Projenin genel çalışma akışı, MR görüntülerinin elde edilmesinden model sonuçlarının görselleştirilmesine kadar birbirini takip eden yedi aşamadan oluşmaktadır.

<img width="252" height="1019" alt="image" src="https://github.com/user-attachments/assets/5cba2432-3890-4320-9f05-4622fd50d18d" />


### 10.1. Blokların Girdi, İşlem ve Çıktıları

| Aşama | Girdi | Yapılan İşlem | Çıktı |
|---|---|---|---|
| 1. MR Görüntülerinin Alınması | Sagittal ve aksiyel bel MR görüntüleri | Görüntülerin veri setine aktarılması | Ham MR görüntüleri |
| 2. Ön İşleme | Ham MR görüntüleri | Görüntü boyutlarının kontrol edilmesi, uygun formata dönüştürülmesi | İşlenmeye hazır MR görüntüleri |
| 3. Veri Etiketleme | MR görüntüleri | Labelme ile ilgili bölgelerin poligon şeklinde işaretlenmesi | Etiketlenmiş görüntüler ve JSON dosyaları |
| 4. Veri Setinin Hazırlanması | Görüntüler ve JSON anotasyonları | COCO formatına dönüştürme ve eğitim/test ayrımı | Eğitime hazır veri seti |
| 5. Model Eğitimi | Eğitim görüntüleri ve anotasyonlar | YOLO ve Mask R-CNN modellerinin uygulanması | Eğitilmiş model ağırlıkları |
| 6. Test ve Performans Değerlendirmesi | Test görüntüleri ve eğitilmiş modeller | Tahminlerin gerçek etiketlerle karşılaştırılması | Performans ölçüm sonuçları |
| 7. Sonuçların Görselleştirilmesi | Test görüntüleri ve model tahminleri | Fıtık bölgelerinin kutu ve maskelerle gösterilmesi | Görselleştirilmiş MR görüntüleri |

## 11. Kullanılan Malzeme ve Veri Listesi

Proje kapsamında kullanılan veri kaynakları, yazılım araçları ve kütüphaneler aşağıda verilmiştir.

| Malzeme / Veri | Adet / Sürüm | Görevi | Elde Edilme Durumu |
|---|---|---|---|
| Bel MR görüntüleri | Sagittal ve aksiyel | Modelin giriş verileri | Mevcut |
| Labelme | Kullanılan sürüm | Görüntülerin poligon ile etiketlenmesi | Kullanıldı |
| Python | Kullanılan sürüm | Yazılım geliştirme dili | Kullanıldı |
| Google Colab | - | Model geliştirme ve eğitim ortamı | Kullanıldı |
| PyTorch | Kullanılan sürüm | Derin öğrenme altyapısı | Kullanıldı |
| Detectron2 | - | Mask R-CNN modelinin uygulanması | Kullanıldı |
| YOLO | - | Fıtık bölgelerinin tespiti | Değerlendirilecek |
| COCO JSON | - | Görüntü ve anotasyon bilgilerinin saklanması | Hazırlandı |
| OpenCV | - | Görüntü işleme | Kullanılacak |
| Pillow | - | Görüntü okuma ve düzenleme | Kullanıldı |

## 12. Projenin Mevcut Durumu

Proje kapsamında bel MR görüntüleri incelenmiş, sagittal ve aksiyel görüntüler düzenlenmiş ve Labelme aracı kullanılarak görüntüler üzerindeki ilgili bölgelerin etiketlenmesine başlanmıştır. Etiketler COCO formatına dönüştürülerek eğitim ve test veri setleri hazırlanmıştır.

Mask R-CNN modeli Detectron2 altyapısı kullanılarak eğitilmiş ve model ağırlıkları kaydedilmiştir. Sonraki aşamada eğitilmiş modelin bağımsız test veri seti üzerinde değerlendirilmesi ve YOLO modeliyle karşılaştırılması planlanmaktadır.

## 13. Beklenen Sistem Çıktıları

- Bel MR görüntülerinde disk fıtığı bölgelerinin otomatik olarak tespit edilmesi.
- İlgili bölgelerin sınırlayıcı kutular ve segmentasyon maskeleriyle gösterilmesi.
- Sagittal ve aksiyel görüntülerdeki sonuçların ayrı ayrı incelenmesi.
- Modellerin performanslarının uygun değerlendirme metrikleriyle karşılaştırılması.
- Elde edilen sonuçların görsel ve sayısal olarak raporlanması.
