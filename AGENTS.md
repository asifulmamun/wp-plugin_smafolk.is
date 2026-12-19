# AGENTS.md

Main instruction file for AI agents working on this repository. `CLAUDE.md` only links here.

## What this repo is

**Smafolk Core - Addon for Feb Slim theme**: a small WordPress plugin for the Icelandic WooCommerce shop smafolk.is. It translates WooCommerce texts into Icelandic, adds +/- quantity buttons on the product page, styles prices and the cart remove button, and blocks checkout under a minimum order total. It is a companion to the Feb Slim theme ([wp-theme_smafolk.is](https://github.com/asifulmamun/wp-theme_smafolk.is)) and depends on it (`_S_VERSION`, theme markup).

## Read first

- `docs/analysis.md` - what the plugin does, findings and known issues.
- `docs/architecture.md` - how WordPress loads it, every hook and filter, the JS flow.
- `docs/structure.md` - every file and what it is for.
- `docs/tasks/index.md` - open tasks.
- `docs/logs/index.md` - finished work. Open a single log only when the index points you to it.

## Rules

- Entry file is `smafolk.is.php` (keep its plugin header block; WordPress reads it). Extra WooCommerce logic goes in `woo_extra_functions.php` or a new file `require_once`d from the entry file.
- Styles are written in `assets/sass/smafolk_core_plugin.scss` and compiled (compressed, with source map) to `assets/css/smafolk_core_plugin.css`. Do not hand-edit the compiled CSS.
- Icelandic UI strings are hard-coded in PHP and JS. Keep PHP and JS translations in sync when you change a string.
- Escape output (`esc_html`, `esc_attr`, `esc_url`) and guard direct access (`defined( 'ABSPATH' ) || exit;`) in new code.
- Prefix new functions with `smafolk_` to avoid clashes (current names are generic, see analysis).
- When you bump the version, change the `Version:` line in the plugin header.
- Never commit secrets or built zips.

## Tasks and logs

Use the skill in `skills/task-log-manage/SKILL.md`:

- Plan big changes in `docs/plans/`.
- Create a task in `docs/tasks/` before work starts (backend PHP and frontend SCSS/JS tasks prepared first).
- When a task is done, turn it into a log in `docs/logs/` and add a row to `docs/logs/index.md`.

## Run and test

See "How to run" in `README.md`. There are no automated tests and no build config in the repo; check the product, cart and checkout pages by hand in a local WordPress with WooCommerce and the Feb Slim theme active. Syntax check: `php -l smafolk.is.php woo_extra_functions.php`.
