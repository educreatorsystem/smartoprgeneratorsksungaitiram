# Sistem OPR SK Sungai Tiram — PWA

Fail ini sedia untuk diterbitkan melalui GitHub Pages.

## Kandungan
- `index.html` — sistem OPR + konfigurasi PWA
- `manifest.webmanifest` — manifest pemasangan
- `sw.js` — service worker/cache
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` — ikon aplikasi
- `apple-touch-icon.png` — ikon iPhone/iPad
- `.nojekyll`

## Publish ke GitHub Pages
1. Muat naik semua fail ini ke root repository GitHub.
2. Buka **Settings → Pages**.
3. Pilih **Deploy from a branch**.
4. Pilih `main` dan `/(root)`.
5. Buka URL GitHub Pages melalui HTTPS.

PWA akan menggunakan laluan relatif, jadi ia sesuai untuk URL GitHub Pages dalam subfolder repository. Data Google Sheet/Apps Script kekal menggunakan tetapan asal sistem.
