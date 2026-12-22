---
title: Güvenlik ve Gizli Bilgiler
tags:
  - genel
  - guvenlik
tur: rehber
olusturma_tarihi: 2026-12-22
guncelleme_tarihi: 2026-12-22
---

# Güvenlik ve Gizli Bilgiler

> [!danger] Bu Vault Herkese Açıktır (Public)
> `projects-vault` deposu GitHub üzerinde **Public** olarak barındırılır. Buraya commit edilen her içerik herkes tarafından görülebilir ve Git geçmişinde kalır.

## Asla Eklenmemesi Gerekenler

- API anahtarları, OAuth/JWT token'ları, kişisel erişim token'ları (PAT)
- Veritabanı şifreleri ve gerçek bağlantı dizeleri (connection string)
- SSH özel anahtarları (`.pem`, `.key`), sertifikalar
- Gerçek `.env` dosyaları
- Gizlilik sözleşmesi (NDA) kapsamındaki müşteri/şirket verileri, gerçek kullanıcı kişisel verileri (PII)
- İç ağ IP adresleri, özel sunucu erişim bilgileri

## Güvenli Belgeleme Örneği

Ortam değişkenlerini belgelendirirken yalnızca anahtar isimlerini ve açıklama/örnek değerleri yazın:

```env
DATABASE_URL=postgresql://<kullanici>:<sifre>@localhost:5432/<veritabani>
API_KEY=<gizli-anahtar-yerel-env-dosyasindan>
APP_ENV=development
```

## Yanlışlıkla Gizli Bilgi Commit Edilirse

1. İlgili anahtarı/parolayı **derhal iptal edin (revoke / rotate)** — yalnızca commit silmek yeterli değildir.
2. Gizli bilgiyi nottan temizleyip yeni commit gönderin (gerekirse `git filter-repo` ile geçmişi temizleyin).
