# Infrangible Catalog Product Option Composite Product Hyvä

Shows the custom options that add another product on the page on which the options of the products of a bundle in the cart are
changed, like [Catalog Product Option Composite Product](https://www.infrangible.dev/modules/catalog-product-option-composite-product) in Luma,
in stores with a Hyvä theme.

## Features

- Simple products have a checkbox, configurable products the swatches or drop-downs of their attributes.
- The product or variant in the cart is selected when the page opens.
- The price of the selected options contains the added product.

## How it works

This module replaces the template of the base module, and uses the script of
[Catalog Product Option Product Hyvä](https://www.infrangible.dev/modules/catalog-product-option-product-hyva). It works with the CSP version of
the theme, too.

## Configuration

There are no settings.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.6 or newer
- PHP 8.1 or newer
- Hyvä Theme 1.3.11 or newer
- `infrangible/m2-catalog-product-option-composite-product` 2.0

## Installation

```bash
composer require infrangible/m2-catalog-product-option-composite-product-hyva
bin/magento module:enable Infrangible_CatalogProductOptionCompositeProductHyva
bin/magento setup:upgrade
```

In production mode, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy`.

## License

Infrangible Catalog Product Option Composite Product Hyvä is licensed under the MIT License - see the LICENSE file for details.
