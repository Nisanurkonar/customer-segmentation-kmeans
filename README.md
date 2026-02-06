# customer-segmentation-kmeans
Müşteri davranış verileri kullanılarak K-Means algoritması ile müşteri segmentasyonu yapılması.
Proje Hakkında

Bu projede müşteri davranış verileri kullanılarak müşterilerin farklı segmentlere ayrılması amaçlanmıştır. Unsupervised learning yaklaşımı kullanılarak veri içerisindeki benzer müşteri grupları keşfedilmiştir. Projede K-Means kümeleme algoritması kullanılarak müşteriler gelir ve harcama davranışlarına göre sınıflandırılmıştır.

Proje Amacı

Müşteri segmentasyonu, şirketlerin pazarlama stratejilerini geliştirmesi ve müşteri davranışlarını daha iyi analiz edebilmesi için önemli bir veri analizi yöntemidir. Bu proje ile:

Benzer harcama alışkanlıklarına sahip müşteri grupları belirlenmiştir

Veri içerisindeki gizli yapılar keşfedilmiştir

Pazarlama ve müşteri analizi süreçlerine katkı sağlayabilecek segmentler oluşturulmuştur

Kullanılan Veri Seti

Projede Mall Customer Segmentation veri seti kullanılmıştır. Veri seti müşterilere ait demografik ve davranışsal bilgileri içermektedir.

Veri Seti Değişkenleri

Customer ID

Gender

Age

Annual Income (Yıllık Gelir)

Spending Score (Harcama Skoru)

Bu projede segmentasyon analizi için yıllık gelir ve harcama skoru değişkenleri kullanılmıştır.

Kullanılan Yöntemler

Proje kapsamında aşağıdaki veri bilimi ve makine öğrenmesi adımları uygulanmıştır:

Veri Ön İşleme

Veri seti incelenmiş ve eksik veri kontrolü yapılmıştır

Segmentasyon için uygun özellikler seçilmiştir

Veri StandardScaler yöntemi ile ölçeklendirilmiştir

Kümeleme Analizi

K-Means kümeleme algoritması kullanılmıştır

Elbow Method ile optimum küme sayısı belirlenmiştir

Müşteriler farklı segmentlere ayrılmıştır

Veri Görselleştirme

Kümeleme sonuçları grafikler ile görselleştirilmiştir

PCA yöntemi kullanılarak veriler iki boyutta görselleştirilmiştir

Kullanılan Teknolojiler ve Kütüphaneler

Python

Pandas

NumPy

Scikit-learn

Matplotlib

Seaborn

Proje Adımları

Veri setinin yüklenmesi

Veri keşfi ve veri analizi

Feature seçimi

Veri ölçeklendirme

Elbow Method ile küme sayısının belirlenmesi

K-Means modeli oluşturulması

Segment sonuçlarının görselleştirilmesi

PCA ile veri görselleştirme

Sonuçlar

K-Means algoritması kullanılarak müşteriler farklı davranış gruplarına ayrılmıştır. Elde edilen segmentler, müşteri davranışlarını analiz etmek ve pazarlama stratejileri geliştirmek için kullanılabilir.

Projenin Katkıları

Bu proje aşağıdaki makine öğrenmesi becerilerinin geliştirilmesini sağlamaktadır:

Unsupervised learning uygulamaları

Kümeleme algoritmaları kullanımı

Veri ön işleme ve veri ölçeklendirme

Veri görselleştirme teknikleri

Müşteri davranış analizi

Geliştirici

Nisanur Konar
Yapay Zeka ve Makine Öğrenmesi Öğrencisi
