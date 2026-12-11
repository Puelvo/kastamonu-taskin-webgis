# Kastamonu Merkez WebGIS

Etkileşimli harita: `index.html`, veri: `data.js`, taşkın sınıfı görüntüsü: `taskin_duyarlilik.png`.
Bu üç dosya `scripts/06_webgis.py` ile otomatik üretilir.

## Yerelde açma
`index.html` dosyasına çift tıklamanız yeterli (internet bağlantısı gerekir: Leaflet ve altlık haritalar CDN'den yüklenir).

## GitHub Pages'te yayınlama
1. GitHub'da yeni, herkese açık bir depo oluşturun (ör. `kastamonu-webgis`).
2. Depo sayfasında **Add file → Upload files** ile bu klasördeki `index.html`, `data.js` ve
   `taskin_duyarlilik.png` dosyalarını yükleyip **Commit changes** deyin.
3. **Settings → Pages** bölümünde *Source* olarak **Deploy from a branch**, dal olarak `main` ve klasör olarak
   `/ (root)` seçip **Save** deyin.
4. 1–2 dakika sonra harita `https://<kullanici-adiniz>.github.io/kastamonu-webgis/` adresinde yayında olur.
   Bu bağlantıyı rapora ve sunuma ekleyebilirsiniz.

Veriler güncellenirse `scripts/06_webgis.py` betiğini yeniden çalıştırıp üç dosyayı tekrar yükleyin.
