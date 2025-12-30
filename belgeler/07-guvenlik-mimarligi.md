# Bölüm 7: Güvenlik Mimarlığı (Sıfır Güven)

Güvenlik bir eklenti değil, tasarımın en başından itibaren var olması gereken bir unsurdur.

## 7.1. Sıfır Güven (Zero Trust) Modeli
"Asla güvenme, her zaman doğrula" prensibi. Ağın içindeki hiçbir şeyin varsayılan olarak güvenilir olmadığını savunur.

## 7.2. AuthN vs AuthZ
- **Authentication (Kimlik Doğrulama):** "Kimsin?" (JWT, OAuth2, OpenID Connect).
- **Authorization (Yetkilendirme):** "Neye iznin var?" (RBAC, ABAC).

## 7.3. Veri Güvenliği
- **Encryption at Rest:** Veritabanındaki verinin şifrelenmesi.
- **Encryption in Transit:** Verinin ağ üzerinden taşınırken şifrelenmesi (TLS/SSL).
