# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

WP Extended Search (WPES) is a WordPress plugin, published on wordpress.org as `wp-extended-search`. It extends core search to also match post meta, taxonomy terms, author display names, chosen post types and attachment MIME types. It also supports multiple named "search settings", each tied to its own search form.

- **First goal: lightweight and fast.** Pick the option that uses the least memory and CPU. Don't keep large values in memory, and don't add extra queries, hashing, serialization or loops where a simple check does the job. Attach hooks only when they're needed. This runs on every front-end search, so weigh every change against it.
- Entry file: `wp-es.php`. Text domain: `wp-extended-search`.
- **Minimum supported: PHP 7.4**, and WordPress as given in the `Requires at least:` header.
  - PHP 7.4 features are fine: typed properties, arrow functions (`fn`), `??=`, array spread, nullable types, `void`.
  - Don't use 8.0+ features: union types, `mixed`, `static` return types, `match`, `?->`, named arguments, constructor property promotion, attributes, `throw` as an expression, `catch` without a variable, trailing commas in parameter lists, enums, `readonly`, first-class callables (`foo(...)`). `composer wpcs` catches these.
  - `str_contains()`, `str_starts_with()` and `str_ends_with()` are fine, because WordPress polyfills them.
  - The code must also run cleanly on PHP 8.x. The linter can't see behaviour differences: on 7.4, `0 == 'text'` is true, and many PHP 8 `TypeError`s are only warnings. Use strict comparisons.
  - Don't use WP APIs newer than the minimum WordPress version unless you guard them with `function_exists`/`class_exists`.
- There are no runtime dependencies and no JS/CSS build step. Edit the files in `assets/` directly. `select2.min.*` and `css/jQueryUI/` are vendored third-party files, so don't edit them.

## Commands

```bash
composer install                        # PHPCS 3.13 + WPCS 3.4 + PHPCompatibilityWP (dev only)
composer wpcs                           # lint all plugin PHP (WPCS + PHP 7.4 compatibility)
composer wpcs <path...>                 # lint only the given files
composer wpcb [path...]                 # auto-fix what phpcbf can

npm install
npx grunt                               # regenerate languages/wp-extended-search.pot (gitignored)
npx grunt build                         # makepot, then copy distributable files to ./build
```

- **The ruleset is `.phpcs.xml.dist`.** PHPCS finds it automatically, so the scripts, a bare `vendor/bin/phpcs` and editor integrations all use it.
  - Standards: WordPress-Core, WordPress-Docs and PHPCompatibilityWP with `testVersion` 7.4-.
  - Files: `wp-es.php` and `includes/` by default. Paths given on the command line replace that list.
  - `vendor/`, `node_modules/`, `build/`, `languages/`, `tmp/` and `assets/` are always excluded.
  - When you add a PHP file or directory outside `includes/`, add a `<file>` entry for it.
  - For personal overrides, copy the file to `.phpcs.xml` (gitignored) instead of editing the committed ruleset.
- To pass extra PHPCS options, put them after `--`, e.g. `composer wpcs -- --report=summary`.
- `phpcs` exits 0 when clean and 2 when it finds violations. Composer reports the 2 as "returned with error code 2", which is not a crash.
- Composer's platform is pinned to PHP 7.4 (`config.platform.php`), so `composer update` only locks dev tools that run on 7.4. PHPCompatibility 10 is still alpha (the 9.x stable line doesn't know PHP 8 syntax), so `composer.json` sets `minimum-stability: alpha` with `prefer-stable: true`.
- **The lint is clean: `composer wpcs` must exit 0.** A few existing violations are deliberately suppressed with inline `// phpcs:ignore <Sniff.Code>` comments. Don't remove those comments or "fix" the code under them as a side effect of unrelated changes.
  - **Never change:** the `WPES()` function name (`wp-es.php`, public API) and the `$print` parameter of `wpes_search_form()` (`wp-es.php`). Sites on PHP 8 can call it with named arguments, so parameter names of public functions are API even though the plugin itself can't use named arguments. Both are suppressed inline.
  - **Also suppressed inline:** loose `==`/`!=` comparisons in `class-wpes-admin.php`, `class-wpes-search-form.php` (2) and `class-wpes-search-widget.php`; the `$array` parameter name in `class-wpes-admin.php`; the "Start the show <3" comment in `wp-es.php`.
  - Always give the full sniff code (`// phpcs:ignore Sniff.Code -- reason`). A bare word like `// phpcs:ignore loose comparison` is read as a sniff code and ignores nothing. WPCS 3 renamed sniffs too: loose comparisons are now `Universal.Operators.StrictComparisons.*`, not `WordPress.PHP.StrictComparisons.*`.
- The PHPCompatibility sniffs currently report nothing. Keep it that way.
- There is no automated test suite. Verify changes by running `composer wpcs <paths>` on the files you touched.

## Architecture

### Bootstrap and singleton
`wp-es.php` defines the path/URL constants (`WPES_DIR`, `WPES_INCLUDES_PATH`, `WPES_ADMIN_PATH`, `WPES_INTEGRATIONS_PATH`, `WPES_ASSETS_URL`, `WPES_FILENAME`). It requires the core classes, loads the admin classes only when `is_admin()`, and calls `WPES()`. `WPES()` returns the `WPES_Core` singleton, which is the only way other code reaches shared state. Examples: `WPES()->wpes_settings`, `WPES()->current_setting_id`, `WPES()->option_key_name`, `WPES()->wpes_search_form`, `WPES()->wpes_wc`, `WPES()->wpes_wpml`. These are private properties exposed read-only through `__get`/`__isset`.

### Settings storage and the `wpessid` switch
- Global settings live in the option `wp_es_options`.
- Each named setting is a post of the private CPT `wpes_setting` (`WPES_Settings_CPT`). The post stores only the name. Its config lives in the option `wp_es_options_{post_ID}`, which is deleted when the post is deleted.
- `WPES_Core::wp_es_options()` runs once in the constructor and reads the `wpessid` request parameter (`$_REQUEST`). If the ID is valid, it switches `option_key_name` and `current_setting_id` for the whole request. In admin, "valid" means the CPT post exists. On the front end, it means the option exists. Values are merged over `default_options()`.
- The settings page (`admin.php?page=wp-es[&wpessid=ID]`) uses the Settings API. It has one option group, `wp_es_option_group`, registered against whichever option key is active. Every field name is `WPES()->option_key_name . '[key]'`. Checkboxes use a hidden `value="0"` input before the checkbox so unchecked boxes still save.
- **Adding a new setting touches four places:**
  1. `WPES_Core::default_options()`.
  2. `add_settings_field` plus a render callback in `WPES_Admin::admin_init()`.
  3. Validation in `WPES_Admin::wp_es_save()`.
  4. Code that uses the setting in `WPES_Core` (or in an integration).

### Search query pipeline (`includes/class-wpes-core.php`)
- Hooks are attached only on front-end requests, or on admin-ajax requests that `is_frontend_ajax()` treats as front end. That method skips a hard-coded list of admin AJAX actions (media library, menus, ACF, Elementor, WC/YITH JSON search) and skips any request whose referer is in wp-admin. Compatibility fixes for third-party admin AJAX usually mean adding to that list.
- In `init`, the `wpes_enabled` filter can turn everything off. Otherwise it attaches:
  - `pre_get_posts` (priority 500): sets post types, date exclusion, posts_per_page, orderby/order, exact match, and attachment post_status/MIME handling.
  - `posts_search` (priority 500): rebuilds the WHERE clause from `search_terms` with AND/OR between terms. It ORs title, content, excerpt, `espm` meta, `estt`/`est` taxonomy and `esusers` author matches, then, only when there are search terms, adds the join (`posts_join_request`) and `DISTINCT` (`posts_distinct_request`). `remove_query_filters()` on `posts_request` removes both again once that query's SQL is built, and only for the query that added them, so they don't leak into later queries. The table aliases `espm`, `estr`, `estt`, `est`, `esusers` are shared between the WHERE builder and `wp_es_join_table()`, so keep them in sync.
- `WPES_Core::is_search( $query )` is the single gatekeeper that every hook checks. It requires `is_search`, a non-blank `s` (an empty `s` counts only for the main query, so `?s=` lists the setting's post types while secondary queries with `'s' => ''` are left to core), no `suppress_filters`, no `disable_wpes` query var, and that the request is not bbPress. REST requests count only when `wpessid` is present. Setting the `disable_wpes` query var is how to exclude a specific query. `add_additional_compatibility_hooks()` uses this for the Query Loop block.
- All SQL fragments go through `$wpdb->prepare()` with `$wpdb->esc_like()` for LIKE terms.

### Search forms
`WPES_Search_Form` is created on `plugins_loaded`, and it registers its shortcode and default args on `init`. Forms come from the `[wpes_search_form]` shortcode, `WPES_Search_Widget` (a classic widget), or the `wpes_search_form( $args, $print )` PHP function. A theme can override the form with `wpes-searchform-{ID}.php` or `wpes-searchform.php`. The plugin always injects the hidden `wpessid` field. When a request is already scoped to a setting, forms for other settings render as an empty string. Translatable shortcode attributes must also be listed in `wpml-config.xml`.

### Integrations (`includes/integrations/`)
These are loaded on `plugins_loaded`:
- `WPES_WC` loads only when WooCommerce is active **and** the current setting has `wc_search` on. Its `init()` is called from `WPES_Core::wp_es_init()` so it still respects `wpes_enabled`. It forces the product archive template and narrows the admin field lists through the plugin's own filters.
- `WPES_WPML` loads when `SitePress` exists. It carries `wpessid` through the language switcher and translates widget strings.

### Public hooks (treat as API: don't rename or change their arguments)
`wpes_enabled`, `wpes_posts_search`, `wp_es_terms_relation_type`, `wpes_meta_keys_query`, `wpes_meta_keys`, `wpes_tax_args`, `wpes_tax`, `wpes_post_types_args`, `wpes_post_types`. Other public API: the `disable_wpes` query var, the `wpessid` parameter, the `WPES()` and `wpes_search_form()` functions (including their parameter names, because of PHP 8 named arguments), and the option names.

## Coding conventions

- Follow WordPress Coding Standards: tabs, Yoda conditions, `array()` long syntax, spaces inside parentheses, strict `in_array( ..., true )` and `===`.
- Every PHP file starts with a file docblock (`@package WPES/Classes` or `WPES\Integrations`, `@author 5um17`), followed by `defined( 'ABSPATH' ) || exit();`.
- Files are named `class-wpes-*.php` and classes `WPES_*`. Methods are snake_case. Legacy methods use the `wp_es_` prefix. New prefixed identifiers (hooks, options, handles, CSS) use `wpes_`/`wpes-`.
- Every class, method, property and `apply_filters`/`do_action` call gets a docblock with `@since`. For anything new, write `@since dev`, never a version number; the release replaces it (see "Releases and versioning"). Hook docblocks go immediately above the `apply_filters` call.
- All user-facing strings use the `wp-extended-search` text domain. Add a `/* translators: */` comment wherever a string has placeholders. Pass JS strings through `wp_localize_script` (`wpes_admin_vars`, `wpes_admin_cpt_vars`).
- Escape new output (`esc_html`, `esc_attr`, `esc_url`). The configured standard (Core + Docs) does not include WPCS security sniffs, so the linter won't catch missing escaping. Version 2.1.2 shipped an XSS fix in the search form.
- Admin JS is plain jQuery inside `jQuery(document).ready`. Scripts are enqueued per screen in `WPES_Admin::register_scripts()`.

## Releases and versioning

- Bump the version in **`wp-es.php`** (the `Version:` header), **`readme.txt`** (`Stable tag:`), **`package.json`** and **`package-lock.json`** together.
- When bumping the version, replace every `@since dev` with the new version number (find them with `grep -rn "@since dev" wp-es.php includes/`). The person making the release does this, as part of the release. Don't do it as part of ordinary changes.
- Add a changelog entry at the top of the `== Changelog ==` section in `readme.txt`, formatted as `= X.Y.Z - YYYY-MM-DD =` followed by `* ` bullets. Update `Tested up to:` when you verify against a new WordPress release.
- `readme.txt` is the wordpress.org readme. `README.md` is GitHub-only and is excluded from the build.
- Git tags are `vX.Y.Z` on `master`. Commit messages are short and imperative (e.g. "fix issue with WP 6.8").
- `grunt build` excludes dotfiles (including `.phpcs.xml.dist`), `README.md`, `CLAUDE.md`, `CLAUDE.local.md`, `tmp/`, Composer/npm files, `vendor/` and `node_modules/`. If you add another dev-only file, add it to the excludes in `Gruntfile.js`.
