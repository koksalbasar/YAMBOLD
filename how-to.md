# Yeni Proje için Miyo & Memory Bank Kurulum Kılavuzu

> Bu belge, `docs/00_startup/` kitini kullanarak **yeni bir projeye** (greenfield) **Miyo** tabanlı Memory Bank + OpenCode ekosistemini nasıl kuracağınızı adım adım açıklar.

---

## 1. Ön Hazırlıklar (Bir Kere Yapılır)

### 1.1. Miyo Kurulumu ve Yapılandırması
- [Miyo](https://miyo.md/) masaüstü uygulamasını indirin ve **bir kez çalıştırın** (ilk açılış `miyo` CLI'ını kurar).
- Miyo, notlarınızı, belgelerinizi ve kaydedilmiş yapay zeka sohbetlerinizi **yerel olarak** indexler; `miyo` CLI ile sorgulayıp okursunuz.

**Miyo CLI çağrısı (tam yol — PATH'e güvenmeyin):**

| Ortam | Çağrı |
|-------|-------|
| Windows PowerShell | `& "$env:LOCALAPPDATA\Miyo\bin\miyo\miyo.exe"` |
| Windows cmd | `"%LOCALAPPDATA%\Miyo\bin\miyo\miyo.exe"` |
| macOS / Linux | `~/.miyo/bin/miyo` |

**Yapılandırma (projenizin Memory Bank'ını Miyo'ya tanıtmak):**
1. Miyo uygulamasını açın → **klasör ekle**.
2. Projenizin kök klasörünü (veya en az `.project-docs/` klasörünü) izlenecek klasör olarak ekleyin.
3. İndeksin tamamlandığını `miyo folders` ile doğrulayın (`indexed_files` = `total_files` olmalı).

**Doğrulama:**
```bash
miyo folders        # kayıtlı klasörleri ve indeks durumunu listeler
miyo files          # indekslenen dosyaları listeler
```
> "Cannot connect to Miyo service" hatası → Miyo uygulaması açık değil demektir; uygulamayı açın. Bu, "kullanıcının notu yok" anlamına **gelmez**.

### 1.2. OpenCode Kurulu Olmalı
```bash
# OpenCode kurulumu (yoksa)
npm i -g @opencode-ai/cli
```

### 1.3. Git Reposu Hazır
```bash
mkdir yeni-proje && cd yeni-proje
git init
```

---

## 2. Kit Dosyalarını Kopyalama

`00_startup/` klasörünü **yeni projenizin köküne** kopyalayın.

**Kopyalanacak yapı:**
```
yeni-proje/
├── 00_startup/
│   ├── startup.md                    # Ana kurulum talimatı (AI'ya vereceksiniz)
│   ├── third-party-manifest.md       # 3. taraf kaynak listesi
│   ├── resources/
│   │   ├── 00_SessionBasedWorkflow_Methodology.md
│   │   ├── memory-bank.md
│   │   └── istekler-listesi-sablon.md
│   └── templates/
│       ├── AGENTS.template.md
│       ├── projectbrief.template.md
│       ├── productContext.template.md
│       ├── systemPatterns.template.md
│       ├── techContext.template.md
│       ├── activeContext.template.md
│       └── progress.template.md
```

---

## 3. Kurulumu Başlatma (OpenCode Oturumunda)

### 3.1. OpenCode'u Proje Kökünde Açın
```bash
cd yeni-proje
opencode
```

### 3.2. AI'ya `startup.md`'yi Verin
OpenCode sohbet penceresine **`00_startup/startup.md` dosyasının tamamını yapıştırın**.

> **Ne olacak:** AI (Orchestrator) `startup.md` içindeki 10 adımlı prosedürü yürütecek. Sizden onay/karar alacağı yerlerde soru soracak.

---

## 4. AI Sizden İsteyeceği Bilgiler (Hazır Olun)

| Bilgi | Örnek |
|---------|-------|
| **Proje adı** | `AcmeAnalytics` |
| **Proje tipi** | `Web uygulaması` / `API` / `Kütüphane` / `CLI` |
| **Çerçeve (framework)** | `Blazor Server .NET 10` / `Next.js 15` / `FastAPI` |
| **Programlama dili** | `C#` / `TypeScript` / `Python` |
| **Runtime / paket yöneticisi** | `.NET 10 / NuGet` / `Node 22 / npm` |
| **Proje amacı (1-2 cümle)** | `Şirket içi analitik dashboard'u` |
| **Temel hedefler** | `1. Gerçek zamanlı veri 2. Çoklu kiracı 3. Offline-first` |

---

## 5. AI Karşınızda Yürecek Adımlar (Ne Olacak)

### Adım 0 — Proje Aşaması
> "Bu proje başlangıç mı (greenfield) yoksa ilerlemiş mi (brownfield)?"

**Cevap:** `Başlangıç` (yeni proje için).

### Adım 1 — Proje Tespiti
AI kökteki dosyalara bakarak çerçeve/dili tespit eder. Eksikse sizden ister.

### Adım 2 — Çakışma Kontrolü
Yeni projede dosya yok → atlanır.

### Adım 3 — Modül Seçimi (Siz Seçersiniz)
AI bir checklist sunar. **Zorunlular** her zaman kurulu; opsiyonelleri işaretlersiniz:

| Modül | Açıklama | Seç? |
|-------|----------|------|
| `core-directory` | `.project-docs/` klasör yapısı | ✅ Zorunlu |
| `core-agents` | Kök `AGENTS.md` | ✅ Zorunlu |
| `core-memory-bank` | 7 Memory Bank dosyası (Markdown) | ✅ Zorunlu |
| `core-rules` | `memory-bank.md` kural dosyası | ✅ Zorunlu |
| `workflow-methodology` | Oturum bazlı faz metodolojisi | ✅ Önerilir |
| `ai-prompts-infra` | İstekler listesi şablonu + görev klasörü | ✅ Önerilir |
| `plugin-orchestrator` | `oh-my-opencode-slim` (specialist lanes) | ✅ Önerilir |
| `miyo-integration` | **Miyo** (Memory Bank okuma / indeksleme) | ✅ **Önerilir** |
| `skill-frontend-design` | Görsel tasarım skill'i | İsterseniz |
| `skill-superpowers` | Web clone, visual verdict, TDD vb. | İsterseniz |
| `mcp-radzen` | Radzen Blazor Studio MCP | Blazor ise |
| `mcp-stitch` | Stitch MCP | Tasarım-kod akışı varsa |

### Adım 4 — Dizin Yapısı Oluşturulur
AI `.project-docs/` altındaki tüm klasörleri oluşturur.

### Adım 5 — 3. Taraf Kurulumları
Seçtiğiniz modüller için:
- `npm i -D oh-my-opencode-slim` (plugin)
- Skill klasörleri `.opencode/skills/` altına kopyalanır
- MCP konfigürasyonu `.opencode/opencode.json`'a yazılır

### Adım 6 — Memory Bank Dosyaları Üretilir
7 şablon (`templates/*.template.md`) doldurularak `.project-docs/20_memory-bank/` altına **doğrudan Markdown (.md) dosyaları** olarak yazılır:
- `projectbrief.md`, `productContext.md`, `systemPatterns.md`, `techContext.md`, `activeContext.md`, `progress.md`

### Adım 6b — Miyo İndeks Kaydı (miyo-integration Seçildiyse)
1. Miyo'nun projenizi (veya `.project-docs/` klasörünü) izleyen klasör olarak ekleyin (bkz. §1.1).
2. İndeksin tamamlandığını `miyo folders` ile doğrulayın.
3. `miyo search "<ProjeAdı>"` ile Memory Bank dosyalarının indekslendiğini teyit edin.

> **Not:** Bu adım bir kez yapılır; sonrasında `.md` dosyalarına yapılan her yazım Miyo'nun izlediği klasöre düşer ve bir sonraki taramada indekslenir.

### Adım 7 — `AGENTS.md` Üretilir
Kök dizine `AGENTS.md` yazılır. İçerisinde:
- Metodoloji + Memory Bank protokolü (Miyo ile okuma, `.md` ile yazma)
- Proje bilgileri (Adım 1'de toplananlar)
- Proje amacı/yöntemi

### Adım 8 — Doğrulama ve Özet
AI kurulum raporu verir:
- Ne kuruldu, hangi sürümler
- `.project-docs/20_memory-bank/` dosyaları ve Miyo indeks durumu
- `00_startup/` kitini saklamak mı silmek mi? (Öneri: saklayın)

---

## 6. Kurulum Sonrası — Ne Elde Edersiniz?

### Proje Yapısı
```
yeni-proje/
├── AGENTS.md                              # OpenCode ana talimatı
├── .opencode/
│   ├── opencode.json                      # Plugin + MCP konfigürasyonu
│   ├── package.json                       # npm dev bağımlılıkları
│   └── skills/                            # Kurulan skill'ler
├── .project-docs/
│   ├── 00_workflow/
│   │   └── 00_SessionBasedWorkflow_Methodology.md
│   ├── 10_rules/
│   │   └── memory-bank.md
│   ├── 20_memory-bank/                    # Memory Bank (.md — Miyo indeksler)
│   │   ├── projectbrief.md
│   │   ├── productContext.md
│   │   ├── systemPatterns.md
│   │   ├── techContext.md
│   │   ├── activeContext.md
│   │   └── progress.md
│   ├── 30_ai-prompts/
│   │   ├── istekler-listesi-sablon.md
│   │   └── <is-konu-slug>/                # Gelecek görevler için
│   ├── 40_project/                        # Proje dokümanları
│   └── 50_helpers/                        # Yardımcılar
└── (proje kodunuz)
```

### Miyo İndexinde (Canlı Hafıza)
```
Miyo (izlenen klasör: <proje-kökü> / .project-docs/)
└── 20_memory-bank/
     ├── projectbrief.md
     ├── productContext.md
     ├── systemPatterns.md
     ├── techContext.md
     ├── activeContext.md
     └── progress.md
```
`miyo search` ile bu dosyalar anlamsal (semantic) olarak sorgulanabilir.

---

## 7. Günlük Kullanım (AI ile Çalışırken)

### Yeni Oturum Başladığında
1. OpenCode açın
2. AI otomatik `AGENTS.md` okur
3. **Memory Bank okuma (Miyo skilleri):**
   - `miyo search "<sorgu>"` — Memory Bank ve notlarda anlamsal arama
   - `miyo files` — indekslenen dosyaları listeleme
   - `.project-docs/20_memory-bank/` altındaki `.md` dosyaları doğrudan okunabilir

### İş Bitiminde (Memory Bank Güncelleme)
1. AI değişiklikleri **doğrudan `.md` dosyalarına** yazar: `.project-docs/20_memory-bank/activeContext.md`, `progress.md`, vb.
2. `git add . && git commit -m "Memory Bank: <açıklama>"`
3. **Miyo indeksi güncellenir:** `.md` dosyaları Miyo'nun izlediği klasörde olduğu için bir sonraki taramada indekslenir (doğrulama: `miyo folders`).

> **Özet:** Okuma → Miyo (`miyo search`/`miyo files`). Yazma → doğrudan `.md`. Senkron → Miyo indeksi (otomatik tarama).

---

## 8. Sık Karşılaşılan Sorunlar

| Sorun | Çözüm |
|-------|-------|
| `miyo` komutu bulunamadı | Miyo uygulamasını bir kez çalıştırın; tam yol ile çağırın (bkz. §1.1). |
| "Cannot connect to Miyo service" | Miyo masaüstü uygulaması **açık** olmalı. |
| Miyo'da proje dosyaları görünmüyor | Klasörün Miyo'ya eklendiğini ve indeksin tamamlandığını `miyo folders` ile kontrol edin. |
| İndeks güncel değil | `.md` dosyaları izlenen klasörde; Miyo'nun bir sonraki taraması indeksi günceller. `miyo folders` ile `indexed_files`/`total_files` karşılaştırın. |

---

## 9. Tek Komutla Özet (Deneyimliyseniz)

```bash
# 1. Proje oluştur
mkdir yeni-proje && cd yeni-proje && git init

# 2. Kit kopyala
cp -r /path/to/YAMBOLD ./00_startup

# 3. Miyo'yu aç (klasör olarak projeyi ekle)

# 4. OpenCode başlat
opencode

# 5. AI sohbetine 00_startup/startup.md'yi yapıştır
# 6. Sorduğu bilgileri ver, modül seç, bekle

# 7. Bittiğinde:
#    - .project-docs/20_memory-bank/ .md dosyalarını kontrol et
#    - miyo folders ile indeksi doğrula
#    - git commit et
```

---

## 10. Kitin Akıbeti

Kurulum bittikten sonra `00_startup/` klasörünü:
- **Saklayın (önerilen):** Gelecek projelerde tekrar kullanırsınız; versiyon kontrolüne de koyabilirsiniz.
- **Silin:** Tek kullanımlıksa `rm -rf 00_startup`.

---

## Ek: Miyo İndex Güncelleme

Memory Bank `.md` dosyalarına yazıldıktan sonra Miyo indeksinin güncel kalması gerekir:

1. `.md` dosyaları, Miyo'nun izlediği klasörün içindeyse (bkz. §1.1) Miyo bunları **otomatik** tarar ve indeksler.
2. İndeks durumunu doğrulamak için: `miyo folders` → `indexed_files` = `total_files` olmalı.
3. Arama ile teyit: `miyo search "<ProjeAdı>"` → `.project-docs/20_memory-bank/*.md` sonuçlarda görünmeli.

> İndex, **canlı kaynaktır**; `.md` dosyaları ise **yazılan kalıcı içeriktir**. Okuma Miyo üzerinden, yazma `.md` üzerinden yapılır.

---

**Hazırlayan:** YAMBOLD kiti  
**Tarih:** 2026-12-10  
**Sürüm:** 1.1 (LogSeq → Miyo geçişi)
