# Bölüm 7: Güvenlik Mimarlığı (Kale Duvarlarından Hücre Yapısına)

Eskiden güvenlik "dışarıdan içeri kimseyi alma" (Kale Modeli) şeklindeydi. Bulut çağında ise "içerideki herkes şüphelidir" (Hücre/Zero Trust Modeli) geçerlidir.

## 7.1. OWASP Top 10 (Mimar Gözüyle)
Geliştiricilerin ezbere bildiği listeye mimari açıdan bakalım:
1.  **Broken Access Control:** Yetkisi olmayan birinin `admin` endpoint'ine erişmesi. -> *Çözüm:* API Gateway seviyesinde merkezi yetki kontrolü.
2.  **Injection (SQLi):** -> *Çözüm:* ORM kullanımı ve WAF (Web Application Firewall) konumlandırması.
3.  **Insecure Design:** Tasarım aşamasında güvenliğin düşünülmemesi. -> *Çözüm:* Threat Modeling (Tehdit Modellemesi).

## 7.2. Kimlik ve Erişim Yönetimi (IAM)
- **OAuth 2.0:** Yetkilendirme (Authorization) standardı. "Google ile Giriş Yap" dediğinizde şifrenizi vermezsiniz, sadece bir "Access Token" alırsınız.
- **OpenID Connect (OIDC):** Kimlik Doğrulama (Authentication) katmanı. OAuth 2.0'ın üzerine "Bu kim?" sorusunu ekler.
- **JWT (JSON Web Token):**
    - **Stateless:** Sunucu token'ı hafızada tutmaz, token kendi kendini doğrular (imza sayesinde).
    - **Dikkat:** Token çalınırsa süresi dolana kadar kullanılabilir. Refresh Token mekanizması şarttır.

## 7.3. Şifreleme (Cryptography)
- **Hashing vs Encryption:**
    - *Hashing (Özetleme):* Tek yönlüdür (Şifreler için). Geri döndürülemez. (Bcrypt, Argon2).
    - *Encryption (Şifreleme):* İki yönlüdür (Kredi kartı verisi için). Anahtarla geri açılabilir. (AES-256).
- **Key Management (Anahtar Yönetimi):** Şifreleme anahtarlarını kodun içinde (hardcoded) saklamak, anahtarı paspasın altına koymak gibidir. (AWS KMS, HashiCorp Vault kullanın).

## 7.4. DevSecOps
Güvenliği CI/CD boru hattına entegre etmek.
- **SAST (Static Analysis):** Kodu derlemeden tarar. (SonarQube).
- **DAST (Dynamic Analysis):** Çalışan uygulamaya saldırı simülasyonu yapar. (OWASP ZAP).
