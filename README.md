# Shopify blog study 2026

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24919384.svg)](https://doi.org/10.5281/zenodo.24919384)

![136 Shopify store blogs, checked one by one](chart.png)

In early December 2026 I checked the blogs of 136 Shopify stores. Mostly I wanted to know one thing: when a store writes a post and links to a product, does that product still exist a few months later?

Often it doesn't. In 43% of the blogs, the 10 newest posts had at least one link to a product that was deleted (404) or sold out.

This repo has the per-store data behind that number, with store names removed. The write-up with tables and charts is here: **[Shopify blog study: 43% of stores link to dead or sold-out products](https://www.vibrantmedia.com/blog/shopify-blog-study/)**

## What's in the numbers

- 52 of 120 stores with a readable blog linked to a 404 or sold-out product in their 10 newest posts. If you only count stores that link to products at all, it's 52 of 83.
- 38% of stores have no blog or haven't posted in 6+ months.
- Only 40% of blog posts (1,665 of 4,149) link to any product.
- Zero stores were missing a sitemap or blocking Google. Shopify handles the technical basics fine, the blog is where things rot.

## Files

```
data/shopify_blog_study_2026.csv   one row per store, 136 rows
COLUMNS.md                          what every column means
chart.png                           the summary chart
```

Quick start:

```python
import pandas as pd
df = pd.read_csv("data/shopify_blog_study_2026.csv")
checked = df[df.newest_posts_checked > 0]
bad = checked[(checked.links_404 > 0) | (checked.links_sold_out > 0)]
print(len(bad), "of", len(checked))   # 52 of 120
```

## How it was collected

Only public stuff: robots.txt, sitemaps, the blog's Atom feed, `/products.json` and the pages themselves. Every store was confirmed as Shopify through `/products.json`. For the link check I took the 10 newest posts per store, pulled every link to the store's own `/products/` pages and requested each product. "Sold out" means Shopify's `available` flag was false at that moment.

Everything is one snapshot from 3 December 2026.

## Things to keep in mind

- It's not a random sample. These are indie and DTC brands I already knew about, mostly US and English-language. They're probably better run than an average Shopify store.
- It was holiday season, so some sold-out products will come back. The 404s won't.
- Stores that block bots dropped out (33 of 169 candidates were rejected).
- 6 big stores hit my request limit, so not every link was checked there (`link_check_capped = yes`).
- Product page checks are based on a small sample of pages per store, so treat them as "found at least once", not a rate.

Store names are left out on purpose. The point is the pattern, not calling anyone out.

## Using it

Data is CC BY 4.0. Use it however you like, just link back to the [study page](https://www.vibrantmedia.com/blog/shopify-blog-study/) as the source ("Shopify blog study, Vibrant Media, December 2026").

For a paper or a report, you can cite the archived copy on Zenodo instead: https://doi.org/10.5281/zenodo.24919384 (this DOI always points to the latest version).

If you spot something off in the data or want to ask about the method: hello@vibrantmedia.com

Juri
