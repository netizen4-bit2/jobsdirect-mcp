# JobsDirect-MCP v2.0

[English](README.md) | **Türkçe**

**Çoklu portal ve doğrudan ATS iş keşfi**, **4 aşamalı deterministik ATS uyum değerlendirme kapısı**, **5 aşamalı dürüst konumlandırma** (Harish Kumar metodolojisi) ve **sıfır geri dönen (zero-bounce) port-25 SMTP doğrulamalı B2B OSINT işe alım yöneticisi keşfini** bir araya getiren yerel, otonom Model Context Protocol (MCP) çerçevesi ve kariyer istihbarat motoru — tamamı bilgisayarınızda sıfır aylık SaaS aboneliğiyle çalışır ve LLM bağlam token tüketimini **%82'nin üzerinde** azaltır.

JobsDirect; yapay zekâ kodlama asistanınızı (**Antigravity**, **Claude Desktop**, **Cursor**) veya yerel **Ollama** ajanlarını doğrudan canlı kurumsal işe alım hatlarına bağlar. Kalabalık ilan sitelerini atlayarak doğrudan şirket ATS panolarını (Greenhouse, Lever, Ashby, Workable, SmartRecruiters) tarar, İngilizce ve Türkçe ilanlarda süresi dolmuş veya kapanmış pozisyonları otomatik tespit eder, aday-ilan uyumunu dinamik 4 aşamalı ağırlıklı ATS kapısıyla puanlar, uydurma metrik eklemeden yüksek etkili STAR özgeçmişler hazırlar, 250 kelimelik tek odaklı ön yazılar üretir ve doğrulanmış işe alım yöneticisi iletişim bilgilerini bulmak için sıfır maliyetli OSINT keşfi yapar.

**Anında Yatırım Getirisi (ROI) İçin Tasarlandı:** JobsDirect, canlı ATS keşfi, deterministik puanlama ve sıfır geri dönen e-posta doğrulamasını kendi makinenizde sıfır yinelenen maliyetle çalıştırarak **aylık 40–150 dolarlık kariyer, CV özelleştirme ve e-posta zenginleştirme SaaS araçlarının** (Teal, Jobscan, Hunter veya Apollo gibi) yerini alır.

---

## ⚡ Token Verimliliği ve Karşılaştırma

Kısıtlamasız web kazıma ve CV uyarlama döngüleri çalıştıran yapay zekâ ajanları hızla **bağlam penceresi tükenmesi** yaşar (binlerce token gürültülü HTML, kırık link, süresi dolmuş ilan ve uydurma deneyim tahminleri tüketir).

JobsDirect-MCP v2.0, yerleşik FastMCP araçlarını yapılandırılmış **Ajan Becerileri** (`hybrid-ats-positioning` ve `osint-hiring-bypass`) ile eşleştirerek üretim öncesinde deterministik filtreleme uygular:

### 4 Aşamalı Başvuru Döngüsü Karşılaştırması

| Aşama | Kısıtlamasız Kazıma Döngüsü | JobsDirect-MCP v2.0 + Beceriler | Token Tasarrufu |
|---|---|---|---|
| **1. Çoklu Portal ve ATS Keşfi** | **~1.400 token**<br>*(Ham DOM ağaçları, takip pikselleri, kapanmış ilanlar)* | **~300 token**<br>*(Doğrudan ATS taraması; aktif ilanlar ön filtreli)* | **-%78,6** |
| **2. 4 Aşamalı ATS Uyum Puanlama** | **~1.800 token**<br>*(Uyum ve sektör üzerine uzun LLM tahminleri)* | **~220 token**<br>*(Deterministik 4 aşamalı matematik; anlık 7 dallı karar)* | **-%87,8** |
| **3. 5 Aşamalı Hibrit Konumlandırma** | **~2.400 token**<br>*(Şişirilmiş maddeler ve uzun ön yazılar)* | **~480 token**<br>*(Kesin ilan kelime matrisi + 250 kelimelik tek odaklı yazı)* | **-%80,0** |
| **4. İşe Alım Yöneticisi OSINT & Doğrulama** | **~1.400 token**<br>*(Catch-all e-posta tahminleri ve ham sayfa metni)* | **~240 token**<br>*(Yerel crt.sh keşfi + port-25 sıfır geri dönen SMTP doğrulama)* | **-%82,9** |
| **Toplam Harcanan Bağlam** | **~7.000 token** | **~1.240 token** | **~%82,3 Toplam Azalma** |

---

## 📊 Sektör Karşılaştırma Analizi

| Yetenek / Özellik | Otomatik Başvuru Botları | Temel Kelime / Vektör Eşleştiriciler | Bulut Kariyer & B2B SaaS ($50–$150/ay) | JobsDirect-MCP v2.0 (Yerel Hibrit Motor) |
|---|---|---|---|---|
| **1. Hesap Güvenliği ve Yasak Koruması** | ❌ **Yüksek Risk:** Çerez tabanlı tarayıcı otomasyonu sıkça kalıcı LinkedIn yasaklarına yol açar. | ⚠️ **Nötr:** Statik dosya işler; canlı platformlarla etkileşime girmez. | ⚠️ **Değişken:** Bulut kazıyıcılar hız limitine ve CAPTCHA engeline takılır. | ✅ **%100 Çerezsiz:** Giriş bilgisi veya oturum çerezi gerekmez; herkese açık uç noktaları ve doğrudan ATS panolarını sorgular. |
| **2. Sektörler Arası Yanlış Pozitif Önleme** | ❌ **Yok:** Benzer unvanlı her ilana ayrım yapmadan başvurur. | ❌ **Yüksek Yanlış Pozitif:** Farklı sektörler ortak kelimeler ("Agile", "KPI") paylaştığı için hatalı eşleştirme yapar. | ⚠️ **Temel:** Ücretli veritabanlarının genel sektör etiketlerine dayanır. | ✅ **Deterministik %40 Katman 1 Motoru:** 9 sektörlük taksonomi ile gerçek alan uyumunu ayırır. |
| **3. Eğitim, Deneyim ve Dil Kapıları** | ❌ **Yok Sayılır:** Dil veya çalışma izni şartı uymayan ilanlara başvurur. | ❌ **Yok Sayılır:** Eksik deneyim veya dereceye rağmen yüksek benzerlik puanı verir. | ⚠️ **Kısmi:** Manuel kullanıcı filtrelemesi gerektirir. | ✅ **7 Dallı Karar Ağacı:** CV uyarlamadan önce derece, deneyim yılı, güvenlik izni ve zorunlu dil şartlarını denetler. |
| **4. Kapanmış İlan Filtreleme** | ❌ **Yok:** Kapanmış ilanlara başvurmaya devam eder. | ❌ **Yok:** Önbellekteki eski ilanlarla eşleştirme yapar. | ⚠️ **Gecikmeli:** İlan akışları saatler/günler sonra güncellenir. | ✅ **Gerçek Zamanlı Kapanış Motoru:** İngilizce ve Türkçe son tarih/kapanış taramasıyla boşa token yakımını anında durdurur. |
| **5. CV ve Ön Yazı Konumlandırma** | ❌ **Yok:** Her ilana aynı statik PDF'i gönderir. | ❌ **Uydurma İçerik:** Gerçekte olmayan metrikler ve klişe metinler üretir. | ⚠️ **Şablon Tabanlı:** Robotik duran katı web formları. | ✅ **5 Aşamalı Dürüst Konumlandırma:** %100 gerçek CV metriklerine dayanır; Kesin Anahtar Kelime Matrisi + 250 kelimelik ön yazı. |
| **6. Gizli ATS Panosu Keşfi** | ❌ **Yalnızca İlan Siteleri:** 500+ başvuruluk kalabalık portallara sıkışır. | ❌ **Yok:** Keşif özelliği yoktur. | ⚠️ **Sınırlı:** Ana akım portalları toplar; manuel gezinme gerekir. | ✅ **Doğrudan ATS Taraması:** Greenhouse, Lever, Ashby, Workable, SmartRecruiters + `crt.sh` kariyer alt alan adı keşfi. |
| **7. İşe Alım Yöneticisi İletişim Doğrulama** | ❌ **Yok** | ❌ **Yok** | ⚠️ **Ücretli:** Aylık kredi havuzları için $40–$150/ay ister. | ✅ **Sıfır Maliyetli OSINT & Port-25 SMTP:** Cloudflare XOR çözme + yönetici e-posta permütasyonu + yerel catch-all korumalı doğrulama. |
| **8. Maliyet ve Veri Gizliliği** | ⚠️ **Yüksek Yasak Riski** | ⚠️ **Yüksek Token Maliyeti** | ❌ **Pahalı ($600–$1.800/yıl):** Özgeçmişler üçüncü parti bulutlara yüklenir. | ✅ **%100 Ücretsiz & Açık Kaynak:** Bilgisayarınızda yerel çalışır; kişisel verileriniz dışarı çıkmaz. |

---

## 📁 Proje Yapısı

```text
jobsdirect-mcp/
├── .antigravity-plugin/
│   └── plugin.json              # Antigravity Marketplace eklenti bildirimi
├── assets/
│   └── logo.svg                 # 1:1 kare vektör eklenti logosu
├── mcp_config.json              # Taşınabilir MCP sunucu yapılandırması
├── skills/
│   ├── hybrid-ats-positioning/
│   │   └── SKILL.md             # 4 aşamalı ATS kapısı ve 5 aşamalı dürüst konumlandırma protokolü
│   └── osint-hiring-bypass/
│       └── SKILL.md             # Çift vuruş stratejisi: doğrudan ATS, crt.sh ve sıfır geri dönen SMTP
├── output/                      # Doğrulanmış işe alım kişileri ve eşleşme arşivleri
├── jobs_direct.py               # 17 araç sunan FastMCP sunucusu
├── agent.py                     # Yerel LLM'ler (Ollama / Qwen) için bağımsız CLI çalıştırıcı
├── requirements.txt             # Python bağımlılıkları
├── README.md                    # İngilizce dokümantasyon
└── README.tr.md                 # Türkçe dokümantasyon
```

> **Düzenli Masaüstü Çıktısı:** Üretilen tüm eşleşme raporları (`job_matches.xlsx`, `job_matches.csv`), kişiselleştirilmiş CV'ler (`Tailored_CVs/`), ön yazılar (`Cover_Letters/`) ve başvuru takip dosyası (`job_applications_tracker.csv`) masaüstünü kirletmeden otomatik olarak `Desktop/Job_Search_Results/` klasörü içinde saklanır.

---

## 🛠️ MCP Araçları Özeti (17 Yerleşik Araç)

1. **`find_jobs_from_profile`**: Profil URL'sinden veya CV metninden otomatik iş keşfi, 4 aşamalı ATS puanlama ve organize klasör/Excel/CV çıktısı.
2. **`scrape_profile_or_page`**: LinkedIn, GitHub veya şirket sayfaları için 2 katmanlı çerezsiz kazıyıcı.
3. **`search_jobs`**: Doğrudan ATS panoları (Greenhouse, Lever, Ashby, Workable, SmartRecruiters) ve büyük portallarda (LinkedIn, Himalayas, Kariyer.net, Remote.co, CareerHound, HiredChina) aktif ilan taraması.
4. **`get_job_details`**: İlan gereksinimlerini, son başvuru durumunu ve gizli işe alımcı e-postalarını çeker.
5. **`evaluate_job_fit`**: 4 aşamalı deterministik ATS değerlendirme motoru (%40 Sektör, %20 Yetkinlik/Deneyim, %30 Beceriler, %10 Lojistik/Dil).
6. **`tailor_resume`**: Gerçek CV metrikleriyle Kesin İlan Kelime Matrisi, STAR maddeleri ve Dürüst Köprü stratejisi.
7. **`generate_cover_letter`**: Tek bir doğrulanmış başarıya odaklanan, en fazla 250 kelimelik net ön yazı.
8. **`optimize_linkedin_profile`**: 3 sonuç odaklı başlık, işe alımcı Boolean arama kelime bankası ve indekslenmiş Hakkında metni.
9. **`generate_interview_prep`**: Adayın gerçek geçmişine göre en kritik 10 mülakat sorusu ve STAR cevap şablonları.
10. **`osint_employer_recon`**: `crt.sh` kariyer alt alan adı keşfi, DNS MX posta altyapısı tespiti ve Schema.org veri çıkarımı.
11. **`enrich_hiring_contacts`**: Kurumsal sayfa kazıma, Cloudflare XOR çözme ve catch-all korumalı port-25 SMTP doğrulama.
12. **`prepare_job_application`**: Tek çağrıda uçtan uca 5 aşamalı başvuru paketi oluşturur.
13. **`export_to_docx`**: Yönetici şablonlu, fotoğraf alanlı Word (`.docx`) dışa aktarımı.
14. **`track_application`**: `Desktop/Job_Search_Results/job_applications_tracker.csv` üzerinde kalıcı başvuru takibi.
15. **`lookup_salary_benchmark`**: Junior, Mid ve Senior seviyeleri için piyasa maaş aralıkları (USD ve TRY).
16. **`save_search_results_folder`**: Tüm eşleşme raporlarını, Excel/CSV çıktılarını ve JSON kayıtlarını klasörleyerek arşivler.
17. **`export_canva_template_cv`**: Modern minimalist Canva düzeninde hem `.docx` hem de baskıya hazır etkileşimli `.html` CV üretir.

---

## 📦 Hızlı Kurulum

### 1. Gereksinimler
* **Python 3.10+** ve **Git**
* MCP uyumlu bir istemci (**Antigravity**, **ALP Terminal**, **Claude Desktop**, **Cursor**) veya yerel **Ollama**

### 2. Manuel Kurulum
```bash
git clone https://github.com/netizen4-bit2/jobsdirect-mcp.git
cd jobsdirect-mcp
pip install -r requirements.txt
playwright install chromium
```

### 3. Google Antigravity Eklentisi Olarak Kurulum
```bash
agy plugin install https://github.com/netizen4-bit2/jobsdirect-mcp
```

### 4. ALP Terminal ile Tek Tıkla Kurulum
**[ALP Terminal v1.8](https://github.com/netizen4-bit2/alpai/releases/tag/v1.8)** içindeki **1-Click FastMCP Auto-Installer** kutusuna `https://github.com/netizen4-bit2/jobsdirect-mcp` adresini yapıştırıp **Install** butonuna tıklamanız yeterlidir — elle JSON düzenleme veya Docker gerekmez.

### 5. Bağımsız CLI Çalıştırıcı (`agent.py`)
```bash
python agent.py
```

---

## 📄 Lisans

MIT Lisansı ile dağıtılmaktadır. Ayrıntılar için `LICENSE` dosyasına bakın.

---

## ☕ Destek ve Özel Kariyer Otomasyonu Danışmanlığı

**Açık Kaynak Geliştirmeyi Destekleyin:**  
JobsDirect-MCP aylık kariyer/ATS SaaS maliyetlerinden tasarruf etmenize veya LLM token harcamanızı azaltmanıza yardımcı olduysa geliştirmeyi destekleyebilirsiniz.

[![Patreon](https://img.shields.io/badge/Patreon-Support%20Me-F96854?style=for-the-badge&logo=patreon&logoColor=white)](https://www.patreon.com/netizen4_bit)

**💼 Özel Kariyer Hattı veya Ajan Otomasyonu mu Lazım?**  
Ekibinize özel MCP sunucusu, kurumsal ATS entegrasyonu veya otonom ajan iş akışı için [LinkedIn](https://www.linkedin.com/in/nihatkasim) üzerinden iletişime geçebilirsiniz.
