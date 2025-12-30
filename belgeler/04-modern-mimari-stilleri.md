# Bölüm 4: Modern Mimari Stilleri

Teknoloji dünyasında "en iyi mimari" yoktur. Sadece "o anki probleminiz için en az ödünleşime sahip mimari" vardır.

## 4.1. Monolith (Tek Parça) - Gömülü Hazine
Gereksiz yere mikroservis yapmak, bir mimarın yapabileceği en büyük hatalardan biridir.
- **Güçlü Yanları:** Kolay dağıtım, düşük gecikme, kolay hata ayıklama.
- **Zayıf Yanları:** Ölçeklenme zorluğu, teknoloji kilidi (lock-in).

## 4.2. Microservices (Mikroservisler) - Dağıtık Kaos
- **Güçlü Yanları:** Bağımsız ölçeklenebilirlik, teknolojik özgürlük.
- **Zayıf Yanları:** Operasyonel karmaşıklık, network gecikmesi, veri bütünlüğü zorlukları.

## 4.3. Event-Driven Architecture (Olay Güdümlü)
Sistemlerin birbirine sıkı sıkıya bağlı (tight coupling) olması yerine, olaylar (events) üzerinden konuşması.
- **Anahtar Kavram:** Pub/Sub modelleri (Kafka, RabbitMQ).
- **Avantajı:** Sistemin bir parçası çökse bile diğerleri çalışmaya devam eder (Fault Tolerance).

## 4.4. Serverless (Sunucusuz)
Altyapıyı tamamen soyutlayıp sadece koda (Function as a Service - FaaS) odaklanma.
- **Ne Zaman?** Öngörülemeyen trafiklerde ve maliyet odaklı projelerde.
