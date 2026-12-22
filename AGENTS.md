# Projects Vault — Ajan Kuralları

Bu depo tüm projeler için kullanılan ortak **Obsidian** bilgi ve dokümantasyon kasasıdır. Bu kasa üzerinde çalışırken aşağıdaki kurallara uy:

## 1. Güvenlik (Public Repo!)
- Bu depo **herkese açıktır (Public)**.
- **Asla** API anahtarı, erişim token'ı, parola, özel anahtar, gerçek `.env` değeri, iç IP/bağlantı dizesi (connection string) veya gizli müşteri/şirket verisi yazma.
- Ortam değişkenlerini yalnızca örnek/yer tutucu değerlerle (`API_KEY=<buraya-anahtar>`) belgeleyebilirsin.

## 2. Klasör ve Dosya Düzeni
- **Proje klasörü:** Her proje için `01 - Projeler/<Proje Adı>/` altında tek bir klasör kullan.
- **Proje ana dosyası:** Her proje klasöründe mutlaka `01 - Projeler/<Proje Adı>/<Proje Adı>.md` dosyası bulunmalı ve `03 - Şablonlar/Proje Genel Bakış.md` frontmatter yapısına (`tags: [proje]`, `durum`, `oncelik`, `teknolojiler`, `repo`) uymalıdır.
- **Standart alt dokümanlar (gerektikçe):**
  - `Mimari.md` (`03 - Şablonlar/Mimari Dokümanı.md`)
  - `Kurulum ve Çalıştırma.md` (`03 - Şablonlar/Kurulum ve Çalıştırma.md`)
  - `API ve Entegrasyonlar.md` (`03 - Şablonlar/API ve Entegrasyonlar.md`)
  - `Veritabanı ve Veri Modeli.md` (`03 - Şablonlar/Veritabanı ve Veri Modeli.md`)
  - `Sorun Giderme ve Runbook.md` (`03 - Şablonlar/Sorun Giderme ve Runbook.md`)
  - `Kararlar/ADR-001 - <Başlık>.md` (`03 - Şablonlar/Karar Kaydı (ADR).md`)
  - `Notlar/YYYY-MM-DD - <Başlık>.md` (`03 - Şablonlar/Toplantı ve Çalışma Notu.md`)
- **Genel dokümanlar:** Birden fazla projeyi ilgilendiren rehber ve prensipleri `02 - Genel Dokümanlar/` altına koy.
- **Arşiv:** Kapanan projeleri silmek yerine `durum: arsivlendi` olarak işaretle ve gerekirse `99 - Arşiv/` klasörüne taşı.

## 3. Obsidian Sözdizimi
- Kasa içi bağlantılarda daima `[[Not Adı]]` (wikilink) formatını kullan; standart Markdown linklerini (`[metin](url)`) yalnızca dış bağlantılar için kullan.
- YAML frontmatter alanlarını (`title`, `tags`, `tur`, `durum`, `olusturma_tarihi`, `guncelleme_tarihi`) koru ve güncelleme yaptığında `guncelleme_tarihi` alanını yenile.
- Önemli uyarı ve ipuçları için Obsidian callout sözdizimini (`> [!info]`, `> [!warning]`, `> [!tip]`) kullan.
- Diyagramlar için Mermaid kod bloklarını tercih et.

## 4. Güvenli Düzenleme
- Kullanıcı açıkça istemedikçe mevcut notları silme veya toplu olarak üzerine yazma.
- `.obsidian/` klasöründeki kullanıcı ayar dosyalarına dokunma.
- Aksi belirtilmedikçe dokümanları temiz ve anlaşılır **Türkçe** olarak yaz (kod, teknik terimler ve API isimleri orijinal kalabilir).

## 5. Git, Proaktif Güncelleme ve Otomatik Push
- Herhangi bir projede mimari, kurulum, API, veritabanı, önemli özellik veya teknik karar değişikliği yapıldığında ilgili projenin bu kasadaki notlarını da proaktif olarak güncel tut.
- Kasada düzenleme yapmadan önce `origin/main` ile senkronize ol; başka cihazdan yapılan not değişikliklerini ezme.
- Bu kasada yapılan **her** güncelleme için **PR veya ayrı branch açmadan**, bekletmeden doğrudan `main` dalına commit edip GitHub'a otomatik push et.
- Yerel `git push` kimlik bilgisi isterse (`GIT_TERMINAL_PROMPT=0`) `gh api` üzerinden doğrudan `main` dalını güncelle ve yerel kopyayı `origin/main` ile eşitle ki kullanıcı ne zaman çekse en güncel halini alsın.
