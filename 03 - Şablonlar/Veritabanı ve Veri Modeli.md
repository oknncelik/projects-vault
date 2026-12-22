---
title: "{{title}} — Veritabanı ve Veri Modeli"
tags:
  - veritabani
tur: veritabani
proje: ""
olusturma_tarihi: "{{date}}"
guncelleme_tarihi: "{{date}}"
---

# Veritabanı ve Veri Modeli

**İlgili Proje:** [[Proje Adı]]

## Veritabanı Teknolojisi

- **Motor:** PostgreSQL / SQLite / Firestore / MongoDB
- **ORM / Migration Aracı:** 

## Varlık-İlişki Diyagramı (ER)

```mermaid
erDiagram
    USERS ||--o{ ITEMS : creates
    USERS {
        string id PK
        string name
        datetime created_at
    }
    ITEMS {
        string id PK
        string user_id FK
        string title
        string status
    }
```

## Tablolar / Koleksiyonlar

### `tablo_adi`
- **Amaç:** 
- **Önemli İndeksler:** 
- **İlişkiler:** 

## Migration ve Yedekleme Notları

- Yeni şema değişikliği nasıl oluşturulur ve uygulanır?
- Yedekleme / geri yükleme stratejisi:
