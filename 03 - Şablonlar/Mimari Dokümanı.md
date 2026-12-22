---
title: "{{title}} — Mimari"
tags:
  - mimari
tur: mimari
proje: ""
olusturma_tarihi: "{{date}}"
guncelleme_tarihi: "{{date}}"
---

# Mimari Dokümanı

**İlgili Proje:** [[Proje Adı]]

## Üst Düzey Genel Bakış

Sistemin genel çalışma prensibini ve ana bileşenlerini özetleyin.

```mermaid
flowchart LR
    Client["İstemci (Web / Mobil)"] --> API["API / Backend"]
    API --> DB["Veritabanı"]
    API --> External["Dış Servisler"]
```

## Katmanlar ve Klasör Yapısı

| Katman / Modül | Sorumluluk | Konum |
| :--- | :--- | :--- |
| Sunum / UI | Kullanıcı arayüzü | `src/ui` |
| Uygulama / Servis | İş kuralları ve akışlar | `src/services` |
| Veri Erişimi | Veritabanı ve harici çağrılar | `src/data` |

## Kritik Veri Akışları

1. İstek girişi ve doğrulama
2. İş mantığı yürütülmesi
3. Kalıcılık (persistence) ve yanıt döndürme

## Bağımlılıklar ve Kısıtlar

- **Harici Bağımlılıklar:** 
- **Performans / Ölçekleme Notları:** 
- **Güvenlik Notları:** 

## İlgili Mimari Kararlar (ADR)

- 
