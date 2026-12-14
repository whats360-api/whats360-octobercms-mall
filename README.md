# Whats360 Order Alerts for OFFLINE Mall

Connect OFFLINE Mall order events to Whats360 Order Alerts. This free adapter passes events and order fields into the base plugin, which renders and queues free-text WhatsApp alerts through the connected Whats360 device. It does not charge, fulfil, cancel or refund orders.

## Requirements and installation

Tested on October CMS **4.4.15**, OFFLINE Mall **3.8.49**, PHP **8.5**, and Whats360 Order Alerts **1.0.1**. Requires PHP 8.2 or later, the base plugin, OFFLINE Mall and its RainLab dependencies. Download the [source ZIP](dist/whats360-mall-1.0.0.zip), extract at the October root and run `php artisan october:migrate`. It installs under `plugins/whats360/mall`. Configure a default currency and NEW order state in Mall and configure the device, token, event switches and templates in the base extension. The source ZIP includes neither installed dependencies nor shop data.

## Setup and event rules

When editing a RainLab user, choose **Whats360** and set **Whats360 recipient phone (OFFLINE Mall)** after verifying the intended recipient and consent. A programmatic order can override with `custom_fields.whats360_phone`; an existing `user.phone` from another extension is a last fallback. No number is taken from free-form shipping details.

- Creation comes from Mall's `mall.order.created` event.
- Confirmed and delivered come from mapped states, using `mall:id:`, `mall:flag:`, or `mall:name:` in the shared status map, in that priority order. E.g. `mall:id:2=order_confirmed` (use your real state ID).
- Shipping can follow the first shipment timestamp; cancellation can follow a `CANCELLED` flag. Refund alerts can follow Mall's refunded payment state outside the checkout flow. Those events can also be mapped from order states.
- `order_created` is the only enabled event by default. Templates, retries, log states, and other controls live in the base extension. No WhatsApp delivery guarantee is implied by the `sent` log status.
- `{order_number}`, `{order_total}`, `{order_currency}`, `{customer_name}`, `{site_name}`, `{order_status}`, `{order_url}` are supported; the adapter leaves the URL empty. Don't place the recipient in the template.

## Documentation and source

1. [Manifest](manifest.json)
2. [Arabic screen guide](docs/ar/screens.md) · [English screen guide](docs/en/screens.md)
3. [Arabic illustrated PDF, 14 pages](docs/whats360-mall-ar.pdf)
4. [Source ZIP](dist/whats360-mall-1.0.0.zip) · [Entity JSON](dist/whats360-mall-1.0.0.entity.json)
5. [Changelog](CHANGELOG.md) · [License](LICENSE.md)

For support, open an issue containing versions, configured event and redacted output. Never include customer records, credentials, or a database backup.
