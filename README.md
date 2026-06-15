[E Commerce Price Extractor](https://apify.com/smacient/e-commerce-price-extractor?fpr=data)

# Smart Price Extractor

Extract product prices, stock status, and details from any e-commerce website - fast and accurate.

---

## What It Does

Paste product URLs, get structured pricing data. Works with virtually any online store including Amazon, Flipkart, Shopify stores, WooCommerce sites, and thousands more.

**Output for each product:**

- Product name
- Selling price (current price)
- Listing price (original/MRP)
- Discount percentage
- Stock availability
- Rating
- Currency

---

## How to Use

### Step 1: Add Your URLs

Paste up to **20 product URLs** per run. Each URL should be a direct link to a product page.

```
{
  "urls": [
    "https://www.amazon.in/dp/B0EXAMPLE1",
    "https://www.flipkart.com/product-name/p/item123",
    "https://yourstore.com/products/item-name"
  ]
}
```

### Step 2: Run

Click **Start** and wait for the extraction to complete. Most products are extracted in under 10 seconds each.

### Step 3: Get Results

Download your results as JSON or CSV. Each product includes all available pricing details.

---

## Input Options

| Field | Description | Default |
| --- | --- | --- |
| `urls` | List of product page URLs (required) | — |
| `maxConcurrency` | How many URLs to process simultaneously (1-5) | 3 |
| `maxTotalChargeUsd` | Budget limit to stop processing | No limit |

---

## Output Format

```
{
  "url": "https://example.com/product/blue-shirt",
  "product_name": "Classic Blue Cotton Shirt",
  "selling_price": 1299,
  "listing_price": 1999,
  "discount_percentage": 35,
  "rating": "4.2/5",
  "currency": "INR",
  "in_stock": true,
  "extracted_at": "2025-01-22T10:30:00.000Z"
}
```

**Notes:**

- Prices are numbers without currency symbols
- `in_stock` is `true`, `false`, or `null` (when unclear)
- Failed extractions include an `error` field explaining what went wrong

---

## Pricing

| Event | Cost | When |
| --- | --- | --- |
| Successful extraction | $0.04 | Product data extracted |
| Partial extraction | $0.01 | Page loaded but no product found |

**Budget Control:** Set `maxTotalChargeUsd` to automatically stop when your budget is reached.

---

## Supported Stores

Works with most e-commerce platforms:

- **Marketplaces:** Amazon, Flipkart, eBay, Walmart
- **Platforms:** Shopify, WooCommerce, BigCommerce, Magento
- **Brand stores:** Nike, Apple, Samsung, and thousands of D2C brands
- **Regional stores:** Works globally with automatic currency detection

---

## Tips for Best Results

1. **Use direct product URLs** - not search results or category pages
2. **Check the URL loads** - if you can't see the product in a browser, the extractor can't either
3. **One product per URL** - bundle/variant pages may return the default variant's price

---

## Limitations

- Maximum 20 URLs per run
- Some heavily protected sites may occasionally block requests
- Prices are extracted as displayed (may include/exclude taxes based on the site)

---

## Need Help?

If extraction fails for a specific URL:

1. Verify the URL opens correctly in your browser
2. Ensure it's a product page (not a category or search page)
3. Try running again - occasional blocks are usually temporary

---

## Example Use Cases

- **Price monitoring** - Track competitor prices daily
- **Catalog building** - Extract product details for your database
- **Market research** - Compare pricing across retailers
- **Dropshipping** - Monitor supplier prices automatically

---

Built for reliability. No complex setup required.