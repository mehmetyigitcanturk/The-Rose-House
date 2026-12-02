# The Rose House

<p align="center"><img src="assets/logo-lockup.png" alt="The Rose House" width="480"></p>

Online çiçek siparişi sitesi: aynı gün teslimat, görsel onaylı teslim, karanlık/aydınlık tema.

Tek dosyalık statik siteyi (`index.html`) içerir. Fontlar dosyanın içine gömülüdür, derleme veya bağımlılık gerekmez.

## Yerelde çalıştırma

`index.html` dosyasını tarayıcıda açın veya:

```bash
python3 -m http.server 8000
```

## GitHub Pages ile yayınlama

1. Depoyu GitHub'a gönderin (`main` dalı).
2. **Settings → Pages → Source: GitHub Actions** seçin.
3. `.github/workflows/pages.yml` her push'ta siteyi otomatik yayınlar.

## Dosyalar

- `index.html`: site (HTML, CSS, JS, gömülü fontlar)
- `favicon.svg`, `assets/`: logo (SVG koyu/açık, 512 px ikon, apple-touch-icon, favicon, yatay logo). Siteki gül çizimiyle aynıdır
- `.nojekyll`: Pages'in Jekyll işlemesini kapatır
- `.github/workflows/pages.yml`: otomatik yayın
