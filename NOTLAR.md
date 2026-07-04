# Geliştirme Notları — BOZKIR

4 Temmuz 2026, Claude Code ile.

## Konsept

Kurgusal bir kraft bira markası: **BOZKIR** — Ankara'nın kenarında eski bir un değirmeninde
kurulmuş bağımsız bira fabrikası. Tek dosyalık vitrin sitesi (`index.html`), framework yok.

## Tasarım kararları

- **Tek tema (koyu):** "gece taphanesi" atmosferi bilinçli tercih — koyu kavrulmuş malt zemini
  (#191007), kehribar vurgu (#E9A03B), krem metin
- **Tipografi:** Alfa Slab One (ahşap baskı hissi, başlıklar) + Archivo (gövde) + sistem mono
  (ABV/IBU/SRM verileri). Fontlar Türkçe (latin-ext) alt kümeleriyle base64 gömülü — site çevrimdışı da aynı görünür
- **Musluk listesi:** 6 kurgusal bira, her satırda gerçek bira terminolojisi (ABV/IBU/SRM);
  renk örnekleri gerçek SRM ölçeğine göre boyanır, satır hover'da kendi bira rengiyle parlar
- **Hero:** CSS ile çizilmiş bardak + canvas'ta yükselen baloncuklar
  (`prefers-reduced-motion` açıksa animasyon durur)

## Biralar

Sarı Başak (Pilsner) · Meltem (Ege IPA) · Tuz Gölü (Gose) · Kervan (Amber Ale) ·
Ayaz (Baltık Porter) · Kaçkar (Kestane Ballı Stout)

## Yayın

- GitHub Pages: https://denizcanseker.github.io/bozkir-bira/
- İlk Pages build'i "building"de takıldı; `POST /pages/builds` ile yeniden tetiklenince açıldı
