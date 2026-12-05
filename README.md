# Gelişim Planı (GitHub Pages PWA)

Faz 1 (5 Ara 2026 – 17 Oca 2027) ve Faz 2 (18 Oca 2027 →) planının günlük takip uygulaması. Tek sayfa, sunucu yok, veriler tarayıcıda (localStorage).

## 2 dakikada yayına alma

1. github.com/new → Repository name: `p-7k2x` → **Public** → Create repository.
2. "uploading an existing file" bağlantısına tıkla, bu klasördeki 6 dosyayı sürükle: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md` → Commit changes.
3. Repo → **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, klasör `/ (root)` → Save.
4. 1–2 dakika sonra adres: **https://aydnomer.github.io/p-7k2x/**

## Telefona ve PC'ye kurma

- **Android (Chrome):** adresi aç → ⋮ menü → *Ana ekrana ekle* / *Uygulamayı yükle*.
- **PC (Chrome/Edge):** adres çubuğundaki "yükle" simgesi.

## Veriler ve yedek

- Telefon ve PC ayrı veri tutar. Her Pazar 20:00 değerlendirmesinde **Ayarlar → JSON indir**, diğer cihazda **JSON yükle**.
- Tarayıcı verilerini silersen kayıtlar gider; yedek dosyası tek güvencen.

## Güncelleme

`index.html`'i repoda değiştirip commit et; açık uygulama bir sonraki açılışta yeni sürümü alır (ağ öncelikli service worker).

## Sekmeler

| Sekme | Ne işe yarar |
| --- | --- |
| Bugün | Günün saat saat blokları, Normal / Yoğun / Sıfır modu, 3 değişmez (commit, gece İngilizcesi, 01:00 uyku), gün sonu kartı |
| Hafta | 7 günün özeti ve tamamlanma durumu |
| Pazar | Pazar bloğunun işleri, hafta içi notlar için Pazar kutusu, LinkedIn kurulumu ve haftalık rutin |
| Başvuru | Başvuru panosu: son gün, hedef Pazar, durum, notlar |
| Hata | Hata defteri, 1-3-7-14-30 gün aralıklı tekrar |
| KPI | Haftalık otomatik + elle KPI'lar, haftalık değerlendirme, aylık rapor, EF SET |
| Ayarlar | Final tarihleri, finalde gereken not, GNO hesaplayıcı, Bahar dersleri, yedek |
