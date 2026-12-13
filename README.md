<div align="center">
  <img src="varliklar/banner.png" alt="Teknoloji Mimarlığı Zanaatı Banner" width="100%">
</div>

# Teknoloji Mimarlığı Zanaatı: Masterclass ve Rehber

[![Lisans: MIT](https://img.shields.io/badge/Lisans-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Durum: Devam Ediyor](https://img.shields.io/badge/Durum-Devam_Ediyor-orange.svg)]()
[![Mimar: Bahattin Yunus Çetin](https://img.shields.io/badge/Mimar-Bahattin_Yunus_Çetin-blue.svg)]()

> "Mimar, en zor kodu yazan kişi değil, yazılması gereken kod miktarını en aza indiren kişidir."

## 📚 Hızlı Erişim
[📖 Sözlük](SOZLUK.md) | [🗺️ Yol Haritası](YOL_HARITASI.md) | [📝 Katkı Rehberi](KATKI_REHBERI.md) | [🎯 Vizyon](VIZYON.md)

---

## 🌌 Giriş: Neden "Zanaat"?

Teknoloji dünyasında "Mimar" unvanı, genellikle fildişi kulelerinden sahaya inmeyen, diyagramları gerçek hayattan kopuk, soyut yöneticilerle karıştırılmaktadır. Bu algı, sektördeki en büyük yanılgılardan biridir. Oysa gerçek teknoloji mimarlığı, köklerini derin bir teknik bilgiden alan, sanatsal bir titizlik gerektiren saf bir **zanaattır (craft)**. Tıpkı bir heykeltıraşın mermeri işlemesi veya usta bir marangozun ahşaba şekil vermesi gibi; bir teknoloji mimarı da veriyi, ağ trafiğini, sunucu kaynaklarını ve en önemlisi insan kaynağını işleyerek, yaşayan ve nefes alan sürdürülebilir bir ekosistem inşa eder.

Bu depo, bir yazılım geliştiricinin sadece "nasıl kod yazılacağını" öğrendiği kaynaklardan biri değildir. Burası, "neden o teknolojinin seçilmesi gerektiğini", bu seçimin 5 yıl sonra sistemi nasıl etkileyeceğini ve teknik borcun nasıl yönetileceğini anlatan, kandan ve terden beslenen, siperlerde öğrenilmiş derslerle dolu bir başvuru kaynağıdır. Amacımız, sizi sadece iyi bir mühendis değil, vizyoner bir zanaatkar yapmaktır.

---

## 📚 İçindekiler (Genişletilmiş)

1. [Bölüm 1: Yazılımcıdan Mimara Geçiş](#bölüm-1-yazılımcıdan-mimara-geçiş---zihniyet-dönüşümü)
2. [Bölüm 1.5: Vaka Analizi - Hızlı Büyümenin Sancısı](#bölüm-15-vaka-analizi---hızlı-büyümenin-sancısı)
3. [Bölüm 2: Mimari Odak Noktaları (-ilities)](belgeler/02-mimari-odak-noktalari.md)
4. [Bölüm 3: Büyük Resmi Görmek (Sistem Akışı)](belgeler/03-buyuk-resmi-gormek.md)
5. [Bölüm 4: Modern Mimari Stilleri](belgeler/04-modern-mimari-stilleri.md)
6. [Bölüm 5: Veri Mimarlığı](belgeler/05-veri-mimarligi.md)
7. [Bölüm 6: API Tasarımı ve Stratejileri](belgeler/06-api-tasarimi.md)
8. [Bölüm 7: Güvenlik Mimarlığı (Zero Trust)](belgeler/07-guvenlik-mimarligi.md)
9. [Bölüm 8: Observability (Gözlemlenebilirlik)](belgeler/08-observability.md)
10. [Bölüm 9: Test Mimarlığı ve Kalite Güvencesi](belgeler/09-test-mimarligi.md)
11. [Bölüm 10: Mimari Liderlik ve Mentorluk](belgeler/10-mimari-liderlik.md)
12. [📊 Zanaatkarın Karar Matrisi](#-zanaatkarın-karar-matrisi)
13. [🚫 Zanaatkarın Anti-Desenleri](#-zanaatkarın-anti-desenleri)
14. [✅ Zanaatkarın Checklist'i (Checklist)](#-zanaatkarın-check-listi)
15. [🧰 Zanaatkarın Araç Çantası](#-zanaatkarın-araç-çantası)
16. [🏗 Depo Yapısı](#-depo-yapısı)

---

# Bölüm 1: Yazılımcıdan Mimara Geçiş - Zihniyet Dönüşümü

Yazılımcılıktan mimarlığa geçiş, sadece unvanın değişmesi değil, tüm düşünce yapısının (mindset) kökünden değişmesidir. Bir yazılımcı genellikle "Bu fonksiyon çalışıyor mu?" veya "Bu algoritma ne kadar hızlı?" sorularına odaklanır. Ancak bir mimar, "Bu çözüm 2 yıl sonra ekibimin başına bela olur mu?", "Bu kütüphaneyi seçersek kime bağımlı kalırız?" veya "Bu sistemin bakım maliyeti, getirdiği kârdan yüksek mi?" sorularıyla boğuşur. Bu bölümde, kodun detaylarında kaybolmaktan çıkıp, sistemin genel sağlığına ve geleceğine odaklanmayı, yani "büyük resmi görmeyi" öğreneceğiz.

### 🚀 Mimari Borç ve Sistem Entropisi
Kod yazarken "şimdilik böyle yapalım, sonra düzeltiriz" dediğiniz her an, sisteme görünmez bir faiz yükü bindirirsiniz. İşte buna **Mimari Borç (Technical Debt)** denir. Mimarın en asli görevi, borç almayı yasaklamak değil, bu borcun faizini (bakım ve değişim maliyeti) yönetilebilir seviyede tutmaktır. Ayrıca, termodinamiğin ikinci yasası gibi, yazılım sistemleri de zamanla **Sistem Entropisi**'ne yenik düşer; yani doğal olarak karmaşaya, düzensizliğe ve çürümeye meyillidirler. Gerçek bir zanaatkar, yazdığı temiz kodla değil, kurduğu disiplinli mimari yapıyla bu kaçınılmaz çürümeye karşı koyan kişidir.

---

# Bölüm 1.5: Vaka Analizi - "Hızlı Büyümenin Sancısı"

Teorik bilgi her zaman pratikte sınanmaya muhtaçtır. Bu yüzden, gerçek hayattan alınmış, kanlı canlı bir senaryo üzerinden mimari düşünce yapısını incelememiz hayati önem taşır. Çoğu start-up, teknik yetersizlikten değil, yanlış mimari kararların getirdiği operasyonel yükün altında ezildiği için batar.

### 📋 Senaryo: Black Friday Sınavı
Hızla büyüyen bir E-Ticaret girişiminde çalıştığınızı hayal edin. Yönetim, yaklaşan "Black Friday" (Efsane Cuma) indirimlerinde trafiğin normalin 20, hatta 50 katına çıkacağını öngörüyor. Mevcut sistem monolitik, veritabanı şişmiş ve sunucular zaten %80 kapasiteyle çalışıyor. Bir yazılımcı refleksiyle hemen "kodu optimize edelim", "sunucu kiralayalım" diyebilirsiniz. Ancak bir mimar, soruna daha stratejik yaklaşır.

**Zanaatkarın Refleksi:** Mimar, "Tüm sistemin ayakta kalmasına gerek yok" diyerek olaya başlar. Kritik olmayan servisleri (yorum yapma, favoriye ekleme) kapatmayı, siparişleri anlık işlemek yerine bir kuyruğa (Queue) atarak veritabanını korumayı ve kullanıcıya "Siparişiniz alındı" diyerek asenkron bir deneyim sunmayı planlar. Bu zafer hikayesi, mimarlığın kod yazmak değil, trafik ve veri akışını yönetmek olduğunu kanıtlar. **Zanaatkarın Öğretisi:** "Yazılım problemleri genellikle yanlış koddan değil, yanlış yapılandırılmış veri akışlarından kaynaklanır."

---

## 📊 Zanaatkarın Karar Matrisi

Mimarlık, her gün yüzlerce seçenek arasından "en az kötü olanı" seçme sanatıdır. Mükemmel çözüm yoktur, sadece o anki şartlara en uygun "ödünleşim" (trade-off) vardır. Aşağıdaki matris, en sık karşılaşılan teknoloji seçimlerinde bir pusula görevi görmesi için hazırlanmıştır.

| Özellik | REST | gRPC | GraphQL | Açıklama ve Zanaatkar Notu |
| :--- | :--- | :--- | :--- | :--- |
| **Protokol** | HTTP 1.1/2 | HTTP/2 (Binary) | HTTP (Tek Endpoint) | REST evrenseldir, gRPC performans canavarıdır, GraphQL ise esneklik sunar. |
| **Yük (Payload)** | JSON/XML (Okunabilir) | Protobuf (Sıkıştırılmış) | JSON (Seçimli) | Binary veri (gRPC) CPU dostudur ama debug etmesi zordur. JSON insan dostudur ama şişkindir. |
| **Kullanım Alanı** | Public API'lar | Microservices arası | Dashboard, Mobil | Dış dünyaya REST açın, içeride gRPC ile uçun, Mobile GraphQL verin. |
| **Öğrenme Eğrisi**| Düşük | Orta | Yüksek | Ekip yetkinliği burada kritik bir karardır. Junior ağırlıklı bir ekibe gRPC dayatmak intihardır. |

---

## 🚫 Zanaatkarın Anti-Desenleri

Tarih, sadece başarı hikayeleriyle değil, aynı zamanda ibretlik felaketlerle doludur. Bir mimar olarak ne yapmanız gerektiğini bildiğiniz kadar, **ne yapmamanız** gerektiğini de bilmelisiniz. İşte mimarların sıkça düştüğü ölümcül tuzaklar:

1.  **The Stovepipe System (Soba Borusu Sistemi):** Birbirinden tamamen kopuk, kendi veritabanlarına ve kurallarına sahip, entegrasyonu imkansız alt sistemler inşa etmek. Bu, şirketi silolara böler ve veri tutarlılığını yok eder.
2.  **Gold Hammer (Altın Çekiç):** "Elimdeki tek alet çekiçse, her sorun bana çivi gibi görünür." Sırf çok seviyorsunuz veya trend oldu diye, her probleme (örneğin basit bir blog sitesine) Mikroservis veya Kubernetes ile saldırmak, projenin sonunu getirir.
3.  **Architecture Astronaut (Mimari Astronot):** Gerçeklikten, koddan ve iş ihtiyaçlarından o kadar kopmuş bir mimar ki, sadece bulutların üzerinde, uygulanması imkansız, aşırı karmaşık ve soyut diyagramlar çizer. Bu sistemler kağıt üzerinde mükemmel, gerçekte ise birer hayaldir.
4.  **The Big Ball of Mud (Büyük Çamur Topu):** Başlangıçta "hızlı çıkalım" diye kuralsızca yazılan, zamanla kimsenin dokunmaya cesaret edemediği, her yeri birbirine dolanmış, dokümantasyonsuz ve test edilmez kaotik kod yığınları.

---

## ✅ Zanaatkarın Check-list'i (Checklist)

Yeni bir sistem tasarlarken, bir kodu review ederken veya kritik bir mimari karar alırken, aşağıdaki listeyi bir "Pilotun Uçuş Öncesi Kontrol Listesi" gibi kullanın. Bu sorular hayat kurtarır.

- [ ] **Sadelik (Simplicity):** Bu sistemi daha basit, daha az hareketli parça ile kurgulayabilir miydim? Karmaşıklık, güvenilirliğin en büyük düşmanıdır. (KISS prensibi).
- [ ] **Geri Dönülebilirlik (Reversibility):** Bu karardan 6 ay sonra vazgeçmek istersek bize maliyeti ne olur? Kapıları üzerinize kilitlemeyin. (Two-way door decisions).
- [ ] **Ölçeklenebilirlik (Scalability):** Tasarladığım bu yapı, trafik veya veri 10 katına (10x), hatta 100 katına (100x) çıkarsa nerede kırılır? Şimdiden bilmek zorundasınız.
- [ ] **İzlenebilirlik (Observability):** Gece yarısı sistem çöktüğünde, sorunun kaynağını (Log, Metric, Trace) 5 dakika içinde bulabilecek miyim? Yoksa kör uçuş mu yapıyorum?
- [ ] **Güvenlik (Security):** En kötü senaryoda (veritabanı sızdığında), veriler şifreli mi? Yetki kontrolleri katmanlı mı?

---

## 🚀 Modern Teknoloji Yığınları (Örnek Stackler)

Teknoloji seçimi, moda dergisine bakarak yapılmaz; işin ihtiyaçlarına ve ekibin yetkinliğine göre yapılır. İşte farklı senaryolar için kendini kanıtlamış "Savaş Testinden Geçmiş" (Battle-Tested) teknoloji kombinasyonları.

### 1. Ultra-Hızlı MVP (Startup Odaklı)
Hızın her şey olduğu, pazar doğrulamasının gerektiği senaryolar.
- **Frontend:** Next.js / Tailwind (Hızlı UI)
- **Backend:** Supabase / Firebase (Backend as a Service - Sunucu yönetimi yok)
- **Deployment:** Vercel (Tek tıkla yayına al)
- **Avantaj:** 1 günde ürün çıkarabilirsiniz. **Dezavantaj:** Ölçeklendikçe maliyet artar.

### 2. Yüksek Ölçekli Kurumsal (Enterprise Odaklı)
Güvenilirlik, ölçeklenebilirlik ve bakımın ön planda olduğu senaryolar.
- **Frontend:** React / Micro-frontends (Büyük ekipler için)
- **Backend:** Go / Java Spring Boot (Performans ve tip güvenliği)
- **Veri:** PostgreSQL (Master-Slave Replication) + Redis (Önbellek) + Kafka (Event Bus)
- **Infrastructure:** Kubernetes on AWS/GCP (Tam kontrol)
- **Avantaj:** Sonsuz ölçeklenebilir. **Dezavantaj:** Kurulum ve yönetim maliyeti yüksektir.

---

## 🧰 Zanaatkarın Araç Çantası

Bir ustayı alet çantasından tanırsınız. İşte modern bir teknoloji mimarının günlük hayatında elinin altında mutlaka bulunması gereken dijital enstrümanlar.

- **Diyagram ve Görselleştirme:**
    - [Mermaid.js](https://mermaid.js.org/): Kodu diyagrama çevirmek için vazgeçilmez. Dokümantasyonun içinde yaşar.
    - [Excalidraw](https://excalidraw.com/): Beyaz tahta hissi veren, hızlı karamalar ve toplantılar için ideal.
    - [Lucidchart](https://www.lucidchart.com/): Daha resmi ve kurumsal şemalar için endüstri standardı.
- **Karar Kayıtları:**
    - [ADR-tools](https://github.com/npryce/adr-tools): Mimari kararları Git üzerinde tutmak için CLI aracı.
- **Gözlem ve Takip:**
    - [Grafana](https://grafana.com/): Metrikleri görselleştirmek için dünyanın en iyi dashboard'u.
    - [Prometheus](https://prometheus.io/): Zaman serisi verilerini toplamak için standart.
- **Altyapı Yönetimi:**
    - [Terraform](https://www.terraform.io/): Altyapıyı kod olarak yönetmek (IaC) için tartışmasız lider.
    - [Kubernetes](https://kubernetes.io/): Konteyner orkestrasyonu için endüstri standardı.

---

## 🏗 Depo Yapısı

Bu repoyu gezerken kaybolmamanız için oluşturulmuş, her klasörün amacını ve barındırdığı zenginliği anlatan rehber.

```bash
├── belgeler/               # Teknik derinliği yüksek 10 bölümden oluşan, her biri bir kitap bölümü niteliğindeki masterclass içerikler.
├── diyagramlar/            # Sistem tasarımlarını, veri akışlarını ve mimari desenleri görselleştiren şemalar.
├── kaynaklar/              # Küratörlüğünü titizlikle yaptığımız okuma listeleri, videolar ve makale arşivleri.
├── ornekler/               # Gerçek hayattan uyarlanmış ADR şablonları, vaka analizleri ve kod parçacıkları.
├── varliklar/              # Deponun görsel bütünlüğünü sağlayan banner, logo ve ikon setleri.
├── SOZLUK.md               # Teknik terimler ansiklopedisi; kavram karmaşasına son veren tanımlar.
├── YOL_HARITASI.md         # Kariyer gelişim planı; junior'dan architect'e giden yol.
└── KATKI_REHBERI.md        # Topluluk katılım kuralları ve açık kaynak kültürü.
```

---

## 👨‍💻 Yazar ve Geliştirici

**Bahattin Yunus Çetin**
*BT Mimarı*

Trabzon, Of'ta yaşayan, teknik sistemler ve yazılım tasarımı zanaatında ustalaşmaya kendini adamış bir BT Mimarisi meraklısı ve üniversite öğrencisi. Teknolojiyi sadece bir iş olarak değil, insan hayatını iyileştiren bir sanat formu olarak görüyorum.

### 🌐 Benimle İletişime Geçin
- **GitHub:** [@bahattinyunus](https://github.com/bahattinyunus)
- **LinkedIn:** [Bahattin Yunus Çetin](https://www.linkedin.com/in/bahattinyunus/) - Bağlantı kurmaktan çekinmeyin!

---

## 🛡️ Lisans
Bu proje, bilginin özgürce paylaşılmasını desteklemek amacıyla [MIT Lisansı](LICENSE) altında lisanslanmıştır. Kaynak göstererek dilediğiniz gibi kullanabilir, değiştirebilir ve dağıtabilirsiniz.

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>Teknoloji Mimarlığı Zanaatı: Masterclass ve Rehber — SİSTEM TASARIMI</h3>

<p>
  <i>Disiplinler arası sistem düşüncesi ve ileri teknoloji odağında geliştirilen proje.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/The-Craft-of-Tech-Architecture#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0STEM%20TASARIMI-C8102E?style=for-the-badge" alt="PROJECT FOCUS: SİSTEM TASARIMI" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/The-Craft-of-Tech-Architecture#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
