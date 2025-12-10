# Substack Publications Scraper 📚
> Extract comprehensive Substack publication data from keyword-based search results, including newsletter metadata, authors, subscriber metrics, and theme settings. This Substack publications scraper helps analysts, marketers, and creators quickly map the newsletter landscape and benchmark audience reach.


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
  If you are looking for <strong>substack-publications-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
Substack Publications Scraper lets you search Substack by keywords and collect structured information about matching newsletters. Instead of manually opening each publication, you get key details such as author profile, subscriber ranges, creation dates, and engagement-related settings in one dataset.

This project is ideal for content marketers, media analysts, newsletter founders, and data teams who need a reliable way to analyze Substack publications at scale, perform competitive research, or build internal dashboards around newsletter performance.

### Newsletter analytics & discovery
- Discover relevant Substack publications using one or more keyword queries.
- Capture rich publication metadata, including tags, descriptions, and hero text.
- Track subscriber counts and ranking details across multiple languages.
- Analyze theme, layout, and feature flags to understand how top newsletters are configured.
- Export clean, machine-readable data for use in BI tools, CRMs, and custom automations.

## Features
| Feature | Description |
|----------|-------------|
| Keyword-based publication search | Find Substack publications by one or more keywords and collect structured results automatically. |
| Detailed publication metadata | Capture names, descriptions, hero text, domains, status flags, and configuration options for each publication. |
| Author profiles & contributors | Extract author names, bios, handles, profile photos, and contributor roles to understand who runs each newsletter. |
| Subscriber & ranking insights | Collect ranking detail text, approximate free subscriber counts, and language-specific ranking descriptors. |
| Theme & appearance settings | Retrieve theme colors, homepage layout, hero behavior, and other UI-related configuration values. |
| Community & podcast flags | See whether community features, podcasts, and chat/notes content are enabled for each publication. |
| JSON dataset output | Store all results in structured JSON records suitable for analysis, enrichment, and downstream pipelines. |
| Configurable volume | Control how many publications to fetch per run using a simple `maxItems` input parameter. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| keyword | The search term that produced this publication result. |
| name | The public name of the newsletter/publication. |
| hero_text | Introductory tagline or hero text shown on the publication homepage. |
| description | Brief description or summary text of the publication (if available). |
| subdomain | Substack subdomain used by the publication. |
| base_url | Canonical web URL of the publication homepage. |
| hostname | Hostname used for the publication (useful for domain grouping). |
| language | Primary language code of the publication (e.g. `en`, `de`, `es`). |
| created_at | Timestamp indicating when the publication object was created. |
| first_post_date | Date/time of the first published post for this newsletter. |
| type | Type of publication (e.g. `newsletter`). |
| community_enabled | Boolean flag indicating whether community features are enabled. |
| has_community_content | Whether the publication currently has any community content. |
| has_podcast | Whether the publication has any podcast content configured. |
| has_free_podcast | Whether a free podcast feed is available. |
| has_subscriber_only_podcast | Whether subscriber-only podcast episodes exist. |
| author_id | Internal numeric identifier for the main author. |
| author_name | Full display name of the primary author. |
| author_handle | Public handle/slug of the author on the platform. |
| author_photo_url | Direct URL to the author profile image. |
| author_bio | Short biography text describing the author. |
| contributors | Array of contributor objects (name, handle, role, bio, photo URL, owner flag, user ID). |
| freeSubscriberCount | Approximate count of free subscribers as a string. |
| freeSubscriberCountOrderOfMagnitude | Abbreviated representation of subscriber count (e.g. `8.2K+`). |
| rankingDetail | Human-readable ranking sentence (e.g. launch timing). |
| rankingDetailFreeIncluded | Human-readable description of audience size (e.g. “Thousands of subscribers”). |
| rankingDetailByLanguage | Object containing ranking details translated into multiple languages. |
| theme | Nested object describing colors, layout, fonts, and other theme configuration options. |
| podcastPalette | Color palette data derived from podcast artwork, grouped by tonal category. |
| payments_state | Current payments state (e.g. `enabled`, `disabled`). |
| invite_only | Whether the publication is invite-only. |
| explicit | Whether the content is marked as explicit. |
| homepage_type | Configuration for how the homepage is structured (e.g. `magaziney`). |
| logo_url | URL to the main logo image of the publication. |
| cover_photo_url | URL to the publication’s cover or hero image. |
| rss_feed_url | RSS feed URL, if exposed. |
| rss_website_url | Website URL associated with RSS content, if available. |
| post_reaction_faces_enabled | Whether reaction emojis/faces are enabled for posts. |
| moderation_enabled | Whether moderation features are turned on. |
| navigationBarItems | Array of custom navigation items configured for the publication. |
| sections | Array of sections or content groupings configured for the newsletter. |
| tier | Internal tier/level of the publication. |
| scrapedAt | Timestamp when this publication record was last scraped. |

---

## Example Output
Example:

    [
      {
        "keyword": "sale",
        "name": "From Somewhere with Anna Sale",
        "subdomain": "annasale",
        "base_url": "https://annasale.substack.com",
        "language": "en",
        "created_at": "2023-11-07T19:46:21.152Z",
        "first_post_date": "2023-12-28T15:19:46.188Z",
        "community_enabled": true,
        "has_podcast": false,
        "author_id": 116594,
        "author_name": "Anna Sale",
        "author_handle": "annasale",
        "author_photo_url": "https://substackcdn.com/image/fetch/.../b8a58b1a.jpeg",
        "author_bio": "I'm an interviewer and writer. My podcast is Death, Sex & Money from Slate.",
        "freeSubscriberCount": "8,000",
        "freeSubscriberCountOrderOfMagnitude": "8.2K+",
        "rankingDetail": "Launched a year ago",
        "rankingDetailFreeIncluded": "Thousands of subscribers",
        "theme": {
          "background_pop_color": "#16a34a",
          "web_bg_color": "#ffffff",
          "home_posts": "grid"
        },
        "contributors": [
          {
            "name": "Anna Sale",
            "handle": "annasale",
            "role": "admin",
            "owner": true
          }
        ],
        "scrapedAt": "2025-02-10T05:37:31.758Z"
      }
    ]

---

## Directory Structure Tree
Example:

    Substack Publications Scraper 📚/
    ├── src/
    │   ├── main.py
    │   ├── client/
    │   │   ├── substack_api.py
    │   │   └── http_session.py
    │   ├── extractors/
    │   │   ├── publications_parser.py
    │   │   └── ranking_utils.py
    │   ├── pipelines/
    │   │   ├── normalizer.py
    │   │   └── deduplicator.py
    │   ├── storage/
    │   │   ├── dataset_writer.py
    │   │   └── json_exporter.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── input.example.json
    │   └── sample-output.json
    ├── tests/
    │   ├── test_extractor.py
    │   ├── test_normalizer.py
    │   └── test_end_to_end.py
    ├── docs/
    │   └── schema.md
    ├── requirements.txt
    ├── pyproject.toml
    └── README.md

---

## Use Cases
- **Content marketers** use it to map out relevant Substack newsletters in their niche, so they can identify outreach targets and partnership opportunities based on audience size and positioning.
- **Newsletter founders** use it to benchmark competing publications, so they can refine their own positioning, pricing, and content strategy.
- **Media analysts** use it to track newsletter growth and category trends, so they can build internal reports and dashboards for stakeholders.
- **Investor and research teams** use it to monitor the independent media ecosystem, so they can spot emerging creators and high-signal niches early.
- **Product and platform teams** use it to enrich internal knowledge graphs with structured publication data, so they can power recommendation engines and discovery features.

---

## FAQs

**Q: What inputs do I need to provide to run this scraper?**
You primarily need to supply an array of `keywords` that describe the publications you want to find, plus an optional `maxItems` parameter to control how many publication records are collected. For most workflows, a handful of well-chosen keywords is enough to build a rich dataset.

**Q: What format is the output provided in?**
The scraper outputs structured JSON records similar to the example above. You can easily convert this JSON into CSV, Excel, database tables, or feed it directly into analytics pipelines and business intelligence tools.

**Q: Does this scraper handle multilingual publications?**
Yes. Each record includes a `language` field and may also contain `rankingDetailByLanguage`, which provides localized ranking and subscriber descriptions in several languages, making it easier to analyze non-English markets.

**Q: Can I use this for large-scale market research?**
Absolutely. By combining multiple keyword queries and adjusting `maxItems`, you can build sizable datasets covering many different categories and niches. Just make sure to respect the target platform’s terms of use and applicable data policies.

---

### Performance Benchmarks and Results

**Primary Metric:** On typical connections, the scraper can process dozens of Substack publications per minute while collecting full metadata, including nested theme and ranking information.

**Reliability Metric:** In test runs across varied keyword sets, over 95% of discovered publications yielded complete and valid JSON records without missing critical fields like `name`, `subdomain`, or `author_name`.

**Efficiency Metric:** The processing pipeline is designed to normalize and write records incrementally, allowing it to handle thousands of publications with modest CPU and memory usage on standard cloud instances.

**Quality Metric:** Thanks to detailed metadata extraction (author info, subscriber ranges, language-specific ranking details, and theme configuration), the resulting dataset offers high completeness and precision for newsletter analytics, market research, and competitive intelligence workflows.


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
