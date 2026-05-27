# Web Security Analyzer / Web Güvenlik Analizörü

## Türkçe

Web Security Analyzer, web sitelerinin güvenlik risklerini ve kullanılan teknolojileri analiz eden bir Chrome uzantısıdır. Uzantı; HTTPS/SSL kullanımını, mixed content durumunu, güvenlik header'larını, form güvenliğini ve yaygın güvenlik açıklarını kontrol eder. Aynı zamanda web sitesinde kullanılan JavaScript framework'leri, CSS framework'leri, CMS/generator sistemleri ve analitik araçlarını tespit eder.

Uzantı, analiz sonucunda 0-100 arasında bir güvenlik skoru hesaplar ve kullanıcıya modern, anlaşılır bir arayüz üzerinden detaylı rapor sunar. Analiz sonuçları JSON formatında indirilebilir ve sayfa değişikliklerinde gerçek zamanlı olarak yeniden analiz yapılabilir.

## English

Web Security Analyzer is a Chrome extension that analyzes website security risks and detects the technologies used on a website. The extension checks HTTPS/SSL usage, mixed content, security headers, form security, and common vulnerabilities. It also detects JavaScript frameworks, CSS frameworks, CMS/generator systems, and analytics tools used on the website.

After the analysis, the extension calculates a security score between 0 and 100 and presents a detailed report through a modern and user-friendly interface. Analysis results can be downloaded in JSON format, and pages can be re-analyzed in real time when changes occur.

---

# Özellikler / Features

## Türkçe

### Güvenlik Analizi

Uzantı, web sitesinin güvenli bağlantı kullanıp kullanmadığını kontrol eder ve HTTPS/SSL durumunu analiz eder. HTTPS sayfalarında HTTP kaynakların kullanılıp kullanılmadığını tespit ederek mixed content risklerini gösterir. Ayrıca Content-Security-Policy, X-Frame-Options, X-Content-Type-Options, Strict-Transport-Security ve Referrer-Policy gibi güvenlik header'larını inceler.

Form güvenliği kapsamında, formların HTTPS üzerinden gönderilip gönderilmediğini, CSRF koruması bulunup bulunmadığını, şifre alanlarının güvenliğini ve dosya yükleme alanlarını kontrol eder. Bunun yanında HTTP üzerinden şifre formu gönderimi, aşırı inline script kullanımı ve güvensiz dış kaynak yüklemeleri gibi yaygın güvenlik açıklarını da tespit eder.

### Teknoloji Tespiti

Web Security Analyzer; React, Vue.js, AngularJS ve jQuery gibi JavaScript framework'lerini tespit edebilir. Bootstrap ve Tailwind CSS gibi CSS framework'lerini tanır. Ayrıca WordPress ve Jekyll gibi CMS veya generator sistemlerini belirleyebilir. Google Analytics ve Facebook Pixel gibi analitik araçları da analiz kapsamında tespit edilir.

### Detaylı Raporlama

Uzantı, analiz sonuçlarına göre 0-100 arasında bir güvenlik skoru hesaplar. Modern ve kullanıcı dostu arayüzü sayesinde kullanıcılar sonuçları kolayca inceleyebilir. Analiz raporu JSON formatında indirilebilir ve sayfa değişikliklerinde analiz otomatik olarak güncellenebilir.

## English

### Security Analysis

The extension checks whether the website uses a secure connection and analyzes its HTTPS/SSL status. It detects whether HTTP resources are being used on HTTPS pages and highlights mixed content risks. It also analyzes security headers such as Content-Security-Policy, X-Frame-Options, X-Content-Type-Options, Strict-Transport-Security, and Referrer-Policy.

For form security, the extension checks whether forms are submitted over HTTPS, whether CSRF protection exists, whether password fields are secure, and whether file upload fields may introduce risks. It also detects common vulnerabilities such as password forms submitted over HTTP, excessive inline script usage, and insecure external resource loading.

### Technology Detection

Web Security Analyzer can detect JavaScript frameworks such as React, Vue.js, AngularJS, and jQuery. It recognizes CSS frameworks such as Bootstrap and Tailwind CSS. It can also identify CMS or generator systems such as WordPress and Jekyll. Analytics tools such as Google Analytics and Facebook Pixel are also detected during the analysis.

### Detailed Reporting

The extension calculates a security score between 0 and 100 based on the analysis results. Thanks to its modern and user-friendly interface, users can easily review the results. The analysis report can be downloaded in JSON format, and the analysis can be automatically updated when page changes occur.

---

# Kurulum / Installation

## Türkçe

### Chrome Web Store'dan Kurulum

Uzantı henüz Chrome Web Store'da yayınlanmamıştır. Yayınlandıktan sonra Chrome Web Store üzerinden doğrudan kurulabilecektir.

### Manuel Kurulum

Uzantıyı manuel olarak kurmak için öncelikle proje dosyalarını indirmeniz gerekir. Bunun için aşağıdaki komutları kullanabilirsiniz:

```bash
git clone https://github.com/your-username/web-security-analyzer.git
cd web-security-analyzer
```

Daha sonra Chrome'u açın ve adres çubuğuna `chrome://extensions/` yazın. Sağ üst köşedeki **Geliştirici modu** anahtarını etkinleştirin. Ardından **Paketlenmemiş uzantı yükle** butonuna tıklayın ve indirdiğiniz `web-security-analyzer` klasörünü seçin. Uzantı otomatik olarak Chrome'a yüklenecektir.

Kurulum tamamlandıktan sonra herhangi bir web sitesine gidin, Chrome araç çubuğundaki Web Security Analyzer ikonuna tıklayın ve analiz sonuçlarını görüntüleyin.

## English

### Installation from Chrome Web Store

The extension has not yet been published on the Chrome Web Store. Once it is published, it will be available for direct installation through the Chrome Web Store.

### Manual Installation

To install the extension manually, first download the project files. You can use the following commands:

```bash
git clone https://github.com/your-username/web-security-analyzer.git
cd web-security-analyzer
```

Then open Chrome and type `chrome://extensions/` in the address bar. Enable the **Developer mode** switch in the top-right corner. Next, click **Load unpacked** and select the downloaded `web-security-analyzer` folder. The extension will be installed in Chrome automatically.

After the installation is complete, go to any website, click the Web Security Analyzer icon in the Chrome toolbar, and view the analysis results.

---

# Kullanım / Usage

## Türkçe

Web Security Analyzer'ı kullanmak için analiz etmek istediğiniz web sitesine gidin ve Chrome araç çubuğundaki uzantı ikonuna tıklayın. Uzantı sayfayı otomatik olarak analiz eder ve sonuçları kullanıcıya gösterir.

Sonuçlar üç ana sekmede görüntülenebilir. **Genel Bakış** sekmesi hızlı güvenlik durumu ve özet bilgiler sunar. **Teknolojiler** sekmesi tespit edilen teknolojileri ve varsa sürüm bilgilerini gösterir. **Güvenlik** sekmesi ise detaylı güvenlik analizi ve önerileri içerir.

Gelişmiş kullanımda, sağ üst köşedeki yenile butonu ile sayfa yeniden analiz edilebilir. **Rapor İndir** butonu ile analiz sonuçları JSON formatında indirilebilir. Kullanıcılar ayrıca 0-100 arasında hesaplanan güvenlik skorunu takip ederek sitenin genel güvenlik durumunu hızlıca değerlendirebilir.

## English

To use Web Security Analyzer, go to the website you want to analyze and click the extension icon in the Chrome toolbar. The extension automatically analyzes the page and displays the results.

The results can be viewed in three main tabs. The **Overview** tab provides a quick security status and summary information. The **Technologies** tab shows detected technologies and version information when available. The **Security** tab includes detailed security analysis and recommendations.

For advanced usage, the page can be re-analyzed using the refresh button in the top-right corner. The analysis results can be downloaded in JSON format using the **Download Report** button. Users can also track the calculated security score between 0 and 100 to quickly evaluate the overall security status of the website.

---

# Güvenlik Skoru Hesaplama / Security Score Calculation

## Türkçe

Güvenlik skoru, web sitesinin güvenlik durumunu özetleyen 0-100 arası bir değerdir. HTTPS kullanımı 30 puan değerindedir. HTTPS sayfalarda mixed content bulunmaması 15 puan katkı sağlar. Tespit edilen güvenlik açıkları skor üzerinden düşülür; yüksek riskli açıklar 20 puan, orta riskli açıklar 10 puan, düşük riskli açıklar ise 5 puan azaltır.

Form güvenliği de skor üzerinde etkilidir. HTTP üzerinden gönderilen şifre formları 25 puan kayba neden olur. CSRF korumasının eksik olması ise 5 puan düşürür. Bu hesaplama sayesinde kullanıcılar sitenin genel güvenlik seviyesini hızlı ve anlaşılır şekilde değerlendirebilir.

## English

The security score is a value between 0 and 100 that summarizes the security status of the website. HTTPS usage is worth 30 points. The absence of mixed content on HTTPS pages contributes 15 points. Detected vulnerabilities reduce the score; high-risk vulnerabilities subtract 20 points, medium-risk vulnerabilities subtract 10 points, and low-risk vulnerabilities subtract 5 points.

Form security also affects the score. Password forms submitted over HTTP cause a 25-point deduction. Missing CSRF protection causes a 5-point deduction. This scoring system allows users to evaluate the website's overall security level quickly and clearly.

---

# Teknik Detaylar / Technical Details

## Türkçe

Web Security Analyzer, Chrome'un Manifest V3 standardına uygun olarak geliştirilmiştir. Uzantı, Service Worker tabanlı background script yapısını kullanır. Declarative content scripts ve modern Chrome API'leri ile uyumlu şekilde çalışır.

Projenin dosya yapısı aşağıdaki gibidir:

```text
web-security-analyzer/
├── manifest.json
├── src/
│   ├── background/
│   │   └── background.js
│   ├── content/
│   │   └── content.js
│   ├── popup/
│   │   ├── popup.html
│   │   ├── popup.css
│   │   └── popup.js
│   └── assets/
│       └── icons/
├── docs/
└── README.md
```

`manifest.json` uzantının manifest dosyasıdır. `background.js` background service worker görevlerini yürütür. `content.js` sayfa analizinden sorumludur. `popup.html`, `popup.css` ve `popup.js` dosyaları popup arayüzünü oluşturur. `assets/icons` klasörü uzantı ikonlarını, `docs` klasörü ise dokümantasyon dosyalarını içerir.

Analiz edilen güvenlik kriterleri arasında SSL/TLS güvenliği, HTTPS protokol kullanımı, mixed content kontrolü, güvenli bağlantı durumu, güvenlik header'ları, form güvenliği ve yaygın güvenlik açıkları yer alır.

## English

Web Security Analyzer is developed in compliance with Chrome's Manifest V3 standard. The extension uses a Service Worker-based background script structure. It works with declarative content scripts and modern Chrome APIs.

The project file structure is as follows:

```text
web-security-analyzer/
├── manifest.json
├── src/
│   ├── background/
│   │   └── background.js
│   ├── content/
│   │   └── content.js
│   ├── popup/
│   │   ├── popup.html
│   │   ├── popup.css
│   │   └── popup.js
│   └── assets/
│       └── icons/
├── docs/
└── README.md
```

`manifest.json` is the extension manifest file. `background.js` handles background service worker tasks. `content.js` is responsible for page analysis. `popup.html`, `popup.css`, and `popup.js` create the popup interface. The `assets/icons` folder contains extension icons, while the `docs` folder contains documentation files.

The analyzed security criteria include SSL/TLS security, HTTPS protocol usage, mixed content checks, secure connection status, security headers, form security, and common vulnerabilities.

---

# Geliştirme / Development

## Türkçe

Geliştirme için Chrome 88 veya üzeri bir sürüm gereklidir, çünkü Manifest V3 desteği bu sürüm ve sonrasında sağlanır. Ayrıca temel HTML, CSS ve JavaScript bilgisi yeterlidir.

Geliştirme ortamını kurmak için projeyi klonlayın, Chrome'da geliştirici modunu etkinleştirin ve uzantıyı paketlenmemiş olarak yükleyin. Kod üzerinde değişiklik yaptıktan sonra Chrome uzantılar sayfasından uzantıyı yeniden yükleyerek güncel halini test edebilirsiniz.

Katkıda bulunmak için bu repository'yi fork edin, yeni bir branch oluşturun, değişikliklerinizi commit edin, branch'inizi push edin ve Pull Request oluşturun.

```bash
git checkout -b feature/amazing-feature
git commit -m 'Add some amazing feature'
git push origin feature/amazing-feature
```

## English

For development, Chrome 88 or later is required because Manifest V3 support is available from this version onward. Basic knowledge of HTML, CSS, and JavaScript is also sufficient.

To set up the development environment, clone the project, enable developer mode in Chrome, and load the extension as unpacked. After making code changes, reload the extension from the Chrome extensions page to test the updated version.

To contribute, fork this repository, create a new branch, commit your changes, push your branch, and create a Pull Request.

```bash
git checkout -b feature/amazing-feature
git commit -m 'Add some amazing feature'
git push origin feature/amazing-feature
```

---

# Lisans / License

## Türkçe

Bu proje MIT lisansı altında lisanslanmıştır. Detaylar için `LICENSE` dosyasına bakın.

## English

This project is licensed under the MIT License. See the `LICENSE` file for details.

---

# Destek / Support

## Türkçe

Herhangi bir sorun yaşarsanız veya öneriniz varsa GitHub Issues bölümünde issue açabilir ya da e-posta ile iletişime geçebilirsiniz.

## English

If you encounter any issues or have suggestions, you can open an issue in the GitHub Issues section or contact the project owner by email.

---

# Sürüm Geçmişi / Version History

## Türkçe

### v1.0.0 — İlk Sürüm

İlk sürümde temel güvenlik analizi özellikleri, teknoloji tespit sistemi, modern popup arayüzü, Manifest V3 uyumluluğu, güvenlik skoru hesaplama ve rapor indirme özelliği eklenmiştir.

## English

### v1.0.0 — Initial Release

The initial release includes basic security analysis features, a technology detection system, a modern popup interface, Manifest V3 compatibility, security score calculation, and report download functionality.

---

# Gelecek Özellikler / Upcoming Features

## Türkçe

Gelecek sürümlerde daha detaylı SSL/TLS analizi, vulnerability database entegrasyonu, otomatik güvenlik önerileri, çoklu dil desteği, karanlık tema, gelişmiş raporlama seçenekleri ve API entegrasyonları eklenmesi planlanmaktadır.

## English

Future versions are planned to include more detailed SSL/TLS analysis, vulnerability database integration, automatic security recommendations, multi-language support, a dark theme, advanced reporting options, and API integrations.

---

# GitHub

**https://github.com/efemehmet1965**

---

# Not / Note

## Türkçe

Bu uzantı eğitim ve bilgilendirme amaçlıdır. Profesyonel güvenlik denetimi için uzman güvenlik araçları kullanılması önerilir.

## English

This extension is intended for educational and informational purposes. For professional security audits, using specialized security tools is recommended.
