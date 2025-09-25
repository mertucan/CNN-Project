# Göğüs Röntgeni Görüntüleri ile Zatürre Tespiti

Bu repo, göğüs röntgeni görüntülerinden zatürre tespiti yapan bir Evrişimli Sinir Ağı (CNN) projesini içermektedir.

## Giriş

Projenin temel amacı, [Chest X-Ray Images (Pneumonia)](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia) veri setini kullanarak zatürre ve normal olarak etiketlenmiş röntgen görüntülerini sınıflandıran bir derin öğrenme modeli oluşturmaktır. Proje boyunca veri ön işleme, veri çoğaltma (data augmentation), model mimarisi tasarımı ve sınıf dengesizliği gibi yaygın problemlerin çözümü üzerine odaklanılmıştır.

Kullanılan temel teknolojiler TensorFlow ve Keras'tır. Model, `Conv2D`, `MaxPooling2D`, `BatchNormalization` ve `Dropout` gibi standart CNN katmanlarından oluşmaktadır.

## Metrikler

Modelin performansı değerlendirilirken karşılaşılan en büyük zorluk, veri setindeki sınıf dengesizliği olmuştur. İlk denemelerde model, öğrenme sürecinde kararsızlık göstermiş ve tek bir sınıfı tahmin etmeye eğilim göstermiştir. Bu sorun, eğitim sırasında **sınıf ağırlıklandırma (`class_weight`)** tekniği ve öğrenme oranının (`learning_rate`) dikkatli bir şekilde ayarlanmasıyla çözülmüştür.

Nihai model, test seti üzerinde **yaklaşık %80 doğruluk (accuracy)** oranına ulaşmıştır. Karmaşıklık matrisi (confusion matrix) incelendiğinde, modelin özellikle zatürre vakalarını tespit etmede yüksek bir duyarlılığa (`recall`) sahip olduğu görülmüştür. Bu, tıbbi bir teşhis probleminde hatalı negatif (hasta birini sağlıklı sanma) sayısını en aza indirmek için tercih edilen bir durumdur.

Ayrıca, modelin yorumlanabilirliğini artırmak için **Grad-CAM** tekniği kullanılmıştır. Isı haritası analizleri, modelin karar verirken akciğerlerdeki ilgili bölgelere odaklandığını, dolayısıyla sadece ezber yapmak yerine anlamlı bir öğrenme gerçekleştirdiğini göstermiştir.

## Sonuç ve Gelecek Çalışmalar

Bu proje, sınıf dengesizliği gibi gerçek dünya problemlerini ele alarak başarılı bir görüntü sınıflandırma modelinin nasıl geliştirilebileceğini göstermektedir. Elde edilen %80'lik doğruluk oranı, projenin hedeflerine ulaştığının bir göstergesidir.

Gelecek çalışmalar için potansiyel adımlar şunlar olabilir:
*   **Transfer Learning:** ImageNet gibi büyük veri setleri üzerinde eğitilmiş VGG16, ResNet, EfficientNet gibi daha karmaşık modelleri kullanarak modelin doğruluğunu artırmak.
*   **Kullanıcı Arayüzü (UI):** Streamlit veya Gradio gibi araçlarla, kullanıcıların kendi röntgen görüntülerini yükleyip anında tahmin alabilecekleri basit bir web arayüzü oluşturmak.
*   **Daha Kapsamlı Optimizasyon:** Keras Tuner gibi araçlarla hiperparametre optimizasyonunu otomatize ederek daha iyi parametre setleri bulmak.

## Linkler

Projenin tüm teknik detaylarını, kodlarını ve çıktılarını içeren Kaggle Notebook'una aşağıdaki linkten ulaşabilirsiniz:

- **Kaggle Notebook:** [https://www.kaggle.com/code/mertucan/notebookadb217974d](https://www.kaggle.com/code/mertucan/notebookadb217974d)