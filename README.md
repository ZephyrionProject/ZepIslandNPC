# ZepIslandNPC

![Minecraft](https://img.shields.io/badge/Minecraft-1.20%2B-2ea043?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Paper%20%2F%20Purpur-3b82f6?style=flat-square)
![Java](https://img.shields.io/badge/Java-21%2B-f59e0b?style=flat-square)
![Lisans](https://img.shields.io/badge/Lisans-T%C3%BCm%20Haklar%C4%B1%20Sakl%C4%B1d%C4%B1r-64748b?style=flat-square)

Sunucu entity yükü oluşturmadan PacketEvents üzerinden çalışan, tamamen yapılandırılabilir ada NPC eklentisi. Ada sahiplerinin kendi NPC'lerini taşımasına, döndürmesine, görünümünü düzenlemesine ve gizleyip göstermesine olanak tanır.

> Bu depo yalnızca tanıtım ve bilgilendirme amaçlıdır. Eklentinin kaynak kodları ve derlenmiş `.jar` dosyası bu depoda yer almaz.

## Özellikler

- **Paket Tabanlı Performans:** Gerçek dünya entity'si yerine PacketEvents ile görüntülenir; yalnızca görüş mesafesindeki oyunculara gönderilir.
- **Ada İçi Özelleştirme:** Oyuncular kendi adalarındaki NPC'nin konumunu taşıyabilir, yönünü çevirebilir ve görünüm menüsünden düzenleyebilir.
- **Görünürlük Kontrolü:** Her oyuncu `/inpc hide` ve `/inpc show` ile ada NPC'lerini kendi ekranında gizleyip gösterebilir.
- **SuperiorSkyblock2 ve FancyHolograms:** Ada oluşturma/silme otomasyonu için SuperiorSkyblock2, başlık metinleri için FancyHolograms desteği.
- **SQLite Veri Saklama:** NPC konumları ve özelleştirmeleri dahili SQLite veritabanında tutulur.

## Gereksinimler ve Uyumluluk

| Bileşen | Durum |
| :--- | :--- |
| Paper / Purpur 1.20+ | Zorunlu |
| Java 21+ | Zorunlu |
| PacketEvents | Zorunlu |
| SuperiorSkyblock2 | Opsiyonel (ada otomasyonu ve sahiplik kontrolü) |
| FancyHolograms | Opsiyonel (NPC başlık hologramları) |

## Komutlar

| Komut | Kısaltmalar | Açıklama | Yetki |
| :--- | :--- | :--- | :--- |
| `/islandnpc <reload\|list\|create\|remove\|tp\|edit\|hide\|show>` | `/inpc` | Ada NPC yönetim, düzenleme ve görünürlük komutları | `islandnpc.admin` / `islandnpc.edit` / `islandnpc.hide` |

## Yetkiler

| Yetki | Açıklama | Varsayılan |
| :--- | :--- | :--- |
| `islandnpc.admin` | Yönetim komutları (`reload`, `create`, `remove`, `tp`) | OP |
| `islandnpc.edit` | Kendi adasındaki NPC'yi taşıma ve döndürme | Herkes |
| `islandnpc.hide` | NPC'leri kendi ekranında gizleme/gösterme | Herkes |

## Satın Alma ve Destek

- **Web Sitesi:** [zephyrionproject.com](https://zephyrionproject.com)
- **GitHub:** [github.com/ZephyrionProject](https://github.com/ZephyrionProject)

---

© Zephyrion Project. Tüm hakları saklıdır. İzinsiz kopyalanamaz, dağıtılamaz veya yeniden paylaşılamaz.
