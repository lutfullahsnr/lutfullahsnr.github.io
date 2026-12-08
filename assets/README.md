# assets/ — medya klasörleri

Görsel eklemek için kod değiştirmen gerekmez: dosyayı doğru adla doğru klasöre koyman yeterli.
Dosya yoksa site o kartta otomatik olarak "Medya yakında" yer tutucusunu gösterir.

| Dosya | Ne işe yarar | Önerilen boyut |
|---|---|---|
| `img/profile.jpg` | Giriş ve İletişim bölümlerindeki profil fotoğrafı | 1200×1600 (3:4) |
| (tek fotoğraf) | Aynı `profile.jpg` iletişim bölümünde de kullanılır | dikey 3:4 önerilir |
| `cv/Lutfullah_Sener_CV.pdf` | Eklendiğinde "CV İndir" butonu kendiliğinden görünür | — |
| `projects/<slug>/cover.jpg` | Proje kartı kapağı | 1200×750 (16:10) |
| `projects/<slug>/gameplay.gif` | Detay penceresinde oynanış GIF'i (BugMan, The Mystery of Souls) | 800px genişlik, < 5 MB |
| `projects/telerehab/demo.gif` | Telerehabilitasyon demo GIF'i | 800px genişlik, < 5 MB |

Proje klasörleri (`<slug>`): `bugman`, `telerehab`, `the-mystery-of-souls`, `kahramankazan-dss`,
`war-sort`, `chefs-journey`, `parolla`, `alfa-petek`, `wonder-kid-plague`,
`football-sim`, `bouncy-ball`, `crazy-runner`, `platformer-2d`.

## Video ve mağaza bağlantıları
`index.html` içinde en üstteki `PROJECTS` listesinde ilgili projeyi bul:

```js
media: { cover: "...", gif: "...", youtube: "VIDEO_ID", fit: "cover" },
links: { playstore: "https://play.google.com/store/apps/details?id=...", itch: "https://lutfullahsnr.itch.io/...", github: "https://github.com/lutfullahsnr/..." },
```

- `youtube`: sadece video ID'si (youtube.com/watch?v=**BU_KISIM**). Kartta oynat simgesi çıkar, detay penceresinde video gömülür.
- `gallery: ["assets/projects/<slug>/1.jpg", "..."]` ile ek ekran görüntüleri eklenebilir.
- Boş bırakılan bağlantıların butonu gösterilmez.
- Dikey (telefon) ekran görüntülerinde `fit: "contain"` kullan.

## GitHub Pages'te yayınlama
1. GitHub'da **`lutfullahsnr.github.io`** adında *public* bir depo oluştur.
2. Bu klasörün içeriğini (index.html + assets/) deponun köküne yükle (index.html deponun en üst seviyesinde olmalı).
3. Birkaç dakika sonra site **https://lutfullahsnr.github.io** adresinde yayında olur.
   (Gerekirse: Settings → Pages → Branch: `main` / root.)
