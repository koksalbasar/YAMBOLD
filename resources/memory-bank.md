# Memory Bank (Miyo + Markdown Tabanlı)

> Bu doküman, AI kodlama asistanının oturumlar arası kalıcı bağlamı için kullanılan Memory Bank'ın **yöntemini** tanımlar.
>
> **Mimari:** `.md` dosyaları (kalıcı içerik / yazma) + Miyo indeksi (canlı okuma / anlamsal arama).
>
> **Uygun olduğu araçlar:** OpenCode + Oh My OpenCode Slim, Cline veya oturum bellek sıfırlaması olan herhangi bir AI kodlama aracı.

---

## 1. Neden Memory Bank?

AI, oturumlar arasında hafızasını kaybeder. Memory Bank, projenin kalıcı bilgisini tutar; **her oturum başında okunur**. Memory Bank olmadan AI her seferinde sıfırdan başlar. Bu bir sınırlama değil — mükemmel dokümantasyonun neden gerekli olduğunu gösteren şeydir.

## 2. Mimari (2 Katman)

| Katman | Konum | Rol |
|--------|-------|-----|
| **Kalıcı içerik (yazma)** | `.project-docs/20_memory-bank/*.md` | Doğrudan yazılan Markdown; git'te sürümlenir |
| **Canlı okuma (Miyo indeksi)** | Miyo (izlenen klasör) | Anlamsal arama (`miyo search`), dosya listeleme (`miyo files`) |

> **Not:** Memory Bank içeriği `.md` dosyalarında yaşar. Miyo bu dosyaları indeksler; **okuma** Miyo üzerinden, **yazma** doğrudan `.md` üzerinden yapılır. Yazmadan sonra Miyo indeksi izlenen klasörde bir sonraki taramada yenilenir.

## 3. Yapı (Dosya Tabanlı)

**Canonical yapı: 6 core + opsiyonel `project`.** Memory Bank, `.project-docs/20_memory-bank/` altındaki ayrı `.md` dosyalarından oluşur. **6 core** her zaman üretilir; **`project.md`** (Project Intelligence) opsiyoneldir. (`templates/` içindeki `AGENTS.template.md` kök `AGENTS.md` içindir, Memory Bank için değil.)

```
.project-docs/20_memory-bank/
  ├── projectbrief.md        # Project Brief      (core)
  ├── productContext.md      # Product Context    (core)
  ├── systemPatterns.md      # System Patterns    (core)
  ├── techContext.md         # Tech Context       (core)
  ├── activeContext.md       # Active Context     (core)
  ├── progress.md            # Progress           (core)
  └── project.md             # Project Intelligence  (opsiyonel)
```

### Bileşenler

| Öğe | Dosya | Açıklama |
|-----|-------|----------|
| **(Opsiyonel) Proje** | `project.md` | *(opsiyonel)* Proje zekâsı: kritik desenler, kullanıcı tercihleri, kararların evrimi, bilinen zorluklar |
| **Project Brief** | `projectbrief.md` | Projenin özeti, temel hedefleri, kapsamı, kısıtları |
| **Product Context** | `productContext.md` | Neden var, çözdüğü problemler, nasıl çalışmalı |
| **System Patterns** | `systemPatterns.md` | Mimari genel bakış, teknik kararlar, bileşen ilişkileri |
| **Tech Context** | `techContext.md` | Teknolojiler, geliştirme kurulumu, kısıtlar |
| **Active Context** | `activeContext.md` | Güncel odak, son değişiklikler, aktif kararlar, sonraki adımlar |
| **Progress** | `progress.md` | Durum özeti, ne çalışıyor / ne kaldı, bilinen sorunlar |

## 4. Okuma, Yazma ve İndeks (Miyo + .md)

### 4.1 Okuma — Miyo üzerinden
- `miyo search "<sorgu>"` — Memory Bank ve notlarda anlamsal (semantic) arama.
- `miyo files` — indekslenen dosyaları listeleme.
- `.project-docs/20_memory-bank/*.md` dosyaları doğrudan da okunabilir.
- **Ön koşul:** Miyo masaüstü uygulaması açık olmalı; proje klasörü Miyo'ya eklenmiş olmalı (bkz. `how-to.md` §1.1).
- "Cannot connect to Miyo service" hatası → uygulama açık değil; bu, "not yok" anlamına **gelmez**.

### 4.2 Yazma — doğrudan `.md`
- Değişiklikler `.project-docs/20_memory-bank/*.md` dosyalarına **doğrudan yazılır**.
- Yazma Miyo'ya bağımlı değildir; `.md` dosyaları kalıcı içeriktir ve git ile sürüm kontrolü altındadır.

### 4.3 İndeks Güncelleme — Miyo
- `.md` dosyaları Miyo'nun izlediği klasörde olduğu için, bir sonraki taramada indekslenir.
- Doğrulama: `miyo folders` → `indexed_files` = `total_files`; `miyo search` ile teyit.

## 5. İş Akışı

### Oturum başında
1. Miyo açık mı? (`miyo folders` çağır; "Cannot connect" ise uygulamayı açın.)
2. Memory Bank'ı oku: `miyo search` / `miyo files` veya `.project-docs/20_memory-bank/*.md`.
3. Özellikle `activeContext.md` (güncel odak, kalan işler) ve `progress.md` (ne çalışıyor, ne kaldı) güncel durumu verir.

### İş bitiminde
- Anlamlı her değişiklik / iş / faz sonunda Memory Bank güncellenir:
  - `activeContext.md` — güncel odak, son değişiklikler, aktif kararlar.
  - `progress.md` — ne çalışıyor, ne kaldı, bilinen sorunlar.
- Değişiklikler **doğrudan `.md` dosyalarına** yazılır → `git add` + `git commit`.
- Miyo indeksi otomatik yenilenir (doğrulama: `miyo folders`).
- Faz bazlı işlerde `CHECKPOINT.md` güncellenir; tüm fazlar onaylandığında `CHECKPOINT.md → COMPLETED.md` dönüşümü yapılır.

## 6. Ne Yakalanır?

- Kritik implementasyon yolları
- Kullanıcı tercihleri ve iş akışı
- Projeye özel desenler
- Bilinen zorluklar
- Kararların evrimi
- Araç kullanım desenleri

> Format esnektir — AI'nın projeyle daha etkili çalışmasına yardımcı olan değerli içgörüleri yakalamaya odaklan. Memory Bank, proje büyüdükçe zenginleşen canlı bir yapıdır.

---

## Özet (Mimari Karar Kaydı)

| Karar | Değer |
|-------|-------|
| Kalıcı içerik (yazma) | `.project-docs/20_memory-bank/*.md` (doğrudan yazılır) |
| Canlı okuma | Miyo indeksi (`miyo search` / `miyo files`) |
| İndeks güncelleme | Otomatik tarama (`miyo folders` ile doğrula) |
| Yapı | Dosya tabanlı: **6 core + opsiyonel `project`** (en fazla 7 `.md`; canonical 6 + opsiyonel project) |
| Dokümanlar | projectbrief, productContext, systemPatterns, techContext, activeContext, progress + opsiyonel project |
| Yazma bağımlılığı | Yok (`.md` doğrudan yazılır; Miyo yalnızca okuma/içindekiler) |
