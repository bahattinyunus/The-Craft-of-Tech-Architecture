# Bölüm 8: Observability (Gözlemlenebilirlik)

"Sistemim neden yavaş?" sorusuna cevap verebilmek için sistemin iç durumunu dışarıdan gözlemleyebilmemiz gerekir.

## 8.1. Üç Sütun (Three Pillars)
1. **Metrics:** Sayısal veriler (Kaç istek geldi? CPU kullanımı ne?).
2. **Logging:** Olayların metin tabanlı kayıtları (Ne oldu?).
3. **Tracing:** Bir isteğin tüm sistem içindeki yolculuğu (Nerede vakit geçti?).

## 8.2. SLO, SLA ve SLI
- **SLI (Indicator):** Ölçtüğümüz değer (örneğin gecikme).
- **SLO (Objective):** Hedeflediğimiz değer (%99.9 oranında 200ms altı).
- **SLA (Agreement):** Müşteriye verilen yasal taahhüt.
