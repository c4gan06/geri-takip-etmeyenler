# Geri Takip Etmeyenler

Instagram'da seni geri takip etmeyen hesapları bulan küçük bir web sitesi.

Instagram'dan indirdiğin veri dosyasını siteye atıyorsun, site takip ettiklerinle takipçilerini karşılaştırıp listeyi çıkarıyor.

**Canlı site:** https://c4gan06.github.io/geri-takip-etmeyenler/

## Gizlilik

- Şifre istemez, Instagram hesabına giriş yapmaz.
- Yüklediğin dosya **hiçbir sunucuya gönderilmez**. Her şey senin tarayıcında hesaplanır, sayfayı kapatınca gider.
- Kodun tamamı bu repoda, `index.html` içinde. İsteyen açıp kontrol edebilir.
- Takipten çıkarma gibi bir işlem yapmaz. Sadece liste gösterir, sen profillere girip elle çıkarırsın.

> Bu proje Instagram veya Meta ile bağlantılı değildir, resmi bir araç değildir.

## Özellikler

- ZIP dosyasını direkt okur, ya da `followers_1.json` ve `following.json` dosyalarını ayrı ayrı seçebilirsin (HTML biçimi de desteklenir).
- 3 sekme: seni geri takip etmeyenler, senin takip etmediğin takipçilerin, karşılıklı takipleşenler.
- Arama ve sıralama (en eski / en yeni takip, A-Z, Z-A).
- Kontrol ettiğin hesapları ✓ ile işaretleme (işaretler sadece senin tarayıcında saklanır).
- Listeyi kopyalama.
- "Örnekle dene" butonuyla dosya yüklemeden deneme.

## Veri dosyası nasıl indirilir

1. Instagram'da profil → ☰ menü → **Hesaplar Merkezi** (ya da ayarlarda "dışa aktar" diye ara).
2. **Bilgilerin ve izinlerin** → **Bilgilerini dışa aktar** → **Dışa aktarma oluştur**.
3. Hesabını seç → **Cihaza aktar**.
4. **Bilgileri özelleştir**'den sadece **Takipçiler ve takip edilenler**'i seç.
5. Tarih aralığı **Tüm zamanlar**, biçim **JSON** → **Dışa aktarmayı başlat**.
6. Hazır olunca ZIP'i indir ve siteye at.

Direkt link: https://accountscenter.instagram.com/info_and_permissions/dyi/

## Kullanılanlar

- HTML, CSS, JavaScript (framework yok)
- [JSZip](https://stuk.github.io/jszip/) — ZIP dosyasını tarayıcıda açmak için

## Geliştiren

Murat Çağan Şahin — [@c4gan06](https://github.com/c4gan06)
