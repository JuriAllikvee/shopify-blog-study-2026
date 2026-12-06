# Columns

One row per store. Empty cell = not measured for that store (usually: no blog, or the feed couldn't be read).

| column | meaning |
|---|---|
| `store_id` | random id, S001 to S136. Order is shuffled |
| `niche` | coffee-tea, food, skincare, pets, apparel, outdoor, kids, home-decor, jewelry, fitness, crafts, beverage, stationery, bikes |
| `catalog_size` | number of products: 10-100, 101-500, 501-999, 1000+ |
| `has_blog` | yes if the store has at least one blog post |
| `days_since_last_post` | days between the newest post's publish date and 3 Dec 2026 |
| `posts_last_6m` | posts published in the 6 months before 3 Dec 2026 |
| `posts_last_6m_at_least` | yes if the feed was cut off, so the real number is higher |
| `feed_posts_read` | posts read from the blog feeds (up to 30 per blog, two biggest blogs) |
| `feed_posts_linking_products` | of those, posts that link to at least one `/products/` page of the store |
| `newest_posts_checked` | how many of the newest posts went into the link check (max 10) |
| `product_links` | links to `/products/` pages found in those posts (repeats included) |
| `products_checked` | distinct products actually requested |
| `links_404` | products that returned 404 |
| `links_sold_out` | products that exist but are sold out (`available: false`) |
| `links_redirect_away` | product URLs that now redirect to the home page or a collection |
| `links_redirect_other_product` | product URLs that redirect to a different live product |
| `link_check_capped` | yes if the store hit the request limit and not every product was checked |
| `products_sampled` | newest products read from the catalog (max 20) |
| `short_descriptions` | of those, products with a description under 200 characters |
| `duplicate_descriptions` | of those, products sharing the same description text with another product |
| `pages_read` | pages fetched for the page checks (home page, product pages, a few others) |
| `pages_missing_h1` | pages without an H1 |
| `pages_missing_meta_description` | pages without a meta description |
| `images_without_alt` | product images without alt text. Only filled when 30% or more of the images on the product pages read had no alt, otherwise 0 |
| `blog_post_missing_meta_description` | yes if a recent blog post had no meta description |
| `has_sitemap` | sitemap.xml found |
| `blocks_google` | robots.txt blocks Googlebot from the whole site |
| `noindex_home` | home page has a noindex tag |
