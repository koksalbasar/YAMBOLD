# Memory Bank (LogSeq 2.0 DB Tabanlı)

> Bu doküman, AI kodlama asistanının oturumlar arası kalıcı bağlamı için kullanılan Memory Bank'ın **yöntemini** tanımlar.
>
> **Mimari:** LogSeq 2.0 DB (canlı kaynak) + Markdown export (git yedeği) + MCP (AI erişimi).
>
> **Uygun olduğu araçlar:** OpenCode + Oh My OpenCode Slim, Cline veya oturum bellek sıfırlaması olan herhangi bir AI kodlama aracı.

---

## 1. Neden Memory Bank?

AI, oturumlar arasında hafızasını kaybeder. Memory Bank, projenin kalıcı bilgisini tutar; **her oturum başında okunur**. Memory Bank olmadan AI her seferinde sıfırdan başlar. Bu bir sınırlama değil — mükemmel dokümantasyonun neden gerekli olduğunu gösteren şeydir.

## 2. Mimari (3 Katman)

| Katman | Konum | Rol |
|--------|-------|-----|
| **Canlı kaynak** | LogSeq 2.0 DB (yerel, `~\logseq\graphs\<graph>`) | Grafik, backlink, QL sorgusu |
| **Git yedeği** | `.project-docs/20_memory-bank/` | Markdown export, portabilite, geçmiş, fallback |
| **AI erişimi** | `mcp-logseq` (masaüstü uygulama parçası) | DB'ye sorgu / yazma |

> **Not:** LogSeq 2.0, Markdown dosyalarını *birincil kaynak* olarak değil **DB** olarak kullanır. Markdown, DB'den **export** edilerek elde edilir. Bu yüzden "canlı kaynak" DB'dir; Markdown bir **yedek/fallback** katmanıdır.

## 3. Yapı (Tag-Class + Property Tabanlı)

Memory Bank, LogSeq 2.0'ın **Tag Class** ve **Property** özellikleri üzerine kuruludur. Ayrı bir namespace veya sayfa ağacı yoktur; her şey etiketler ve `Project Name` özelliği ile bağlanır.

```
[[Memory Bank]]                         # Tek hub sayfası (tüm projeler için ortak)
  └─ "<ProjeAdı>"                        # Blok (H1) — #memory-bank, Project Name → proje
      ├─ "Project Brief"                 # Blok (H2) — #project-brief
      ├─ "Product Context"               # Blok (H2) — #product-context
      ├─ "System Patterns"               # Blok (H2) — #system-patterns
      ├─ "Tech Context"                  # Blok (H2) — #tech-context
      ├─ "Active Context"                # Blok (H2) — #active-context
      └─ "Progress"                      # Blok (H2) — #progress
```

**Proje Node'u** ayrı bir sayfadır ve `#project` etiketiyle işaretlenir:

```
"<ProjeAdı>"                             # Sayfa — #project
```

### Bileşenler

| Öğe | Tür | Açıklama |
|-----|-----|----------|
| **Proje** | Sayfa | `#project` etiketli; projenin kendisidir. `#project` Tag Class'ı proje yönetimi özelliklerini (Deadline, Scheduled, Stage, Related Projects) tanımlar. |
| **Memory Bank hub** | Sayfa | `[[Memory Bank]]` — graph'taki tüm projelerin kayıtlarını altında toplayan tek sayfa. |
| **Memory Bank kaydı** | Blok | Hub altındaki `<ProjeAdı>` bloğu; `#memory-bank` etiketi + `Project Name` özelliği ile projeye bağlanır. |
| **Doküman** | Blok | Kaydın alt bloğu; aşağıdaki etiketlerden biriyle işaretlenir. |

### Doküman → Etiket Eşlemesi

| Doküman | Etiket |
|---------|--------|
| Project Brief | `#project-brief` |
| Product Context | `#product-context` |
| System Patterns | `#system-patterns` |
| Tech Context | `#tech-context` |
| Active Context | `#active-context` |
| Progress | `#progress` |

## 4. Etiketler ve Özellikler (Tag Class + Project Name)

Her etiket (`#memory-bank`, `#project-brief`, `#product-context`, `#system-patterns`, `#tech-context`, `#active-context`, `#progress`) bir **Tag Class**'tır (Root Tag'i extend eder) ve **`Project Name`** özelliğini tanımlar.

- **`Project Name`** özelliği: `type: node` (sayfa referansı), `cardinality: one`.
- Her etiketli bloğun `Project Name` değeri, o bloğun ait olduğu **`#project` etiketli proje sayfası**dır.
- `#memory-bank` Tag Class'ında `Project Name` **bidirectional**'dır — proje sayfası, kendi Memory Bank kaydına geri-link alır.
- `#project` Tag Class'ı ise proje yönetimi özelliklerini (`Deadline`, `Scheduled`, `Stage`, `Related Projects`) tanımlar.

Bu sayede QL sorgularıyla aynı etiketli bloklar `Project Name` özelliğine göre proje bazında filtrelenebilir; graf görünümünde proje ↔ Memory Bank kaydı ↔ dokümanlar arasında bağlantılar otomatik oluşur.

## 5. AI Erişimi (Çift Mod)

### 5.1 Birincil — MCP (LogSeq açıkken)

**Birincil (LogSeq MCP) yalnızca `mcp-logseq` aracı mevcut ve başarılı bir çağrı döndürüyorsa kullanılır.** Aksi halde fallback zorunludur ve oturum başında açıkça beyan edilir. "Tamamlandı/onaylandı" ifadeleri MCP doğrulamasının yerini tutmaz.

| İşlem | Yöntem |
|-------|--------|
| Erişilebilirlik kontrolü | Mevcut araç kataloğunda `mcp-logseq` var mı ve başarılı çağrı döndürüyor mu? (oturum başında zorunlu) |
| Hub'ı oku | `[[Memory Bank]]` sayfasının blok ağacını çek (`get_page_blocks_tree`) |
| Proje kaydını bul | `#memory-bank` etiketli, `Project Name = <ProjeAdı>` olan bloğu bul |
| Dokümanı oku | İlgili etiketli alt bloğun içeriğini oku (`#project-brief`, `#product-context`, …) |
| Filtrele | `Project Name` özelliğine veya etikete göre sorgula (QL) |
| Yaz / güncelle | `update_block` / `create_block` / `insert_block` ile bloğa yaz |

### 5.2 Fallback — Markdown export (LogSeq kapalıyken)

- `.project-docs/20_memory-bank/` altındaki export edilmiş Markdown dosyaları okunur (her doküman için bir dosya).
- Bu katman, LogSeq açık olmasa bile Memory Bank'ın her zaman erişilebilir olmasını sağlar.

## 6. Senkronizasyon (Seçenek A — Elle)

Her önemli güncellemeden sonra:

1. LogSeq'ten **Markdown export** al (`[[Memory Bank]]` sayfasını ve dokümanları dışa aktar).
2. `.project-docs/20_memory-bank/` içine yaz.
3. `git add` + `git commit`.

> ⚠️ **Hatırlatma (Seçenek B — Otomasyon):** Elle eşitleme yerine `pre-commit` git hook ile otomatik LogSeq export senkronizasyonu **ileride değerlendirilecek**. Otomasyon ihtiyacı doğduğunda bu not hatırlatıcıdır.

## 7. İş Akışı

### Oturum başında
1. LogSeq açık mı?
   - **Evet (birincil):** MCP ile `[[Memory Bank]]` blok ağacını oku; `Project Name` ve etiketlerle ilgili projenin kaydını ve dokümanlarını çek.
   - **Hayır (fallback):** `.project-docs/20_memory-bank/` Markdown dosyalarını oku.
2. Özellikle `activeContext` (güncel odak, kalan işler) ve `progress` (ne çalışıyor, ne kaldı) dokümanları güncel durumu verir.

### İş bitiminde
- Anlamlı her değişiklik / iş / faz sonunda Memory Bank güncellenir:
  - `activeContext` — güncel odak, son değişiklikler, aktif kararlar.
  - `progress` — ne çalışıyor, ne kaldı, bilinen sorunlar.
- Değişiklikler MCP ile DB'deki ilgili bloğa yazılır; ardından export → `.project-docs/20_memory-bank/` → git commit (Seçenek A).
- Faz bazlı işlerde `CHECKPOINT.md` güncellenir; tüm fazlar onaylandığında `CHECKPOINT.md → COMPLETED.md` dönüşümü yapılır.

## 8. Ne Yakalanır?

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
| Canlı kaynak | LogSeq 2.0 DB (yerel) |
| Git yedeği | `.project-docs/20_memory-bank/` (Markdown export) |
| AI erişimi | MCP (birincil) + Markdown (fallback) |
| Yapı | Tag Class (`#project`, `#memory-bank`, doküman etiketleri) + `Project Name` özelliği |
| Hub | `[[Memory Bank]]` tek sayfası (tüm projeler ortak) |
| Dokümanlar | 6 alt blok (`#project-brief`, `#product-context`, `#system-patterns`, `#tech-context`, `#active-context`, `#progress`) |
| Senkronizasyon | Seçenek A (elle); Seçenek B (otomasyon) ileride |
