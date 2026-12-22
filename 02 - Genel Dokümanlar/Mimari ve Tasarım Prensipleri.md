---
title: Mimari ve Tasarım Prensipleri
tags:
  - genel
  - mimari
tur: rehber
olusturma_tarihi: 2026-12-22
guncelleme_tarihi: 2026-12-22
---

# Mimari ve Tasarım Prensipleri

Tüm projelerde ortak olarak gözetilen temel tasarım ve dokümantasyon prensipleri.

## Temel İlkeler

- **Basitlik önce gelir:** Gerçek bir ihtiyaç oluşmadan soyutlama veya mikroservis karmaşıklığı ekleme.
- **Sorumlulukların ayrımı:** İş mantığı, veri erişimi ve arayüz/sunum katmanlarını belirgin sınırlarda tut.
- **Kararları belgele:** Önemli mimari seçimleri (veritabanı, framework, kimlik doğrulama, dağıtım modeli) ilgili projenin `Kararlar/` klasöründe [[Karar Kaydı (ADR)]] şablonuyla kaydet.
- **Gözlemlenebilirlik:** Hata ayıklamayı kolaylaştırmak için yapılandırılmış loglama ve anlamlı hata mesajları kullan.
- **Test edilebilirlik:** Kritik iş kuralları dış bağımlılıklardan izole edilerek test edilebilir olmalıdır.

## Dokümantasyon Kontrol Listesi (Yeni Proje)

- [ ] Proje ana özeti oluşturuldu (`01 - Projeler/<Proje Adı>/<Proje Adı>.md`)
- [ ] Yerel kurulum adımları doğrulandı (`Kurulum ve Çalıştırma.md`)
- [ ] Üst düzey mimari diyagramı çizildi (`Mimari.md`)
- [ ] Kritik teknik kararlar ADR olarak kaydedildi (`Kararlar/`)
- [ ] Ortam değişkenleri gizli bilgi olmadan listelendi ([[Güvenlik ve Gizli Bilgiler]])
