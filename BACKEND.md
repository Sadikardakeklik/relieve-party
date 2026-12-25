# Backend notları

## Yayınlama (Render, ücretsiz)
1. Bu klasörü bir GitHub reposuna gönder (server.mjs kökte, ekran dosyaları public/ içinde).
2. render.com → New → Blueprint → repoyu seç (render.yaml ayarları hazır) → Apply.
3. Çıkan https adresini iki telefondan aç, bir tur oyna.

- Ücretsiz sunucu 15 dk istek gelmezse uyur; ilk açılış yaklaşık 1 dk sürer. Sunumdan önce siteyi aç.
- Odalar bellekte: sunucu yeniden başlarsa veya yeni deploy gelirse oyunlar silinir. Sunum sırasında push etme. Tek instance çalışmalı.

## API (Ata için)
Hepsi `POST /api`, JSON gövde: `{type, ...}`. `create` ve `join` `{token, state}` döner.
Diğer isteklere `code` ve `token` eklenir.

| type | ek alanlar | kim / ne zaman |
|---|---|---|
| create | name, rounds (3/5/7/8/10), demo? | herkes |
| join | name, code | lobi |
| state | - | 650 ms'de bir sorgu |
| start | - | oda sahibi, en az 3 kişi |
| answer | round, text ("" = pas) | write |
| vote | round, option (null = pas) | vote |
| next | round | oda sahibi, reveal |
| leave | - | çıkışta (isteğe bağlı), `{left:true}` döner |

Aşamalar: lobby → write → vote → reveal → ... → final. Hata: `{error}` + 400/401/404/413/429/503.

## Ortam değişkenleri
- `PORT` (varsayılan 5174)
- `TRUST_PROXY=1`: proxy arkasında gerçek IP için (render.yaml'da var)
- `ALLOWED_ORIGIN=https://site-adresi`: yalnızca frontend ayrı bir adreste yayınlanırsa

## Bu sürümde eklenenler
- Oda sahibi 30 sn sessiz kalırsa sahiplik aktif bir oyuncuya geçer
- Lobide 2 dk sessiz kalan oyuncu listeden düşer
- `leave` isteği, `/health` adresi
- Dakikada 30 oda kurma / 30 hatalı kod sınırı (IP başına), en çok 500 oda
- Soru sayısı 10 → 30; 7 ve 10 tur desteği
- Parçalı gelen isteklerde Türkçe karakterlerin bozulabilmesi düzeltildi
