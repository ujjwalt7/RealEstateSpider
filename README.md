# RealEstateSpider 🕷️ – My Scrapy Learning Project

I built this project from the ground up to really dive deep and learn Scrapy.

The core goal was to create a powerful web spider capable of automatically downloading real estate information, including text data and images. It was a great challenge figuring out how to handle the recursion—I made sure the spider digs all the way into the end page to pull out every useful detail from individual listings.

### Why Scrapy? (And Why It's Fast!)

I specifically chose Scrapy because I wanted to understand asynchronous programming in a real-world application. I was seriously impressed with the results.

This spider is incredibly fast! Based on my personal tests, the async nature of Scrapy made it about **10 times faster** than if I had tried to build the same scraper using just the standard `requests` library. Learning asynchronous methods has been a huge win.

---

### Quick Start (If you want to run my code!)

This spider is set up for non-commercial and educational use only, as I designed it strictly for learning purposes.

#### Prerequisites

Make sure you have Python installed, then grab Scrapy:

```bash
pip install Scrapy
```

#### Running the Spider

1. Clone this repository and navigate into the main directory.
2. Run the spider using the standard Scrapy command line tool. You can output the results to a file (like JSON or CSV):

```bash
scrapy crawl real_estate_spider -o output.json
```

That’s it! It should start crawling and saving the data right away.