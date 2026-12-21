# BuildLord's Tabs (Fabric, Minecraft 26.3, sadece istemci) - v1.2.0

Yaratıcı mod envanterine 16 sekme ekler:

| Sekme | İçerik |
|---|---|
| Araçlar | İşaretleyiciler (16 renk), Son Blok Aracı, Yatay/Dikey Doldurma Çubukları |
| Sancak Harfleri | 16 renk x (A-Z, 0-9, noktalama). Koyu sancakta beyaz, açıkta siyah harf. Her sancağın sonunda arka plan renginde çerçeve var. |
| Mini Bloklar | Oyundaki temel blokların mini kafa hali |
| Harf Kafaları | Meşe, taş ve beton (16 renk) harf/rakam/noktalama kafaları |
| İnsanlar, Canavarlar, Yiyecekler, Elektronik Cihazlar | Temalı kafalar |
| Dekoratif Bloklar / Dekoratif Bloklar 2 | Fıçı, çalışma masası vb. mini hali / vanilla'da olmayan dekoratif kafalar |
| Yılbaşı, Cadılar Bayramı | Temalı kafalar |
| Ülke Bayrakları | Ülke bayrakları (Türkçe isimli) |
| Sade Renkler | Düz renkli kafalar |
| Tılsımlar | Büyü masası dili ve rün kafaları |
| Semboller | Ok, artı/eksi, simge ve trafik işareti kafaları |

## Ayarlar
Mod Menu > BuildLord's Tabs > Ayarlar: her sekmeyi açıp kapatabilirsin. Kapalı sekme yaratıcı modda görünmez.
Değişiklikler oyunu yeniden başlatınca geçerli olur. Ayar dosyası: `config/buildlords_tabs.json`.

Gereksinimler: Minecraft 26.3, Fabric Loader 0.20.1+, Fabric API (26.3), Java 25. Mod Menu isteğe bağlı.

## Derleme (GitHub Actions)
Depoya yükle, Actions sekmesinden `BuildLords-Tabs-jar` dosyasını indir.

## Veri kaynakları
- Sancak tarifleri: 256Arts/Minecraft-Letter-Banners (CC0).
- Kafa dokuları: Minecraft-Heads.com herkese açık verisi (Random-MC/MinecraftHeads yansısı).
- `tools/generate_data.py`, `data.json` dosyasını üretir.

## Araçlar (v1.2.0)
Araçlar sadece "BuildLord'un Araçları" sekmesinden alınanlarla çalışır; sıradan boya/çubuk/tüy bir şey yapmaz.
- **İşaretleyici (16 renk):** 2 bloğa sağ tıkla, alanın kenarları o renkte parçacıkla çizilir. Shift + sağ tık işareti kaldırır.
- **Son Blok Aracı:** Sağ tık, en son koyduğun bloğun koordinatını yazar (şulker kutusu gibi eşyalarda içindekilerle birlikte) ve 10 sn çerçeveler.
- **Doldurma çubukları:** Alan işaretliyken, yan ele blok al, ana elde çubukla bir yüzeye sağ tıkla. Yatay çubuk yatay, dikey çubuk dikey düzlemi doldurur.
  Doldurma `/fill` komutuyla yapılır, bu yüzden yetki (OP / hile açık) gerekir.
