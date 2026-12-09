---
title: Miscellaneous Filters
description: Hooks that did not match a more specific filter category.
---

# Miscellaneous Filters

Hooks that did not match a more specific filter category.

20 unique filter hooks currently map to this category, across 30 call sites.

## Hook Inventory

| Hook | Edition | Call Sites | First Source |
| --- | --- | --- | --- |
| [`fluent_booking/host_view_page_vars`](#fluentbookinghostviewpagevars) | Core | 1 | `fluent-booking/app/Services/LandingPage/LandingPageHandler.php:185` |
| [`fluent_booking/i18n_date_time_config`](#fluentbookingi18ndatetimeconfig) | Core | 1 | `fluent-booking/app/Services/DateTimeHelper.php:516` |
| [`fluent_booking/is_new`](#fluentbookingisnew) | Core | 1 | `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:609` |
| [`fluent_booking/meeting_bookmarks`](#fluentbookingmeetingbookmarks) | Core | 1 | `fluent-booking/app/Models/Booking.php:1603` |
| [`fluent_booking/public_booking_url`](#fluentbookingpublicbookingurl) | Core | 3 | `fluent-booking/app/Models/Calendar.php:263` |
| [`fluent_booking/save_event_booking_field_`](#fluentbookingsaveeventbookingfield) | Core | 1 | `fluent-booking/app/Services/BookingFieldService.php:529` |
| [`fluent_booking/update_advanced_settings_validation_rule`](#fluentbookingupdateadvancedsettingsvalidationrule) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Http/Controllers/CalendarController.php:128` |
| [`fluent_booking/update_coupon_data`](#fluentbookingupdatecoupondata) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Modules/Coupon/Http/Controllers/CouponController.php:115` |
| [`fluent_booking/upload_folder_name`](#fluentbookinguploadfoldername) | Core | 3 | `fluent-booking/app/Services/Libs/FileSystem.php:28` |
| [`fluent_booking/user_search_meta_query_arguments`](#fluentbookingusersearchmetaqueryarguments) | Core | 2 | `fluent-booking/app/Http/Controllers/AdminController.php:37` |
| [`fluent_booking/validate_coupon_data`](#fluentbookingvalidatecoupondata) | <span class="pro-badge">PRO</span> | 2 | `fluent-booking-pro/app/Modules/Coupon/CouponModule.php:74` |
| [`fluent_booking/will_parse_redirect_url_value`](#fluentbookingwillparseredirecturlvalue) | Core | 1 | `fluent-booking/app/Models/Booking.php:1071` |
| [`fluent_calendar/global_booking_vars`](#fluentcalendarglobalbookingvars) | Core | 1 | `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:596` |
| [`fluent_calender/auto_booking_fluent_crm_sync`](#fluentcalenderautobookingfluentcrmsync) | Core | 1 | `fluent-booking/app/Models/Booking.php:87` |
| [`fluent_sl/api_request_query_params`](#fluentslapirequestqueryparams) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Services/PluginManager/PluginUpdater.php:266` |
| [`fluent_sl/updater_payload_`](#fluentslupdaterpayload) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Services/PluginManager/PluginUpdater.php:283` |
| [`fluent_toolkit/can_auto_install`](#fluenttoolkitcanautoinstall) | Core | 2 | `fluent-booking/app/Http/Controllers/McpController.php:100` |
| [`fluentcrm_funnel_will_process_`](#fluentcrmfunnelwillprocess) | Core | 4 | `fluent-booking/app/Services/Integrations/FluentCRM/BookingCompletedTrigger.php:103` |
| [`fluentform_stripe_request_headers`](#fluentformstriperequestheaders) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Services/Integrations/PaymentMethods/Stripe/API/ApiRequest.php:88` |
| [`fluentform/rendering_field_html_`](#fluentformrenderingfieldhtml) | Core | 1 | `fluent-booking/app/Services/Integrations/FluentForms/BookingElement.php:193` |

<a id="fluentbookinghostviewpagevars"></a>

## `fluent_booking/host_view_page_vars`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/LandingPage/LandingPageHandler.php:185`

**Example**

```php
add_filter('fluent_booking/host_view_page_vars', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingi18ndatetimeconfig"></a>

## `fluent_booking/i18n_date_time_config`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/DateTimeHelper.php:516`

**Example**

```php
add_filter('fluent_booking/i18n_date_time_config', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingisnew"></a>

## `fluent_booking/is_new`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:609`

**Example**

```php
add_filter('fluent_booking/is_new', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingmeetingbookmarks"></a>

## `fluent_booking/meeting_bookmarks`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Models/Booking.php:1603`

**Example**

```php
add_filter('fluent_booking/meeting_bookmarks', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingpublicbookingurl"></a>

## `fluent_booking/public_booking_url`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 3

**Source locations**

- `fluent-booking/app/Models/Calendar.php:263`
- `fluent-booking/app/Models/CalendarSlot.php:731`
- `fluent-booking/app/Services/Helper.php:733`

**Example**

```php
add_filter('fluent_booking/public_booking_url', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingsaveeventbookingfield"></a>

## `fluent_booking/save_event_booking_field_`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/BookingFieldService.php:529`

**Example**

```php
add_filter('fluent_booking/save_event_booking_field_', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingupdateadvancedsettingsvalidationrule"></a>

## `fluent_booking/update_advanced_settings_validation_rule`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Http/Controllers/CalendarController.php:128`

**Example**

```php
add_filter('fluent_booking/update_advanced_settings_validation_rule', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingupdatecoupondata"></a>

## `fluent_booking/update_coupon_data`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Modules/Coupon/Http/Controllers/CouponController.php:115`

**Example**

```php
add_filter('fluent_booking/update_coupon_data', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookinguploadfoldername"></a>

## `fluent_booking/upload_folder_name`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 3

**Source locations**

- `fluent-booking/app/Services/Libs/FileSystem.php:28`
- `fluent-booking/app/Services/Libs/FileSystem.php:46`
- `fluent-booking/app/Services/Libs/FileSystem.php:128`

**Example**

```php
add_filter('fluent_booking/upload_folder_name', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingusersearchmetaqueryarguments"></a>

## `fluent_booking/user_search_meta_query_arguments`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 2

**Source locations**

- `fluent-booking/app/Http/Controllers/AdminController.php:37`
- `fluent-booking/app/Http/Controllers/AdminController.php:60`

**Example**

```php
add_filter('fluent_booking/user_search_meta_query_arguments', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingvalidatecoupondata"></a>

## `fluent_booking/validate_coupon_data`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 2

**Source locations**

- `fluent-booking-pro/app/Modules/Coupon/CouponModule.php:74`
- `fluent-booking-pro/app/Modules/Coupon/CouponModule.php:203`

**Example**

```php
add_filter('fluent_booking/validate_coupon_data', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingwillparseredirecturlvalue"></a>

## `fluent_booking/will_parse_redirect_url_value`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Models/Booking.php:1071`

**Example**

```php
add_filter('fluent_booking/will_parse_redirect_url_value', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentcalendarglobalbookingvars"></a>

## `fluent_calendar/global_booking_vars`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:596`

**Example**

```php
add_filter('fluent_calendar/global_booking_vars', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentcalenderautobookingfluentcrmsync"></a>

## `fluent_calender/auto_booking_fluent_crm_sync`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Models/Booking.php:87`

**Example**

```php
add_filter('fluent_calender/auto_booking_fluent_crm_sync', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentslapirequestqueryparams"></a>

## `fluent_sl/api_request_query_params`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Services/PluginManager/PluginUpdater.php:266`

**Example**

```php
add_filter('fluent_sl/api_request_query_params', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentslupdaterpayload"></a>

## `fluent_sl/updater_payload_`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Services/PluginManager/PluginUpdater.php:283`

**Example**

```php
add_filter('fluent_sl/updater_payload_', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluenttoolkitcanautoinstall"></a>

## `fluent_toolkit/can_auto_install`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 2

**Source locations**

- `fluent-booking/app/Http/Controllers/McpController.php:100`
- `fluent-booking/app/Http/Controllers/McpController.php:221`

**Example**

```php
add_filter('fluent_toolkit/can_auto_install', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentcrmfunnelwillprocess"></a>

## `fluentcrm_funnel_will_process_`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 4

**Source locations**

- `fluent-booking/app/Services/Integrations/FluentCRM/BookingCompletedTrigger.php:103`
- `fluent-booking/app/Services/Integrations/FluentCRM/BookingRescheduledTrigger.php:103`
- `fluent-booking/app/Services/Integrations/FluentCRM/CancelBookingTrigger.php:105`
- `fluent-booking/app/Services/Integrations/FluentCRM/NewBookingTrigger.php:103`

**Example**

```php
add_filter('fluentcrm_funnel_will_process_', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentformstriperequestheaders"></a>

## `fluentform_stripe_request_headers`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Services/Integrations/PaymentMethods/Stripe/API/ApiRequest.php:88`

**Example**

```php
add_filter('fluentform_stripe_request_headers', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentformrenderingfieldhtml"></a>

## `fluentform/rendering_field_html_`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Integrations/FluentForms/BookingElement.php:193`

**Example**

```php
add_filter('fluentform/rendering_field_html_', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```
