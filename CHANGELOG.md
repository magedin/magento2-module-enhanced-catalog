# Changelog

All notable changes to the `MagedIn_EnhancedCatalog` module are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- The search results page showed the least relevant products first, even with the default settings. The
  configured direction no longer replaces the one that a page, a layout file or another module chooses.
- The value saved for a website or a store view was ignored. **After the update, values already saved in
  those scopes start to apply.** Check them before updating.
- A missing value would stop the product listing with a type error. It now falls back to Magento's own default.

### Changed

- The field is now called `Product Listing Sort Direction`, with the options `Ascending` and
  `Descending`. The old options, `Oldest to Newest` and `Newest to Oldest`, were only right when sorting
  by date. The saved values and the configuration path are the same.
- `Model\Config` no longer extends Magento's `AbstractHelper`, and reads the current store view by default.
- The configuration is read once for each toolbar, instead of every time the direction is asked for.

### Added

- Unit tests.

## [1.0.0] - 2024-09-12

- First release: default sort direction of the product listing pages.
