# MagedIn_EnhancedCatalog Extension for Magento 2

This extension enhances the catalog feature in Magento 2.

[![Magento 2 Coding Standard](https://github.com/magedin/magento2-module-enhanced-catalog/actions/workflows/coding-standard.yml/badge.svg)](https://github.com/magedin/magento2-module-enhanced-catalog/actions/workflows/coding-standard.yml)

## Features

- Choose the default sort direction, ascending or descending, of the product listing pages.
- Set it for each website and store view.
- The shopper can still change the direction, as usual.
- Search results keep the most relevant products first.
- Works with Luma and Hyvä, with no extra module.

## Requirements

- Magento 2.4, or 2.3.7
- PHP 7.4 or later

## Installation

```bash
composer require magedin/module-enhanced-catalog
php bin/magento module:enable MagedIn_EnhancedCatalog
php bin/magento setup:upgrade
php bin/magento setup:di:compile
```

In production mode, also run `bin/magento setup:static-content:deploy`.

### Manual installation

Copy the files to `app/code/MagedIn/EnhancedCatalog` and run the same `bin/magento` commands.

## Configuration

Go to `STORES > Settings > Configuration > CATALOG > Catalog > Storefront` and set
`Product Listing Sort Direction`.

![The field in the configuration page](https://github.com/magedin/magento2-module-enhanced-catalog/blob/master/.github/assets/images/config-field.png?raw=true)

What each option does depends on how the products are sorted, which is Magento's own setting
`Product Listing Sort by`:

| Sorted by | Ascending | Descending |
|---|---|---|
| Position | The order set in the category | The reverse of that order |
| Product Name | A to Z | Z to A |
| Price | Cheapest first | Most expensive first |

## Usage

The direction applies to category pages and to the advanced search results, until the shopper chooses
another one. The search results page keeps its own direction, because its products are sorted by relevance.

Magento 2.4.9 has a similar field, `Product Listing Sort by Order`. It does not change the direction of the
listing: it only decides the order of products that are tied, such as two products with the same price.

## Technical implementation

- `Plugin\Block\Product\ProductList\ToolbarPlugin` listens to the toolbar of the product listing.
- `Service\DefaultDirectionApplier` gives the toolbar the configured direction, unless one was already chosen.
- `Model\Config` reads `catalog/frontend/default_sort_order` in the current store view.

## Customization

To use another direction in one listing, set the `default_direction` argument of its product list block in a
layout file. It takes precedence over the configuration:

```xml
<referenceBlock name="category.products.list">
    <arguments>
        <argument name="default_direction" xsi:type="string">desc</argument>
    </arguments>
</referenceBlock>
```

## Troubleshooting

- **The new direction does not appear in the store.** Refresh the Configuration and Page Cache in
  `SYSTEM > Tools > Cache Management`.
- **The order does not change when sorting by position.** The products have the same position in the category.
  Set the positions in the category page, or sort by another attribute.

## Support

Write to support@magedin.com.

## Changelog

See [CHANGELOG.md](https://github.com/magedin/magento2-module-enhanced-catalog/blob/master/CHANGELOG.md).

<br>

<div style="text-align: center;">
    <a href="https://github.com/magedin/magento2-module-enhanced-catalog">
        <img src="https://raw.githubusercontent.com/magedin/assets/c0cd4f15cee6580c6c96848400cf089e91417529/images/logo/magedin_horizontal.svg?raw=true" width="200" alt="MagedIn Technology" title="MagedIn Technology"/>
    </a>
</div>
