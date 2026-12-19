# Architecture

## Load order

1. WordPress loads `smafolk.is.php` (plugin header) when the plugin is active.
2. At load time the file registers actions and filters, calls `add_to_cart_iceland()` (which registers more filters), and `require_once`s `woo_extra_functions.php`.
3. On the front end, `wp_enqueue_scripts` (priority 99) adds the CSS in `<head>` and the JS in the footer.
4. WooCommerce fires the hooks below while it renders product, cart and checkout pages.
5. After the page loads, the footer JS runs once: it wires the +/- buttons and replaces English texts with Icelandic.

```
WordPress
 └─ smafolk.is.php
     ├─ wp_enqueue_scripts ─► assets/css/smafolk_core_plugin.css
     │                       └► assets/js/smafolk_core_plugin.js (footer, version _S_VERSION from theme)
     ├─ WooCommerce hooks/filters (texts, tabs, quantity markup, coupons)
     └─ woo_extra_functions.php
         └─ minimum order check (cart notice, checkout error)
```

## PHP hooks and filters

| Hook | Callback | Effect |
|---|---|---|
| `wp_enqueue_scripts` | `smafolk_custom_scripts` | **undefined function** (see analysis) |
| `wp_enqueue_scripts` (99) | anonymous | enqueue CSS and JS |
| `woocommerce_before_quantity_input_field` | `wc_text_before_quantity` | `<span class="before_quantity">Velja magn</span>` on product pages with any category |
| `woocommerce_after_quantity_input_field` | `wc_text_after_quantity` | `<div class="after_quantity"><span id="plus">+</span><span id="minus">-</span></div>` |
| `add_to_cart_text`, `woocommerce_product_single_add_to_cart_text` | `woo_custom_single_add_to_cart_text` | "Setja í körfu" |
| `woocommerce_product_add_to_cart_text` | `woocommerce_custom_product_add_to_cart_text`, then anonymous (10) | "Setja í körfu"; variable products "Veldu Valkostir" |
| `woocommerce_product_tabs` (98) | `filter_product_tabs` | tab titles Lýsing / Viðbótarupplýsingar / Umsagnir (n), priorities 5/10/15 |
| `gettext` | `bt_rename_coupon_field_on_cart` | coupon strings in the `woocommerce` domain, front end only |
| `woocommerce_coupon_error`, `woocommerce_coupon_message`, `woocommerce_cart_totals_coupon_label` | `bt_rename_coupon_label` | replaces "Coupon" with "Afsláttarmiði" |
| `woocommerce_checkout_coupon_message` | `bt_rename_coupon_message_on_checkout` | "Ertu með afsláttarmiða kóða? ..." |
| `woocommerce_checkout_process`, `woocommerce_before_cart` | `wc_minimum_order_amount` | total under 1500: notice on cart, error that blocks checkout |

## JavaScript (`assets/js/smafolk_core_plugin.js`)

Plain JS, no jQuery, no build step. Runs once in the footer.

- **Quantity buttons:** if `#plus` / `#minus` exist, copies colours from `.single_add_to_cart_button`, adds click handlers that change `input[type=number].qty` (minus stops at 1), and hover colours from the theme's tab link.
- **Translations:** `translate_by_selector_with_auth(selector, englishText, icelandicText)` replaces text only when it matches exactly. Two groups: `translate_single_product_page()` and `translate_cart_page()`.
- **Reload hack:** coupon apply/remove, "Update cart" and shipping address "Update" reload the page after 3 s so the translations run again on the fresh HTML.

## Styles

`assets/sass/smafolk_core_plugin.scss` is compiled (compressed, with source map) to `assets/css/smafolk_core_plugin.css`. The compiler and its settings are not in the repo (likely an editor Sass extension). It styles the nav, price badges, quantity row and +/- buttons, and the cart remove button.

## Data

No database tables, options, settings page, REST routes or AJAX handlers. Everything is hard-coded.
