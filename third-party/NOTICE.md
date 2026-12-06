# Third-party skills: provenance and review (2026-12-06)

Bu klasör ve `.claude/skills/` altındaki aşağıdaki skill'ler üçüncü taraf kaynaklıdır.
Kaynak kod başka yerden alınmıştır; 7ALLAB tarafından yazılmamıştır.
Registry v1.1.1 (`governance/skill-tool-registry.md`) değiştirilmemiştir; bu belge ek kayıttır.

## Aktif edilenler (skill-only, hook YOK)

| Skill (.claude/skills/) | Özgün kaynak | Sabit commit | Lisans | Değişiklik |
|---|---|---|---|---|
| ponytail, ponytail-audit, ponytail-debt, ponytail-gain, ponytail-help, ponytail-review | https://github.com/DietrichGebert/ponytail (v5.3.3) | ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10 | MIT | Yok, birebir |
| unslop-audit | https://github.com/0design/unslop-skill (`skills/audit`, v1.0.3) | 12a35cc5f003ec08dcb6dd828ed0d059904902cd | MIT AND CC-BY-4.0 (kural kanonu) | `SKILL.md` frontmatter `name: audit` -> `name: unslop-audit` (genel ad çakışmasını önlemek için) |

Lisans metinleri: `third-party/ponytail/LICENSE`, `third-party/unslop-0design/`.

### Bilinen davranışlar
- Ponytail'in hook'ları (her tur CSV defteri `~/.config/ponytail/`, arka plan süreci, isteğe bağlı webhook) bu repoya KOPYALANMADI.
  Yalnızca skill'ler aktif. Hook'lu tam plugin sadece kullanıcının kendi makinesinde `/plugin install ponytail@ponytail` ile gelir ve bu repo onu etkinleştirmez.
- unslop-audit kural kanonunu `https://oleg.design/unslop/mcp` (salt-okunur, yalnızca resources) adresinden okur. `.mcp.json` KOPYALANMADI;
  MCP bağlantısı kurulmadıkça skill kanon adımında durur. Detector (`scripts/detect.mjs`) tamamen yerel çalışır ve kaynak kodu ağa göndermez.

## Reddedilen / ertelenen (aktif EDİLMEDİ)

Durumların tek yetkili kaynağı `docs/DECISIONS-REQUIRED.md` içindeki **D19**'dur; bu tablo yalnızca gerekçeleri ve sabit commit'leri taşır.

| Kaynak | Sabit commit | Durum | Neden |
|---|---|---|---|
| https://github.com/tonone-ai/elephant | e187d1a7f6296a3bcb7ca0f59a84931953a83ee6 | REJECTED (D19) | `elephant-autorecord.js` her `git commit` öncesi `ELEPHANT.md` dosyasını sessizce stage eder; "yetkisiz stage/commit yok" kuralı ve scope-guard ile çatışır |
| https://github.com/Panniantong/Agent-Reach | 8d9ecc1f5521fe7d223cde782aaa4005695e2671 | ERTELENDİ (CANDIDATE, D19) | Sistem paketleri (node, uv, ffmpeg, chrome), sosyal platform çerezleri, "cloak" stealth tarayıcı backend'i. Engineering Office kapsamında (uygulama geliştirme, kod, ajan otomasyonu) ihtiyaç yok; gerçek bir araştırma ihtiyacı doğunca D19'daki tetikleyiciyle yeniden açılır |
| https://github.com/poteto/noodle (unslop skill) | 82d2921c52370f23f29086de81ccfb600939c037 | REJECTED (D19) | Aynı işlevi (UI/kod kalitesi denetimi) ikinci bir sahiple kapsar; asıl ürün Engineering Director ile çakışan bir Go orkestratörü |

## Elephant: vishesh9131/elephant (CANDIDATE, D19; Windows pilotu BAŞARISIZ, kaldırıldı)

**Sonuç (2026-12-06):** Owner makinesinde (Windows) `claude plugin list` `partly loaded` ve `Hook load failed: JSON Parse error: Unexpected token '.'` gösterdi; hook'lar yüklenmedi. Olası neden Windows'ta sembolik bağlantının metne dönüşmesi (DOĞRULANMADI). Eklenti ve marketplace kaldırıldı, listede yok. Aşağıdaki kurulum şartları yalnızca yeniden açılırsa geçerlidir; ayrıntı D19 pilot kanıtındadır.

Kaynak: https://github.com/vishesh9131/elephant, v0.4.5, sabit commit 05161a44faf6a30e5b6e2596858de9807a6e8b4d, MIT.
Skill'leri (`elephant`, `resume`) plugin'in sağladığı `elephant_command` MCP aracına bağlıdır; bu yüzden repoya KOPYALANMADI,
tek başına çalışmazlar. Entegrasyon, geliştiricinin kendi makinesinde plugin kurulumudur (Claude Code'da iki ayrı istem):

    /plugin marketplace add vishesh9131/elephant
    /plugin install elephant@elephant

Gereksinim: `python3` (3.10+) PATH'te. Kurulumdan ÖNCE şartlar:
1. Veri konumu proje dışında ve sabit olsun: `ELEPHANT_DATA_DIR` ortam değişkeni tanımlanmalı (varsayılan `~/.elephant/`). Repo içine ASLA yönlendirilmez.
2. Kayıt yerel ve maskelenmiş olsa da prompt ve araç olayları saklanır. Sır içeren oturumlarda (borsa API anahtarı, KAP/finans belgeleri, kişisel veri) önce `forget` / `clean --yes` komutlarının nasıl çalıştığı doğrulanmalıdır.
3. İlk kurulumdan sonra `doctor` ve `status` komutlarıyla gerçek kayıt davranışı doğrulanır; bu doğrulama yapılana kadar durum **UNKNOWN**'dur.
4. Bu kurulum global geliştirme ayarı değişikliğidir; kullanıcı kendi makinesinde yapar. Repo `.claude/settings.json` içine Elephant hook'u EKLENMEMİŞTİR.

Gizlilik bildirimi (kaynak): analitik/telemetri yok, hesap yok, veri yerel; `forget`, `clean`, `pin`, `compact` komutları var.

## Entegre EDİLEMEyenler (D19 ile aynı statü)

| Kaynak | Statü (D19) | Sebep |
|---|---|---|
| https://github.com/howells/skills (unslop), commit a52eba9f99a7b837e01c885a71ce7faa0142b799 | REJECTED | Repoda LICENSE dosyası yok; lisanssız kodu kopyalamak yasak. Yazar lisans eklerse yeniden açılır |
| Lewdwig-V/unslop | UNKNOWN (kapalı sayılır) | Repo herkese açık değil ya da kaldırılmış (anonim klon reddedildi) |

## Durum etiketleri
- Kaynak ve commit: VERIFIED (GitHub'dan indirildi, `diff -r` ile birebir karşılaştırıldı).
- Çalışma davranışı (Claude Code içinde skill tetiklenmesi, `detect.mjs` gerçek proje taraması): NOT TESTED.
- Windows uyumluluğu: UNKNOWN.
