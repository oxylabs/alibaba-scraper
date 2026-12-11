# Alibaba Scraper API

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=alibaba-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=alibaba-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=alibaba-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=alibaba-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Oxylabs’ [Alibaba Scraper](https://oxylabs.io/products/web-api/scrape/ecommerce/alibaba?utm_source=github&utm_medium=referral&utm_content=alibaba-scraper&groupid=877) is a dedicated endpoint for collecting public Alibaba data, so you do not have to build and maintain the fetching layer yourself. New projects reach it through [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=alibaba-scraper&groupid=877); this guide explains how the Alibaba Scraper works and provides code examples you can run.

- [What is the Alibaba Scraper?](#what-is-the-alibaba-scraper)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is the Alibaba Scraper?

Alibaba.com is a B2B wholesale marketplace, and that changes what a "price" is. A listing does not
carry one number: it carries a minimum order quantity and a tiered price that falls as the quantity
rises, often alongside a negotiable range rather than a fixed figure. Collecting only the headline
price throws away the part that matters.

The supplier is as much of the record as the product. Listings carry company details, years
trading, response rate and trade assurance status, and buyers weigh those as heavily as the unit
cost. Pages are localised by currency and language, and much of the listing loads client-side, so
request a rendered page and keep the quantity tiers together with the price.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=alibaba-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=alibaba-scraper&groupid=877) instead.

## How it works

You can get Alibaba results by providing your own URLs to our service. We can return the HTML for any page you like.

### Python code example

The example below illustrates how you can get HTML of Alibaba page.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
    'source': 'universal',
    'url': 'https://www.alibaba.com/trade/search?spm=a2700.galleryofferlist.pagemodule_fy23_pc_search_bar.keydown__enter&tab=all&searchtext=phone'
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('user', 'pass1'),
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with the result.
pprint(response.json())
```
Find code examples for other programming languages [**here**](https://github.com/oxylabs/alibaba-scraper/tree/main/code%20examples)

### Output Example
```json
{
  "results": [
    {
      "content": " ... </html>",
      "created_at": "2025-01-10 09:36:34",
      "updated_at": "2025-01-10 09:37:07",
      "page": 1,
      "url": "https://www.alibaba.com/trade/search?spm=a2700.galleryofferlist.pagemodule_fy23_pc_search_bar.keydown__enter&tab=all&searchtext=phone",
      "job_id": "7150782465571876865",
      "status_code": 613
    }
  ]
}
```
With our Alibaba Scraper, you can seamlessly pull public data from any Alibaba web page. Gather essential clothing information, such as fabric, styles, price, and customer reviews, to understand the fashion industry trends and outpace your competitors. If you encounter any issues, reach out to our support team through live chat or email us at support@oxylabs.io.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Wholesale price benchmarking | Unit costs at a given order quantity across suppliers for the same product |
| Supplier research | Company profiles, trade assurance status and response metrics for shortlisting |
| MOQ analysis | How minimum order quantities and price breaks differ across a product category |
| Sourcing cost models | Tiered pricing to feed landed-cost calculations at the volumes you actually buy |
| Category discovery | Which products and suppliers surface for a search term, and how that set shifts |
| Shipping and lead time inputs | Stated dispatch times and shipping options, which often matter more than unit price |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=alibaba-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Why does one listing show several prices?

Alibaba prices by quantity band — a lower unit cost for larger orders — and many listings also show a negotiable range. Capture the whole tier table with its quantity thresholds; a single number is not meaningful on its own.

### What is MOQ and why does it matter?

The minimum order quantity is the smallest order a supplier accepts. Two listings with the same unit price are not comparable if one starts at 10 units and the other at 10,000, so collect MOQ alongside the price.

### Can I collect supplier details?

Yes. Company name, location, years on the platform, response rate and trade assurance status are all on the public listing and are usually worth keeping with the product record.

### Does it render JavaScript?

Yes. Listing details and price tiers load client-side, so request a rendered page. The example below handles that through the Universal source.

### Is scraping Alibaba legal?

Collecting publicly available information is generally permitted, but it depends on your jurisdiction, the data and your use of it. Review the site's terms and take your own legal advice.

## Learn more

- [Alibaba Scraper API](https://oxylabs.io/products/web-api/scrape/ecommerce/alibaba?utm_source=github&utm_medium=referral&utm_content=alibaba-scraper&groupid=877) — the product page for this target
- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=alibaba-scraper&groupid=877) — parameters, sources and response formats
- [E-commerce scraping targets](https://oxylabs.io/products/web-api/scrape/ecommerce?utm_source=github&utm_medium=referral&utm_content=alibaba-scraper&groupid=877) — other marketplaces and retailers
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=alibaba-scraper&groupid=877) — usage, credentials and live chat

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=alibaba-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
