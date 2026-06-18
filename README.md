[Amazon Bestsellers Scraper](https://apify.com/amazon-scraper/amazon-bestsellers-scraper?fpr=data)

## ⭐️ What is Amazon Best Sellers Scraper?

This Amazon Best Sellers Scraper allows you to scrape the 100 top-selling items on Amazon. It extracts data from Amazon Best Sellers pages in structured formats such as JSON, XML, CSV, or Excel. With this Amazon API, you will be able to:

- extract data from different domains: US, GB, DE, FR, ES, IN, JP, AU and IT.
- scrape Amazon Best Seller categories and subcategories.
- extract all Amazon Best Seller product details: asin, name, price, URL, category, parent categories, and thumbnail image.
- besides Amazon Best Seller categories, you can now also scrape the following Amazon categories with this scraper: Most Wished, Movers and Shakers, New Releases, and Gift Ideas. For examples of URLs that be scraped, head over to the [Input section](https://apify.com/amazon-scraper/amazon-bestsellers-scraper#input-parameters).

## Supported locales

- United States (US): `www.amazon.com`
- Australia (AU): `www.amazon.com.au`
- Canada (CA): `www.amazon.ca`
- France (FR): `www.amazon.fr`
- Germany (DE): `www.amazon.de`
- India (IN): `www.amazon.in`
- Italy (IT): `www.amazon.it`
- Japan (JP): `www.amazon.co.jp`
- Spain (ES): `www.amazon.es`
- United Kingdom (GB): `www.amazon.co.uk`

## Supported roots & URL patterns

Supported “root” list pages (slugs):

- `bestsellers`
- `new-releases`
- `most-wished-for`
- `most-gifted`
- `movers-and-shakers`

Supported URL shapes:

- Modern `/gp/<rootSlug>` pages:

- `https://www.amazon.com/gp/bestsellers`
- `https://www.amazon.com/gp/new-releases/digital-text/ref=...`
- Legacy `/zgbs/` pages (US common when users copy from browser):

- `https://www.amazon.com/Best-Sellers/zgbs/ref=...`
- `https://www.amazon.com/Best-Sellers-Clothing-Shoes-Jewelry/zgbs/fashion/ref=...`

## Input

Configure the actor run via Apify input:

- `urls` (string[], required): Amazon category URLs to start from.

- Recommended: provide an array of URLs.
- Backward-compatible: a newline-separated string is still accepted.
- `subcategoryLevel` (number): How many child levels to discover (minimum 0).

### Example input

```
{
  "urls": [
    "https://www.amazon.com/gp/bestsellers",
    "https://www.amazon.co.jp/gp/bestsellers",
    "https://www.amazon.es/gp/bestsellers",
    "https://www.amazon.it/gp/bestsellers",
    "https://www.amazon.fr/gp/bestsellers",
    "https://www.amazon.de/gp/bestsellers",
    "https://www.amazon.ca/gp/bestsellers",
    "https://www.amazon.com.au/gp/bestsellers",
    "https://www.amazon.in/gp/bestsellers"
  ],
  "subcategoryLevel": 2
}
```

## Related Amazon Scrapers

- [Amazon Search Terms Scraper](https://apify.com/amazon-scraper/amazon-search-terms-scraper)
- [Amazon Product Offers Scraper](https://apify.com/amazon-scraper/amazon-product-offers-scraper)
- [Amazon Bestsellers Categories Scraper](https://apify.com/amazon-scraper/amazon-bestsellers-categories-scraper)

## Output example

![Output example](https://images.apifyusercontent.com/QCPBS_C4r2d9gytrWmzmQkehWaQhLS4RFHe1z_1oQoI/w:1800/cb:1/aHR0cHM6Ly9pLmltZ3VyLmNvbS9FYWpHdGp2LnBuZw.webp)

```
[{
    "position": 1,
    "asin": "B09L45VFCN",
    "title": "Ring Chime",
    "link": "https://www.amazon.com/Ring-Chime/dp/B09L45VFCN/ref=zg_bs_g_370783011_d_sccl_1/136-3566984-1089821?psc=1",
    "image": "https://images-na.ssl-images-amazon.com/images/I/61OIHg12JiL._AC_UL300_SR300,200_.jpg",
    "price": "$31.49",
    "stars": 4.6,
    "reviewsCount": 42652,
    "category": "Best Sellers in Amazon Device Accessories",
    "categoryUrl": "https://www.amazon.com/Best-Sellers-Amazon-Devices-Accessories-Amazon-Device-Accessories/zgbs/amazon-devices/370783011/ref=zg_bs_nav_amazon-devices_1",
    "parents": [
        {
            "position": 1,
            "name": "Amazon Devices & Accessories",
            "link": "https://www.amazon.com/Best-Sellers-Amazon-Devices-Accessories/zgbs/amazon-devices/ref=zg_bs_unv_amazon-devices_1_370783011_1"
        }
    ],
    "currency": "USD",
    "status": 200
},
{
    "position": 2,
    "asin": "B076JKHDQT",
    "title": "Ring Rechargeable Quick Release Battery Pack",
    "link": "https://www.amazon.com/Ring-Rechargeable-Battery-Pack/dp/B076JKHDQT/ref=zg_bs_g_370783011_d_sccl_2/136-3566984-1089821?psc=1",
    "image": "https://images-na.ssl-images-amazon.com/images/I/51kpytThp1L._AC_UL300_SR300,200_.jpg",
    "price": "$31.49",
    "stars": 4.7,
    "reviewsCount": 121552,
    "category": "Best Sellers in Amazon Device Accessories",
    "categoryUrl": "https://www.amazon.com/Best-Sellers-Amazon-Devices-Accessories-Amazon-Device-Accessories/zgbs/amazon-devices/370783011/ref=zg_bs_nav_amazon-devices_1",
    "parents": [
        {
            "position": 1,
            "name": "Amazon Devices & Accessories",
            "link": "https://www.amazon.com/Best-Sellers-Amazon-Devices-Accessories/zgbs/amazon-devices/ref=zg_bs_unv_amazon-devices_1_370783011_1"
        }
    ],
    "currency": "USD",
    "status": 200
}]
```

```
[{
    "position": 1,
    "asin": "B0D7J2FTBS",
    "title": "MAM Sauger 0 im Doppelpack, Flaschensauger Größe 0 (Durchflussrate langsam) speziell für Neugeborene ab der Geburt, besonders zarter Trinksauger passend für alle MAM Flaschen",
    "link": "https://www.amazon.de/MAM-Flaschensauger-Durchflussrate-Neugeborene-Trinksauger/dp/B07RCH59ML/ref=zg_bsms_g_baby_d_sccl_1/257-3303951-5874563?psc=1",
    "image": "https://images-eu.ssl-images-amazon.com/images/I/710n5gspwYL._AC_UL300_SR300,200_.jpg",
    "price": "5,95 €",
    "stars": 4,
    "reviewsCount": 16512,
    "category": "Aufsteiger des Tages in Baby",
    "categoryUrl": "https://www.amazon.de/gp/movers-and-shakers/baby/ref=zg_bsms_nav_baby_0_garden",
    "parents": [],
    "currency": "EUR",
    "status": 200
},
{
    "position": 2,
    "asin": "B0DBZ9G6J8",
    "title": "NUK Soft & Easy elektrische Doppel-Milchpumpe | Brustaufsätze aus 100 % Silikon | Klein, leicht und leise | Akku für unterwegs | Brustaufsätze 24 mm & 27 mm | 2x Perfect Match Babyflaschen",
    "link": "https://www.amazon.de/NUK-elektrische-Doppel-Milchpumpe-Brustaufs%C3%A4tze-Babyflaschen/dp/B0CLS755B4/ref=zg_bsms_g_baby_d_sccl_2/257-3303951-5874563?psc=1",
    "image": "https://images-eu.ssl-images-amazon.com/images/I/71XtFkFL95L._AC_UL300_SR300,200_.jpg",
    "price": "44,90 €",
    "price2": "159,19 €",
    "stars": 4,
    "reviewsCount": 5484,
    "category": "Aufsteiger des Tages in Baby",
    "categoryUrl": "https://www.amazon.de/gp/movers-and-shakers/baby/ref=zg_bsms_nav_baby_0_garden",
    "parents": [],
    "currency": "EUR",
    "status": 200
}]
```