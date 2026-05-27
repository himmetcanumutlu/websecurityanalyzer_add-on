# Web Security Analyzer / Web Güvenlik Analizörü

**TR:** Web sitelerinin güvenlik risklerini ve kullanılan teknolojileri analiz eden Chrome uzantısı.  
**EN:** A Chrome extension that analyzes website security risks and detects the technologies being used.

---

## Özellikler / Features

### 🔒 Güvenlik Analizi / Security Analysis

- **TR:** **HTTPS/SSL Kontrolü:** Web sitesinin güvenli bağlantı kullanıp kullanmadığını kontrol eder.  
  **EN:** **HTTPS/SSL Check:** Checks whether the website uses a secure connection.

- **TR:** **Mixed Content Tespiti:** HTTPS sayfalarında HTTP kaynak kullanımını tespit eder.  
  **EN:** **Mixed Content Detection:** Detects HTTP resources used on HTTPS pages.

- **TR:** **Güvenlik Header'ları:** CSP, X-Frame-Options gibi güvenlik header'larını analiz eder.  
  **EN:** **Security Headers:** Analyzes security headers such as CSP and X-Frame-Options.

- **TR:** **Form Güvenliği:** Formların HTTPS üzerinden gönderilip gönderilmediğini ve CSRF koruması olup olmadığını kontrol eder.  
  **EN:** **Form Security:** Checks whether forms are submitted over HTTPS and whether CSRF protection exists.

- **TR:** **Güvenlik Açıkları:** Yaygın güvenlik açıklarını tespit eder.  
  **EN:** **Vulnerabilities:** Detects common security vulnerabilities.

### 🔧 Teknoloji Tespiti / Technology Detection

- **TR:** **JavaScript Framework'leri:** React, Vue.js, AngularJS, jQuery gibi framework'leri tespit eder.  
  **EN:** **JavaScript Frameworks:** Detects frameworks such as React, Vue.js, AngularJS, and jQuery.

- **TR:** **CSS Framework'leri:** Bootstrap, Tailwind CSS gibi CSS framework'lerini tanır.  
  **EN:** **CSS Frameworks:** Recognizes CSS frameworks such as Bootstrap and Tailwind CSS.

- **TR:** **CMS/Generator:** WordPress, Jekyll gibi içerik yönetim sistemlerini tespit eder.  
  **EN:** **CMS/Generator:** Detects content management systems and generators such as WordPress and Jekyll.

- **TR:** **Analytics:** Google Analytics, Facebook Pixel gibi analitik araçları tanır.  
  **EN:** **Analytics:** Recognizes analytics tools such as Google Analytics and Facebook Pixel.

### 📊 Detaylı Raporlama / Detailed Reporting

- **TR:** **Güvenlik Skoru:** 0-100 arası güvenlik skoru hesaplar.  
  **EN:** **Security Score:** Calculates a security score between 0 and 100.

- **TR:** **Görsel Arayüz:** Modern ve kullanıcı dostu arayüz sunar.  
  **EN:** **Visual Interface:** Provides a modern and user-friendly interface.

- **TR:** **Rapor İndirme:** Analiz sonuçlarını JSON formatında indirme imkanı sunar.  
  **EN:** **Report Download:** Allows downloading analysis results in JSON format.

- **TR:** **Gerçek Zamanlı Analiz:** Sayfa değişikliklerinde otomatik analiz yapar.  
  **EN:** **Real-Time Analysis:** Automatically analyzes pages when changes occur.

---

## Kurulum / Installation

### Chrome Web Store'dan Kurulum / Installation from Chrome Web Store

**TR:** *Henüz Chrome Web Store'da yayınlanmamıştır.*  
**EN:** *Not yet published on the Chrome Web Store.*

### Manuel Kurulum / Manual Installation

1. **Uzantı dosyalarını indirin / Download the extension files**

   ```bash
   git clone https://github.com/your-username/web-security-analyzer.git
   cd web-security-analyzer
   ```

2. **Chrome'da Geliştirici Modunu Etkinleştirin / Enable Developer Mode in Chrome**

   **TR:**
   - Chrome'u açın.
   - Adres çubuğuna `chrome://extensions/` yazın.
   - Sağ üst köşedeki **Geliştirici modu** anahtarını açın.

   **EN:**
   - Open Chrome.
   - Type `chrome://extensions/` in the address bar.
   - Turn on the **Developer mode** switch in the top-right corner.

3. **Uzantıyı Yükleyin / Load the Extension**

   **TR:**
   - **Paketlenmemiş uzantı yükle** butonuna tıklayın.
   - İndirdiğiniz `web-security-analyzer` klasörünü seçin.
   - Uzantı otomatik olarak yüklenecektir.

   **EN:**
   - Click **Load unpacked**.
   - Select the downloaded `web-security-analyzer` folder.
   - The extension will be installed automatically.

4. **Uzantıyı Kullanın / Use the Extension**

   **TR:**
   - Herhangi bir web sitesine gidin.
   - Chrome araç çubuğundaki uzantı ikonuna tıklayın.
   - Analiz sonuçlarını görüntüleyin.

   **EN:**
   - Go to any website.
   - Click the extension icon in the Chrome toolbar.
   - View the analysis results.

---

## Kullanım / Usage

### Temel Kullanım / Basic Usage

1. **TR:** Analiz etmek istediğiniz web sitesine gidin.  
   **EN:** Go to the website you want to analyze.

2. **TR:** Chrome araç çubuğundaki Web Security Analyzer ikonuna tıklayın.  
   **EN:** Click the Web Security Analyzer icon in the Chrome toolbar.

3. **TR:** Uzantı otomatik olarak sayfayı analiz edecektir.  
   **EN:** The extension will automatically analyze the page.

4. **TR:** Sonuçları üç farklı sekmede görüntüleyebilirsiniz.  
   **EN:** You can view the results in three different tabs.

   - **TR:** **Genel Bakış:** Hızlı güvenlik durumu ve özet bilgiler.  
     **EN:** **Overview:** Quick security status and summary information.

   - **TR:** **Teknolojiler:** Tespit edilen teknolojiler ve versiyonları.  
     **EN:** **Technologies:** Detected technologies and their versions.

   - **TR:** **Güvenlik:** Detaylı güvenlik analizi ve öneriler.  
     **EN:** **Security:** Detailed security analysis and recommendations.

### Gelişmiş Özellikler / Advanced Features

- **TR:** **Yeniden Analiz:** Sağ üst köşedeki yenile butonuyla sayfayı tekrar analiz edebilirsiniz.  
  **EN:** **Re-analyze:** Re-analyze the page using the refresh button in the top-right corner.

- **TR:** **Rapor İndirme:** **Rapor İndir** butonuyla analiz sonuçlarını JSON formatında indirebilirsiniz.  
  **EN:** **Download Report:** Download the analysis results in JSON format using the **Download Report** button.

- **TR:** **Güvenlik Skoru:** 0-100 arası hesaplanan güvenlik skorunu takip edebilirsiniz.  
  **EN:** **Security Score:** Track the calculated security score between 0 and 100.

---

## Güvenlik Skoru Hesaplama / Security Score Calculation

**TR:** Güvenlik skoru aşağıdaki kriterlere göre hesaplanır:  
**EN:** The security score is calculated based on the following criteria:

- **TR:** **HTTPS Kullanımı** (30 puan): Site HTTPS kullanıyor mu?  
  **EN:** **HTTPS Usage** (30 points): Does the site use HTTPS?

- **TR:** **Mixed Content** (15 puan): HTTPS sayfada HTTP kaynak var mı?  
  **EN:** **Mixed Content** (15 points): Are there HTTP resources on an HTTPS page?

- **TR:** **Güvenlik Açıkları:**  
  **EN:** **Vulnerabilities:**
  - **TR:** Yüksek risk: -20 puan  
    **EN:** High risk: -20 points
  - **TR:** Orta risk: -10 puan  
    **EN:** Medium risk: -10 points
  - **TR:** Düşük risk: -5 puan  
    **EN:** Low risk: -5 points

- **TR:** **Form Güvenliği:**  
  **EN:** **Form Security:**
  - **TR:** HTTP üzerinden şifre formu: -25 puan  
    **EN:** Password form over HTTP: -25 points
  - **TR:** CSRF koruması eksik: -5 puan  
    **EN:** Missing CSRF protection: -5 points

---

## Teknik Detaylar / Technical Details

### Manifest V3 Uyumluluğu / Manifest V3 Compatibility

**TR:** Bu uzantı Chrome'un en yeni Manifest V3 standardına uygun olarak geliştirilmiştir:  
**EN:** This extension is developed in compliance with Chrome's latest Manifest V3 standard:

- **TR:** Service Worker tabanlı background script.  
  **EN:** Service Worker-based background script.

- **TR:** Declarative content scripts.  
  **EN:** Declarative content scripts.

- **TR:** Modern Chrome API'lerinin kullanımı.  
  **EN:** Usage of modern Chrome APIs.

### Dosya Yapısı / File Structure

```text
web-security-analyzer/
├── manifest.json              # TR: Uzantı manifest dosyası / EN: Extension manifest file
├── src/
│   ├── background/
│   │   └── background.js       # TR: Background service worker / EN: Background service worker
│   ├── content/
│   │   └── content.js          # TR: Content script, sayfa analizi / EN: Content script, page analysis
│   ├── popup/
│   │   ├── popup.html          # TR: Popup arayüzü / EN: Popup interface
│   │   ├── popup.css           # TR: Popup stilleri / EN: Popup styles
│   │   └── popup.js            # TR: Popup JavaScript / EN: Popup JavaScript
│   └── assets/
│       └── icons/              # TR: Uzantı ikonları / EN: Extension icons
├── docs/                       # TR: Dokümantasyon / EN: Documentation
└── README.md                   # TR: Bu dosya / EN: This file
```

### Analiz Edilen Güvenlik Kriterleri / Security Criteria Analyzed

#### SSL/TLS Güvenliği / SSL/TLS Security

- **TR:** HTTPS protokol kullanımı.  
  **EN:** Usage of the HTTPS protocol.

- **TR:** Mixed content kontrolü.  
  **EN:** Mixed content check.

- **TR:** Güvenli bağlantı durumu.  
  **EN:** Secure connection status.

#### Güvenlik Header'ları / Security Headers

- Content-Security-Policy (CSP)
- X-Frame-Options
- X-Content-Type-Options
- Strict-Transport-Security (HSTS)
- Referrer-Policy

#### Form Güvenliği / Form Security

- **TR:** HTTPS üzerinden form gönderimi.  
  **EN:** Form submission over HTTPS.

- **TR:** CSRF token varlığı.  
  **EN:** Presence of CSRF tokens.

- **TR:** Şifre alanları güvenliği.  
  **EN:** Security of password fields.

- **TR:** Dosya yükleme güvenliği.  
  **EN:** File upload security.

#### Yaygın Güvenlik Açıkları / Common Vulnerabilities

- **TR:** HTTP üzerinden şifre formu.  
  **EN:** Password form over HTTP.

- **TR:** Mixed content.  
  **EN:** Mixed content.

- **TR:** Aşırı inline script kullanımı.  
  **EN:** Excessive inline script usage.

- **TR:** Güvensiz dış kaynak yüklemeleri.  
  **EN:** Insecure external resource loading.

---

## Geliştirme / Development

### Gereksinimler / Requirements

- **TR:** Chrome 88+ (Manifest V3 desteği için).  
  **EN:** Chrome 88+ for Manifest V3 support.

- **TR:** Temel HTML, CSS, JavaScript bilgisi.  
  **EN:** Basic knowledge of HTML, CSS, and JavaScript.

### Geliştirme Ortamı Kurulumu / Development Environment Setup

1. **TR:** Projeyi klonlayın.  
   **EN:** Clone the project.

2. **TR:** Chrome'da geliştirici modunu etkinleştirin.  
   **EN:** Enable developer mode in Chrome.

3. **TR:** Uzantıyı paketlenmemiş olarak yükleyin.  
   **EN:** Load the extension as unpacked.

4. **TR:** Değişiklik yaptıktan sonra uzantıyı yeniden yükleyin.  
   **EN:** Reload the extension after making changes.

### Katkıda Bulunma / Contributing

1. **TR:** Bu repository'yi fork edin.  
   **EN:** Fork this repository.

2. **TR:** Yeni bir branch oluşturun.  
   **EN:** Create a new branch.

   ```bash
   git checkout -b feature/amazing-feature
   ```

3. **TR:** Değişikliklerinizi commit edin.  
   **EN:** Commit your changes.

   ```bash
   git commit -m 'Add some amazing feature'
   ```

4. **TR:** Branch'inizi push edin.  
   **EN:** Push your branch.

   ```bash
   git push origin feature/amazing-feature
   ```

5. **TR:** Pull Request oluşturun.  
   **EN:** Create a Pull Request.

---

## Lisans / License

**TR:** Bu proje MIT lisansı altında lisanslanmıştır. Detaylar için `LICENSE` dosyasına bakın.  
**EN:** This project is licensed under the MIT License. See the `LICENSE` file for details.

---

## Destek / Support

**TR:** Herhangi bir sorun yaşarsanız veya öneriniz varsa:  
**EN:** If you encounter any issues or have suggestions:

- **TR:** GitHub Issues bölümünde issue açabilirsiniz.  
  **EN:** You can open an issue in the GitHub Issues section.

- **TR:** E-posta ile iletişime geçebilirsiniz.  
  **EN:** You can contact us by email.

---

## Sürüm Geçmişi / Version History

### v1.0.0 — İlk Sürüm / Initial Release

- **TR:** Temel güvenlik analizi özellikleri.  
  **EN:** Basic security analysis features.

- **TR:** Teknoloji tespit sistemi.  
  **EN:** Technology detection system.

- **TR:** Modern popup arayüzü.  
  **EN:** Modern popup interface.

- **TR:** Manifest V3 uyumluluğu.  
  **EN:** Manifest V3 compatibility.

- **TR:** Güvenlik skoru hesaplama.  
  **EN:** Security score calculation.

- **TR:** Rapor indirme özelliği.  
  **EN:** Report download feature.

---

## Gelecek Özellikler / Upcoming Features

- [ ] **TR:** Daha detaylı SSL/TLS analizi.  
      **EN:** More detailed SSL/TLS analysis.

- [ ] **TR:** Vulnerability database entegrasyonu.  
      **EN:** Vulnerability database integration.

- [ ] **TR:** Otomatik güvenlik önerileri.  
      **EN:** Automatic security recommendations.

- [ ] **TR:** Çoklu dil desteği.  
      **EN:** Multi-language support.

- [ ] **TR:** Karanlık tema.  
      **EN:** Dark theme.

- [ ] **TR:** Gelişmiş raporlama seçenekleri.  
      **EN:** Advanced reporting options.

- [ ] **TR:** API entegrasyonları.  
      **EN:** API integrations.

---

## GitHub

**https://github.com/efemehmet1965**

---

## Not / Note

**TR:** Bu uzantı eğitim ve bilgilendirme amaçlıdır. Profesyonel güvenlik denetimi için uzman güvenlik araçları kullanılması önerilir.  
**EN:** This extension is intended for educational and informational purposes. For professional security audits, using specialized security tools is recommended.
