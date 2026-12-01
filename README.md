# Custom Availability Messages for WooCommerce

Customize WooCommerce stock messages and shipping lead times globally, by category, product or variation.

Write separate messages for in stock, low stock, on backorder and out of stock. Preview messages in the editor. Configure a single dispatch time or a range in hours, calendar days or business days. Enable token replacement to include the effective dispatch time through `{lead_time}`.

On supported single-product forms, the message can switch to the backorder rule when shoppers select more units than are in stock. This uses the quantity on the product page and works without a request for each change. WooCommerce controls inventory, pricing, the cart and checkout. The plugin also supports High-Performance Order Storage.

## Installation

1. Use WordPress 7.0 or later, PHP 8.3 or later and active WooCommerce 11.2 or later.
2. Install the plugin ZIP through **Plugins → Add New Plugin → Upload Plugin**, then activate it.
3. Go to **WooCommerce → Settings → Products → Availability messages**. Open **Getting started** for the configuration steps.
4. Set defaults there. For overrides, edit a product category, open **Product data → Inventory**, or expand **Availability messages** inside a variation.

Version 1.0.0 was verified on WordPress 7.1.5 with WooCommerce 11.3.1. See [the plugin readme](readme.txt) for rule precedence, token replacement and examples.

## Quantity and stock privacy

Quantity-aware messages work with the classic WooCommerce product form and with the Product Stock Indicator inside Add to Cart with Options. WooCommerce must track the stock and allow backorders. By default, the plugin respects WooCommerce's stock visibility settings. Enable **Allow this also when stock quantities are hidden** under **Dynamic availability messages**, immediately below **Getting started**, only if you are comfortable with shoppers learning the threshold through browser data or by changing the selected quantity.

The message reflects the units currently selected on the product page. Units already in the cart and stock changes after the page loaded are handled by WooCommerce's purchase validation.

## PHP integration

After `woocommerce_init`, call `\PiotrPesta\CustomAvailabilityMessages\get_effective_lead_time()` with a product ID or a WooCommerce product object. Pass the variation ID or object for variation-specific rules. The read-only function returns the effective dispatch time, unit, status and source. Integrations can handle calendars, delivery dates and external data feeds separately. See the [API contract](docs/public-api.md) for all return fields.

## License

GPL-2.0-or-later. See [LICENSE](LICENSE).
