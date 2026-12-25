# MagedIn Enhanced Catalog for Magento 2

Sales text for the product page. It is based on version 1.0.1: its code, documentation and tests. Prices, support terms and license terms are not here: they are defined on the website.

## Name and promise

- Name on the sales page: **MagedIn Enhanced Catalog for Magento 2**
- SKU: `MGD-M2XP-PRD-ENHANCEDCATALOG` (suggested)
- Module name: `MagedIn_EnhancedCatalog`
- Composer package: `magedin/module-enhanced-catalog`
- Promise: **Choose if your product lists start in ascending or descending order.**

## The problem and who has it

Magento lets you choose the field that sorts the products, but not the direction. The list by price always starts with the cheapest product, even when you want to show the best ones first.

- Stores that want the most expensive products first.
- Stores that sort by a date or a number, where the highest value matters most.

## Features and benefits

- Default direction of the product lists: ascending or descending.
- A different choice for each website and store view.
- The customer can still change the direction.
- The search results keep the most relevant products first.

## How it works

1. Choose the direction in the settings.
2. Clean the cache.
3. The category pages start in that direction.

## Settings and defaults

Stores > Configuration > Catalog > Catalog > Storefront.

| Setting | Default | What it does |
| --- | --- | --- |
| Product Listing Sort Direction | Ascending | First direction of the product lists |

## What people see

**Customer:** The products in the order that you chose. The buttons do not change.

**Admin:** One more field in Magento's own catalog settings.

## Luma and Hyvä

Works in both, with no extra module.

## Requirements and tested versions

- Magento 2.4 and PHP 7.4 or newer.

Tested: Magento Open Source 2.4.9 and 2.4.8-p5 with PHP 8.4, and 2.4.7-p10 with PHP 8.3.

Not tested: 2.4.6 and older, PHP 7.4, Adobe Commerce, a second website.

## Installation and update

```
composer require magedin/module-enhanced-catalog
bin/magento module:enable MagedIn_EnhancedCatalog
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento cache:clean
```

In production mode, also run `bin/magento setup:static-content:deploy` before cleaning the cache.

**Before an update:** From 1.0.0, a direction saved for a website or a store view starts to apply. Check them before the update.

## Limits

- It is one setting. It does not add new fields to sort by.
- The direction is the same for every category of the store view.

## Questions and answers

**Magento 2.4.9 has "Product Listing Sort by Order". Is it the same?** No. That one only decides the order of products that are tied, such as two with the same price.

**Does it change the search results?** No. They keep the most relevant first.

## SEO

- Title: Default Sort Direction for Magento 2 | MagedIn
- Description: Choose ascending or descending as the default order of the Magento 2 product lists, by website and store view. For Luma and Hyvä.
- Short description: Choose if the category pages start in ascending or descending order, for each store view. For Luma and Hyvä.

## What changed in 1.0.1

- Fixed: the search results no longer start with the least relevant products.
- Fixed: the value of a website or store view is now used.
- The options are now called Ascending and Descending.
