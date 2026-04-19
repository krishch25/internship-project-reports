# WebScrapy — Moglix B2B Scraping Platform — Comprehensive Project Report

**Project Name:** WebScrapy — AI-Powered B2B E-Commerce Scraping Platform  
**Developer:** Krish Choudhary  
**Organization:** Ernst & Young — AI Incubator Division  
**Date:** April 2026  
**Status:** Development Paused (Core Complete, 1,181+ products scraped)  
**Source Location:** `/Users/krishchoudhary/Downloads/webscrapy-docs/webscrapy/`  
**Frontend Source:** `scrapy_ai_engine/frontend/`  
**Backend Source:** `scrapy_ai_engine/api/`, `scrapy_ai_engine/engine/`

---

## 1. Executive Summary

WebScrapy is a full-stack web scraping platform targeting **Moglix.com** — India's largest B2B industrial e-commerce marketplace. The system uses Playwright (headless Chromium) to scrape product data from Moglix's Angular SPA, automatically discovers sub-categories via API interception and HTML parsing, handles custom encoding (`&q;`, `&a;`), implements intelligent stop conditions to prevent infinite pagination loops, stores data in SQLite (WAL mode), and displays results in a real-time professional inventory dashboard built with React. The platform has scraped **1,181+ products** across House Wires, Multicore Cables, Pipe Benders, and other categories.

---

## 2. Problem Statement

### Domain: B2B E-Commerce Product Intelligence

| Challenge | Why It's Hard | Solution |
|-----------|--------------|---------|
| Moglix is Angular SPA | Traditional scrapers get empty HTML | **Playwright** headless browser |
| Custom encoding | `&q;` for quotes, `&a;` for ampersands | **Custom decoder** in scraper |
| Pagination infinite loop | Page 130+ returns page 1 data | **Zero-new-streak stop** (3 consecutive empty pages) |
| Anti-bot detection | `navigator.webdriver` flag | Set to `false` via Playwright script |
| Category discovery | Sub-categories hidden in API responses | **API interception** + HTML regex fallback |
| Concurrent DB access | Multiple scrapers writing simultaneously | **SQLite WAL mode** |

---

## 3. Technology Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| Scraper | Playwright (headless Chromium) | JavaScript rendering |
| Backend | FastAPI + Uvicorn | REST API |
| Frontend | React 18 + Vite 6 | Dashboard UI |
| Database | SQLite + aiosqlite (WAL mode) | Local storage |
| AI | EY GPT Incubator (Azure OpenAI) | Product analysis |
| Target Migration | Supabase PostgreSQL | Cloud DB (in progress) |

---

## 4. Scraping Engine — How It Works

### Phase 1: Category Discovery
```python
# Three-strategy approach:
# 1. API interception: Listen for XHR responses containing category JSON
# 2. HTML regex: Find categoryName/categoryLink patterns in rendered HTML  
# 3. taxonomyName: Extract from product data embedded in page
# If no sub-categories found → treat whole URL as one category
```

### Phase 2: Concurrent Scraping
```python
async def scrape_all_categories(categories, semaphore=asyncio.Semaphore(3)):
    tasks = [scrape_category(cat, semaphore) for cat in categories]
    await asyncio.gather(*tasks)

async def scrape_category(category_url, semaphore):
    async with semaphore:  # Max 3 parallel browsers
        page = 1
        zero_new_streak = 0
        while True:
            url = f"{category_url}?page={page}"
            products = await scrape_page(url)
            
            new_products = [p for p in products if not is_duplicate(p)]
            if len(new_products) == 0:
                zero_new_streak += 1
                if zero_new_streak >= 3:  # STOP: 3 empty pages in a row
                    break
            else:
                zero_new_streak = 0
                await store_products(new_products)  # Store immediately
            page += 1
```

### Phase 3: Product Extraction (regex-based)
```python
# Extract from Angular-rendered HTML:
product_names = re.findall(r'"productName"\s*:\s*"([^"]+)"', html)
sales_prices = re.findall(r'"salesPrice"\s*:\s*(\d+\.?\d*)', html)
mrps = re.findall(r'"mrp"\s*:\s*(\d+\.?\d*)', html)
brand_names = re.findall(r'"brandName"\s*:\s*"([^"]+)"', html)
taxonomy_names = re.findall(r'"taxonomyName"\s*:\s*"([^"]+)"', html)

# Decode Moglix custom encoding:
def decode_moglix(text):
    return text.replace("&q;", '"').replace("&a;", "&").replace("&lt;", "<")
```

### Anti-Bot Evasion
```python
# Before loading any page:
await page.add_init_script("""
    Object.defineProperty(navigator, 'webdriver', { get: () => false });
""")
# Block unnecessary resources for speed:
await page.route("**/*.{png,jpg,jpeg,gif,svg,woff,woff2,ttf}", lambda route: route.abort())
```

---

## 5. Database Schema (11 Tables)

```sql
-- Core tables
CREATE TABLE websites (id, name, base_url, status, created_at);
CREATE TABLE scrape_jobs (id, website_id, target_url, status, products_found, started_at, completed_at);
CREATE TABLE categories (id, website_id, name, url, parent_id, level, product_count);
CREATE TABLE products (id, website_id, job_id, category_id, source_id, name, brand,
    sales_price, mrp, discount_percent, rating, rating_count,
    taxonomy_name, source_url, scraped_at);

-- Extended tables
CREATE TABLE product_images (id, product_id, url, position);
CREATE TABLE product_specs (id, product_id, key, value);
CREATE TABLE product_history (id, product_id, price, mrp, scraped_at);  -- Price tracking
CREATE TABLE product_reviews (id, product_id, author, rating, text, date);
CREATE TABLE extraction_rules (id, website_id, field, selector, type);
CREATE TABLE validation_logs (id, job_id, check_type, status, details);
CREATE TABLE raw_pages (id, job_id, url, html, scraped_at);
```

---

## 6. Frontend Dashboard Features

- **Dark header** with live stats (product count, active jobs)
- **Horizontal job cards** with status badges + Pause/Stop/Resume controls
- **Live scraping progress** banner with animated progress bar
- **Sidebar filters:** search, product type chips, brand chips, expandable category tree
- **Active filter tags** with individual ×clear and "Clear all"
- **Stats cards:** Total Products, Avg Price, Brands, Categories
- **Data table** with ratings, prices, discounts, category paths
- **Smart pagination** (First/Prev/1...5/Next/Last)

---

## 7. Scraping Results

| Category | Products | Brands |
|----------|:--------:|:------:|
| House Wires | 487 | Havells, Polycab, Finolex |
| Multicore Cables | 181 | Various |
| Pipe Benders | 157 | Various |
| Submersible Cables | 134 | Various |
| Coaxial Cables | 59 | Various |
| CCTV Cables | 59 | Various |
| **Total in DB** | **1,181** | |

---

## 8. Effects

| Metric | Manual | WebScrapy |
|--------|:------:|:---------:|
| Products/hour | 20-30 | **500+** |
| Category discovery | Manual browsing | **Automatic** |
| Price tracking | Not feasible | **Built-in** history tables |
| Live monitoring | None | **4-second polling** dashboard |

---

*Report prepared for the EY AI Incubator Internship — April 2026*
