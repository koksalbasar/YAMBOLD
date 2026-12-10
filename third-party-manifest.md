# Üçüncü Taraf Kaynak Manifesti

> Bu dosya, `startup.md` tarafından **kurulum anında** okunur.
> Burada yalnızca **bize ait olmayan** (üçüncü taraf) varlıklar listelenir.
> Bize ait kaynakların tam kopyası `resources/` klasöründedir; bu listeye girmez.
>
> **Kural:** Her kurulumda, listedeki varlığın **en güncel sürümü** kaynağından (GitHub / npm / resmî web sitesi) çekilir. Aşağıdaki `last-known-version` alanları yalnızca referanstır; bağlayıcı değildir. Kurulum anında gerçek son sürüm doğrulanır (gerekirse `@Slim-Librarian` ile).

---

## 1. Eklentiler (Plugins)

### 1.1. oh-my-opencode-slim
- **Tür:** OpenCode eklentisi (agent orchestration / specialist lanes)
- **Açıklama:** Slim uzman temsilci şeritleri (`@Slim-Orchestrator`, `@Slim-Explorer`, `@Slim-Fixer`, `@Slim-Designer`, `@Slim-Oracle`, `@Slim-Librarian`) sağlayan, `oh-my-opencode`'un sadeleştirilmiş fork'u.
- **Kaynak (GitHub):** https://github.com/alvinunreal/oh-my-opencode-slim
- **npm:** `oh-my-opencode-slim`
- **Kurulum yöntemi (dev bağımlılık):**
  ```bash
  npm i -D oh-my-opencode-slim
  ```
- **OpenCode'e tanıtım:** `.opencode/opencode.json` içinde plugin referansı (giriş noktası `dist/index.js`). Kesin sözdizimi kurulum anında paketin `README`'sinden doğrulanır.
- **last-known-version:** `3.0.6`
- **Not:** Bu projedeki eski kurulumda `^2.1.0` + bundle (`plugins/oh-my-opencode-slim.js`) birlikte kullanılıyordu. Yeni projelerde yalnızca npm paketi kullanılır; bundle kopyası taşınmaz.

---

## 2. Yetenekler (Skills)

### 2.1. anthropics/skills
- **Tür:** Agent Skills koleksiyonu (çok sayıda skill)
- **Kaynak (GitHub):** https://github.com/anthropics/skills
- **Bu projede kullanılan ilgili skill:** `frontend-design` (distinctive/intentional görsel tasarım yönergesi)
- **Kurulum yöntemi:** Skill'ler kendi klasörlerinde `SKILL.md` içeren bağımsız klasörlerdir. İstenen skill'ler `.opencode/skills/<skill-adı>/` altına kopyalanır (yalnızca seçilenler). En güncel içerik ana repodan çekilir.
- **Lisans:** Apache 2.0 (çoğu skill; docx/pdf/pptx/xlsx hariç — bunlar source-available)

### 2.2. obra/superpowers
- **Tür:** Agent Skills framework + yazılım geliştirme metodolojisi
- **Kaynak (GitHub):** https://github.com/obra/superpowers
- **Bu projede kullanılan ilgili skill'ler:** `web-clone` (URL'den site klonlama), `visual-verdict` (görsel karşılaştırma), ayrıca `brainstorming`, `writing-plans`, `test-driven-development`, `subagent-driven-development`, `requesting-code-review`, `using-git-worktrees`, `finishing-a-development-branch` vb.
- **Kurulum yöntemi (OpenCode):**
  ```
  Fetch and follow instructions from https://raw.githubusercontent.com/obra/superpowers/refs/heads/main/.opencode/INSTALL.md
  ```
  Kurulum anında bu `INSTALL.md` okunup izlenir; yalnızca kullanıcının seçtiği skill'ler alınır.
- **Lisans:** MIT

---

## 3. MCP Sunucuları

> MCP sunucuları kod içi "skill" değil, OpenCode'e dış araç bağlayan konfigürasyonlardır.
> Her biri ayrı bir **opsiyonel modül** olarak sunulur. Kesin `command`/`args`/`env` değerleri kurulum anında resmî kaynağından doğrulanır.

### 3.1. Radzen Blazor Studio MCP
- **Açıklama:** Radzen Blazor Studio ile entegrasyon — uygulama/sayfa scaffolding, bileşen düzenleme, tema, veri kaynakları; proje listeleme / entity ve veritabanı bağlantılarının keşfi. *(Ayrı ürün olarak **Radzen Blazor MCP** — hosted component-docs MCP `https://app.radzen.com/mcp` + `X-Radzen-Key` — farklıdır; bu modül **Radzen Blazor Studio** local MCP'dir.)*
- **Kaynak:** https://www.radzen.com/blazor-studio/documentation/mcp-server
- **Not:** Yalnızca Radzen/Blazor projelerde anlamlıdır. **MCP paketi `npx @radzen/mcp-server` DEĞİLDİR.**
- **Ön koşul:** Radzen Blazor Studio **açık ve projeniz yüklü**; **.NET 10 runtime**; `dotnet` PATH'te. *(Radzen Blazor Studio içindeki AI paneli bu MCP'yi otomatik yapılandırır; bu bölüm dışarıdan çalışan agent içindir.)*
- **Sunucu:** `Radzen.Server.dll`, Radzen Blazor Studio ile birlikte gelir. transport **stdio**; command `dotnet`; args `["<Radzen.Server.dll tam yolu>", "--mcp"]`. **Port / API key / env ayarı gerekmez.**
  - Windows DLL örneği: `c:\Program Files\Radzen Blazor Studio\resources\Radzen.Server\Radzen.Server.dll`
  - macOS DLL örneği: `/Applications/Radzen Blazor Studio.app/Contents/Resources/Radzen.Server/Radzen.Server.dll`
  - Kayıt adı: `radzen-blazor-studio`. Kit modülü: `mcp-radzen`.
- **Örnek MCP Konfigürasyonu (`.opencode/opencode.json`'a eklenecek):**
  ```json
  {
    "mcp": {
      "radzen-blazor-studio": {
        "type": "local",
        "command": ["dotnet", "c:\\Program Files\\Radzen Blazor Studio\\resources\\Radzen.Server\\Radzen.Server.dll", "--mcp"],
        "enabled": true
      }
    }
  }
  ```
- **Kurulum notu:** `Radzen.Server.dll` tam yolunu **kendi OS'iniz** için düzeltin. Doğrulama: `claude mcp list`, agent'tan *"list the projects in my solution"*, veya OpenCode'da `radzen-blazor-studio` server listesi. Sorun olursa Radzen Blazor Studio açık + proje yüklü, `dotnet` PATH'te, DLL yolu doğru mu kontrol edin.

### 3.2. Stitch MCP
- **Açıklama:** Google Stitch (design-to-code); AI ile tasarım üretimi / ekran / tema; agent ile tasarım-dan-koda akışı. Kaynak tasarımlar https://stitch.withgoogle.com üzerinde oluşturulabilir.
- **Kaynak:** Stitch resmî MCP (remote, `https://stitch.googleapis.com/mcp`) + https://stitch.google.com/docs/mcp/setup. Kurulum anında güncel dokümantasyon doğrulanır.
- **Örnek MCP Konfigürasyonu (`.opencode/opencode.json`'a eklenecek):**
  ```json
  {
    "mcp": {
      "stitch": {
        "type": "remote",
        "url": "https://stitch.googleapis.com/mcp",
        "enabled": true,
        "headers": {
          "Accept": "application/json",
          "X-Goog-Api-Key": "<STITCH_API_KEY>"
        }
      }
    }
  }
  ```
- **Kurulum notu:** Stitch API key **Stitch Settings → API Keys**'ten alınır (`X-Goog-Api-Key`; alternatif auth: OAuth `Authorization: Bearer <access-token>` + `X-Goog-User-Project`). API key kullanıcıya tek tek sorulur; secret repo'ya yazılmaz. `@stitch-mcp/server` **kit varsayılanı değildir**; `stitch-mcp` npm paketi community local sunucudur. Kitin varsayılanı official remote'tur.

---

## 4. Miyo (Memory Bank okuma / indeksleme) — **MCP DEĞİL**

> Miyo, bir MCP sunucusu **değildir**; yerel masaüstü uygulaması + `miyo` CLI + `miyo-search` skill sürecidir. Bu bölüm **MCP Sunucuları**'ndan ayrı tutulur.

- **Açıklama:** Miyo, notları/belgeleri ve kaydedilmiş yapay zeka sohbetlerini **yerel olarak** indeksler; `miyo` CLI ile anlamsal (semantic) arama sunar. Memory Bank'a **okuma** erişimi bu yolla yapılır; **yazma** doğrudan `.md` dosyalarına yapılır. İş bitiminde `.md` dosyaları güncellenir; Miyo indeksi izlenen klasörde bir sonraki taramada otomatik yenilenir.
- **Kaynak:** https://miyo.md/
- **Kurulum:** Miyo masaüstü uygulamasını indirin ve bir kez çalıştırın (ilk açılış `miyo` CLI'ını kurar). **Ayrı bir MCP konfigürasyonu gerektirmez.**
- **CLI çağrısı (tam yol):**
  - Windows PowerShell: `& "$env:LOCALAPPDATA\Miyo\bin\miyo\miyo.exe"`
  - Windows cmd: `"%LOCALAPPDATA%\Miyo\bin\miyo\miyo.exe"`
  - macOS / Linux: `~/.miyo/bin/miyo`
- **Yapılandırma:** Miyo uygulamasında projenizin kök klasörünü (veya `.project-docs/`) izlenecek klasör olarak ekleyin. `miyo folders` ile `indexed_files` = `total_files`, `miyo search "<ProjeAdı>"` ile teyit edin.
- **Kullanım:** `miyo search <sorgu>`, `miyo files`, `miyo folders`.
- **Kurulum notu:** Miyo masaüstü uygulaması açıkken servis çalışır. "Cannot connect to Miyo service" hatası uygulamanın kapalı olduğunu gösterir; bu, "not yok" anlamına **gelmez**. `miyo mcp` komutu (mevcut sürümlerde) **deprecated**'dır; kullanmayın. `miyo-search` skill + `miyo` CLI + doğrudan `.md` yazımı kullanılır. Kit modülü: `miyo-integration`.

---

## Kurulum Anında Sürüm Doğrulama Kuralı

1. Her varlık için yukarıdaki `Kaynak` URL'sine bak.
2. `npm` tabanlı ise `npm view <paket> version` ile son sürümü oku.
3. GitHub tabanlı ise reponun son release/tag bilgisini (veya `main` dalını) kullan.
4. Kaynak ulaşılamazsa kullanıcıya bilgi ver ve **elle kurulum** alternatifini sun; sessizce eski bir sürüm kurma.
