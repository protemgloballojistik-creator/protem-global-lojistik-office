# PROTEM GLOBAL LOJİSTİK — AI Ofis Teslimi

## İndir

[PROTEM_AI_OFIS_TAM_CALISIR_SURUM.zip dosyasını indir](https://github.com/protemgloballojistik-creator/protem-global-lojistik-office/raw/refs/heads/main/PROTEM_AI_OFIS_TAM_CALISIR_SURUM.zip)

Depo özeldir; GitHub hesabınızla giriş yapmanız gerekir.

## Teslim raporu

- **Dahil:** 9 Protem departmanı, ayrı Yapay Zekâ Planlayıcısı ve insan Genel Müdür yetkisi; hareketli 3D ofis; gerçek görev durumları ve sayıları; yerel JSON görev kayıtlarında saklanan denetlenebilir onay talepleri; Windows başlatıcısı; kurulum, kullanım ve geri yükleme talimatları.
- **Test edilen:** Kaynak ZIP olarak çıkarıldıktan sonra `npm test` başarılı (62 test); JavaScript sözdizimi ve ZIP bütünlüğü doğrulandı; uygulama `127.0.0.1:4747` üzerinde açıldı ve panel/API ile dokuz departman kontrol edildi. Testlerde sahte Claude çalıştırıcısı kullanıldı; gerçek Claude hesabıyla ajan görevi bu ortamda doğrulanmadı.
- **Bağlantı bekliyor:** Google Sheets/Drive, Gmail, Apps Script/OAuth callback, WhatsApp ve LinkedIn. Bu kaynaklarda bu servislerin bağlayıcıları/yetkilendirmeleri yoktur. Bu nedenle `:4174/__auth/callback` hatası güvenli biçimde giderildiği iddia edilmez; gerçek OAuth kurulumu ayrıca gerekir.
- **Kullanıcı ayarları:** Node.js 20+, Claude Code kurulumu ve hesap girişi; Genel Müdür kararları için en az 12 karakterli gizli `OFIS_ONAY_PIN`. PIN tanımlanmadığında onay karar düğmeleri devre dışı kalır. ZIP'e görev verileri veya gizli anahtar eklenmemiştir.
- **Harici işlem sınırı:** Onay kararı yalnızca kayda alınır. Paket müşteri teklifi göndermez, taşıyıcı atamaz, sosyal paylaşım yapmaz ve ödeme talimatı oluşturmaz. Görevler mevcut JSON kayıt sisteminde tutulur; Sheets veri kaynağıymış gibi davranılmaz.

## Windows kurulumu

1. ZIP dosyasını indirip bir klasöre çıkarın.
2. Komut İstemi'nde uygulama klasörüne geçin:

   ```bat
   cd baslangic-ofisi
   set "OFIS_ONAY_PIN=BURAYA_GIZLI_12_KARAKTERDEN_UZUN_PAROLA"
   baslat.bat
   ```

3. Tarayıcıda `http://127.0.0.1:4747` açın. Claude Code eksikse kurun, terminalde `claude` ile giriş yapın ve ofisi yeniden başlatın.

Diğer kurulum, yedekleme ve geri dönüş ayrıntıları ZIP içindeki `README.md` dosyasındadır. Portu internete herkese açmayın; ofis varsayılan olarak yalnızca bu bilgisayarda dinler.
