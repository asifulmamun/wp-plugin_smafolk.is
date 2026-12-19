# Analysis

Snapshot of the plugin as of 2026-12-19 (last code commit `a22cfed`, 2021-09-30, version 1.0.2).

## What it is

A site-specific WordPress plugin for the Icelandic WooCommerce shop **smafolk.is**. The header calls it *"Smafolk Core - Addon for Feb Slim theme"*: it changes shop behaviour without touching the theme. It works together with the Feb Slim theme ([wp-theme_smafolk.is](https://github.com/asifulmamun/wp-theme_smafolk.is)).

## Features

| Feature | Where | How |
|---|---|---|
| Icelandic "Add to cart" / "Select options" button text | `smafolk.is.php` `add_to_cart_iceland()` | WooCommerce filters |
| Icelandic product tab titles (Description, Additional information, Reviews) | `filter_product_tabs()` | `woocommerce_product_tabs` filter |
| Icelandic coupon texts and messages (cart and checkout) | `bt_rename_coupon_*` functions | `gettext` and coupon filters |
| "Velja magn" (choose quantity) label before the quantity box | `wc_text_before_quantity()` | `woocommerce_before_quantity_input_field` |
| +/- quantity buttons after the quantity box | `wc_text_after_quantity()` + JS | `woocommerce_after_quantity_input_field`, click handlers |
| Icelandic texts on the single product page and cart page that WooCommerce filters do not reach | `assets/js/smafolk_core_plugin.js` | DOM text replacement after page load |
| Page reload 3 s after coupon apply/remove, cart update, address update | JS | `setTimeout(location.reload)` |
| Minimum order total of 1500 (shop currency) | `woo_extra_functions.php` | error notice on cart, blocks checkout |
| Price badge (yellow), struck-through old price, uppercase nav, red cart remove button | `assets/sass/smafolk_core_plugin.scss` | CSS |

## Requirements

- WordPress 5.2+ and PHP 7.2+ (from the plugin header).
- WooCommerce active (functions like `is_product()`, `WC()`, `wc_price()` are called without checks).
- Feb Slim theme active: the script enqueue uses the theme constant `_S_VERSION`, and the JS reads theme markup for button colours.

## Code quality

- Small and readable: two PHP files, one JS file, one SCSS file. About 200 lines of PHP and 260 lines of JS.
- No build config, no tests, no linting, no `languages/` folder (though the header names one).
- Translations are hard-coded Icelandic strings in PHP and JS instead of a `.po/.mo` file.

## Known issues

Recorded only; nothing was changed. Not run in a live WordPress here, so the PHP-version effects are from reading the code.

1. **Hook to an undefined function.** `add_action('wp_enqueue_scripts', 'smafolk_custom_scripts')` (`smafolk.is.php` line 22) names a function that does not exist. On PHP 7 this gives a warning on every front-end page; on PHP 8 WordPress's `call_user_func_array` throws, which would likely break the front end.
2. **Depends on the theme's `_S_VERSION`.** Line 29 uses `_S_VERSION`, defined by the Feb Slim theme. With any other theme, PHP 8 throws "Undefined constant".
3. **JS loads on every page.** The comment says "js only single product", but the script is enqueued site-wide. It does nothing harmful when the elements are missing, except:
4. **Hover handler can throw.** The +/- hover reads `.described>.row>div>div>ul>li:first-child>a` (theme markup). If that element is missing, `getComputedStyle(null)` throws a TypeError on hover.
5. **+/- buttons ignore min/max/step** of the quantity input and do not fire a `change` event, so WooCommerce scripts listening for it are not told.
6. **Placeholder plugin header.** `Plugin URI` and `Update URI` point to `example.com`, and `Text Domain` is `my-basics-plugin`.
7. **No direct-access guard.** Neither PHP file has `defined( 'ABSPATH' ) || exit;`.
8. **Generic function names** (`filter_product_tabs`, `wc_text_before_quantity`, `wc_minimum_order_amount`, `bt_rename_coupon_label`) can clash with other plugins or snippets.
9. **Hard-coded minimum order (1500).** Uses `WC()->cart->total`, which includes shipping and tax, so the rule is on the grand total, not the products. No admin setting.
10. **JS translations are fragile.** They match exact English `innerText` (some in capitals because of CSS `text-transform`), so a WooCommerce or theme text change silently stops them, and the English text shows briefly before the swap.
11. **Reload after 3 s** is a workaround for WooCommerce's AJAX cart refresh dropping the JS translations; slow connections can reload too early or late.
12. **`add_to_cart_text`** filter (line 85) is for WooCommerce older than 2.1 and is unused today.

## Secrets check

Files and full git history checked for passwords, keys, tokens and credentials: none found.
