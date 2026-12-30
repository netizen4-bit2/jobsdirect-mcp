# JobsDirect-MCP

[English](README.md) | **Türkçe**

JobsDirect-MCP; yerel iş keşfi, deterministik ATS uyum puanlaması, dürüst özgeçmiş uyarlama ve işe alım kişisi doğrulama için geliştirilmiş açık kaynaklı bir [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) sunucusudur. Ücretli kariyer SaaS abonelikleri veya harici bulut CV yüklemeleri olmadan kendi bilgisayarınızda çalışır.

MCP uyumlu istemcileri (Antigravity, Claude Desktop, Cursor, [ALP Terminal](https://github.com/netizen4-bit2/alpai) veya yerel Ollama ajanları) doğrudan herkese açık iş portallarına ve şirket ATS panolarına—Greenhouse, Lever, Ashby, Workable, SmartRecruiters, LinkedIn, Himalayas, Kariyer.net, Remote.co, CareerHound ve HiredChina—bağlar; üretilen tüm CV, ön yazı, rapor ve başvuru takip dosyalarını yerelde `Desktop/Job_Search_Results/` klasöründe düzenli tutar.

---

## Özellikler

- **Doğrudan ATS ve çoklu portal araması:** Şirket ATS panolarını ve genel iş portallarını İngilizce ve Türkçe kapanmış/süresi dolmuş ilan tespitiyle tarar.
- **4 aşamalı deterministik ATS uyum kapısı:** Belge üretmeden önce aday-ilan uyumunu Sektör Uyumu (%40), Eğitim ve Deneyim (%20), Temel Beceriler (%30) ile Lojistik ve Dil (%10) üzerinden puanlar.
- **Dürüst CV ve ön yazı uyarlama:** İlandaki anahtar kelimeleri yalnızca adayın kaynak CV'sindeki doğrulanmış başarılarıyla eşleştirir—uydurma metrik veya yetkinlik eklemez—gerçek eksikleri açıkça belirtir.
- **Word (`.docx`) ve HTML CV dışa aktarımı:** `Desktop/Job_Search_Results/` altında düzenli `.docx` özgeçmişler, Canva tarzı `.docx`/`.html` şablonları, 250 kelimelik ön yazılar ve Excel/CSV eşleşme raporları oluşturur.
- **LinkedIn Boolean uyumu ve mülakat hazırlığı:** İşe alımcı Boolean arama dizeleri, profil metinleri ve role özgü STAR mülakat soruları üretir.
- **Yerel işveren OSINT ve SMTP doğrulama:** Sertifika Şeffaflığı (`crt.sh`) kayıtlarıyla kariyer alt alan adlarını listeler, DNS MX kayıtlarını inceler, Cloudflare gizli e-postalarını çözer ve catch-all korumalı yerel port-25 SMTP doğrulaması yapar.
- **Dahili Ajan Becerileri ve Antigravity eklenti paketi:** `skills/hybrid-ats-positioning/SKILL.md`, `skills/osint-hiring-bypass/SKILL.md`, `.antigravity-plugin/plugin.json` ve `mcp_config.json` dosyalarını içerir.

---

## Araçlar

| Araç | Amaç |
| :--- | :--- |
| `find_jobs_from_profile` | Uçtan uca akış: profil URL'si veya CV okur, uygun ilanları tarar, uyum puanlar, rapor ve uyarlanmış CV'leri kaydeder. |
| `search_jobs` | Doğrudan ATS panolarında ve iş portallarında aktif ilan araması yapar. |
| `get_job_details` | İlan bağlantısından tam gereksinimleri, kapanış durumunu ve işe alımcı e-postalarını çeker. |
| `evaluate_job_fit` | 4 aşamalı deterministik ATS motorunu çalıştırıp sayısal puan ve karar döner. |
| `tailor_resume` | İlan kelime eşleştirme matrisi, doğrulanmış STAR maddeleri ve eksik beceri köprü notları oluşturur. |
| `generate_cover_letter` | Doğrulanmış bir başarıya dayanan 250 kelimenin altında özlü ön yazı hazırlar. |
| `optimize_linkedin_profile` | Hedef role uygun başlıklar, işe alımcı Boolean arama bankası ve Hakkında metni üretir. |
| `generate_interview_prep` | Sektör, teknik beceri, eksik alanlar ve liderlik odaklı 10 STAR mülakat sorusu hazırlar. |
| `prepare_job_application` | İlan çekme, uyum puanlama, CV uyarlama, ön yazı, mülakat hazırlığı ve isteğe bağlı kişi doğrulamayı tek çağrıda çalıştırır. |
| `export_to_docx` | CV, ön yazı veya raporları `Desktop/Job_Search_Results/` içine Word (`.docx`) olarak kaydeder. |
| `export_canva_template_cv` | Minimalist iki sütunlu `.docx` ve baskıya hazır `.html` CV çıktısı üretir. |
| `save_search_results_folder` | Eşleşmeleri `job_matches.xlsx`, `job_matches.csv`, `.docx`, Markdown ve JSON olarak arşivler. |
| `scrape_profile_or_page` | Herkese açık profiller, portföyler ve şirket sayfaları için çerezsiz tarayıcı. |
| `osint_employer_recon` | `crt.sh` alt alan adları, DNS MX sorgusu ve Schema.org çıkarımı ile pasif alan adı keşfi. |
| `enrich_hiring_contacts` | Catch-all korumalı yerel port-25 SMTP kontrolleriyle işe alım ekibi e-postalarını doğrular. |
| `track_application` | Başvuruları `Desktop/Job_Search_Results/job_applications_tracker.csv` dosyasında kaydeder ve günceller. |
| `lookup_salary_benchmark` | Rol ve konuma göre referans maaş aralıklarını döner. |

---

## Hızlı kurulum

JobsDirect-MCP için Python 3.10+ ve Git gerekir.

```bash
git clone https://github.com/netizen4-bit2/jobsdirect-mcp.git
cd jobsdirect-mcp
pip install -r requirements.txt
playwright install chromium
```

### Antigravity eklentisi olarak kurulum

```bash
agy plugin install https://github.com/netizen4-bit2/jobsdirect-mcp
```

### MCP istemcisine ekleme

Sunucuyu MCP istemci yapılandırmanıza (`mcp_config.json`, `claude_desktop_config.json` veya Cursor MCP ayarları) ekleyin:

```json
{
  "mcpServers": {
    "jobsdirect": {
      "command": "python",
      "args": [
        "/yol/jobsdirect-mcp/jobs_direct.py"
      ]
    }
  }
}
```

Windows'ta ileri eğik çizgi (`C:/yol/jobsdirect-mcp/jobs_direct.py`) veya kaçışlı ters eğik çizgi (`\\`) kullanın.

### ALP Terminal ile kullanım

[ALP Terminal](https://github.com/netizen4-bit2/alpai) kullanıyorsanız, 17 aracın tamamını otomatik kurmak ve kaydetmek için **Ayarlar > Aktif MCP Sunucuları** bölümüne `https://github.com/netizen4-bit2/jobsdirect-mcp` adresini yapıştırın.

### Bağımsız CLI

Harici bir MCP istemcisi olmadan yerel Ollama modeliyle çalıştırmak için:

```bash
python agent.py
```

---

## Proje yapısı

```text
jobsdirect-mcp/
├── jobs_direct.py               # 17 kariyer aracını sunan FastMCP sunucusu
├── agent.py                     # Yerel Ollama CLI çalıştırıcı
├── .antigravity-plugin/
│   └── plugin.json              # Antigravity eklenti bildirimi
├── mcp_config.json              # Taşınabilir MCP sunucu yapılandırması
├── assets/logo.svg              # Eklenti simgesi
├── skills/
│   ├── hybrid-ats-positioning/SKILL.md
│   └── osint-hiring-bypass/SKILL.md
├── output/                      # Yerel arşiv klasörü
└── requirements.txt
```

---

## Gizlilik ve sorumlu kullanım

Tüm özgeçmiş ayrıştırma, uyum puanlama ve belge üretimi kendi bilgisayarınızda yerel olarak çalışır—aday dosyaları üçüncü parti CV platformlarına yüklenmez. OSINT iletişim araçlarını kullanırken yalnızca herkese açık kurumsal bilgileri sorgulayın ve geçerli veri koruma ile iletişim yasalarına uyun.

---

## Lisans ve destek

[MIT Lisansı](LICENSE) ile dağıtılmaktadır.

- Kaynak kod: [github.com/netizen4-bit2/jobsdirect-mcp](https://github.com/netizen4-bit2/jobsdirect-mcp)
- Masaüstü istemcisi: [ALP Terminal](https://netizen4-bit2.github.io/alpai/)
- Geliştirmeyi destekle: [Patreon](https://www.patreon.com/netizen4_bit) · [Open Collective](https://opencollective.com/alpai)
- Özel entegrasyonlar: [LinkedIn](https://www.linkedin.com/in/nihatkasim)
