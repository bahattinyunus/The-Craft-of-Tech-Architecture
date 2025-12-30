# Bölüm 4: Modern Mimari Stilleri

Mimari stiller birer moda akımı değil, belirli kısıtlamalara verilen yapısal cevaplardır.

## 4.1. Monolith (Modüler Tek Parça)
Her şeyin tek bir `deployable` (dağıtılabilir) ünitede olduğu yapı.
- **Yanlış Bilinen:** Monolith "kötü kod" demek değildir. İyi tasarlanmış bir "Modular Monolith", dağıtık bir sistemden çok daha performanslı ve yönetilebilir olabilir.
- **Kullanım Yeri:** İş alanının (Domain) henüz netleşmediği start-up aşamaları.

## 4.2. Microservices (Mikrosonizmler)
Lütfen dikkat: **"Microservices, bir teknik problem değil, bir organizasyonel ölçekleme çözümüdür."**
- **Saga Pattern:** Dağıtık transaction yönetimi. Bir servis hata verirse, önceki servislere "işlemi geri al" (compensating transaction) emri gönderme.
    - *Choreography (Koreografi):* Herkes kendi olayını dinler.
    - *Orchestration (Orkestrasyon):* Bir merkez (orkestra şefi) herkesi yönetir.
- **API Composition:** Birden fazla servisten veri toplayıp tek cevap dönme zorluğu.

## 4.3. Event-Driven Architecture (EDA)
Sistemlerin "Sen şunu yap" (Komut) yerine "Şu olay oldu" (Bildirim) diyerek haberleşmesi.
- **Avantaj:** Decoupling (Bağ koparma). Sipariş servisi çökerse, Fatura servisi bundan etkilenmez, kuyruktaki mesajı sonra işler.
- **Zorluk:** Debugging. Olayın izini sürmek (Distributed Tracing) zordur.

## 4.4. CQRS (Command Query Responsibility Segregation)
Okuma (Query) ve Yazma (Command) modellerini birbirinden ayırmak.
- **Neden?** Genelde sistemler %90 okunur, %10 yazılır. Okuma veritabanını (Read DB) ve Yazma veritabanını (Write DB) ayırarak ikisini bağımsız ölçekleyebilirsiniz.
- **Bedeli:** Eventual Consistency (Yazılan veri, okuma tarafına hemen yansımayabilir).

## 4.5. Serverless & FaaS
- **Cold Start Problemi:** Fonksiyonun ilk çalıştırıldığında konteynerin ayağa kalkma süresi. Mimarın buna göre dil seçimi (Java yavaş, Node/Go hızlı) yapması gerekir.
