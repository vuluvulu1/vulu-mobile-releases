# vulu mobil — sürümler

vulu mobil uygulamasının (Android) yayımlanmış APK'ları. Kaynak kod ayrı, gizli bir depoda.

- **İlk kurulum:** [`apk/`](apk) klasöründeki en yeni APK’yı aç, **Download raw file** ile indir ve kur.
- **Sonrası:** uygulama açılışta `update.json`a bakar; yeni sürüm varsa kendisi indirir, başlatıcıda
  **Güncelle** düğmesi çıkar. Android her güncellemede bir kez onay ister.

`update.json` biçimi: `version`, `url` (bu deponun `apk/` klasöründeki dosya), `sha1`, `size`, `notes`.
