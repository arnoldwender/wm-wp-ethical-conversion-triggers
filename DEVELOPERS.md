# Developers — WM Ethical Conversion Triggers

Developer reference for `wm-ethical-conversion-triggers` (`WMEthicalConversionTriggers`). Every symbol, route, hook, option, and command below matches the source files in `includes/`, `wm-ethical-conversion-triggers.php`, and `uninstall.php`.

---

## 1. Boot & File Layout

| File | Responsibility |
| --- | --- |
| `wm-ethical-conversion-triggers.php` | Plugin header (`Requires Plugins: woocommerce`), HPOS declaration (`custom_order_tables`), constants (`WM_ECT_VERSION`, `WM_ECT_FILE`, `WM_ECT_PATH`, `WM_ECT_URL`), activation PHP guard, and `plugins_loaded` boot (`wm_ect_init()`). |
| `uninstall.php` | Opt-in cleanup (`wm_ethical_triggers_delete_data_on_uninstall`): deletes `wm_ect_webhook_secret`, `wm_ethical_triggers_delete_data_on_uninstall`, and `_transient_*wm_ect_sales_*` rows only when enabled. |
| `includes/class-plugin.php` | Singleton `Plugin`. Registers `wm_register_suite_module` before checking `class_exists( 'WooCommerce' )`; without WooCommerce it registers only `admin_notices` (`missing_woocommerce_notice`). |
| `includes/class-frontend.php` | `Frontend`: enqueues local assets only on `is_product()`, calculates verified notices (`get_verified_notices()`, `format_notice_text()`), and renders at `woocommerce_before_add_to_cart_form` (priority `15`). |
| `includes/class-stock-verifier.php` | `Stock_Verifier`: HPOS-compatible prepared SQL query counting distinct paid orders (`parent_id = 0`) over `{prefix}wc_order_product_lookup` and `{prefix}wc_order_stats` (cached in `wm_ect_sales_<id>` transient for `HOUR_IN_SECONDS`). Returns `null` when `get_manage_stock()` is `false`. |
| `includes/class-webhook-validator.php` | `Webhook_Validator`: registers `POST /wp-json/wm-ect/v1/stock-update`, validates base64 HMAC-SHA256 header `x-wc-webhook-signature` with `hash_equals()`, updates managed stock, clears transients. |
| `includes/class-settings.php` | `Settings`: registers **Settings > Ethical Triggers** (`options-general.php?page=wm-ethical-conversion-triggers`, capability `manage_options`). |
| `includes/class-integrations.php` | `Integrations`: WM Suite Hub filter callback, WP 6.5+ Block Bindings source, and GenerateBlocks 2.x Dynamic Tag. |
| `includes/class-spoke-adapter.php` | `Spoke_Adapter`: implements `ArnoldWender\SuiteHub\Contracts\WM_Plugin_Module_Interface`. |

---

## 2. REST API

| Method | Route | Permission callback | Request / Status codes |
| --- | --- | --- | --- |
| `POST` | `/wp-json/wm-ect/v1/stock-update` | `Webhook_Validator::verify_signature` (HMAC-SHA256 in `x-wc-webhook-signature`) | JSON `{"product_id": int, "stock_quantity": int}`. Returns `500 missing_secret` (fail-closed when neither `WM_ECT_WEBHOOK_SECRET` nor `wm_ect_webhook_secret` is set), `401 missing_signature`, `403 invalid_signature`, `400 invalid_payload`, `501 woocommerce_missing`, `404 not_found`, or `200 {"success": true, "message": "Stock updated."}`. |

---

## 3. Hooks & Editor Bridges

| Type | Name | Notes |
| --- | --- | --- |
| filter | `wm_ethical_triggers_config` | Arguments: `( array $config, int $product_id )`. Keys: `low_stock_threshold` (`1..50`, default `5`), `enable_sales_notice` (`bool`), `enable_stock_notice` (`bool`). |
| filter | `wm_register_suite_module` | Appends `Spoke_Adapter` when `WM_Plugin_Module_Interface` exists. Hooked even when WooCommerce is inactive so the Hub reports `ERROR`. |
| filter | `generateblocks_dynamic_tag_replacement` | Fallback renderer for `wm_ethical_trigger` when `$output` is empty. |
| action | `wm_ethical_triggers_ready` | Fires on `init` (priority `0`) with `Plugin $instance` when WooCommerce is active. |
| action | `wm_ethical_triggers_stock_updated` | Fires after a verified webhook call updates managed stock: `( int $product_id, int $stock )`. |
| action | `woocommerce_update_product` | Clears `wm_ect_sales_<id>` transient via `Stock_Verifier::clear_product_transients`. |

**Block Bindings (WP 6.5+):** `wm-ethical-triggers/metrics` (`args.key`: `summary`, `sales_notice`, `stock_notice`; optional `args.product_id` or `postId` context).

**GenerateBlocks 2.x Dynamic Tag:** `{{wm_ethical_trigger}}` (`options.field`: `summary`, `sales_notice`, `stock_notice`; `options.id`: optional product ID).

---

## 4. Options, Constants & Transients

- **Constant:** `WM_ECT_WEBHOOK_SECRET` (recommended over DB option for webhook HMAC secret).
- **Options:** `wm_ect_webhook_secret`, `wm_ethical_triggers_delete_data_on_uninstall` (default `'0'`, non-autoloaded on activation).
- **Transients:** `wm_ect_sales_<product_id>` (`HOUR_IN_SECONDS`).

---

## 5. Verification

```bash
php tests/test-suite.php
php tests/test-pot-freshness.php
bash tests/run-mutations.sh
python3 .github/scripts/security-audit.py
```
