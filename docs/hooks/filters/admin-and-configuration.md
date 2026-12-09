---
title: Admin & Configuration Filters
description: Filters affecting admin UI, menu items, dashboard widgets, and global defaults.
---

# Admin & Configuration Filters

Filters affecting admin UI, menu items, dashboard widgets, and global defaults.

33 unique filter hooks currently map to this category, across 34 call sites.

## Hook Inventory

| Hook | Edition | Call Sites | First Source |
| --- | --- | --- | --- |
| [`fluent_booking/admin_base_url`](#fluentbookingadminbaseurl) | Core | 1 | `fluent-booking/app/Services/Helper.php:813` |
| [`fluent_booking/admin_menu_items`](#fluentbookingadminmenuitems) | Core | 1 | `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:280` |
| [`fluent_booking/admin_portal_vars`](#fluentbookingadminportalvars) | Core | 1 | `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:284` |
| [`fluent_booking/admin_vars`](#fluentbookingadminvars) | Core | 1 | `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:503` |
| [`fluent_booking/allow_share_stats`](#fluentbookingallowsharestats) | Core | 1 | `fluent-booking/app/Hooks/Scheduler/DailyScheduler.php:71` |
| [`fluent_booking/asset_listed_slugs`](#fluentbookingassetlistedslugs) | Core | 2 | `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:340` |
| [`fluent_booking/backend_sanitized_values`](#fluentbookingbackendsanitizedvalues) | Core | 1 | `fluent-booking/app/Services/Helper.php:1403` |
| [`fluent_booking/dashboard_notices`](#fluentbookingdashboardnotices) | Core | 1 | `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:569` |
| [`fluent_booking/dashboard_widgets`](#fluentbookingdashboardwidgets) | Core | 1 | `fluent-booking/app/Http/Controllers/ReportController.php:96` |
| [`fluent_booking/data_export_limit`](#fluentbookingdataexportlimit) | Core | 1 | `fluent-booking/app/Http/Controllers/SchedulesController.php:61` |
| [`fluent_booking/default_booking_filters`](#fluentbookingdefaultbookingfilters) | Core | 1 | `fluent-booking/app/Services/Helper.php:2606` |
| [`fluent_booking/default_coupon_data`](#fluentbookingdefaultcoupondata) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Modules/Coupon/CouponService.php:11` |
| [`fluent_booking/default_currency_settings`](#fluentbookingdefaultcurrencysettings) | Core | 1 | `fluent-booking/app/Services/CurrenciesHelper.php:21` |
| [`fluent_booking/default_email_notification_settings`](#fluentbookingdefaultemailnotificationsettings) | Core | 1 | `fluent-booking/app/Services/Helper.php:1986` |
| [`fluent_booking/default_paginations`](#fluentbookingdefaultpaginations) | Core | 1 | `fluent-booking/app/Services/Helper.php:2616` |
| [`fluent_booking/default_sms_notification_settings`](#fluentbookingdefaultsmsnotificationsettings) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Services/Integrations/Twilio/TwilioHelper.php:139` |
| [`fluent_booking/default_terms_and_conditions`](#fluentbookingdefaulttermsandconditions) | Core | 1 | `fluent-booking/app/Services/Helper.php:1930` |
| [`fluent_booking/editor_shortcodes_groups`](#fluentbookingeditorshortcodesgroups) | Core | 1 | `fluent-booking/app/Services/Helper.php:2356` |
| [`fluent_booking/general_settings`](#fluentbookinggeneralsettings) | Core | 1 | `fluent-booking/app/Http/Controllers/SettingsController.php:92` |
| [`fluent_booking/get_features`](#fluentbookinggetfeatures) | Core | 1 | `fluent-booking/app/Services/Helper.php:2739` |
| [`fluent_booking/get_general_integration_feed_`](#fluentbookinggetgeneralintegrationfeed) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Http/Controllers/IntegrationSettingsController.php:293` |
| [`fluent_booking/global_modules`](#fluentbookingglobalmodules) | Core | 1 | `fluent-booking/app/Services/GlobalModules/GlobalModules.php:36` |
| [`fluent_booking/integrations_menu_items`](#fluentbookingintegrationsmenuitems) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Http/Controllers/IntegrationSettingsController.php:55` |
| [`fluent_booking/license_grace_period_days`](#fluentbookinglicensegraceperioddays) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Http/Controllers/LicenseController.php:137` |
| [`fluent_booking/max_per_page`](#fluentbookingmaxperpage) | Core | 1 | `fluent-booking/app/Services/Helper.php:2854` |
| [`fluent_booking/optin_enabled`](#fluentbookingoptinenabled) | Core | 1 | `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:169` |
| [`fluent_booking/pro_upgrade_base_url`](#fluentbookingproupgradebaseurl) | Core | 1 | `fluent-booking/app/Services/Helper.php:838` |
| [`fluent_booking/render_top_menu_bar`](#fluentbookingrendertopmenubar) | Core | 1 | `fluent-booking/app/Views/admin/menu.php:25` |
| [`fluent_booking/settings_menu_items`](#fluentbookingsettingsmenuitems) | Core | 1 | `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:653` |
| [`fluent_booking/share_stats_data`](#fluentbookingsharestatsdata) | Core | 1 | `fluent-booking/app/Hooks/Scheduler/DailyScheduler.php:100` |
| [`fluent_booking/supported_featured`](#fluentbookingsupportedfeatured) | Core | 1 | `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:555` |
| [`fluent_booking/title_suffix`](#fluentbookingtitlesuffix) | Core | 1 | `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:517` |
| [`fluent_cart/admin_base_url`](#fluentcartadminbaseurl) | Core | 1 | `fluent-booking/app/Services/Integrations/FluentCart/CustomerProfileService.php:69` |

<a id="fluentbookingadminbaseurl"></a>

## `fluent_booking/admin_base_url`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:813`

**Example**

```php
add_filter('fluent_booking/admin_base_url', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingadminmenuitems"></a>

## `fluent_booking/admin_menu_items`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:280`

**Example**

```php
add_filter('fluent_booking/admin_menu_items', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingadminportalvars"></a>

## `fluent_booking/admin_portal_vars`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:284`

**Example**

```php
add_filter('fluent_booking/admin_portal_vars', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingadminvars"></a>

## `fluent_booking/admin_vars`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:503`

**Example**

```php
add_filter('fluent_booking/admin_vars', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingallowsharestats"></a>

## `fluent_booking/allow_share_stats`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Scheduler/DailyScheduler.php:71`

**Example**

```php
add_filter('fluent_booking/allow_share_stats', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingassetlistedslugs"></a>

## `fluent_booking/asset_listed_slugs`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 2

**Source locations**

- `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:340`
- `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:382`

**Example**

```php
add_filter('fluent_booking/asset_listed_slugs', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingbackendsanitizedvalues"></a>

## `fluent_booking/backend_sanitized_values`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1403`

**Example**

```php
add_filter('fluent_booking/backend_sanitized_values', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingdashboardnotices"></a>

## `fluent_booking/dashboard_notices`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:569`

**Example**

```php
add_filter('fluent_booking/dashboard_notices', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingdashboardwidgets"></a>

## `fluent_booking/dashboard_widgets`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Http/Controllers/ReportController.php:96`

**Example**

```php
add_filter('fluent_booking/dashboard_widgets', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingdataexportlimit"></a>

## `fluent_booking/data_export_limit`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Http/Controllers/SchedulesController.php:61`

**Example**

```php
add_filter('fluent_booking/data_export_limit', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingdefaultbookingfilters"></a>

## `fluent_booking/default_booking_filters`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:2606`

**Example**

```php
add_filter('fluent_booking/default_booking_filters', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingdefaultcoupondata"></a>

## `fluent_booking/default_coupon_data`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Modules/Coupon/CouponService.php:11`

**Example**

```php
add_filter('fluent_booking/default_coupon_data', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingdefaultcurrencysettings"></a>

## `fluent_booking/default_currency_settings`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/CurrenciesHelper.php:21`

**Example**

```php
add_filter('fluent_booking/default_currency_settings', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingdefaultemailnotificationsettings"></a>

## `fluent_booking/default_email_notification_settings`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1986`

**Example**

```php
add_filter('fluent_booking/default_email_notification_settings', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingdefaultpaginations"></a>

## `fluent_booking/default_paginations`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:2616`

**Example**

```php
add_filter('fluent_booking/default_paginations', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingdefaultsmsnotificationsettings"></a>

## `fluent_booking/default_sms_notification_settings`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Services/Integrations/Twilio/TwilioHelper.php:139`

**Example**

```php
add_filter('fluent_booking/default_sms_notification_settings', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingdefaulttermsandconditions"></a>

## `fluent_booking/default_terms_and_conditions`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1930`

**Example**

```php
add_filter('fluent_booking/default_terms_and_conditions', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingeditorshortcodesgroups"></a>

## `fluent_booking/editor_shortcodes_groups`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:2356`

**Example**

```php
add_filter('fluent_booking/editor_shortcodes_groups', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookinggeneralsettings"></a>

## `fluent_booking/general_settings`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Http/Controllers/SettingsController.php:92`

**Example**

```php
add_filter('fluent_booking/general_settings', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookinggetfeatures"></a>

## `fluent_booking/get_features`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:2739`

**Example**

```php
add_filter('fluent_booking/get_features', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookinggetgeneralintegrationfeed"></a>

## `fluent_booking/get_general_integration_feed_`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Http/Controllers/IntegrationSettingsController.php:293`

**Example**

```php
add_filter('fluent_booking/get_general_integration_feed_', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingglobalmodules"></a>

## `fluent_booking/global_modules`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/GlobalModules/GlobalModules.php:36`

**Example**

```php
add_filter('fluent_booking/global_modules', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingintegrationsmenuitems"></a>

## `fluent_booking/integrations_menu_items`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Http/Controllers/IntegrationSettingsController.php:55`

**Example**

```php
add_filter('fluent_booking/integrations_menu_items', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookinglicensegraceperioddays"></a>

## `fluent_booking/license_grace_period_days`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Http/Controllers/LicenseController.php:137`

**Example**

```php
add_filter('fluent_booking/license_grace_period_days', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingmaxperpage"></a>

## `fluent_booking/max_per_page`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:2854`

**Example**

```php
add_filter('fluent_booking/max_per_page', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingoptinenabled"></a>

## `fluent_booking/optin_enabled`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:169`

**Example**

```php
add_filter('fluent_booking/optin_enabled', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingproupgradebaseurl"></a>

## `fluent_booking/pro_upgrade_base_url`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:838`

**Example**

```php
add_filter('fluent_booking/pro_upgrade_base_url', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingrendertopmenubar"></a>

## `fluent_booking/render_top_menu_bar`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Views/admin/menu.php:25`

**Example**

```php
add_filter('fluent_booking/render_top_menu_bar', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingsettingsmenuitems"></a>

## `fluent_booking/settings_menu_items`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:653`

**Example**

```php
add_filter('fluent_booking/settings_menu_items', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingsharestatsdata"></a>

## `fluent_booking/share_stats_data`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Scheduler/DailyScheduler.php:100`

**Example**

```php
add_filter('fluent_booking/share_stats_data', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingsupportedfeatured"></a>

## `fluent_booking/supported_featured`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:555`

**Example**

```php
add_filter('fluent_booking/supported_featured', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingtitlesuffix"></a>

## `fluent_booking/title_suffix`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:517`

**Example**

```php
add_filter('fluent_booking/title_suffix', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentcartadminbaseurl"></a>

## `fluent_cart/admin_base_url`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Integrations/FluentCart/CustomerProfileService.php:69`

**Example**

```php
add_filter('fluent_cart/admin_base_url', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```
