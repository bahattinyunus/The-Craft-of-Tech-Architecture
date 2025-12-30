# Bölüm 3: Büyük Resmi Görmek (Sistem Akış Denklemi)

Bir mimarın en büyük yeteneği, bir kullanıcının yaptığı basit bir "tık" işleminin arka planda hangi çarkları döndürdüğünü, her aşamadaki gecikme (latency) maliyetini ve risk noktalarını görebilmesidir.

## 3.1. Bir İsteğin Yaşam Döngüsü
Bir HTTP isteği sadece sunucuya gitmez; bu bir zincirleme reaksiyondur:
1. **DNS Çözümleme:** En başta yaşanan o gizli 20-100ms.
2. **CDN & Edge:** Statik içeriklerin en yakın noktadan sunulması.
3. **Load Balancer (Yük Dengeleyici):** Trafiğin yönlendirilmesi (Round Robin, Least Connections vb.).
4. **API Gateway:** Kimlik doğrulama, hız sınırlama (rate limiting) ve routing.
5. **Business Logic (İş Mantığı):** Uygulamanın kalbi.
6. **Cache (Önbellek):** Redis/Memcached ile DB yükünü azaltma.
7. **Database (Veritabanı):** En ağır yük ve en büyük darbe noktası.

## 3.2. Latency Budget (Gecikme Bütçesi)
Mimar, "Sistem yavaş" demez. "Veritabanı sorgusu 50ms, network 20ms, toplamda 70ms bütçemiz var" der. Her eklenen katman (Microservice, Sidecar, Proxy) bu bütçeden yer.

---
> **Zanaatkarın Sırrı:** Bir sistemi optimize etmeden önce, o sistemin **kritik yolu (critical path)** üzerinde olmayan her şeyi sistemden çıkarmayı öğrenin.
