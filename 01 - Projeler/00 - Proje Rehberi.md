---
title: Proje Rehberi
tags:
  - rehber
  - proje-yonetimi
tur: rehber
olusturma_tarihi: 2026-12-22
guncelleme_tarihi: 2026-12-22
---

# Proje Klasör Rehberi

Her proje için bu klasörün altında kendi adıyla bir alt klasör oluşturulur:

```text
01 - Projeler/
└── <Proje Adı>/
    ├── <Proje Adı>.md                  # Ana proje özet dosyası (zorunlu, tags: [proje])
    ├── Mimari.md                       # Sistem mimarisi, katmanlar ve bileşen diyagramları
    ├── Kurulum ve Çalıştırma.md        # Yerel geliştirme, bağımlılıklar, komutlar
    ├── API ve Entegrasyonlar.md        # Uç noktalar, dış servisler, sözleşmeler
    ├── Veritabanı ve Veri Modeli.md    # Şema, tablolar, ilişkiler, migration notları
    ├── Sorun Giderme ve Runbook.md     # Bilinen hatalar, loglar, operasyonel adımlar
    ├── Kararlar/                       # Mimari Karar Kayıtları (ADR-001 - ...)
    └── Notlar/                         # Toplantı, geliştirme ve araştırma notları
```

> [!tip] Sade Başlayın
> Küçük bir projede tüm dosyaları baştan açmanız gerekmez. Önce `<Proje Adı>.md` dosyasını [[Proje Genel Bakış]] şablonundan oluşturun; proje büyüdükçe diğer dokümanları `03 - Şablonlar/` klasöründen kopyalayıp ekleyin.

## Durum Değerleri (`durum`)

Frontmatter içindeki `durum` alanı için aşağıdaki standart değerleri kullanın (`Projeler.base` bunları otomatik tanır):

| Değer | Anlamı |
| :--- | :--- |
| `planlaniyor` | Fikir, analiz veya tasarım aşamasında |
| `aktif` | Aktif olarak geliştiriliyor veya bakımı yapılıyor |
| `beklemede` | Geçici olarak durduruldu |
| `tamamlandi` | Geliştirme tamamlandı |
| `arsivlendi` | Artık kullanılmıyor (`99 - Arşiv/` altına taşınabilir) |
