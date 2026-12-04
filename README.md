# TK TV

Xtream Codes ve M3U listeleri için IPTV oynatıcı. Mac ve Samsung Smart TV / Smart Monitor (Tizen) için.

**TK TV içerik sağlamaz.** Kendi IPTV aboneliğinin bilgileriyle (Xtream Codes ya da M3U bağlantısı) kullanılır. Bilgilerin yalnızca kendi cihazında saklanır.

## İndir

Son sürüm: **[Releases](../../releases/latest)**

| Cihaz | Dosya |
|---|---|
| Mac (Apple Silicon: M1, M2, M3, M4) | `TK-TV-mac-arm64.dmg` |
| Mac (Intel) | `TK-TV-mac-x64.dmg` |
| Samsung TV / Smart Monitor (Tizen) | `TK-TV.wgt` |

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
