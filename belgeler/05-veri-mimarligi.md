# Bölüm 5: Veri Mimarlığı (Sistemin Hafızası)

Kod gelip geçicidir, ancak veri kalıcıdır. Bir mimarın en stratejik kararları veritabanı başında alınır.

## 5.1. SQL vs NoSQL Karar Matrisi
- **ACID Gereksinimi:** Eğer finansal işlemler gibi kesin tutarlılık gerekiyorsa -> **Relational (SQL)**.
- **Şema Esnekliği & Yatay Ölçekleme:** Milyarlarca döküman ve esnek yapı gerekiyorsa -> **NoSQL (Document, Key-Value)**.

## 5.2. Veri Ölçekleme Teknikleri
1. **Replication (Çoğaltma):** Okuma performansını artırmak için DB yedeği oluşturma (Read Replicas).
2. **Sharding (Parçalama):** Veriyi farklı sunuculara bölmek (Örneğin: A-M harfleri Sunucu 1'de, N-Z Sunucu 2'de).
3. **Partitioning:** Tek bir tabloyu kendi içinde mantıksal parçalara ayırma.

## 5.3. Caching Stratejileri
Veritabanına gitmek pahalıdır.
- **Cache-Aside:** Önce cache'e bak, yoksa DB'den oku ve cache'e yaz.
- **Write-Through:** Hem cache'e hem DB'ye aynı anda yaz.
