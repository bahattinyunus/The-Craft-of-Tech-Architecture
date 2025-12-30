# Bölüm 6: API Tasarımı ve Stratejileri

API'lar sistemin dış dünyaya (veya diğer servislere) açılan kapısıdır. Kötü tasarlanmış bir API, entegrasyon yapan herkes için bir işkenceye dönüşür.

## 6.1. Idempotency (Tekrarlanabilirlik)
Bir işlem (request) birden fazla kez gönderilse bile sonucun değişmemesi özelliğidir.
- **Örnek:** "Ödeme Yap" butonuna internet yavaşken iki kere basan kullanıcı, iki kere ödeme yapmamalıdır.
- **Çözüm:** `Idempotency-Key` header'ı kullanmak. Sunucu bu anahtarı tanır ve "Ben bu işlemi zaten yaptım" der.

## 6.2. Pagination (Sayfalama) Stratejileri
Milyonlarca veriyi tek seferde dönemezsiniz.
- **Offset-Based:** `LIMIT 10 OFFSET 50`. (Basittir ama veri büyüdükçe veritabanını yorar - *Slow Query*).
- **Cursor-Based:** `LIMIT 10 AFTER cursor_id`. (Çok performanslıdır, sonsuz kaydırma için idealdir ama belirli bir sayfaya atlamak zordur).

## 6.3. Hata Yönetimi (Error Handling)
Kullanıcıya veya geliştiriciye anlamlı hatalar dönün.
- **Kötü:** `500 Internal Server Error` (İçerik boş).
- **İyi:** `400 Bad Request` + JSON Body:
```json
{
  "error": "InvalidEmail",
  "message": "Email formatı hatalı.",
  "help": "https://api.docs.com/errors/invalid-email"
}
```

## 6.4. HATEOAS (Hypermedia)
API cevabının içinde, o kaynakla yapılabilecek diğer işlemlerin linklerini de göndermek. REST'in zirve noktasıdır (Maturity Level 3).

## 6.5. Kontrat Testleri (Consumer-Driven Contracts)
Frontend (Tüketici) ve Backend (Sağlayıcı) arasındaki anlaşmanın bozulmadığını garanti altına almak için `Pact` gibi araçlarla yapılan testlerdir. "Backend'de bir alanı değiştirdim, Frontend patladı" sorununu çözer.
