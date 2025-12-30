# Bölüm 8: Observability (Karanlıkta Görebilmek)

Monitoring "Sistem çöktü mü?" diye sorar. Observability "Sistem neden çöktü?" ve "Hangi kullanıcılar etkilendi?" diye sorar.

## 8.1. Dağıtık İzleme (Distributed Tracing)
Mikroservis dünyasında, bir isteğin 10 farklı servisten geçmesi normaldir. Peki 5. serviste hata olursa bunu nasıl bulacağız?
- **Trace ID:** İsteğin en başında üretilen ve tüm servisler boyunca taşınan benzersiz kimlik.
- **Span:** Her bir serviste veya fonksiyonda geçen süre.
- **Araçlar:** Jaeger, Zipkin, OpenTelemetry.

## 8.2. Yapılandırılmış Loglama (Structured Logging)
Logları sadece insanlar okumaz, makineler de okur.
- **Kötü:** `Log.info("Kullanıcı giriş yaptı: " + user.id)` -> String parse etmek zordur.
- **İyi:** `Log.info("LoginSuccess", { userId: 123, ip: "1.1.1.1", duration: 45 })` -> JSON formatında, sorgulanabilir (LogQL, Elasticsearch).

## 8.3. Metrik Tipleri (Prometheus Dili)
1.  **Counter:** Sadece artan değerler. (Toplam istek sayısı, Hatası sayısı). "Araba km sayacı."
2.  **Gauge:** Artıp azalabilen anlık değerler. (CPU kullanımı, Queue boyutu). "Hız göstergesi."
3.  **Histogram:** Dağılımları ölçer. (İsteklerin %95'i kaç milisaniyede bitti? - P95 Latency).

## 8.4. Alarm Yorgunluğu (Alert Fatigue)
Mimarın dikkat etmesi gereken en önemli insan faktörü. Eğer telefonunuz günde 100 kere "Warning" diye ötüyorsa, bir süre sonra gerçek "Critical" hataları da görmezden gelirsiniz.
- **Kural:** Sadece "Hemen müdahale edilmesi gereken" (Actionable) durumlar için insan uyandırılmalıdır. Diğerleri sabah incelenmek üzere kaydedilmelidir.
