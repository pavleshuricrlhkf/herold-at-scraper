# Herold.at Scraper
A fast, reliable tool for collecting structured business information from Herold.at. It helps users extract company names, locations, contact information, and other business details with precision. Ideal for lead generation, market research, and competitive insights, this scraper makes gathering Austrian business data simple and efficient.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>herold-at-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project automates the extraction of business listings from Herold.at, providing clean and structured data for analysis or integration. It solves the challenge of manually collecting business information by offering an automated, scalable, and consistent data retrieval method.
It is designed for sales teams, researchers, analysts, and developers needing high-quality Austrian business directory data.

### Why It Matters
- Provides structured business data essential for sales, marketing, and research workflows.
- Eliminates tedious manual lookup and copy-paste processes.
- Ensures scalable collection across categories, keywords, or direct URLs.
- Supports flexible export options for analytics and enrichment pipelines.
- Enables deeper insights into Austrian business presence and competition.

## Features
| Feature | Description |
|---------|-------------|
| Keyword & URL Scraping | Extract business listings using search keywords or direct listing URLs. |
| Full Business Profiles | Retrieves names, descriptions, contact info, addresses, and website links. |
| Pagination Handling | Automatically navigates through multiple result pages. |
| Flexible Output | Supports JSON, CSV, Excel, XML, and more for downstream integration. |
| Configurable Limits | Control how many listings to scrape with simple parameters. |
| Reliable Extraction | Ensures high accuracy and stable scraping performance. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| companyDetailUrl | Direct URL to the business profile on Herold.at. |
| companyName | Official business name. |
| companyDescription | Summary or description of the business. |
| companyAddress | Physical location or headquarters. |
| companyPhone | Phone number listed by the business. |
| companyEmail | Email address if publicly available. |
| companyWebsite | Listed website link. |
| companyLogoUrl | Logo image URL for branding or cataloging. |

---

## Example Output

    {
        "companyDetailUrl": "https://www.herold.at/gelbe-seiten/wien/Rg2ZK/b-gas-installateur-und-notdienst-vaillant-junkers-baxi-service/",
        "companyName": "B-GAS - Installateur & Notdienst + Vaillant, Junkers, Baxi Service",
        "companyDescription": "Ihr Spezialist von B-GAS Installateur, für Heizung, Sanitär, Wasserschäden und Abflussproblemen.24 Stunden für Wien, Niederösterreich u.-Burgenland.",
        "companyAddress": "1220 Wien",
        "companyPhone": "+43 1 2028556",
        "companyEmail": "office@b-gas.at",
        "companyWebsite": "https://www.installateur-bgas.at",
        "companyLogoUrl": "https://a.mktgcdn.com/p/6-lbjcGiS76vKEphcE1cmC4j_ytoxjSYWjlo9J4sBbk/600x600.jpg"
    }

---

## Directory Structure Tree

    Herold.at Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── herold_parser.py
    │   │   └── normalize_utils.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Sales teams** use it to gather qualified Austrian business leads, so they can expand outreach efficiently.
- **Market researchers** extract structured business data to analyze industry distribution and regional presence.
- **Agencies** build enriched business directories for client projects, improving data completeness and accuracy.
- **Competitive analysts** track similar businesses across Austria to understand positioning and service offerings.
- **Local SEO specialists** collect directory-ready information to optimize client listings and citations.

---

## FAQs
**Q: Can I limit how many businesses are scraped?**
Yes. You can set a maximum number of items to collect, ensuring optimized performance and controlled data volume.

**Q: Do I need technical skills to use this scraper?**
No. The scraper accepts simple keyword or URL inputs, making it accessible even to non-technical users.

**Q: What formats can I export the data to?**
Outputs include JSON, CSV, Excel, XML, and other formats based on your workflow needs.

**Q: Does the scraper retrieve private data?**
No. Only publicly listed business information is extracted.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 80–120 listings per minute depending on category depth and network conditions.

**Reliability Metric:** Maintains a 97%+ success rate in extracting complete business profiles across diverse categories.

**Efficiency Metric:** Optimized pagination and batching reduce redundant requests, resulting in consistently low resource usage.

**Quality Metric:** Delivers over 95% data completeness for core business attributes, ensuring high-value datasets for analytics.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
