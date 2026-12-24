# Changelog

All notable changes to `shopper/migrator` will be documented in this file.

## v1.0.1 - 2026-12-24

> Built for Shopper 3.0 (RC), PHP 8.3+, Laravel 12.x / 13.x.
>
### Fixed

- Coupons with a fixed amount are imported in the minor unit of the store currency. Their amount and minimum spend were multiplied by 100 whatever the currency, so a 5.50 coupon became 550 in an XAF store (expected 6) and in a KWD store (expected 5500). Stores in a two-decimal currency were not affected.

### Changed

- `shopper/framework` is now required at `^3.0.0-rc.15` (was `^3.0.0-rc.4`). The coupon fix needs rc.11, and rc.15 is the release the add-on is tested against.
- `laravel/pint` is now required at `^1.32.2` (was `^1.29`). The previous constraint allowed Pint versions covered by GHSA-x3fj-vxgr-g763 (arbitrary file write outside the project). Pint is a development dependency of the add-on: it is not installed in your application.

### Upgrading

```bash
composer update "shopper/*"
```
This release requires Shopper 3.0.0-rc.15, so every `shopper/*` package moves together. Leave out `-W`: Filament still requires OpenSpout 4.x, every version of which is covered by GHSA-84qc-g7hh-cwgg, and Composer 2.9 or later refuses them once `-W` lets it update `openspout/openspout`. Without `-W` the locked OpenSpout stays. The advisory covers the OpenSpout readers; Filament only uses its XLSX writer.

If the add-on stays on its previous version, `composer why-not shopper/migrator 1.0.1` names the locked package that holds it back: add that package to the update command.

Coupons already imported by 1.0.0 keep their amounts, because a new import skips the codes that exist. Correct their value and minimum spend in the admin, or delete them before you import coupons again.

## v1.0.0 - 2026-10-23

> \[!IMPORTANT\]
> First release of Migrator, a free add-on for Shopper 3. Move a WooCommerce store to Shopper from the admin: the catalog, customers and coupons are read through the WooCommerce REST API and written into Shopper by queued jobs.
>
### Installation

Shopper 3 is still a release candidate, so your application needs:

```json
"minimum-stability": "RC",
"prefer-stable": true

```
```bash
composer require shopper/migrator

```
Register the add-on in the `register` method of your `AppServiceProvider`:

```php
use Shopper\Facades\Shopper;
use Shopper\Migrator\MigratorAddon;

Shopper::addons([
    new MigratorAddon,
]);

```
Then run the installer:

```bash
php artisan shopper:migrator:install

```
It runs the migrations and creates the `migrator.browse` and `migrator.create` permissions, granted to the administrator role. Migrations run on the queue, so a worker must be running.

### New Features

- feat(woocommerce): migrate categories with their hierarchy, tags, brands, attributes with their values, products, customers and coupons from the WooCommerce REST API (`/wp-json/wc/v3`)
- feat(admin): "Import from WooCommerce" panel in the product import modal: store URL and read-only API keys, a connection test, then the data types to migrate with the number of records found for each. Requires `migrator.create`.
- feat(admin): progress panel with the migrated and failed counts and the errors of each data type, refreshed every 2 seconds while the migration runs. Requires `migrator.browse`.
- feat(products): products, variations, options, images, prices and stock go through the core product import pipeline. Products are matched by slug and variants by SKU, so running a migration again updates them instead of duplicating them.
- feat(customers): customers are matched by email and imported with their billing and shipping addresses. WooCommerce does not expose passwords, so customers are created without one.
- feat(discounts): coupons become order-level discounts (percentage or fixed amount, minimum amount, usage limits, expiry date). A coupon with restrictions Shopper cannot represent (products, categories, emails, sale items, maximum amount, `fixed_product` type) is imported disabled, with the dropped restrictions listed in its `metadata`. A code that already exists is skipped.
- feat(security): API keys are stored encrypted. Store URLs must use HTTPS. The store host is resolved once and refused when any of its addresses is not public (private, loopback, link-local or reserved), then every request is pinned to the checked address, so a DNS change cannot aim the migration at an internal service. A redirect to another host is refused and names the address to enter instead. `MIGRATOR_ALLOW_LOCAL_HOSTS` and `MIGRATOR_VERIFY_SSL` lift this for local development, and certificate verification stays on in production. ([#3](https://github.com/shopperlabs/migrator/pull/3))
- feat(sources): `MigrationSource` contract and `MigrationSourceManager`, built on Laravel's `Manager`, to add other platforms ([#1](https://github.com/shopperlabs/migrator/pull/1))
- feat(lang): English, French and Spanish translations

### Requirements

- PHP `8.3+`
- Laravel `12.68+` or `13.27+`
- Shopper `^3.0.0-rc.4`, which also matches `3.0.0` stable
- A queue worker
- A WooCommerce store served over HTTPS, with REST API keys

### Contributors

@mckenziearts

**Full Changelog**: https://github.com/shopperlabs/migrator/commits/v1.0.0
