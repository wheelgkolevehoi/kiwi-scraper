# Kiwi Scraper
> Kiwi Scraper is a practical tool for collecting structured flight option data based on routes, dates, and travel preferences. It helps transform complex flight search results into clean, machine-readable datasets for analysis and decision-making. Built for reliability and flexibility, it supports detailed filtering and consistent outputs.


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
  If you are looking for <strong>kiwi-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
Kiwi Scraper retrieves flight options between specified locations using configurable travel parameters. It solves the problem of manually comparing flight data by producing structured results that are ready for analysis. This project is ideal for developers, analysts, and travel-focused teams who need consistent flight data.

### Flight Search Data Extraction
- Fetches outbound and inbound flight segments with timing and carrier details
- Supports one-way and round-trip searches with date control
- Applies filtering options such as cabin class, stops, and currency
- Outputs structured data suitable for automation and analytics

## Features
| Feature | Description |
|----------|-------------|
| Route-based search | Collect flight options using origin and destination codes. |
| Date filtering | Define departure and return dates for precise results. |
| One-way & round-trip support | Automatically ignores return data when one-way is enabled. |
| Structured pricing data | Extracts prices in selected currency and EUR. |
| Detailed segments | Includes carrier, airport, city, and local time per segment. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| outbound | Outbound flight details including segments and duration. |
| inbound | Return flight details when round-trip is enabled. |
| sectorSegments | Individual flight legs with carrier and airport data. |
| price | Total price in selected currency. |
| priceEur | Converted total price in EUR. |
| duration | Total trip duration in seconds. |
| stopover | Stopover information including nights count. |

---
## Example Output

    [
        {
            "outbound": {
                "sectorSegments": [
                    {
                        "segment": {
                            "source": {
                                "station": {
                                    "code": "PRG",
                                    "city": { "name": "Prague" },
                                    "name": "Václav Havel Airport Prague"
                                },
                                "localTime": "2025-08-28T11:15:00"
                            },
                            "destination": {
                                "station": {
                                    "code": "VIE",
                                    "city": { "name": "Vienna" },
                                    "name": "Vienna International Airport"
                                },
                                "localTime": "2025-08-28T12:05:00"
                            },
                            "carrier": { "name": "Austrian Airlines" }
                        }
                    }
                ],
                "duration": 3000
            },
            "inbound": {
                "sectorSegments": [
                    {
                        "segment": {
                            "source": {
                                "station": {
                                    "code": "VIE",
                                    "city": { "name": "Vienna" },
                                    "name": "Vienna International Airport"
                                },
                                "localTime": "2025-08-30T21:00:00"
                            },
                            "destination": {
                                "station": {
                                    "code": "PRG",
                                    "city": { "name": "Prague" },
                                    "name": "Václav Havel Airport Prague"
                                },
                                "localTime": "2025-08-30T21:50:00"
                            },
                            "carrier": { "name": "Austrian Airlines" }
                        }
                    }
                ],
                "duration": 3000
            },
            "price": { "amount": "370" },
            "priceEur": { "amount": "313.923527" },
            "duration": 6000,
            "stopover": { "nightsCount": 2 }
        }
    ]

---
## Directory Structure Tree

    Kiwi Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── client/
    │   │   └── kiwi_client.py
    │   ├── parsers/
    │   │   └── flight_parser.py
    │   ├── models/
    │   │   └── schemas.py
    │   └── utils/
    │       └── helpers.py
    ├── data/
    │   ├── input.example.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Travel analysts** use it to compare routes and prices, so they can identify cost-efficient travel options.
- **Developers** use it to power flight comparison tools, so they can automate data-driven features.
- **Market researchers** use it to study airline pricing trends, so they can generate insights over time.
- **Frequent travelers** use it to analyze itineraries, so they can optimize travel schedules.

---
## FAQs
**Does it support one-way searches?**
Yes. When one-way mode is enabled, return flight data is automatically ignored.

**Can I customize filtering options?**
The input schema supports multiple filters such as cabin class, stops, currency, and result limits.

**Why do some searches return fewer results?**
Available results depend on route popularity, dates, and filtering constraints, which may limit output size.

**Is the output suitable for automation?**
Yes. The structured format is designed for programmatic processing and further analysis.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes typical flight searches in a few seconds per route with consistent response times.

**Reliability Metric:** Maintains a high success rate across standard routes and date ranges.

**Efficiency Metric:** Minimizes unnecessary data handling by extracting only required fields.

**Quality Metric:** Delivers complete segment, timing, and pricing details for each valid flight option.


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
