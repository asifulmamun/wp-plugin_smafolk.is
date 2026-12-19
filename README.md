# Smafolk Core - WordPress plugin for Smafolk.is

A small WordPress plugin for the Icelandic WooCommerce shop **smafolk.is**. It is an add-on for the Feb Slim theme ([wp-theme_smafolk.is](https://github.com/asifulmamun/wp-theme_smafolk.is)) and changes shop behaviour without editing the theme:

- Translates WooCommerce buttons, product tabs, coupon messages, and product and cart page texts into Icelandic.
- Adds a "Velja magn" label and +/- buttons next to the product quantity box.
- Styles prices (yellow badge, struck-through old price) and the cart remove button.
- Blocks checkout when the order total is under 1500 (shop currency).

## Who made it and when

- Made by **Al Mamun** ([@asifulmamun](https://github.com/asifulmamun)).
- First commit 6 August 2021; last code commit 30 September 2021 (13 commits, version 1.0.2).
- Built alongside the Feb Slim theme for the same shop.

## Tech

- WordPress plugin, PHP 7.2+, WordPress 5.2+
- WooCommerce (required)
- Feb Slim theme (required: provides `_S_VERSION` and the markup the JS reads)
- Plain JavaScript, SCSS compiled to CSS

## How to run (step by step)

### 1. Get a local WordPress

Use any local WordPress: [LocalWP](https://localwp.com/), XAMPP/WAMP/MAMP, or Docker. Example with Docker:

```sh
docker run -d --name wp-db -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=wordpress mysql:8
docker run -d --name wp --link wp-db:mysql -p 8080:80 \
  -e WORDPRESS_DB_HOST=mysql -e WORDPRESS_DB_USER=root -e WORDPRESS_DB_PASSWORD=root wordpress:php7.4
```

The `php7.4` image is used because of the PHP 8 issues listed in `docs/analysis.md`. Open http://localhost:8080 and finish the WordPress install.

### 2. Install the theme and WooCommerce

1. wp-admin > Plugins > Add New: install and activate **WooCommerce**.
2. Install the Feb Slim theme from [wp-theme_smafolk.is](https://github.com/asifulmamun/wp-theme_smafolk.is) (see its README) and activate it.

### 3. Put the plugin in `wp-content/plugins`

```sh
cd path/to/wordpress/wp-content/plugins
git clone https://github.com/asifulmamun/wp-plugin_smafolk.is.git smafolk-core
```

With Docker: `docker cp smafolk-core wp:/var/www/html/wp-content/plugins/`

### 4. Activate and check

1. wp-admin > Plugins: activate **Smafolk Core - Addon for Feb Slim theme**.
2. Add a product with a category, open it: you should see "Velja magn", the +/- buttons and "Setja í körfu".
3. Add it to the cart: Icelandic cart texts, and an error notice if the total is under 1500.

### 5. Change styles (optional)

Edit `assets/sass/smafolk_core_plugin.scss` and compile it with any Sass compiler, for example:

```sh
npx sass --style=compressed assets/sass/smafolk_core_plugin.scss assets/css/smafolk_core_plugin.css
```

## Docs

- [docs/analysis.md](docs/analysis.md) - features and known issues
- [docs/architecture.md](docs/architecture.md) - hooks, JS flow
- [docs/structure.md](docs/structure.md) - file map
- [AGENTS.md](AGENTS.md) - rules for AI agents

## License

GPL v2 or later (from the plugin header).
