# Mimari Sözlük (Glossary)

Teknoloji mimarlığında kullanılan temel ve ileri seviye kavramların ansiklopedik rehberi.

## A
### ACID
Veritabanı transactionlarının 4 temel özelliği: **Atomicity** (Ya hep ya hiç), **Consistency** (Tutarlılık), **Isolation** (İzolasyon), **Durability** (Dayanıklılık).
### API Gateway
Tüm istemcilerin (Web, Mobil) tek bir noktadan giriş yapmasını sağlayan, kimlik doğrulama, yönlendirme ve hız sınırlama yapan sunucu.

## B
### Backpressure
Bir sistemin, kapasitesinin üzerinde gelen yüke karşı koyma ve "yavaşla" sinyali gönderme mekanizması.
### Blue-Green Deployment
Kesintisiz sürüm geçişi için, canlı ortamın (Blue) aynısından bir tane daha (Green) kurup, yeni versiyonu Green'e yükleyip trafiği oraya yönlendirme tekniği.

## C
### CAP Teoremi
Dağıtık sistemlerde Consistency, Availability ve Partition Tolerance üçlüsünden aynı anda sadece ikisinin seçilebileceği kuralı.
### Circuit Breaker
Bir servis hata vermeye başladığında, zincirleme kazayı önlemek için o servise giden trafiği geçici olarak kesen sigorta mekanizması.
### CQRS
Command (Yazma) ve Query (Okuma) sorumluluklarının farklı modellere/veritabanlarına ayrılması deseni.

## E
### Eventual Consistency
Nihai tutarlılık. Verinin anında değil, belirli bir süre sonra tüm sistemde tutarlı hale gelmesi. (Örn: DNS yayılımı).

## H
### Horizontal Scaling (Scale-out)
Sisteme daha fazla RAM/CPU eklemek yerine, sisteme yeni sunucular (node) ekleyerek büyümek. Sınırsız büyüme potansiyeli sunar.

## I
### Idempotency
Bir işlemin kaç kez tekrarlanırsa tekrarlansın sonucun değişmemesi (veya yan etkinin tekrarlanmaması) özelliği.

## L
### Load Balancer
Gelen ağ trafiğini birden fazla sunucuya dağıtarak tek bir sunucunun aşırı yüklenmesini önleyen yapı.

## M
### Microservices
Tek bir uygulamanın, birbirleriyle hafif protokollerle konuşan küçük, bağımsız servisler halinde geliştirilmesi mimarisi.

## O
### Orchestration vs Choreography
Servislerin merkezi bir yöneticiyle mi (Orkestrasyon) yoksa birbirlerini dinleyerek mi (Koreografi) haberleşeceği ayrımı.

## R
### Rate Limiting
Bir kullanıcının veya servisin belirli bir sürede yapabileceği istek sayısını sınırlama. DDoS koruması ve kaynak yönetimi için kritiktir.

## S
### Sharding
Büyük bir veritabanını, veriyi belirli bir kurala göre (örn: Kullanıcı ID) parçalayarak birden fazla sunucuya dağıtma işlemi.
### Sidecar Pattern
Ana uygulamanın yanına, loglama, proxy veya izleme gibi yardımcı işleri yapan ikinci bir konteyner (motorlu sepet) ekleme deseni.

## T
### Technical Debt (Teknik Borç)
Hızlı çıktı üretmek için kaliteden ödün vererek alınan kararların, gelecekte getireceği fazladan çalışma maliyeti.
### Two-Phase Commit (2PC)
Dağıtık sistemlerde birden fazla veritabanında aynı anda işlem yapmayı (veya geri almayı) sağlayan atomik işlem protokolü.
