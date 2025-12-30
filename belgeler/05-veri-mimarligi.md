# Bölüm 5: Veri Mimarlığı (Sistemin Hafızası)

Veri, uygulamanızdan daha uzun yaşar. Mimarinin en zor değiştirilebilir katmanıdır.

## 5.1. CAP Teoremi: İmkansız Üçlü
Dağıtık bir veri deposunda aşağıdakilerden sadece **ikisini** seçebilirsiniz:
1.  **Consistency (Tutarlılık):** Her okuma, en son yazılan veriyi veya hatayı döner.
2.  **Availability (Erişilebilirlik):** Her istek (hata olmadan) bir cevap alır, ancak veri güncel olmayabilir.
3.  **Partition Tolerance (Bölünme Toleransı):** Ağ kopssa bile sistem çalışmaya devam eder.

> **Gerçek Dünyada:** Ağ her zaman kopabilir (P zorunludur). Yani seçiminiz aslında **CP** (Tutarlılık odaklı: Bankalar) veya **AP** (Erişilebilirlik odaklı: Sosyal Medya like sayıları) arasındadır.

## 5.2. Veritabanı Türleri ve Seçim Rehberi
- **Relational (RDBMS - PostgreSQL, MySQL):**
    - Yapısal veri, karmaşık JOIN işlemleri, ACID transaction garantisi.
- **Document (MongoDB, Couchbase):**
    - Esnek şema (JSON), hızlı geliştirme, hiyerarşik veri.
- **Key-Value (Redis, DynamoDB):**
    - Ultra hızlı okuma/yazma, basit sorgular, önbellekleme.
- **Graph (Neo4j):**
    - İlişkilerin veriden daha önemli olduğu durumlar (Sosyal ağlar, Tavsiye motorları).
- **Time-Series (InfluxDB, Prometheus):**
    - Zaman damgalı ölçümler (IoT sensör verileri, sunucu metrikleri).

## 5.3. Ölçekleme Teknikleri (Sharding & Replication)
Veritabanı tek sunucuya sığmadığında ne yaparız?
- **Replication (Çoğaltma):**
    - *Master-Slave:* Yazmalar Master'a, okumalar Slave'lere. Okuma performansını artırır.
- **Sharding (Parçalama):**
    - Veriyi yatay olarak bölmek.
    - *Range Based:* `User_ID` 1-1000 Sunucu A'da, 1001-2000 Sunucu B'de. (Sorun: Sıcak noktalar oluşabilir).
    - *Hash Based:* `User_ID`'nin hash'ini al, modülünü bul. Veriyi eşit dağıtır.

## 5.4. Veri Tutarlılık Modelleri
- **Strong Consistency:** Bir veri yazıldıktan hemen sonra herkes aynısını görür.
- **Eventual Consistency:** Veri bir gün (milisaniyeler içinde) tutarlı hale gelecek, ama şu an garanti yok.
- **Causal Consistency:** Sadece birbiriyle ilişkili olaylar sıralıdır.
