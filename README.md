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
!<img width="1902" height="905" alt="Ekran görüntüsü 2026-12-19 001325" src="https://github.com/user-attachments/assets/71c6d3ec-1c85-42ee-ad44-fd7c80c0f24c" />


### 2. Platform Özellikleri
BuboLex'in sunduğu temel modüllerin ve öne çıkan yeteneklerin özeti.
!<img width="1905" height="912" alt="Ekran görüntüsü 2026-12-19 001413" src="https://github.com/user-attachments/assets/08258430-41a8-4381-a900-d3b077079f26" />


### 3. Ana Sayfa (Dashboard)
Kullanıcının çalışma akışını, görevlerini ve modülleri tek yerden yönettiği ana panel.
!<img width="1920" height="914" alt="Ekran görüntüsü 2026-01-28 235629" src="https://github.com/user-attachments/assets/14fd270a-fbf5-4543-9210-18840627e022" />


### 4. Forum (Topluluk Sistemi)
Hukuk öğrencilerinin ve HMGS adaylarının soru sorup fikir alışverişi yapabildiği topluluk alanı.
!<img width="1459" height="830" alt="Ekran görüntüsü 2026-05-19 183748" src="https://github.com/user-attachments/assets/de34a800-6974-4980-b6e6-629b587e5944" />


### 5. Liderlik Tablosu
Oyunlaştırma (gamification) ve puan sistemiyle kullanıcı motivasyonunu artıran sıralama ekranı.      **Aynı zamanda koyu moda uygundur** 
!<img width="1894" height="901" alt="Ekran görüntüsü 2026-02-14 172122" src="https://github.com/user-attachments/assets/8a0af4cb-4fcf-4c09-961a-e3c5799c1bdb" />


### 6. Yapay Zeka Asistanı (RAG)
Güncel mevzuata dayalı soru-cevap ve pratik üretimi sağlayan RAG destekli hukuk asistanı.
![Yapay Zeka Asistanı](./screenshots/06-yapay-zeka-asistani.png)

### 7. Performans Ekranı
Kullanıcının konu bazlı başarı analizlerini ve eksik olduğu alanları takip ettiği istatistik paneli.
![Performans Ekranı](./screenshots/07-performans-ekrani.png)
---

## 🔗 İletişim
* **LinkedIn:** 
