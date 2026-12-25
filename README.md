# relieve! — Yılbaşı '26 / Party Prototype

Bağımsız oynanabilir prototip; mevcut React/Firebase projesini değiştirmez. Node.js 18+ gerekir. Harici paket, API anahtarı ve Firebase hesabı gerektirmez.

## Çalıştırma

VS Code'da bu klasörü aç, terminalde `npm run dev` çalıştır. Tarayıcıda http://localhost:5174 aç. Tek kişi için **3 botla dene** seçeneği var. Gerçek oyun için **Oda kur** seç, farklı tarayıcı/cihazlardan oda koduyla katıl. Aynı Wi-Fi ağındaki cihazlar bilgisayarın `ipconfig` ile bulunan yerel IPv4 adresini kullanabilir: `http://192.168.x.x:5174`. Windows güvenlik duvarında yalnızca güvenilir özel ağ için izin gerekebilir. Misafir ağı cihazları birbirinden ayırabilir. Sunucuyu durdurmak için Ctrl+C.

## Kurallar

- 3–12 oyuncu, 3/5/7/8/10 tur. Her turda bir oyuncu sırayla hedef olur; gerçek cevap yazar. Diğerleri inandırıcı sahte cevaplar üretir.
- Cevap: 35 saniye, en çok 60 karakter. Pas mümkün. Herkes bitirdiğinde aşama erken kapanır.
- Tahmin: 20 saniye; gerçek cevap sahibi oy vermez, kimse kendi yalanına oy veremez. Pas mümkün.
- Gerçeği bulan +100; bir yalana verilen her yanlış oy yalanın sahibine +100. Gerçek cevap gelmezse veya iki farklı seçenek yoksa tur puansız geçilir. Aynı cevaplar birleştirilir: gerçek cevap önceliklidir; diğer eşit cevaplardan rastgele biri seçilir ve yalnızca o yalan puanlanabilir.
- Sonuç 14 saniye görünür; oda sahibi erken geçebilir. Final: toplam skor, doğru tahmin ve kandırma unvanları. Eşitlikte ortak kazanan.

## Teknik sınırlar

Sunucu otoriteli oyun durumu, oyuncu oturum token'ları, sunucu zamanlayıcısı ve gizli cevap/vote ayrımı. İstemciler durumu 650 ms aralıkla sorgular. Oyunlar RAM'de saklanır; sunucu kapanınca silinir. Bu bir LAN/demo MVP'sidir, üretim ortamına hazır değildir. İnternet dağıtımı için HTTPS, kalıcı depolama, rate limiting, kötüye kullanım önlemleri, oda/oyuncu yeniden bağlanma ve host devri politikaları gerekir. Çıkış yalnızca yerel oturumu temizler; oyuncu listeden otomatik silinmez. Botlar örnek cevap havuzu ve rastgele oy kullanır, gerçek insan davranışını simüle etmez.

`npm test`: gerçek HTTP istekleri üzerinden çok oyunculu tur/puan ve bot demo akışı. JS sözdizimi ayrıca kontrol edildi. Tarayıcı görsel testi çalışma ortamının tarayıcı erişim engeli nedeniyle tamamlanamadı.
