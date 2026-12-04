# TK IPTV

Xtream Codes ve M3U listeleri için IPTV oynatıcı. Mac, iPhone ve Samsung Smart TV / Smart Monitor (Tizen) için.

**TK TV içerik sağlamaz.** Kendi IPTV aboneliğinin bilgileriyle (Xtream Codes ya da M3U bağlantısı) kullanılır. Bilgilerin yalnızca kendi cihazında saklanır.

## İndir

<p align="center">
  <a href="https://github.com/turgutkumas3-create/tk-tv/releases/latest/download/TK-TV-mac-arm64.dmg"><img alt="Mac (M1–M4) indir" src="https://img.shields.io/badge/Mac_M1%E2%80%93M4-%C4%B0ND%C4%B0R-ff5a3c?style=for-the-badge&logo=apple&logoColor=white" height="46"></a>
  &nbsp;
  <a href="https://github.com/turgutkumas3-create/tk-tv/releases/latest/download/TK-TV-mac-x64.dmg"><img alt="Mac (Intel) indir" src="https://img.shields.io/badge/Mac_Intel-%C4%B0ND%C4%B0R-ff5a3c?style=for-the-badge&logo=apple&logoColor=white" height="46"></a>
  &nbsp;
  <a href="https://github.com/turgutkumas3-create/tk-tv/releases/latest/download/TK-TV.wgt"><img alt="Samsung TV indir" src="https://img.shields.io/badge/Samsung_TV-%C4%B0ND%C4%B0R-1428a0?style=for-the-badge&logo=samsung&logoColor=white" height="46"></a>
  &nbsp;
  <a href="https://github.com/turgutkumas3-create/tk-tv/releases/latest/download/TK-TV.ipa"><img alt="iPhone indir" src="https://img.shields.io/badge/iPhone-%C4%B0ND%C4%B0R-111111?style=for-the-badge&logo=apple&logoColor=white" height="46"></a>
</p>

<p align="center"><sub>Hangi Mac'in olduğunu bilmiyorsan: sol üstteki Apple menüsü → <b>Bu Mac Hakkında</b>. "Çip: Apple M…" yazıyorsa <b>M1–M4</b>, "İşlemci: Intel" yazıyorsa <b>Intel</b> butonuna bas.</sub></p>

Tüm dosyalar ve sürüm notları: **[Releases](../../releases/latest)**

## iPhone'a kurulum

App Store'da olmadığı için `TK-TV.ipa` dosyası kendi Apple ID'nle (ücretsiz hesap yeterli) imzalanarak kurulur. En kolay yol Mac'teki **iloader** uygulaması:

1. Mac'e [iloader](https://github.com/nab138/iloader/releases/latest/download/iloader-darwin-universal.dmg)'ı indir ve aç, Apple ID'nle giriş yap.
2. Yukarıdaki **iPhone İNDİR** butonuyla `TK-TV.ipa`'yı Mac'e indir.
3. iPhone'u kabloyla Mac'e bağla. iloader'da iPhone'unu (**USB**) seç → **Import IPA** → `TK-TV.ipa`.
4. iPhone'da **Ayarlar › Genel › VPN ve Aygıt Yönetimi**'nde Apple ID'ne **Güven** de; **Ayarlar › Gizlilik ve Güvenlik › Geliştirici Modu**'nu aç.

Ücretsiz Apple hesabıyla kurulan uygulamalar **7 gün** geçerlidir; süre dolunca aynı adımlarla (3. adım) yeniden kurman yeterli, listen silinmez. İstersen SideStore/AltStore ile de kurabilirsin.

## Telefondan TV'ye liste aktarma (karekod)

1. TV'de **TK IPTV**'yi aç → **Ayarlar › Telefondan aktar** (liste yoksa açılış ekranında). Ekranda bir karekod çıkar.
2. iPhone'da **Kamera**'yla karekodu okut, **TK TV'de aç**'a dokun → **Gönder**.
3. TV listeyi birkaç saniyede alır. Kamera açmazsa telefondaki TK TV'de **Ayarlar › TV'ye gönder**'e TV'deki kodu yaz.

Liste, gönderilmeden önce telefonda şifrelenir ve ntfy.sh aktarma servisi üzerinden TV'ye ulaşır; kod 10 dakika geçerlidir.

## Mac'e kurulum

1. İşlemcine uygun `.dmg` dosyasını indir ve aç.
2. Açılan pencerede **TK TV** simgesini aynı penceredeki **Applications** kısayolunun üzerine sürükle.
3. İlk açılışta "geliştirici doğrulanamadı" uyarısı çıkarsa: **Sistem Ayarları → Gizlilik ve Güvenlik** bölümüne git ve en alttaki **"Yine de Aç"** düğmesine bas. Bu adım bir kez yapılır.

## Samsung TV / Smart Monitor'e kurulum

1. **Geliştirici modunu aç.**
   - 2024 ve sonrası modeller: **Uygulamalar** sekmesinde en alta in ve **Uygulama Ayarları**'nı aç.
   - Daha eski modeller: **Uygulamalar** ekranını aç.
   - Orada **12345** gir. Kumandanda rakam tuşu yoksa telefondaki SmartThings uygulamasının sanal kumandasını (123 düğmesi) ya da bir USB klavye kullan.
   - Açılan pencerede **Developer mode: On** yap ve **Host PC IP** kutusuna bilgisayarının IP adresini yaz.
   - TV'yi fişten çekip 30 saniye sonra tak.
2. Bilgisayarına ya da telefonuna **[Apps2Samsung](https://apps2samsung.madebypatrick.nl)** uygulamasını kur ve TV'ni seç.
3. **"Bir dosya kur…"** seçeneğiyle `TK-TV.wgt` dosyasını seç. İlk kurulumda Samsung hesabınla giriş yapman istenir.

### Kumanda

- **Yön tuşları + OK:** Menülerde, kanal listesinde ve afişlerde gezinme
- **Canlı TV:** Kanala bir kez OK küçük ekranda başlatır, aynı kanala ikinci OK tam ekrana geçirir
- **CH+ / CH−:** Kanal değiştirir
- **Geri:** Tam ekrandan çıkar
- **Kırmızı:** Favoriye ekler
- **Sarı:** Yayın bilgisini açar
- **Mavi:** Görüntü ölçeğini değiştirir
