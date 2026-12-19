# 🦉 BuboLex — Yapay Zeka Destekli Hukuk Eğitimi ve HMGS Hazırlık Platformu

> **Not:** Bu depo projenin mimarisini, teknik detaylarını ve görsellerini sunmak amacıyla oluşturulmuş bir **vitrin (showcase)** reposudur. Projenin kaynak kodları gizlilik ve geliştirme süreçleri nedeniyle kapalı (private) tutulmaktadır.

## 📌 Proje Hakkında
**BuboLex**, hukuk fakültesi öğrencileri ve **Hukuk Mesleklerine Giriş Sınavı (HMGS)** adayları için geliştirilmiş, yapay zeka destekli bir eğitim ve sınav hazırlık platformudur.

Geleneksel çalışma yöntemlerinden farklı olarak **RAG (Retrieval-Augmented Generation)** mimarisi kullanır; böylece kullanıcılara genel yapay zeka yanıtları yerine doğrudan güncel mevzuat ve hukuk kaynaklarına dayalı, halüsinasyon riski minimize edilmiş açıklamalar ve çalışma desteği sunar.

* **Test & Sunum:** Platform, 40 üniversite öğrencisinin eşzamanlı katıldığı demo sürecindedir ve üniversite yönetimi nezdinde tüm etik izinleri alınmıştır.

---

## ✨ Öne Çıkan Özellikler
* **RAG Destekli Hukuk Asistanı:** Hukuki metinlerin vektörleştirilerek anlamlı (semantik) arama yapılması ve bağlama dayalı doğru yanıtların üretilmesi.
* **HMGS Odaklı Çalışma Deneyimi:** Sınav formatına uygun soru-cevap, konu pekiştirme ve interaktif öğrenme akışı.
* **PWA (Progressive Web App) Desteği:** Mobil cihazlarda ana ekrana eklenerek uygulama deneyimi sunan responsive arayüz.
* **Modern ve Hızlı Arayüz:** Uzun süreli çalışma seansları için optimize edilmiş, karanlık mod (dark mode) uyumlu minimalist tasarım.

---

## 🛠️ Teknoloji Yığını (Tech Stack)

| Katman | Kullanılan Teknolojiler |
| :--- | :--- |
| **Frontend** | React, TypeScript, Vite, Tailwind CSS |
| **Backend** | Node.js, NestJS |
| **Veritabanı & Vektör Arama** | Supabase (PostgreSQL + pgvector) |
| **Yapay Zeka & RAG** | Google Gemini API (`text-embedding-004`) |

Kullanıcı Sorusu ──▶ Gemini (text-embedding-004) ──▶ Supabase (pgvector Arama) ──▶ İlgili Mevzuat + Prompt ──▶ Gemini API Yanıtı

---

## 👨‍💻 Proje Bölümleri

* **Veritabanı & Vektör Altyapısı:** Supabase (PostgreSQL) üzerinde ilişkisel tabloların ve RAG aramaları için vektör yapısının kurgulanması.
* **Yapay Zeka Entegrasyonu:** Google Gemini API ve `text-embedding-004` modeli kullanılarak hukuki verilerin işlenmesi ve RAG pipeline'ının geliştirilmesi.
* **Full-Stack Geliştirme:** React & TypeScript ile arayüz bileşenlerinin geliştirilmesi ve backend servisleriyle entegrasyonu.
* **Test ve Doğrulama:** 40 kişilik eşzamanlı kullanıcı testi öncesi sistem performansı ve veri akışı kontrollerinin yürütülmesi.

---

## 📸 Ekran Görüntüleri

### 1. Giriş ve Karşılama Ekranı
Platformun tanıtım ve başlangıç arayüzü.

<img width="1905" height="910" alt="Ekran görüntüsü 2026-12-19 181156" src="https://github.com/user-attachments/assets/35f0e4ef-c14c-44f4-8759-ac9a6279eab3" />



### 2. Platform Özellikleri
BuboLex'in sunduğu temel modüllerin ve öne çıkan yeteneklerin özeti.
<img width="1905" height="912" alt="Ekran görüntüsü 2026-12-19 001413" src="https://github.com/user-attachments/assets/08258430-41a8-4381-a900-d3b077079f26" />


### 3. Ana Sayfa (Dashboard)
Kullanıcının çalışma akışını, görevlerini ve modülleri tek yerden yönettiği ana panel.
<img width="1919" height="912" alt="Ekran görüntüsü 2026-12-19 173211" src="https://github.com/user-attachments/assets/f3f0a9f8-0bde-4de6-ab69-e72bcd932f57" />

### 4. Yapay Zeka Asistanı (RAG)
Güncel mevzuata dayalı soru-cevap ve pratik üretimi sağlayan RAG destekli hukuk asistanı.
<img width="1919" height="908" alt="Ekran görüntüsü 2026-12-19 180001" src="https://github.com/user-attachments/assets/f1fe2e88-c3ff-4abb-b188-5135d6fea8e1" />

<img width="1919" height="908" alt="Ekran görüntüsü 2026-12-19 174906" src="https://github.com/user-attachments/assets/636fc1e4-9c44-440b-8341-de21b4915984" />

### 5. Forum (Topluluk Sistemi)
Hukuk öğrencilerinin ve HMGS adaylarının soru sorup fikir alışverişi yapabildiği topluluk alanı.
<img width="1459" height="830" alt="Ekran görüntüsü 2026-05-19 183748" src="https://github.com/user-attachments/assets/de34a800-6974-4980-b6e6-629b587e5944" />

<img width="1919" height="908" alt="Ekran görüntüsü 2026-12-19 173638" src="https://github.com/user-attachments/assets/8b5df0b4-ec29-49f4-891d-383f0b9ad1cb" />


### 6. Çalışmalar Ekranı
Öğrencilerin çalışmalarını , favori soru ve pratiklerini yönettiği sayfa
<img width="1919" height="915" alt="Ekran görüntüsü 2026-12-19 173300" src="https://github.com/user-attachments/assets/679dd766-8512-4b9c-8460-8e9df95d6f79" />

### 7. Notlar Ekranı
Öğrencilerin hem tablet hem bilgisayar üzerinden notlar alabileceği pdf yükleyebileceği çeşitli araçlara ulaşabileceği alan
<img width="1919" height="911" alt="Ekran görüntüsü 2026-12-19 175159" src="https://github.com/user-attachments/assets/77f6ad2c-8750-403a-901c-18783a477bec" />


### 8. Liderlik Tablosu
Oyunlaştırma (gamification) ve puan sistemiyle kullanıcı motivasyonunu artıran sıralama ekranı.
<br> *Not: Uygulamadaki tüm sayfalar koyu mod (dark mode) desteklidir.*
<img width="1894" height="901" alt="Ekran görüntüsü 2026-02-14 172122" src="https://github.com/user-attachments/assets/8a0af4cb-4fcf-4c09-961a-e3c5799c1bdb" />


### 9. Performans Ekranı
Kullanıcının konu bazlı başarı analizlerini ve eksik olduğu alanları takip ettiği istatistik paneli.
<img width="1878" height="822" alt="Ekran görüntüsü 2026-04-10 165520" src="https://github.com/user-attachments/assets/a48c6915-415a-4537-bba8-8424ad912cf2" />

---

## 🔗 İletişim
* **LinkedIn:** [LinkedIn Profilim](https://www.linkedin.com/in/mehmet-bulut-64a3a62b9)
* **Mail Adresim:** [mehmet.bulut02@hotmail.com](mailto:mehmet.bulut02@hotmail.com)
