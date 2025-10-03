# Göğüs Röntgeni Görüntüleri ile Zatürre Tespiti

Bu repo, göğüs röntgeni görüntülerinden zatürre tespiti yapan bir Evrişimli Sinir Ağı (CNN) projesini içermektedir. Proje, tıbbi görüntü analizi ve derin öğrenme tekniklerini kullanarak akciğer enfeksiyonlarının otomatik tespitini amaçlamaktadır.

## 📋 Proje Özeti

Projenin temel amacı, [Chest X-Ray Images (Pneumonia)](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia) veri setini kullanarak zatürre ve normal olarak etiketlenmiş röntgen görüntülerini sınıflandıran bir derin öğrenme modeli oluşturmaktır. Proje boyunca veri ön işleme, veri çoğaltma (data augmentation), model mimarisi tasarımı ve sınıf dengesizliği gibi yaygın problemlerin çözümü üzerine odaklanılmıştır.

### 🛠️ Kullanılan Teknolojiler
- **TensorFlow & Keras**
- **OpenCV**
- **Scikit-learn**
- **Matplotlib & Seaborn**
- **KerasTuner**

### 🏗️ Model Mimarisi
Model, `Conv2D`, `MaxPooling2D`, `BatchNormalization` ve `Dropout` gibi standart CNN katmanlarından oluşmaktadır. Ayrıca Grad-CAM tekniği ile modelin karar verme sürecinin yorumlanabilirliği artırılmıştır.

## 🎯 Sonuç ve Gelecek Çalışmalar

Bu proje, sınıf dengesizliği gibi gerçek dünya problemlerini ele alarak başarılı bir görüntü sınıflandırma modelinin nasıl geliştirilebileceğini göstermektedir. Elde edilen **~%80 test doğruluğu** oranı, projenin hedeflerine ulaştığının bir göstergesidir. Modelin karar mekanizmasını anlamak için Grad-CAM ile yapılan analizler, modelin akciğerlerdeki ilgili bölgelere odaklandığını göstermiştir.

### 🚀 Gelecek Çalışmalar
- **Transfer Learning:** VGG16, ResNet gibi önceden eğitilmiş modellerle doğruluğu artırmak.
- **Kullanıcı Arayüzü (UI):** Streamlit veya Gradio ile basit bir web arayüzü oluşturmak.
- **Hiperparametre Optimizasyonu:** Keras Tuner ile süreci otomatize etmek.

## 📚 Kaynaklar ve Linkler

- **Veri Seti:** [Chest X-Ray Images (Pneumonia)](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)
- **Kaggle Notebook:** [CNN Pneumonia Detection](https://www.kaggle.com/code/mertucan/notebookadb217974d)
- **GitHub Repository:** [CNN-Project](https://github.com/mertucan/CNN-Project)

---

**⚠️ Önemli Uyarı:** Bu model sadece araştırma ve eğitim amaçlıdır. Gerçek tıbbi teşhislerde kullanılmamalıdır.