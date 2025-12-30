# Bölüm 2: Mimari Odak Noktaları (-ilities)

Bir sistemi "çalışır" durumdan "mükemmel" duruma getiren, fonksiyonel olmayan gereksinimlerin (Non-Functional Requirements - NFR) ustalığıdır. Mimarın paletindeki renkler bunlardır.

## 2.1. İskelet Sistemi: Temel İlitiler
Bu dörtlü, her sistemin sağlık raporunda bakılması gereken ilk değerlerdir.

### 1. Scalability (Ölçeklenebilirlik)
Sistemin artan yüke verdiği tepkidir.
- **Yük Türleri:** İstek sayısı (RPS), veri hacmi (Data Volume), eşzamanlı kullanıcı (Concurrency).
- **Zanaatkar Notu:** "Ölçeklenebilirlik, performans değildir." Sistem yavaş olabilir (düşük performans) ama yük arttıkça yavaşlaması sabit kalıyorsa ölçeklenebilir demektir.

### 2. Availability (Erişilebilirlik - High Availability)
Sistemin ne kadar süre ayakta kaldığıdır.
- **Hesaplama:** `Erişilebilirlik = (Çalışma Süresi) / (Çalışma Süresi + Kesinti Süresi)`
- **9'lar Kuralı:** %99.9 (Yılda 8.7 saat kesinti) vs %99.999 (Yılda 5 dakika kesinti). Her '9' maliyeti 10 kat artırır.

### 3. Reliability (Güvenilirlik)
Sistemin hatasız çalışma olasılığıdır. Erişilebilir bir sistem sürekli 500 hatası dönüyorsa erişilebilirdir ama güvenilir değildir.
- **Resiliency (Dirençlilik):** Hata olduğunda sistemin çökmemesi, kendini iyileştirmesi (Self-healing).

### 4. Maintainability (Bakım Kolaylığı)
Sistemin evrimleşme hızıdır.
- **Göstergeler:** Yeni bir eklenti yapmak ne kadar sürüyor? Hata bulmak (MTBF) ne kadar kolay?

---

## 2.2. İleri Seviye Odak Noktaları

### Elasticity (Esneklik)
Sistemin yük azaldığında kaynakları küçültebilme yeteneğidir (Cost optimization). Bulut mimarisinin kalbidir. Scalability sadece büyümeyi, Elasticity küçülmeyi de kapsar.

### Observability (Gözlemlenebilirlik)
Sistemin iç durumunu, dışarıdan bakarak (loglar, metrikler) anlayabilme yeteneğidir. "Neden bozuldu?" sorusunun cevabıdır.

---

## 2.3. Ödünleşim (Trade-off) Senaryoları

Mimarın günlük hayatta verdiği savaşlar:

| Hedeflenen Özellik | Feda Edilen (Trade-off) | Neden? |
| :--- | :--- | :--- |
| **Yüksek Tutarlılık (Consistency)** | Düşük Gecikme (Latency) | Her veri yazıldığında tüm kopyaların güncellenmesini beklerseniz, hız kaybedersiniz. (CAP Teoremi) |
| **Yüksek Güvenlik (Security)** | Kullanılabilirlik (Usability) | 2FA, karmaşık şifreler ve VPN'ler kullanıcı deneyimini zorlaştırır. |
| **Hızlı Pazara Çıkış (Time-to-Market)** | Bakım Kolaylığı (Maintainability) | Hızlı kod yazmak (Spaghetti code), gelecekteki bakımı kabusa çevirir. (Teknik Borç) |

> **Zanaatkarın Sırrı:** Mükemmel bir mimari yoktur, sadece iş hedefleriyle en iyi örtüşen ödünleşimler vardır. Facebook için "Tutarlılık" feda edilebilir (bir beğeni 3 saniye geç görülebilir) ama bir Banka için asla feda edilemez.
