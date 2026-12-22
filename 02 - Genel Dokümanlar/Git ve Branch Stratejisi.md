---
title: Git ve Branch Stratejisi
tags:
  - genel
  - git
tur: rehber
olusturma_tarihi: 2026-12-22
guncelleme_tarihi: 2026-12-22
---

# Git ve Branch Stratejisi

Projeler ve bu ortak Obsidian kasası için standart Git akışı.

## Branch İsimlendirme

| Önek | Kullanım Amacı | Örnek |
| :--- | :--- | :--- |
| `feat/` | Yeni özellik | `feat/user-auth` |
| `fix/` | Hata düzeltme | `fix/login-redirect` |
| `docs/` | Dokümantasyon ve vault notları | `docs/proje-mimari` |
| `refactor/` | Davranış değiştirmeyen iyileştirme | `refactor/api-client` |
| `chore/` | Yapılandırma, bağımlılık, bakım | `chore/update-deps` |

## Commit Mesajı Formatı (Conventional Commits)

```text
<tip>(<kapsam>): <kısa açıklama>

Örnekler:
docs(projeler): yeni proje mimari dokümanı eklendi
feat(api): kullanıcı profili uç noktası eklendi
fix(auth): token yenileme zaman aşımı düzeltildi
```

## Vault Senkronizasyon İpuçları

> [!tip] Çakışmaları Önleme
> Bilgisayar ve mobil arasında **Obsidian Git** kullanıyorsanız çalışmaya başlamadan önce `git pull --rebase` alın. `.obsidian/workspace*.json` dosyaları `.gitignore` ile hariç tutulduğu için pencere düzeni çakışması yaşanmaz.
