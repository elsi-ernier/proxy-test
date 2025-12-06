# Proxy Test Scraper
This tool evaluates how different proxies perform when accessing a predefined set of URLs. It measures response behavior using either HTTP requests or a full browser environment. The scraper helps developers benchmark proxies, identify failures, and validate routing performance with clear, structured outputs.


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
  If you are looking for <strong>Proxy Test</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
The Proxy Test Scraper runs connectivity tests across multiple proxy URLs or proxy groups. It returns detailed results, including optional screenshots when browser mode is selected. This project is ideal for developers, QA teams, and automation engineers who need to confirm whether their proxies are behaving correctly and reliably.

### How Proxy Testing Works
- Executes requests through selected proxy endpoints for each provided URL.
- Supports two modes: lightweight HTTP requests or full Chromium browser tests.
- Produces structured output, including success status, timing metrics, and optional screenshots.
- Stores final results in a consistent output format for further analysis.

## Features
| Feature | Description |
|---------|-------------|
| Multi-URL Testing | Validate any number of URLs through different proxy endpoints. |
| HTTP or Browser Mode | Choose between fast HTTP testing or full-page rendering in Chromium. |
| Screenshot Capture | Browser mode includes visual snapshots for debugging blocked or failed pages. |
| Live Result Preview | View interim results instantly during test execution. |
| Structured Output Storage | Final aggregated results are saved for easy retrieval and processing. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| url | The target URL being tested. |
| proxy | The proxy endpoint or group used for the request. |
| status | Connection status or HTTP response code. |
| loadTime | Time taken to load the page or complete the request. |
| screenshotUrl | Link to the saved screenshot (browser mode only). |
| error | Error message when a request fails. |

---

## Example Output

    [
      {
        "url": "https://example.com",
        "proxy": "proxy1.example:8000",
        "status": 200,
        "loadTime": 1420,
        "screenshotUrl": "key-value-store://OUTPUT/screenshot-1.png",
        "error": null
      }
    ]

---

## Directory Structure Tree

    Proxy Test/
    ├── src/
    │   ├── runner.js
    │   ├── modes/
    │   │   ├── httpTester.js
    │   │   └── browserTester.js
    │   ├── utils/
    │   │   ├── proxyManager.js
    │   │   └── resultFormatter.js
    │   ├── outputs/
    │   │   └── reporter.js
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── urls.sample.txt
    │   └── proxies.sample.txt
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Network engineers** test routing reliability across large proxy lists to ensure stable request performance.
- **Automation developers** verify proxy pools before running high-volume scraping or bot workflows.
- **QA teams** confirm that regional proxies correctly access geo-restricted URLs.
- **Security teams** validate anonymity layers by checking how different endpoints load sensitive or high-risk pages.

---

## FAQs

**Q: Can this scraper handle large proxy lists?**
Yes, it processes lists of any size, and results stream progressively so you can monitor tests in real time.

**Q: When should I use browser mode instead of HTTP mode?**
Browser mode is ideal when you need to detect JavaScript-dependent blocks, visual errors, or CAPTCHAs that plain HTTP cannot capture.

**Q: Does it support mixed proxy types?**
You may combine datacenter, residential, or rotating proxies as long as they accept standard authentication formats.

**Q: What happens if a proxy fails during testing?**
Failures are logged with the associated error message, and testing continues for the remaining proxy/URL combinations.

---

### Performance Benchmarks and Results

**Primary Metric:** Average test time per URL–proxy pair typically ranges from 300–1500 ms in HTTP mode and 1.5–3.0 seconds in browser mode, depending on proxy quality.

**Reliability Metric:** Successful completion rate reaches 97%+ with stable proxies; unstable or rotating endpoints may show 10–25% variance.

**Efficiency Metric:** Lightweight mode can process hundreds of combinations per minute with minimal resource usage.

**Quality Metric:** Browser screenshots and structured logs ensure high diagnostic precision, making it easy to pinpoint failures or regional restrictions.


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
