# BİLSEM Oyun Merkezi

Bakırköy BİLSEM Dijital Oyun Tasarlama Atölyesi öğrencilerinin oyunları.

- **Menü:** `index.html` (kategori, arama, rastgele oyun)
- **Oynatıcı:** `oyna.html?o=OYUN-KLASORU` (tüm oyunlar için aynı şablon)
- **Oyun listesi:** `games.json` (menü `oyunlar.js` dosyasını okur; GitHub bunu otomatik üretir)

## Yeni oyun eklemek

1. Küçük harfli, Türkçe karaktersiz, boşluksuz bir klasör aç: `ad-soyad-oyun-adi`
2. Oyunu bu klasöre `index.html` adıyla koy.
3. Depoya yükle. GitHub birkaç dakika içinde oyunu `games.json` ve menüye ekler.
4. İstersen `games.json` içinde oyunun bilgilerini düzenle (aşağıya bak).

## games.json alanları

| Alan | Anlamı |
| --- | --- |
| `slug` | Klasör adı |
| `ad` | Menüde görünen oyun adı |
| `yapan` | Öğrenci adı (yalnızca ilk ad önerilir) |
| `kategori` | Aksiyon, Arcade, Macera, Strateji, Simülasyon, Bilgi Yarışması, Bulmaca, Spor ve Yarış, Tıklama, Diğer |
| `emoji` | Kartta görünen simge |
| `aciklama` | Bir iki cümlelik tanıtım |
| `kontrol` | "Nasıl oynanır?" kutusunda görünen kontroller |
| `olcek` | `null` = oyun ekrana kendisi uyar. `[genişlik, yükseklik]` = sabit boyutlu oyun; oynatıcı bu boyutu ekranı dolduracak şekilde büyütür |
| `klavye` | `true` ise kartta "Klavye" etiketi çıkar, telefonda uyarı gösterilir |
| `uc_boyut` | 3D oyunlar için `true` |
| `iki_oyuncu` | Arkadaşla oynanabiliyorsa `true` |

## Kapak görselleri

`kapaklar/KLASOR-ADI.webp` (640×400). Kapak yoksa kart renkli bir zeminle gösterilir.

## Ortak kütüphaneler

3D oyunlar ve konfeti efekti `lib/` klasöründeki dosyaları kullanır. Böylece oyunlar dış sunuculara bağlı kalmaz.
Yeni bir 3D oyun three.js r128 kullanıyorsa `<script src="../lib/three.min.js"></script>` yazması yeterli.

## Eski sürümler

`arsiv.json` içindeki klasörler eski ya da tekrar eden sürümlerdir; menüde gösterilmez.
Eski bağlantılar (`/ac?oyun=...` ve klasör adresleri) `vercel.json` ile güncel sürüme yönlendirilir.
