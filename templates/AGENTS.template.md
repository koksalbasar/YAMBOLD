# {{PROJE_ADI}}

{{PROJE_ACIKLAMA}}

# ⚠️ Çalışma Metodolojisi ve Memory Bank (ZORUNLU)

Bu projede çalışma biçimi **Oturum Bazlı Faz Yönetimi Metodolojisi** ile yürütülür:
`.project-docs/00_workflow/00_SessionBasedWorkflow_Methodology.md`

Her işlem başlangıcında ve her yeni oturumda bu dokümanın talimatlarına göre çalışılmalıdır.

## 1. Oturum Başlangıç Protokolü (göreve başlamadan ÖNCE, zorunlu sırayla)

1. **Metodolojiyi oku:** `.project-docs/00_workflow/00_SessionBasedWorkflow_Methodology.md`
   - Eğer bu yeni bir görev ve müşteriye ait bir "istekler listesi" mevcut değilse
   - `.project-docs/30_ai-prompts` altında bir dizin adreslenmemişse
   - İşin niteliğine uygun isimde bir dizin oluştur.
   - Verilen yeni iş talimatlarını müşteri isteği olarak isimlendirerek bu klasöre yaz.
     - Müşteri isteği dosyası için `.project-docs/30_ai-prompts/istekler-listesi-sablon.md` dosyasını kullan.
   - İş planı ya da istenen raporu bu klasörde oluştur.
1b. **Miyo Erişilebilirlik Kontrolü (zorunlu — Memory Bank okumadan ÖNCE):**
   - `miyo folders` çağır; Miyo'nun erişilebilir olduğunu doğrula.
   - **"Cannot connect to Miyo service" hatası → Miyo uygulaması açık değildir;** kullanıcıdan açılması istenir. Açılamıyorsa okuma `.project-docs/20_memory-bank/` `.md` dosyalarından yapılır.
   - **Kaynak beyanı (zorunlu):** Okuma kaynağını (`Miyo indeksi` veya `.md` dosyaları) `activeContext.md`'de belirt.
2. **Memory Bank'i oku** (Miyo + `.md`):
   - **Miyo açıksa:** `miyo search "<sorgu>"` ve `miyo files` ile `.project-docs/20_memory-bank/` dosyalarında anlamsal arama yap:
      - `projectbrief.md`, `productContext.md`, `systemPatterns.md`, `techContext.md`, `activeContext.md`, `progress.md`
   - **Miyo kapalıysa:** `.project-docs/20_memory-bank/` altındaki `.md` dosyalarını doğrudan oku (aynı liste).
   - **Kaynak beyanı (zorunlu):** Okuma sonrası `activeContext.md`'de kaynağın güncel tut.
3. **Yarım kalmış iş kontrolü:** `.project-docs/30_ai-prompts/` altındaki her iş klasörünü kontrol et (klasör yoksa yarım kalmış iş yok demektir):
   - Klasörde `COMPLETED.md` **yoksa** → iş **yarım kalmıştır / devam etmektedir** (son durum ve devir notu: `CHECKPOINT.md`)
   - Klasörde `COMPLETED.md` **varsa** → iş **tamamlanmıştır**
   - Kullanıcının talebi doğrudan yarım kalan işe / klasörüne / faz dosyasına aitse → bilgilendirme ve seçenek sunma adımı atlanır, doğrudan o işe devam edilir.
   - Yarım kalmış iş varken kullanıcı **farklı bir talep** ile geldiyse → kısa bilgi notu göster (hangi iş, hangi faz, son devir notu), iki seçenek sun: **(1)** yarım kalan işe devam et, **(2)** yeni talebe öncelik ver. Bilgilendirme sonrası **DERHAL DUR VE BEKLE** (Strict Stop kuralı); karar gelmeden yeni soru yanıtlanmaz, yeni işe başlanmaz.

## 2. İş Bitiminde Memory Bank Kuralı (ZORUNLU)

- Anlamlı her değişiklik / iş / faz sonunda Memory Bank güncellenmelidir:
  - `activeContext` — güncel odak, son değişiklikler, aktif kararlar
  - `progress` — ne çalışıyor, ne kaldı, bilinen sorunlar
- Kurallar ve workflow: `.project-docs/10_rules/memory-bank.md`
- Değişiklikler **doğrudan** `.project-docs/20_memory-bank/` `.md` dosyalarına yazılır; ardından `git add` + `git commit`. Miyo indeksi otomatik yenilenir.
- Faz bazlı işlerde: her faz sonunda `CHECKPOINT.md` güncellenir (devir notu); tüm fazlar onaylandığında `CHECKPOINT.md` → `COMPLETED.md` dönüşümü yapılır.
- `COMPLETED.md` olarak tamamlanan iş `archive` dizinine taşınır.

## 2b. Doğrulama Zorunluluğu (Verification Rule)

- Kullanıcı veya progress kaydı "X tamamlandı/onaylandı" dese bile, Orchestrator ilgili sonucu **doğrulamadan** (ör. `miyo search` / dosya kontrolü) "tamamlandı" statüsüne güvenemez.
- Doğrulanamıyorsa statü **"doğrulanamadı"** olarak işaretlenir.
- Miyo erişilebilirliği her oturum başında yeniden kontrol edilir (`miyo folders`).

---

# Proje Bilgileri (kurulumda tespit edildi)

- **Proje tipi:** {{PROJE_TIPI}}
- **Çerçeve (framework):** {{CERCEVE}}
- **Programlama dili:** {{DIL}}
- **Runtime / paket yöneticisi:** {{RUNTIME}}
- **Diğer bağımlılıklar / araçlar:** {{BAGIMLILIKLAR}}

# Proje Amacı ve Hedefleri

{{PROJE_AMACI}}

# Yöntem (Opsiyonel — proje özelinde ek kurallar)

{{PROJE_YONTEM}}
