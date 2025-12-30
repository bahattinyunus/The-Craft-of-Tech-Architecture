# Bölüm 3: Büyük Resmi Görmek (Sistem Akış Denklemi)

Bir mimarın süper gücü, saniyenin binde birinde gerçekleşen olayları ağır çekimde görebilmesidir. Kullanıcının tarayıcısında "Enter" tuşuna bastığı andan, ekrana verinin düştüğü ana kadar geçen o gizemli yolculuğu adım adım parçalayalım.

## 3.1. Bir İsteğin Anatomisi (Yaşam Döngüsü)

### 1. İstemci ve DNS (İlk Temas)
Tarayıcı `api.sirket.com` adresine gitmek ister.
- **DNS Lookup:** Adres defterine bakılır. (Gecikme: 20-100ms).
- **Zanaatkar Notu:** DNS TTL (Time-to-Live) süreleri, acil bir durumda trafiği başka bir veri merkezine yönlendirip yönlendiremeyeceğinizi belirler.

### 2. CDN ve Edge (Sınır Hattı)
İstek sunucularınıza gelmeden önce bir CDN (Cloudflare, AWS CloudFront) tarafından karşılanır.
- **Görev:** Statik dosyaları (resim, CSS, JS) önbellekten verir. DDoS saldırılarını emer.

### 3. Load Balancer (Trafik Polisi)
İstek veri merkezinize ulaştı. Yük Dengeleyici (Nginx, HAProxy, AWS ALB) bekliyor.
- **Algoritmalar:** Round Robin (sırayla), Least Connections (en boş olana), IP Hash (aynı kullanıcı aynı sunucuya).
- **SSL Termination:** Şifre çözme işlemini burada yapıp, arka taraftaki sunucuların yükünü hafifletiriz.

### 4. API Gateway (Gümrük Kapısı)
İstek henüz koda girmedi. Burası "Kimsin?" ve "Nereye?" sorularının sorulduğu yer.
- **Rate Limiting:** "Sen çok hızlı geliyorsun, biraz bekle" (429 Too Many Requests).
- **AuthN/AuthZ:** JWT doğrulama.

### 5. Uygulama Sunucusu (İş Mantığı)
Kodun çalıştığı yer. (Node.js, Go, Java).
- İstek buraya geldiğinde CPU ve RAM harcamaya başlar.

### 6. Caching (Hızlı Erişim)
Veritabanına gitmeden önce Redis veya Memcached'e bakılır. "Bu sorunun cevabı bende var mı?"
- **Cache Hit:** Evet var -> Anında cevap dön (5ms).
- **Cache Miss:** Yok -> Veritabanına git.

### 7. Veritabanı (Gerçeğin Kaynağı)
En pahalı operasyon. Disk I/O, kilitler (locks), transaction yönetimi.
- Mimarın korkulu rüyası: "Full Table Scan".

---

## 3.2. Latency Budget (Gecikme Bütçesi Planlaması)

Kullanıcıya 200ms içinde cevap vermelisiniz. Bütçenizi nasıl harcayacaksınız?

| Bileşen | Maliyet (Ortalama) | Kalan Bütçe | Açıklama |
| :--- | :--- | :--- | :--- |
| **Toplam Bütçe** | - | **200ms** | Hedef |
| Mobile Network (4G) | 50ms | 150ms | Elimizde olmayan fiziksel gecikme. |
| DNS + SSL Handshake | 30ms | 120ms | Bağlantı kurulumu. |
| API Gateway | 10ms | 110ms | Yönlendirme ve Auth. |
| **Logic (Kod)** | 20ms | 90ms | Sizin yazdığınız kodun çalışma süresi. |
| **Database Query** | 50ms | 40ms | Veriyi diskten okuma. |
| Network RTT (Dönüş) | 30ms | 10ms | Cevabın kullanıcıya geri gitmesi. |
| **Pay (Margin)** | - | **10ms** | Hata payı. Çok riskli! |

> **Zanaatkarın Öğretisi:** Gördüğünüz gibi, verimli bir kod yazsanız bile (Logic: 20ms), network ve veritabanı bütçenin %80'ini yer. Bu yüzden mimari optimizasyon, kod optimizasyonundan daha fazla kazandırır.
