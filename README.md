# Traveloka Reviews: Python & JavaScript examples

Download hotel and activity reviews from Traveloka as JSON, CSV or Excel, with original and translated text and business replies.

These examples use the [Traveloka Reviews Scraper](https://apify.com/knagymate/traveloka-reviews-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by Traveloka.

## What you get

- Hotels and activities with the same output fields
- Score and maximum score, review date and text
- Original text next to the translated one, with the translation status
- Travel purpose of hotel guests
- The business reply and its date, when there is one
- Overall rating, number of reviews and category scores of the hotel or activity (`aggregate_ratings`)
- Filters for language, rating band, travel purpose and photos or videos

All fields are described in [FIELDS.md](FIELDS.md). [sample/sample.csv](sample/sample.csv) has 60 real rows. Reviewer, host and review identifiers, links and reply texts are removed, dates are cut to the day and long texts are shortened.

## Who it is for

- **Reputation management:** follow new guest reviews of your own hotels and react to complaints quickly
- **Revenue management:** read scores next to your prices and see where guests feel they got poor value
- **Academic NLP and sentiment research:** collect review text with ratings and dates as labels
- **Competitor monitoring:** compare what guests praise and criticise at nearby hotels

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "urls": [
        {
            "url": "https://www.traveloka.com/en-en/hotel/indonesia/the-apurva-kempinski-bali-3000020019601"
        }
    ],
    "max_review_per_page": 50
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/traveloka-reviews-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("reviewTimestamp"), item.get("reviewScore"), item.get("reviewContentText"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  urls: [
    {
      url: "https://www.traveloka.com/en-en/hotel/indonesia/the-apurva-kempinski-bali-3000020019601"
    }
  ],
  max_review_per_page: 50
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/traveloka-reviews-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.reviewTimestamp, item.reviewScore, item.reviewContentText);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## What it costs

You pay per result plus a small start fee. ~1,000 reviews ≈ $5.00 on the Free plan.

| Results | Free plan | Gold plan and above, about |
|---|---|---|
| 50 reviews | $0.25 | $0.10 |
| 1,000 reviews | $5.00 | $2.00 |
| 10,000 reviews | $50.00 | $20.00 |

Prices as of December 2026; the [Store page](https://apify.com/knagymate/traveloka-reviews-scraper) always shows the current ones. The examples stop at 50 reviews, and the quick start scripts also set a $0.50 limit per run.

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Monitor new reviews | Newest reviews since a date. Move `cutoff_date` forward on every scheduled run. | [monitor-new-reviews.json](examples/monitor-new-reviews.json) | [Run it](https://apify.com/knagymate/traveloka-reviews-scraper) |
| Find complaints | Lowest scores first. | [find-complaints.json](examples/find-complaints.json) | [Run it](https://apify.com/knagymate/traveloka-reviews-scraper) |
| Build an Indonesian review sample | Reviews originally written in Indonesian. The source text is in `reviewOriginalText`. | [indonesian-nlp-sample.json](examples/indonesian-nlp-sample.json) | [Run it](https://apify.com/knagymate/traveloka-reviews-scraper) |
| Compare attractions | Two theme parks in one run, with their overall ratings. | [attraction-reviews.json](examples/attraction-reviews.json) | [Run it](https://apify.com/knagymate/traveloka-reviews-scraper) |
| Focus on one guest type | Hotel reviews by families. | [family-guests.json](examples/family-guests.json) | [Run it](https://apify.com/knagymate/traveloka-reviews-scraper) |

## FAQ

**What are the limits?** Add as many hotel or activity URLs as you need. `max_review_per_page` applies to each URL and is 100 by default.

**Which languages are covered?** All of them by default. `language` narrows the run to one of 8 languages.

**Why do I get only reviews with text?** That is the default. Set `review_type` to `ALL` to include ratings without text.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of Traveloka and with the privacy laws that apply to you, especially if you store fields marked as personal in FIELDS.md.

## Part of the Hotel Review Suite

The same author maintains review Actors for other hotel sites. Each one keeps the field names of its own site, so map the fields you need before you merge the results.

- [Agoda Reviews Scraper](https://apify.com/knagymate/fast-agoda-reviews-scraper): guest reviews of Agoda hotels and apartments, with ratings, room type, length of stay and reviewer country.
- [Trip.com & Ctrip Reviews Scraper](https://apify.com/knagymate/trip-com-reviews-scraper): hotel reviews from Trip.com and Ctrip (携程), with original and translated text and sub-ratings.
- [Despegar Reviews Scraper](https://apify.com/knagymate/despegar-reviews-scraper): hotel reviews from Despegar and Decolar in Latin America, with separate positive and negative comments.
- [Hostelworld Reviews Scraper](https://apify.com/knagymate/hostelworld-reviews-scraper): hostel reviews from Hostelworld, with reviewer country, age range, trip type and category ratings.
- [HRS Reviews Scraper](https://apify.com/knagymate/hrs-reviews-scraper): hotel reviews from HRS, with separate positive and negative comments and category ratings.
- [TripAdvisor Reviews Scraper](https://apify.com/knagymate/tripadvisor-reviews-scraper): hotel, restaurant and attraction reviews from TripAdvisor, with exact timestamps and owner replies.
- [Zoover Reviews Scraper](https://apify.com/knagymate/zoover-reviews-scraper): hotel reviews and scores from Zoover.nl, with travel dates and hotel replies.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
