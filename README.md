# Projects Vault

Tüm yazılım projelerine ait teknik dokümanları, mimari kararları (ADR), kurulum rehberlerini, çalışma notlarını ve genel referansları tek bir ortak **Obsidian** kasasında toplamak için oluşturulmuş genel bilgi deposudur.

> **Uyarı:** Bu depo **Public (Herkese Açık)** olarak yapılandırılmıştır. API anahtarı, şifre, token, `.env` içeriği, sunucu kimlik bilgisi veya gizli müşteri verisi **kesinlikle eklenmemelidir**.

## Klasör Yapısı

```text
projects-vault/
├── 00 - Ana Sayfa.md            # Obsidian ana paneli (Dashboard / MOC)
├── Projeler.base                # Tüm projeler için dinamik tablo & kanban görünümü
├── Kararlar.base                # Tüm projelerdeki mimari karar kayıtları (ADR)
├── AGENTS.md                    # Yapay zeka ajanları için kasa kuralları
├── 01 - Projeler/               # Her proje için ayrı klasör: 01 - Projeler/<Proje Adı>/
├── 02 - Genel Dokümanlar/       # Tüm projelerde ortak geçerli prensipler ve rehberler
├── 03 - Şablonlar/              # Obsidian şablonları (Proje, Mimari, Kurulum, ADR, Not vb.)
├── 04 - Kaynaklar/              # Faydalı bağlantılar, araçlar ve referanslar
└── 99 - Arşiv/                  # Tamamlanan veya rafa kaldırılan projeler
```

## Obsidian Kurulumu

1. Depoyu yerel makinenize klonlayın (varsayılan konum: `~/Documents/GitHub/projects-vault`).
2. Obsidian uygulamasını açın → **Open folder as vault** → `projects-vault` klasörünü seçin.
3. **Settings → Core plugins** bölümünden:
   - **Bases** eklentisinin açık olduğundan emin olun (`Projeler.base` ve `Kararlar.base` için).
   - **Templates** eklentisini açıp şablon klasörünü `03 - Şablonlar` olarak ayarlayın.
4. (Opsiyonel) Otomatik GitHub senkronizasyonu için topluluk eklentilerinden **Obsidian Git** eklentisini kurabilirsiniz.

## Yeni Proje Ekleme

Her yeni proje için `01 - Projeler/<Proje Adı>/` klasörünü açın ve `03 - Şablonlar/` altındaki şablonları kullanarak en azından ana özet dosyasını (`<Proje Adı>.md`) oluşturun. Frontmatter içindeki `tags: [proje]` ve `durum` alanları sayesinde proje otomatik olarak `Projeler.base` ve `00 - Ana Sayfa.md` panellerinde görünür.
