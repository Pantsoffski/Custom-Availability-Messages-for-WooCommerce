# Custom Availability Messages for WooCommerce

Customize WooCommerce stock messages and shipping lead times globally, by category, product or variation.

Write separate messages for in stock, low stock, on backorder and out of stock. Preview messages in the editor. Configure a single dispatch time or a range in hours, calendar days or business days. Enable token replacement to include the effective dispatch time through `{lead_time}`.

The plugin supports classic product pages, the WooCommerce Product Stock Indicator block and High-Performance Order Storage. WooCommerce controls inventory, pricing and checkout.

## Installation

1. Use WordPress 7.0 or later, PHP 8.3 or later and active WooCommerce 11.2 or later.
2. Install the plugin ZIP through **Plugins → Add New Plugin → Upload Plugin**, then activate it.
3. Go to **WooCommerce → Settings → Products → Availability messages**. Open **Getting started** for the configuration steps.
4. Set defaults there. For overrides, edit a product category, open **Product data → Inventory**, or expand **Availability messages** inside a variation.

Version 1.0.0 was verified on WordPress 7.1.5 with WooCommerce 11.3.1. See [the plugin readme](readme.txt) for rule precedence, token replacement and examples.

## PHP integration

After `woocommerce_init`, call `\PiotrPesta\CustomAvailabilityMessages\get_effective_lead_time()` with a product ID or a WooCommerce product object. Pass the variation ID or object for variation-specific rules. The read-only function returns the effective dispatch time, unit, status and source. Integrations can handle calendars, delivery dates and external data feeds separately. See the [API contract](docs/public-api.md) for all return fields.

## License

GPL-2.0-or-later. See [LICENSE](LICENSE).
