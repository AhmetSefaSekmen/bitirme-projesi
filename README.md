Bel MR Görüntülerinde Derin Öğrenme ile Bel Fıtığı ve Anatomik Yapıların Tespiti
Proje Sahibi: Ahmet Sefa Sekmen

Proje Alanı: Yapay Zekâ, Derin Öğrenme ve Tıbbi Görüntü İşleme

Kullanılan Model: Mask R-CNN (ResNet-50 + FPN)

Model Altyapısı: Detectron2

Görüntüleme Yöntemi: İlk çalışan sürümde sagittal bel MR görüntüleri

Veri Etiketleme: LabelMe – Poligon anotasyonları

Anotasyon Formatı: COCO JSON
##2. Proje Hakkında

Bu projenin amacı, bel MR görüntülerinde bulunan anatomik yapıların ve ilgili bölgelerin derin öğrenme yöntemleri kullanılarak otomatik olarak tespit edilmesi ve segmentasyonunun gerçekleştirilmesidir.

Proje kapsamında Mask R-CNN tabanlı bir derin öğrenme modeli kullanılmıştır. Model, MR görüntülerindeki etiketlenmiş bölgeleri tespit ederek sınırlayıcı kutular ve segmentasyon maskeleri oluşturmaktadır.

Çalışmada öncelikle sagittal bel MR görüntüleri üzerinde bir model geliştirilmiş ve eğitilen modelin test görüntülerindeki performansı değerlendirilmiştir.

Proje, tıbbi görüntülerin yapay zekâ destekli analizine yönelik akademik bir araştırma ve prototip geliştirme çalışmasıdır. Klinik tanı veya tedavi amacı taşımamaktadır.

##3. Projenin Amacı ve Hedefleri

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
##4. Projenin Kapsamı

###4.1. Sagittal MR Görüntüleri

Sagittal kesit, omurganın yandan görüntülendiği MR düzlemidir. Bu görüntüler üzerinden omurların dizilimi, disklerin yapısı ve anatomik bölgeler incelenebilir.

İlk çalışan sürümde modelin eğitimi ve değerlendirilmesi sagittal görüntüler üzerinden gerçekleştirilmiştir.

###4.2. Aksiyel MR Görüntüleri

Aksiyel kesit, omurganın enine kesit şeklinde görüntülendiği MR düzlemidir. Bu görüntüler fıtık bölgelerinin çevre anatomik yapılarla ilişkisinin incelenmesini sağlar.

Aksiyel görüntülerin modele dahil edilmesi sonraki geliştirme aşamalarında değerlendirilecektir.

###4.3. Çalışmanın Sınırları
- İlk çalışan sürümde sagittal MR görüntüleri kullanılmıştır.
- Model olarak Mask R-CNN tercih edilmiştir.
- Görüntülerdeki bölgeler poligon anotasyonlarıyla etiketlenmiştir.
- Model hem nesne tespiti hem de örnek düzeyinde segmentasyon gerçekleştirmektedir.
- Aksiyel görüntülerle kapsamın genişletilmesi sonraki aşamalara bırakılmıştır.
- Klinik tanı veya tedavi önerisi verilmemektedir.
##5. Literatür Taraması ve Karşılaştırması

Bu bölümde, bel fıtığının tespiti ve segmentasyonu ile MR görüntülerinin derin öğrenme yöntemleriyle analizi üzerine yapılan çalışmalar incelenmiştir. Çalışmalar; kullanılan yöntemler, veri setleri ve bildirilen performans sonuçları bakımından karşılaştırılmıştır. Böylece mevcut projenin literatürdeki yeri ve geliştirilme alanları ortaya konulmuştur.

###5.1. Literatür Karşılaştırma Tablosu
No.	Çalışma	Kullanılan Yöntem	Veri Seti	Başlıca Sonuçlar	Mevcut Projeden Farkı
[1]	Qian et al. (2024)	U-Net, 3D ResNet18 ve Transformer tabanlı dikkat mekanizması ile MR görüntülerinde fıtık segmentasyonu	590 hasta (456 eğitim, 134 test). Sagittal ve transvers MR görüntüleri.	F1: 0,971 (sagittal), 0,903 (transvers). Dice: 0,774 (sagittal), 0,647 (transvers).	Çalışmada U-Net ve Transformer tabanlı yaklaşımlar kullanılmıştır. Bu projenin ilk çalışan sürümünde sagittal MR görüntüleri üzerinde ResNet-50 + FPN tabanlı Mask R-CNN kullanılmaktadır.
[2]	Sayed et al. (2025)	YOLOv8 ile bölge tespiti; CNN modelleri ve ağırlıklı topluluk yöntemiyle sınıflandırma ve segmentasyon	286 fıtıklı ve 111 normal hasta. Segmentasyon için 403 hasta. Sagittal T2W ve T2*W MR görüntüleri.	YOLOv8: %99,40 mAP50. Ağırlıklı topluluk: %95,74 mIoU ve %91,86 (metrik adı verilen kaynak notunda açıkça belirtilmemiştir).	Çalışmada YOLOv8 ve topluluk yöntemleri kullanılmıştır. Bu projenin ilk sürümünde Detectron2 altyapısıyla Mask R-CNN uygulanmıştır.
[3]	Prisilla et al. (2023)	YOLOv5x, YOLOv6 ve YOLOv7 modellerinin karşılaştırılması	110 hastadan elde edilen 550 T2 ağırlıklı sagittal MR görüntüsü (440 eğitim, 110 doğrulama).	YOLOv5x: mAP %89,30, duyarlılık %90, F1 %81,82.	Çalışmada YOLO modelleri karşılaştırılmıştır. Bu projenin mevcut sürümünde Mask R-CNN kullanılmakta; farklı modellerin karşılaştırılması sonraki geliştirme aşamalarında planlanmaktadır.
[4]	Chen et al. (2025)	YOLOv11n tabanlı KWC-YOLO; dinamik evrişim ve uzamsal kapılama mekanizması.	Klinik bel MR veri seti. Hasta ve görüntü sayısı sağlanan kaynak notunda belirtilmemiştir.	AP50: %86,7. AP95: %63,0. Hesaplama yükünde %36,5 azalma.	Çalışma bel MR görüntülerinde lomber spinal kanal darlığının derecelendirilmesine odaklanmaktadır. Bu proje ise bel fıtığı ve anatomik yapıların tespit ve segmentasyonunu hedeflemektedir.
[5]	Zhang et al. (2022)	ResNet-50 tabanlı Mask R-CNN ile omurga tespiti ve segmentasyonu.	250 ön-arka ve yan omurga röntgen görüntüsü; 170 eğitim, 11 doğrulama ve 70 test görüntüsü olarak bildirilmiştir.	Ön-arka: Segmentasyon doğruluğu %99,8; AP50 %96,8; AR %62,2. Yan: Segmentasyon doğruluğu %81,6; AP50 %83,8; AR %70,5.	Çalışmada röntgen görüntülerinde torakal ve lomber omurların konumlandırılması ele alınmıştır. Bu projede ise MR görüntülerinde disk fıtığı ve anatomik yapıların tespiti ve segmentasyonu hedeflenmektedir.


Veri ve metrik notları: Tabloya aktarılan sayısal sonuçlar sağlanan literatür notlarına dayanmaktadır; makalelerin tam metinleri üzerinden ayrıca doğrulanmalıdır. [2] numaralı çalışmada %91,86 değeri için kullanılan metrik adı netleştirilmelidir. [5] numaralı çalışmada bildirilen toplam görüntü sayısı 250 iken eğitim, doğrulama ve test sayılarının toplamı 251'dir; bu tutarsızlık orijinal yayından kontrol edilmelidir.

###5.2. Literatürün Değerlendirilmesi ve Projenin Konumu

İncelenen çalışmalar, derin öğrenme yöntemlerinin medikal görüntülerde nesne tespiti, sınıflandırma ve segmentasyon görevlerinde kullanılabildiğini göstermektedir. Bununla birlikte, çalışmalar farklı görüntüleme yöntemlerine, anatomik hedeflere ve model mimarilerine odaklanmaktadır. Bu nedenle bildirilen performans değerleri; veri setleri, etiketleme yöntemleri ve değerlendirme protokolleri dikkate alınmadan doğrudan karşılaştırılmamalıdır.

Bu projenin ilk çalışan sürümünde sagittal bel MR görüntüleri kullanılarak ResNet-50 + FPN tabanlı Mask R-CNN modeli Detectron2 altyapısında eğitilmiştir. Görüntüler LabelMe ile poligonlar kullanılarak etiketlenmiş ve anotasyonlar COCO JSON formatına dönüştürülmüştür. Aksiyel MR görüntülerinin sisteme dahil edilmesi ve farklı derin öğrenme modellerinin karşılaştırılması ise sonraki geliştirme aşamaları arasında yer almaktadır.

###5.3. IEEE Kaynakça

[1] J. Qian, G. Su, X. Shu, K. Shen, B. Chen, and X. Wang, “Lumbar disc herniation diagnosis using deep learning on MRI,” Journal of Radiation Research and Applied Sciences, vol. 17, 2024, Art. no. 100988, doi: 10.1016/j.jrras.2024.100988.

[2] M. A. Sayed, G. M. M. Rahman, M. S. Islam, M. A. Islam, J. Park, H. Ahmed, A. Hossain, and R. Shahrior, “Automatic detection, classification, and segmentation of sagittal MR images for diagnosing prolapsed lumbar intervertebral disc,” Scientific Reports, vol. 15, Art. no. 593, 2025, doi: 10.1038/s41598-024-84301-7.

[3] A. A. Prisilla, Y. L. Guo, Y.-K. Jan, C.-Y. Lin, F.-Y. Lin, B.-Y. Liau, J.-Y. Tsai, P. Ardhianto, Y. Pusparani, and C.-W. Lung, “An approach to the diagnosis of lumbar disc herniation using deep learning models,” Frontiers in Bioengineering and Biotechnology, vol. 11, Art. no. 1247112, 2023, doi: 10.3389/fbioe.2023.1247112.

[4] W. Chen, F. Wu, Y. Guo, W. Zhuang, H. Chen, J. Feng, and J. Wu, “KWC-YOLO: An efficient YOLO architecture for lumbar spinal stenosis grading through dynamic convolution and spatially-aware gating,” Computerized Medical Imaging and Graphics, 2025, doi: 10.1016/j.compmedimag.2025.102685.

[5] L. Zhang, J. Zhang, and S. Gao, “Region-based convolutional neural network-based spine model positioning of X-ray images,” Journal of Healthcare Engineering, 2022, Art. no. 7512445, doi: 10.1155/2022/7512445.
##5. Kullanılan Yöntem ve Teknikler

###5.1. Veri Setinin Hazırlanması

Projede bel MR görüntüleri ve bu görüntülere ait LabelMe JSON anotasyonları kullanılmıştır.

Veriler eğitim ve test kümelerine ayrılmıştır. İlk çalışan sürümün COCO veri seti, sagittal görüntüler filtrelenerek hazırlanmıştır.

Veri seti bilgileri:
Özellik	Eğitim	Test
Görüntü sayısı	319	95
Anotasyon sayısı	2521	661


Toplam 414 görüntü ve 3182 anotasyon üzerinden ilk çalışan sürümün veri seti oluşturulmuştur.

###5.2. Veri Ön İşleme

Model eğitiminden önce görüntüler ve anotasyonlar uygun formata dönüştürülmüştür.

Bu aşamada:
- Görüntü dosyaları kontrol edilmiştir.
- LabelMe JSON dosyaları okunmuştur.
- Poligon anotasyonları işlenmiştir.
- Görüntü ve anotasyon bilgileri COCO JSON formatına dönüştürülmüştür.
- Eğitim ve test veri kümeleri hazırlanmıştır.
###5.3. Görüntülerin Etiketlenmesi

Görüntüler LabelMe aracı kullanılarak poligon şeklinde etiketlenmiştir.

Poligon anotasyonları, görüntü üzerindeki ilgili bölgelerin sınırlarını belirlemek amacıyla kullanılmıştır. Bu anotasyonlar COCO formatına dönüştürülerek Mask R-CNN modelinin eğitiminde kullanılmıştır.

###5.4. Model Mimarisi

Projede Mask R-CNN modeli kullanılmıştır.

Modelin temel mimari özellikleri:
Özellik	Kullanılan yapı
Model	Mask R-CNN
Backbone	ResNet-50
Özellik çıkarımı	Feature Pyramid Network (FPN)
Model altyapısı	Detectron2
Anotasyon formatı	COCO JSON
Sınıf sayısı	14
Eğitim iterasyonu	3000


Mask R-CNN, nesne tespitinin yanı sıra görüntüdeki nesnelerin piksel seviyesinde segmentasyonunu da gerçekleştirebilmektedir.

###5.5. Modelin Eğitilmesi

Model, hazırlanan COCO formatındaki eğitim veri seti kullanılarak Detectron2 altyapısında eğitilmiştir.

Eğitim sürecinde:
- ResNet-50 + FPN tabanlı Mask R-CNN mimarisi kullanılmıştır.
- Eğitim 3000 iterasyon üzerinden gerçekleştirilmiştir.
- Model 14 sınıf üzerinde eğitilmiştir.
- Eğitim tamamlandığında model ağırlıkları kaydedilmiştir.
Eğitim sonucunda elde edilen model ağırlıkları model_final.pth dosyasında saklanmıştır.

###5.6. Modelin Test Edilmesi

Eğitilen model, eğitim sürecinde kullanılmayan sagittal test görüntüleri üzerinde çalıştırılmıştır.

Modelin tahminleri görüntüler üzerinde sınırlayıcı kutular ve segmentasyon maskeleriyle gösterilmiştir.

Ayrıca tahmin sonuçları CSV ve JSON formatlarında kaydedilmiştir.

##6. Başarı Ölçütleri ve Performans Değerlendirmesi

Modelin performansını değerlendirmek amacıyla Precision, Recall, F1-score, IoU ve mAP metrikleri kullanılmıştır.

###6.1. Precision (Kesinlik)

Modelin pozitif olarak tahmin ettiği bölgelerin ne kadarının doğru olduğunu gösterir.

###6.2. Recall (Duyarlılık)

Gerçekte bulunan pozitif bölgelerin ne kadarının model tarafından tespit edildiğini gösterir.

###6.3. F1-score

Precision ve Recall değerlerinin harmonik ortalamasıdır. Modelin kesinlik ve duyarlılık performansını birlikte değerlendirmek için kullanılır.

###6.4. IoU (Intersection over Union)

Tahmin edilen maske veya bölge ile gerçek anotasyon arasındaki örtüşme oranını gösterir. Değer 1'e yaklaştıkça örtüşme artar.

###6.5. mAP (Mean Average Precision)

Modelin nesne tespit ve segmentasyon performansını değerlendirmek için kullanılan temel ölçütlerden biridir.
- mAP@0.50: IoU eşiği 0.50 olarak belirlendiğinde hesaplanan ortalama kesinliktir.
- mAP@0.50:0.95: 0.50 ile 0.95 arasındaki farklı IoU eşiklerinde hesaplanan ortalama kesinliktir.
###6.6. İlk Değerlendirme Sonuçları

İlk çalışan sürümde iki ayrı değerlendirme gerçekleştirilmiştir.

A. Özel maske eşleştirme değerlendirmesi

302 test JSON dosyası üzerinde gerçekleştirilen sınıf ayrımı yapılmayan maske eşleştirme değerlendirmesinde elde edilen sonuçlar:
Metrik	Sonuç
İşlenen test JSON sayısı	302
True Positive (TP)	1290
False Positive (FP)	246
False Negative (FN)	144
Precision	%83,98
Recall	%89,96
F1-score	%86,87
Ortalama IoU	%85,61


Bu değerlendirmede tahmin edilen maskeler ile gerçek maskeler karşılaştırılmıştır. Eşleştirme sınıf ayrımı yapılmadan gerçekleştirilmiştir. Dolayısıyla sonuçlar sınıf bazlı sınıflandırma başarısı olarak yorumlanmamalıdır.

B. COCOEvaluator ile mAP değerlendirmesi

95 sagittal test görüntüsü üzerinde Detectron2 COCOEvaluator kullanılarak Bounding Box ve Segmentasyon değerlendirmesi gerçekleştirilmiştir.
Metrik	Bounding Box	Segmentasyon
mAP@0.50:0.95	%9,20	%9,31
mAP@0.50	%16,41	%15,75
mAP@0.75	%9,36	%10,25
APs	%6,19	%5,00
APm	%12,67	%18,08
APl	Hesaplanamadı	Hesaplanamadı


APl değerinin hesaplanamamasının nedeni test kümesinde ilgili büyük nesne örneklerinin bulunmamasıdır.

Değerlendirme notu: Özel maske eşleştirme sonuçları ile COCO mAP sonuçları farklı veri kapsamları ve değerlendirme yöntemleri kullanılarak elde edilmiştir. Bu nedenle doğrudan birbirleriyle karşılaştırılmamalıdır. Recall ve F1-score değerleri sınıf ayrımı yapılmayan özel maske değerlendirmesine, mAP değerleri ise COCOEvaluator değerlendirmesine aittir.

##7. Veri Seti ve Sınıflar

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
Veri setiyle ilgili sınırlılıklar:
- Sınıfların anotasyon sayıları birbirinden farklıdır.
- Bazı sınıflar test veri setinde hiç bulunmamaktadır.
- Bu nedenle bütün sınıflar için ayrı ayrı güvenilir AP değerleri hesaplanamamaktadır.
- Hasta bazlı eğitim/test ayrımının doğruluğu henüz kesin olarak doğrulanmamıştır.
##8. Kullanılan Teknolojiler ve Araçlar
Teknoloji	Kullanım amacı
Python	Model geliştirme ve veri işleme
PyTorch	Derin öğrenme altyapısı
Detectron2	Mask R-CNN modelinin uygulanması
Mask R-CNN	Nesne tespiti ve segmentasyon
ResNet-50	Özellik çıkarımı
FPN	Çok ölçekli özellik çıkarımı
LabelMe	Görüntülerin poligonlarla etiketlenmesi
COCO JSON	Görüntü ve anotasyon bilgilerinin saklanması
OpenCV	Görüntü işleme
Pillow	Görüntü okuma ve düzenleme
NumPy	Sayısal işlemler
Google Colab	Model eğitimi ve deney ortamı
Google Drive	Veri ve model dosyalarının saklanması
GitHub	Proje kodlarının ve dokümantasyonun paylaşılması


##9. Proje Geliştirme Aşamaları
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
##10. Projenin Mevcut Durumu

Proje kapsamında bel MR görüntüleri işlenmiş ve LabelMe aracı kullanılarak görüntüler üzerindeki ilgili bölgeler poligonlarla etiketlenmiştir.

Etiketler COCO JSON formatına dönüştürülerek eğitim ve test veri kümeleri hazırlanmıştır.

Detectron2 altyapısı kullanılarak ResNet-50 + FPN mimarisine sahip Mask R-CNN modeli eğitilmiş ve eğitim sonucunda model ağırlıkları kaydedilmiştir.

Eğitilen model test görüntüleri üzerinde çalıştırılmış, tahmin edilen bölgeler sınırlayıcı kutular ve segmentasyon maskeleriyle görselleştirilmiştir.

İlk değerlendirme aşamasında özel maske eşleştirme yöntemiyle Precision, Recall, F1-score ve IoU değerleri; COCOEvaluator ile ise Bounding Box ve Segmentasyon mAP değerleri elde edilmiştir.

##11. Sistem Blok Şeması

Projenin genel çalışma akışı aşağıdaki aşamalardan oluşmaktadır.

68030e88-411c-4074-a9a3-ec8b5f7f7723

###11.1. Blokların Girdi, İşlem ve Çıktıları
Aşama	Girdi	Yapılan işlem	Çıktı
1. Görüntülerin alınması	Bel MR görüntüleri	Görüntülerin veri setine aktarılması	Ham MR görüntüleri
2. Ön işleme	Ham MR görüntüleri	Görüntülerin kontrol edilmesi ve hazırlanması	İşlenmeye hazır görüntüler
3. Veri etiketleme	MR görüntüleri	LabelMe ile poligon anotasyonu	JSON anotasyonları
4. Veri seti hazırlama	Görüntüler ve JSON dosyaları	COCO formatına dönüştürme	Eğitim ve test veri setleri
5. Model eğitimi	Eğitim görüntüleri ve anotasyonlar	Mask R-CNN eğitimi	Eğitilmiş model ağırlıkları
6. Test ve değerlendirme	Test görüntüleri ve model	Tahminlerin gerçek anotasyonlarla karşılaştırılması	Performans metrikleri
7. Görselleştirme	Test görüntüleri ve tahminler	Kutu ve maskelerin görüntüye işlenmesi	Tahmin görselleri


##12. İlk Çalışan Sürümün Görsel Sonuçları

###12.1. İlk Tahmin Örneği

ff45350e-a513-4c63-b923-a6071314a133

###12.2. Farklı Görüntülerde Tahmin Örnekleri

e71509e7-e80d-4d37-836b-44f1925d6fbe Resim1

###12.3. Model Değerlendirme Sonuçları

Mask R-CNN COCO Değerlendirme Sonuçları image

##13. Kurulum

###13.1. Gereksinimler
- Python
- PyTorch
- Detectron2
- OpenCV
- Pillow
- NumPy
- Google Colab veya uyumlu bir Python ortamı
###13.2. Google Colab Üzerinde Çalıştırma
1. Proje notebook dosyasını Google Colab üzerinden açın.
2. Google Drive bağlantısını gerçekleştirin.
3. Gerekli kütüphaneleri yükleyin.
4. COCO veri setini hazırlama hücrelerini çalıştırın.
5. Eğitilmiş model ağırlıklarını yükleyin.
6. Test görüntüleri üzerinde tahmin işlemini başlatın.
Detectron2 kurulumu:
python -m pip install 'git+https://github.com/facebookresearch/detectron2.git'
###13.3. İlk Çıktı

Model başarıyla çalıştırıldığında test görüntüleri üzerinde tahminler oluşturulur.

Sistem çıktıları:
- Tahmin edilen sınıflar.
- Tahmin güven skorları.
- Sınırlayıcı kutu koordinatları.
- Segmentasyon maskeleri.
- Görselleştirilmiş MR görüntüleri.
- CSV formatında tahmin sonuçları.
- JSON formatında değerlendirme sonuçları.
692a727e-be0d-45ef-83ec-2d98f2964a3d

##14. Dosya ve Sonuçların Saklanması

Eğitim ve değerlendirme sonucunda elde edilen dosyalar Google Drive üzerinde saklanmıştır.

Önemli dosyalar:
Dosya	Açıklama
config.yaml	Model yapılandırma dosyası
model_final.pth	Eğitilmiş model ağırlıkları
annotations.json	COCO anotasyon dosyaları
map_sonuclari.json	COCO değerlendirme sonuçları
tahmin_sonuclari.csv	Model tahmin sonuçları
tahmin_gorselleri/	Görselleştirilmiş tahminler


##15. Bilinen Sorunlar ve Geliştirme Alanları

İlk çalışan sürümde elde edilen sonuçlar, modelin geliştirilmesi gereken bazı alanları olduğunu göstermektedir.
- Veri setindeki sınıf dağılımı dengeli değildir.
- Test veri setinde bazı sınıflar bulunmamaktadır.
- Bazı sınıflarda yeterli sayıda anotasyon bulunmadığından modelin öğrenme performansı sınırlı olabilir.
- Hasta bazlı veri ayrımı henüz doğrulanmamıştır.
- Özel maske eşleştirme metrikleri sınıf ayrımı yapmamaktadır.
- COCO mAP sonuçları ilk sürümde düşük seviyededir.
- Aksiyel görüntüler henüz ilk çalışan sürümün değerlendirmesine dahil edilmemiştir.
Gelecekte Yapılması Planlanan İyileştirmeler
- Sınıf dağılımının dengelenmesi.
- Eksik sınıflar için daha fazla anotasyon hazırlanması.
- Hasta bazlı veri ayrımının doğrulanması.
- Model hiperparametrelerinin iyileştirilmesi.
- Daha kapsamlı test ve değerlendirme yapılması.
- Aksiyel MR görüntülerinin sisteme dahil edilmesi.
- Farklı derin öğrenme modellerinin karşılaştırılması.
- Kullanıcıların MR görüntüsü yükleyebileceği basit bir arayüz geliştirilmesi.
##16. Etik İlkeler ve Kullanım Sınırları

Projede kullanılan MR görüntülerinin gizliliği korunmalıdır. Hasta kimliğini belirleyebilecek kişisel bilgiler paylaşılmamalıdır.

Veri setinin kullanım koşulları ve gerekli izinler gözetilmektedir.

Geliştirilen sistem akademik araştırma ve prototip geliştirme amacı taşımaktadır. Tek başına klinik tanı koymak, tedavi kararı vermek veya sağlık profesyonellerinin değerlendirmesinin yerine geçmek amacıyla kullanılamaz.

