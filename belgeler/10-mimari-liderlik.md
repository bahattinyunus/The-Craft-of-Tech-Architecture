# Bölüm 10: Mimari Liderlik (İnsanları Yönetmek)

Teknik sorunların çözümü vardır, insan sorunları ise sanattır. Bir mimar zamanının %50'sini teknik, %50'sini sosyal konulara harcar.

## 10.1. Paydaş Yönetimi (Stakeholder Management)
Mimar, CEO ile Junior Developer arasındaki köprüdür.
- **CEO'ya:** "Bu refactoring bize %20 hız kazandıracak ve sunucu maliyetini %15 düşürecek." (Para ve Hız dili).
- **Developer'a:** "Bu pattern'i kullanırsak kod tekrarından kurtulacağız ve daha clean code olacak." (Teknik kalite dili).

## 10.2. Karar Verme Sanatı ve ADR
Mimari kararlar toplantı odalarında havada kalmamalıdır. **ADR (Architectural Decision Records)** kullanarak kararları demokratize edin.
- Bir karar alırken "Neden?" sorusunun cevabını, alternatifleri ve kabul edilen riskleri yazılı hale getirin. Gelecekteki ekip arkadaşlarınız size dua edecektir.

## 10.3. Fildişi Kulesi Sendromu (Ivory Tower)
Sadece diyagram çizip kod yazmayan mimar saygısını kaybeder.
- **Tavsiye:** Sprint'lerde %10-%20 oranında kod yazın. Zor problemleri çözün veya angarya işleri (kütüphane güncellemesi) üstlenerek ekibe "sizin yanınızdayım" mesajı verin.

## 10.4. Conway Yasası ve Ters Manşevra
"Sistemler, onları tasarlayan organizasyonların iletişim yapılarını kopyalar."
- **Reverse Conway Maneuver:** İstediğiniz mimari yapıya (örneğin Mikroservisler) uygun organizasyonel yapı (bağımsız küçük takımlar) kurun. Mimariyi düzeltmek için önce takımları düzeltin.
