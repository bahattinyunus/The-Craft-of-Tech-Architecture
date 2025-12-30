# Bölüm 9: Test Mimarlığı (Kaliteyi Tasarlamak)

Test, yazılım bittikten sonra yapılan bir "kontrol" aşaması değil, kodun tasarımını şekillendiren bir "aktivite"dir.

## 9.1. Test Stratejileri ve Piramit
1.  **Unit Tests (Birim):** Fonksiyon bazlı. Dış dünyadan (DB, Network) tamamen izole (Mocking). Çok hızlı. %70 kapsam.
2.  **Integration Tests (Entegrasyon):** Servisin veritabanı veya diğer servislerle konuşmasını test eder. Daha yavaş. %20 kapsam.
3.  **E2E Tests (Uçtan Uca):** Gerçek tarayıcı veya mobil cihaz simülasyonu. Çok yavaş ve kırılgandır (Fragile). %10 kapsam.

## 9.2. Shift-Left Testing
Test süreçlerini yazılım geliştirme döngüsünün (SDLC) en sonundan, en başına (sola) kaydırmak. Hata ne kadar erken bulunursa maliyeti o kadar düşer.

## 9.3. TDD vs BDD
- **TDD (Test Driven Development):** "Önce testi yaz, sonra kodu yaz, sonra refactor et." (Red-Green-Refactor). Kodun test edilebilir olmasını garanti eder.
- **BDD (Behavior Driven Development):** Testleri teknik dille değil, konuşma diliyle (Gherkin: Given-When-Then) yazmak. İş birimi ile yazılımcı arasındaki uçurumu kapatır.
    - *Örnek:* `GIVEN kullanıcının sepetinde ürün var WHEN ödeme butonuna basar THEN sipariş oluşur.`

## 9.4. Performans Testleri
- **Load Testing (Yük):** Beklenen yük altında sistem davranışı.
- **Stress Testing (Stres):** Kırılma noktasını bulmak için aşırı yükleme.
- **Soak Testing (Dayanıklılık):** Uzun süre (24 saat) yük altında bellek sızıntısı (memory leak) kontrolü.
