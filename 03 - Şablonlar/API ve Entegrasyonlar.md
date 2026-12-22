---
title: "{{title}} — API ve Entegrasyonlar"
tags:
  - api
tur: api
proje: ""
olusturma_tarihi: "{{date}}"
guncelleme_tarihi: "{{date}}"
---

# API ve Entegrasyonlar

**İlgili Proje:** [[Proje Adı]]

## Kimlik Doğrulama (Authentication)

- Yöntem: Bearer Token / API Key / OAuth2
- Header formatı: `Authorization: Bearer <token>`

## Temel Uç Noktalar (Endpoints)

| Metot | Yol | Açıklama | Auth |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | Sistem sağlık kontrolü | Hayır |
| `GET` | `/api/items` | Kayıtları listeler | Evet |

## Örnek İstek / Yanıt

```json
{
  "status": "ok"
}
```

## Dış Servis Entegrasyonları

| Servis | Amaç | Dokümantasyon | Hata / Fallback Davranışı |
| :--- | :--- | :--- | :--- |
| Örnek Servis | Bildirim / Ödeme vb. | [Docs](https://example.com) | Retry + log |
