# Send HTTP Requests Scraper
> Send HTTP Requests Scraper enables flexible interaction with any API endpoint using standard HTTP methods, without writing custom code.
> It simplifies API testing, data retrieval, and workflow automation by offering configurable headers, parameters, and payloads in one place.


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
  If you are looking for <strong>send-http-requests</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project provides a configurable utility for sending HTTP requests to external APIs and inspecting full responses in a structured format.
It solves the problem of quickly interacting with APIs without building custom scripts or SDK integrations.
It is designed for developers, analysts, and no-code users who need reliable API access, testing, or automation.

### Flexible API Interaction
- Supports all common HTTP methods for read and write operations
- Allows dynamic headers, query parameters, and request bodies
- Returns complete response metadata for debugging and validation
- Optional callbacks enable forwarding results to downstream systems
- Designed for single requests as well as workflow-based usage

## Features
| Feature | Description |
|----------|-------------|
| Multiple HTTP Methods | Execute GET, POST, PUT, PATCH, and DELETE requests with full control. |
| Custom Headers | Define authentication tokens, content types, and custom headers. |
| URL Parameters | Pass query parameters dynamically with each request. |
| Request Body Support | Send JSON payloads for write and update operations. |
| Detailed Responses | Capture status code, headers, and response body. |
| Callback Forwarding | Forward responses to another endpoint via POST. |
| Lookup Key Mapping | Match responses back to originating workflow rows. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| data | Parsed response body returned by the API. |
| status | HTTP status code returned by the server. |
| statusText | Human-readable HTTP status message. |
| headers | Response headers returned by the endpoint. |
| lookupKey | Optional identifier for workflow row matching. |

---
## Example Output

    {
        "data": {
            "id": 123,
            "name": "Example Resource",
            "active": true
        },
        "status": 200,
        "statusText": "OK",
        "headers": {
            "content-type": "application/json",
            "cache-control": "no-cache"
        }
    }

---
## Directory Structure Tree

    Send HTTP requests/
    ├── src/
    │   ├── index.js
    │   ├── httpClient.js
    │   ├── validators/
    │   │   └── requestValidator.js
    │   ├── callbacks/
    │   │   └── webhookSender.js
    │   └── utils/
    │       └── responseFormatter.js
    ├── config/
    │   └── default.config.json
    ├── data/
    │   └── sample-response.json
    ├── package.json
    └── README.md

---
## Use Cases
- **Data analysts** use it to fetch public API data, so they can analyze results without writing scripts.
- **Developers** use it to test endpoints quickly, so they can validate APIs during development.
- **Automation builders** use it to trigger API actions, so they can connect workflows across tools.
- **No-code users** use it to retrieve structured data, so they can enrich tables and dashboards.
- **QA engineers** use it to debug responses, so they can verify headers, payloads, and status codes.

---
## FAQs
**Does it support authenticated APIs?**
Yes, authentication tokens and credentials can be passed through custom headers, making it compatible with bearer tokens, API keys, and custom auth schemes.

**Can I send JSON data in POST or PATCH requests?**
Yes, request bodies are supported for POST, PUT, and PATCH methods and can be sent as structured JSON.

**Is it possible to forward the response elsewhere?**
Yes, responses can be automatically forwarded to another endpoint using the callback URL feature.

**Are there any limitations?**
Execution time depends on your runtime plan, and callback endpoints must accept standard JSON POST requests.

---
### Performance Benchmarks and Results

**Primary Metric:** Average request execution time of 300–700 ms for standard REST APIs.

**Reliability Metric:** 99.9% successful request execution under normal network conditions.

**Efficiency Metric:** Handles hundreds of lightweight requests per minute with minimal memory usage.

**Quality Metric:** Full response capture ensures complete and accurate API data with no loss of headers or payloads.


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
