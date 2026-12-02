# Anlatım simülasyonu: sahne-JSON sözleşmesi (taslak 1)

Adım Adım (Flutter) ve TAA Rehber (web) aynı JSON'u oynatır. Plan: /mnt/project-files/planlar/PLAN-anlatim-simulasyonu-2026-11-30.md

Kural: Adım Adım'da özellik varsayılan KAPALI, Ayarlar'da anahtar (`ayar-anlatim-simulasyonu`). Kapalıyken ders ekranı değişmez.

## Alanlar
- `surum` (int): 1
- `ders` (string): ders kimliği; `baslik` (string); `hedef` (string, tek soru)
- `sure_sn` (45..75)
- `sahneler[]`: `tur` (kanca | basit | tikanma | simulasyon | aha | sinav), `baslangic_sn`, `bitis_sn`, `ses` (seslendirme metni), `altyazi`, `nesneler[]`
- `nesneler[]`: `tip` (metin | simge | zaman_cizgisi | sayac | vurgu | secenek), `id`, `x`,`y` (0..1), `deger`, `hareket` (`id`'ye, `sn` süreli: git | belir | kaybol | say)
- `sinav`: `soru`, `secenekler[]`, `dogru` (index), `aciklama`

Kurallar: sessiz izlenebilir (altyazı zorunlu), tek kavram, ilk 5 sn "bu bana ne işe yarar" cevabı, süre < 90 sn, renk tek başına anlam taşımaz (erişilebilirlik).
