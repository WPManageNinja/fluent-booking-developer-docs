---
title: Display & Templates Filters
description: Filters affecting front-end templates, html output, landing pages, and receipt rendering.
---

# Display & Templates Filters

Filters affecting front-end templates, html output, landing pages, and receipt rendering.

18 unique filter hooks currently map to this category, across 19 call sites.

## Hook Inventory

| Hook | Edition | Call Sites | First Source |
| --- | --- | --- | --- |
| [`fluent_booking/add_to_calendar_html`](#fluentbookingaddtocalendarhtml) | Core | 1 | `fluent-booking/app/Services/Helper.php:2136` |
| [`fluent_booking/allowed_html_tags`](#fluentbookingallowedhtmltags) | Core | 1 | `fluent-booking/app/Services/Helper.php:1371` |
| [`fluent_booking/author_photo`](#fluentbookingauthorphoto) | Core | 1 | `fluent-booking/app/Services/Helper.php:2698` |
| [`fluent_booking/confirm_and_reject_button_html`](#fluentbookingconfirmandrejectbuttonhtml) | Core | 1 | `fluent-booking/app/Services/Helper.php:2145` |
| [`fluent_booking/front_app_show_footer`](#fluentbookingfrontappshowfooter) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Views/front-app.php:151` |
| [`fluent_booking/get_iframe_html`](#fluentbookinggetiframehtml) | Core | 1 | `fluent-booking/app/Services/Helper.php:2152` |
| [`fluent_booking/get_location_fields`](#fluentbookinggetlocationfields) | Core | 1 | `fluent-booking/app/Models/CalendarSlot.php:782` |
| [`fluent_booking/is_rtl`](#fluentbookingisrtl) | Core | 1 | `fluent-booking/app/Services/Helper.php:2690` |
| [`fluent_booking/location_details_html`](#fluentbookinglocationdetailshtml) | Core | 1 | `fluent-booking/app/Models/Booking.php:558` |
| [`fluent_booking/location_details_text`](#fluentbookinglocationdetailstext) | Core | 1 | `fluent-booking/app/Models/Booking.php:584` |
| [`fluent_booking/location_icon_heading_html`](#fluentbookinglocationiconheadinghtml) | Core | 1 | `fluent-booking/app/Services/LocationService.php:73` |
| [`fluent_booking/login_header`](#fluentbookingloginheader) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Hooks/Handlers/FrontendRenderer.php:336` |
| [`fluent_booking/payment_receipt_html`](#fluentbookingpaymentreceipthtml) | Core | 2 | `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:435` |
| [`fluent_booking/payment_receipt/pre_render_footer`](#fluentbookingpaymentreceiptprerenderfooter) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Services/ReceiptHelper.php:94` |
| [`fluent_booking/payment_receipt/pre_render_header`](#fluentbookingpaymentreceiptprerenderheader) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Services/ReceiptHelper.php:80` |
| [`fluent_booking/payment_receipt/pre_render_item_details`](#fluentbookingpaymentreceiptprerenderitemdetails) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Services/ReceiptHelper.php:129` |
| [`fluent_booking/payment_receipt/pre_render_payment_info`](#fluentbookingpaymentreceiptprerenderpaymentinfo) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Services/ReceiptHelper.php:108` |
| [`fluent_booking/payment_receipt/pre_render_submission_details`](#fluentbookingpaymentreceiptprerendersubmissiondetails) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Services/ReceiptHelper.php:152` |

<a id="fluentbookingaddtocalendarhtml"></a>

## `fluent_booking/add_to_calendar_html`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:2136`

**Example**

```php
add_filter('fluent_booking/add_to_calendar_html', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingallowedhtmltags"></a>

## `fluent_booking/allowed_html_tags`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1371`

**Example**

```php
add_filter('fluent_booking/allowed_html_tags', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingauthorphoto"></a>

## `fluent_booking/author_photo`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:2698`

**Example**

```php
add_filter('fluent_booking/author_photo', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingconfirmandrejectbuttonhtml"></a>

## `fluent_booking/confirm_and_reject_button_html`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:2145`

**Example**

```php
add_filter('fluent_booking/confirm_and_reject_button_html', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingfrontappshowfooter"></a>

## `fluent_booking/front_app_show_footer`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Views/front-app.php:151`

**Example**

```php
add_filter('fluent_booking/front_app_show_footer', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookinggetiframehtml"></a>

## `fluent_booking/get_iframe_html`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:2152`

**Example**

```php
add_filter('fluent_booking/get_iframe_html', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookinggetlocationfields"></a>

## `fluent_booking/get_location_fields`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Models/CalendarSlot.php:782`

**Example**

```php
add_filter('fluent_booking/get_location_fields', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingisrtl"></a>

## `fluent_booking/is_rtl`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:2690`

**Example**

```php
add_filter('fluent_booking/is_rtl', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookinglocationdetailshtml"></a>

## `fluent_booking/location_details_html`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Models/Booking.php:558`

**Example**

```php
add_filter('fluent_booking/location_details_html', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookinglocationdetailstext"></a>

## `fluent_booking/location_details_text`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Models/Booking.php:584`

**Example**

```php
add_filter('fluent_booking/location_details_text', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookinglocationiconheadinghtml"></a>

## `fluent_booking/location_icon_heading_html`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/LocationService.php:73`

**Example**

```php
add_filter('fluent_booking/location_icon_heading_html', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingloginheader"></a>

## `fluent_booking/login_header`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Hooks/Handlers/FrontendRenderer.php:336`

**Example**

```php
add_filter('fluent_booking/login_header', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingpaymentreceipthtml"></a>

## `fluent_booking/payment_receipt_html`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 2

**Source locations**

- `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:435`
- `fluent-booking/app/Services/EditorShortCodeParser.php:495`

**Example**

```php
add_filter('fluent_booking/payment_receipt_html', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingpaymentreceiptprerenderfooter"></a>

## `fluent_booking/payment_receipt/pre_render_footer`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Services/ReceiptHelper.php:94`

**Example**

```php
add_filter('fluent_booking/payment_receipt/pre_render_footer', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingpaymentreceiptprerenderheader"></a>

## `fluent_booking/payment_receipt/pre_render_header`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Services/ReceiptHelper.php:80`

**Example**

```php
add_filter('fluent_booking/payment_receipt/pre_render_header', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingpaymentreceiptprerenderitemdetails"></a>

## `fluent_booking/payment_receipt/pre_render_item_details`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Services/ReceiptHelper.php:129`

**Example**

```php
add_filter('fluent_booking/payment_receipt/pre_render_item_details', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingpaymentreceiptprerenderpaymentinfo"></a>

## `fluent_booking/payment_receipt/pre_render_payment_info`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Services/ReceiptHelper.php:108`

**Example**

```php
add_filter('fluent_booking/payment_receipt/pre_render_payment_info', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingpaymentreceiptprerendersubmissiondetails"></a>

## `fluent_booking/payment_receipt/pre_render_submission_details`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Services/ReceiptHelper.php:152`

**Example**

```php
add_filter('fluent_booking/payment_receipt/pre_render_submission_details', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```
