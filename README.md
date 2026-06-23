[Keywords For Keywords](https://apify.com/opspilot.cc/keywords-for-keywords?fpr=data)

# Keywords For Keywords Generator

Discover related keyword suggestions from Google Ads.

## Features

- **Keyword Discovery** - Up to 20,000 suggestions
- **Search Volume** - Monthly search volumes
- **Competition Data** - CPC and competition index
- **Bid Estimates** - Top of page bid ranges
- **Historical Data** - Up to 4 years

## How It Works

1. Enter seed keywords (up to 20)
2. Get related keyword suggestions
3. See volumes, competition, and bid estimates

## Input

```
{
  "keywords": "coffee\ntea",
  "location": "United States",
  "sortBy": "search_volume"
}
```

| Field | Required | Description |
| --- | --- | --- |
| Keywords | Yes | Up to 20 keywords |
| Location | No | Default: worldwide |
| Language | No | Default: English |
| Sort By | No | relevance, search_volume, etc. |

## Output

```
{
  "keyword": "coffee shop",
  "searchVolume": 120000,
  "competitionIndex": 65,
  "lowTopOfPageBid": 1.50,
  "highTopOfPageBid": 4.20
}
```

Each result includes keyword with full metrics.

## How to Run

**On Apify:**

1. Go to the actor page
2. Fill in the input fields
3. Click "Start"

**Locally:**

```
npm install
APIFY_API_KEY=your_key node src/main.js
```

## Use Cases

- Keyword research
- SEO optimization
- Content planning
- PPC campaigns
- Market analysis

## Free Tier Limits

Free users are limited to **5 runs per day** (reset at midnight UTC).

When the limit is reached, you'll see:

```
⚠️ Free tier limit reached (5 runs/day). Please upgrade to continue.
Visit https://apify.com/pricing to upgrade your plan.
```

Upgrade to a paid Apify plan to get unlimited runs.

## Limitations & Notes

- Rate limit: 12 requests/minute
- Keywords converted to lowercase
- Some fields may be null

## License

MIT License - Free to use and modify.