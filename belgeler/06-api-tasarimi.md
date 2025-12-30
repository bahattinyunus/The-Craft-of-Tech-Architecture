# Bölüm 6: API Tasarımı ve Stratejileri

Sistemlerin birbiriyle nasıl konuştuğu, mimarların en çok vakit ayırdığı konulardan biridir. İyi bir API tasarımı, sistemin evrimleşmesini kolaylaştırır.

## 6.1. Kontrat Öncelikli Tasarım (Contract-First)
API tasarımına kod yazmadan önce başlama prensibi. Bu sayede ekipler birbirini beklemeden paralel çalışabilir.
- **Araç:** OpenAPI (Swagger), Protocol Buffers (proto).

## 6.2. Versiyonlama Stratejileri
Sistemi bozmadan (breaking change yapmadan) nasıl güncelleriz?
- **URI Versioning:** `/v1/users`
- **Header Versioning:** `Accept: application/vnd.myapi.v1+json`

## 6.3. API Stil Karşılaştırması
- **REST:** Standartlar, HTTP metodları, kaynak (resource) odaklı.
- **gRPC:** Yüksek performans, HTTP/2, tip güvenliği.
- **GraphQL:** İstemcinin istediği veriyi seçebilmesi, over-fetching önleme.
