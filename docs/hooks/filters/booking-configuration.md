---
title: Booking Configuration Filters
description: Filters that shape booking data, fields, exports, and confirmation/rescheduling responses.
---

# Booking Configuration Filters

Filters that shape booking data, fields, exports, and confirmation/rescheduling responses.

31 unique filter hooks currently map to this category, across 34 call sites.

## Hook Inventory

| Hook | Edition | Call Sites | First Source |
| --- | --- | --- | --- |
| [`fluent_booking/after_booking_data`](#fluentbookingafterbookingdata) | Core | 1 | `fluent-booking/app/Services/BookingService.php:72` |
| [`fluent_booking/booked_events`](#fluentbookingbookedevents) | Core | 1 | `fluent-booking/app/Services/TimeSlotService.php:312` |
| [`fluent_booking/booking_confirmation_page_title`](#fluentbookingbookingconfirmationpagetitle) | Core | 1 | `fluent-booking/app/Services/LandingPage/LandingPageHandler.php:238` |
| [`fluent_booking/booking_confirmation_page_vars`](#fluentbookingbookingconfirmationpagevars) | Core | 1 | `fluent-booking/app/Services/LandingPage/LandingPageHandler.php:347` |
| [`fluent_booking/booking_confirmation_response`](#fluentbookingbookingconfirmationresponse) | Core | 1 | `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:900` |
| [`fluent_booking/booking_data`](#fluentbookingbookingdata) | Core | 1 | `fluent-booking/app/Services/BookingService.php:38` |
| [`fluent_booking/booking_export_columns`](#fluentbookingbookingexportcolumns) | Core | 1 | `fluent-booking/app/Http/Controllers/SchedulesController.php:102` |
| [`fluent_booking/booking_export_row`](#fluentbookingbookingexportrow) | Core | 1 | `fluent-booking/app/Http/Controllers/SchedulesController.php:91` |
| [`fluent_booking/booking_fields`](#fluentbookingbookingfields) | Core | 1 | `fluent-booking/app/Services/BookingFieldService.php:265` |
| [`fluent_booking/booking_meeting_title`](#fluentbookingbookingmeetingtitle) | Core | 1 | `fluent-booking/app/Models/Booking.php:945` |
| [`fluent_booking/booking_meta_info_main_meta`](#fluentbookingbookingmetainfomainmeta) | Core | 1 | `fluent-booking/app/Http/Controllers/SchedulesController.php:585` |
| [`fluent_booking/booking_meta_info_main_meta_`](#fluentbookingbookingmetainfomainmeta) | Core | 1 | `fluent-booking/app/Http/Controllers/SchedulesController.php:586` |
| [`fluent_booking/booking_per_page_options`](#fluentbookingbookingperpageoptions) | Core | 1 | `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:365` |
| [`fluent_booking/booking_period_options`](#fluentbookingbookingperiodoptions) | Core | 1 | `fluent-booking/app/Services/Helper.php:1793` |
| [`fluent_booking/booking_receipt_landing_base_url`](#fluentbookingbookingreceiptlandingbaseurl) | Core | 1 | `fluent-booking/app/Services/Helper.php:2642` |
| [`fluent_booking/booking_rescheduled_response`](#fluentbookingbookingrescheduledresponse) | Core | 1 | `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:504` |
| [`fluent_booking/booking_status_changing_times_schema`](#fluentbookingbookingstatuschangingtimesschema) | Core | 1 | `fluent-booking/app/Services/Helper.php:1735` |
| [`fluent_booking/booking_webhook_request`](#fluentbookingbookingwebhookrequest) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Services/Integrations/Webhook/WebhookIntegration.php:141` |
| [`fluent_booking/buffer_times_schema`](#fluentbookingbuffertimesschema) | Core | 1 | `fluent-booking/app/Services/Helper.php:1635` |
| [`fluent_booking/custom_fields_types`](#fluentbookingcustomfieldstypes) | Core | 1 | `fluent-booking/app/Services/Helper.php:1866` |
| [`fluent_booking/enforce_phone_validation`](#fluentbookingenforcephonevalidation) | Core | 1 | `fluent-booking/app/Services/Helper.php:1207` |
| [`fluent_booking/exporting_booking_data_csv`](#fluentbookingexportingbookingdatacsv) | Core | 1 | `fluent-booking/app/Hooks/Handlers/DataExporter.php:117` |
| [`fluent_booking/file_upload_validation_rules_data`](#fluentbookingfileuploadvalidationrulesdata) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Hooks/Handlers/UploadHandler.php:99` |
| [`fluent_booking/initialize_booking_data`](#fluentbookinginitializebookingdata) | Core | 2 | `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:790` |
| [`fluent_booking/payment_coupon_field`](#fluentbookingpaymentcouponfield) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Services/Integrations/PaymentMethods/PaymentHelper.php:209` |
| [`fluent_booking/phone_max_digits`](#fluentbookingphonemaxdigits) | Core | 1 | `fluent-booking/app/Services/Helper.php:1224` |
| [`fluent_booking/phone_min_digits`](#fluentbookingphonemindigits) | Core | 1 | `fluent-booking/app/Services/Helper.php:1223` |
| [`fluent_booking/pre_schedule_validation_error`](#fluentbookingpreschedulevalidationerror) | Core | 1 | `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:654` |
| [`fluent_booking/schedule_custom_field_data`](#fluentbookingschedulecustomfielddata) | Core | 2 | `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:744` |
| [`fluent_booking/schedule_receipt_data`](#fluentbookingschedulereceiptdata) | Core | 1 | `fluent-booking/app/Services/BookingService.php:447` |
| [`fluent_booking/schedule_validation_rules_data`](#fluentbookingschedulevalidationrulesdata) | Core | 2 | `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:729` |

<a id="fluentbookingafterbookingdata"></a>

## `fluent_booking/after_booking_data`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/BookingService.php:72`

**Example**

```php
add_filter('fluent_booking/after_booking_data', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingbookedevents"></a>

## `fluent_booking/booked_events`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/TimeSlotService.php:312`

**Example**

```php
add_filter('fluent_booking/booked_events', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingbookingconfirmationpagetitle"></a>

## `fluent_booking/booking_confirmation_page_title`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/LandingPage/LandingPageHandler.php:238`

**Example**

```php
add_filter('fluent_booking/booking_confirmation_page_title', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingbookingconfirmationpagevars"></a>

## `fluent_booking/booking_confirmation_page_vars`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/LandingPage/LandingPageHandler.php:347`

**Example**

```php
add_filter('fluent_booking/booking_confirmation_page_vars', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingbookingconfirmationresponse"></a>

## `fluent_booking/booking_confirmation_response`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:900`

**Example**

```php
add_filter('fluent_booking/booking_confirmation_response', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingbookingdata"></a>

## `fluent_booking/booking_data`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/BookingService.php:38`

**Example**

```php
add_filter('fluent_booking/booking_data', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingbookingexportcolumns"></a>

## `fluent_booking/booking_export_columns`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Http/Controllers/SchedulesController.php:102`

**Example**

```php
add_filter('fluent_booking/booking_export_columns', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingbookingexportrow"></a>

## `fluent_booking/booking_export_row`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Http/Controllers/SchedulesController.php:91`

**Example**

```php
add_filter('fluent_booking/booking_export_row', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingbookingfields"></a>

## `fluent_booking/booking_fields`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/BookingFieldService.php:265`

**Example**

```php
add_filter('fluent_booking/booking_fields', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingbookingmeetingtitle"></a>

## `fluent_booking/booking_meeting_title`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Models/Booking.php:945`

**Example**

```php
add_filter('fluent_booking/booking_meeting_title', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingbookingmetainfomainmeta"></a>

## `fluent_booking/booking_meta_info_main_meta`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Http/Controllers/SchedulesController.php:585`

**Example**

```php
add_filter('fluent_booking/booking_meta_info_main_meta', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingbookingmetainfomainmeta"></a>

## `fluent_booking/booking_meta_info_main_meta_`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Http/Controllers/SchedulesController.php:586`

**Example**

```php
add_filter('fluent_booking/booking_meta_info_main_meta_', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingbookingperpageoptions"></a>

## `fluent_booking/booking_per_page_options`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:365`

**Example**

```php
add_filter('fluent_booking/booking_per_page_options', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingbookingperiodoptions"></a>

## `fluent_booking/booking_period_options`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1793`

**Example**

```php
add_filter('fluent_booking/booking_period_options', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingbookingreceiptlandingbaseurl"></a>

## `fluent_booking/booking_receipt_landing_base_url`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:2642`

**Example**

```php
add_filter('fluent_booking/booking_receipt_landing_base_url', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingbookingrescheduledresponse"></a>

## `fluent_booking/booking_rescheduled_response`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:504`

**Example**

```php
add_filter('fluent_booking/booking_rescheduled_response', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingbookingstatuschangingtimesschema"></a>

## `fluent_booking/booking_status_changing_times_schema`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1735`

**Example**

```php
add_filter('fluent_booking/booking_status_changing_times_schema', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingbookingwebhookrequest"></a>

## `fluent_booking/booking_webhook_request`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Services/Integrations/Webhook/WebhookIntegration.php:141`

**Example**

```php
add_filter('fluent_booking/booking_webhook_request', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingbuffertimesschema"></a>

## `fluent_booking/buffer_times_schema`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1635`

**Example**

```php
add_filter('fluent_booking/buffer_times_schema', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingcustomfieldstypes"></a>

## `fluent_booking/custom_fields_types`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1866`

**Example**

```php
add_filter('fluent_booking/custom_fields_types', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingenforcephonevalidation"></a>

## `fluent_booking/enforce_phone_validation`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1207`

**Example**

```php
add_filter('fluent_booking/enforce_phone_validation', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingexportingbookingdatacsv"></a>

## `fluent_booking/exporting_booking_data_csv`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Handlers/DataExporter.php:117`

**Example**

```php
add_filter('fluent_booking/exporting_booking_data_csv', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingfileuploadvalidationrulesdata"></a>

## `fluent_booking/file_upload_validation_rules_data`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Hooks/Handlers/UploadHandler.php:99`

**Example**

```php
add_filter('fluent_booking/file_upload_validation_rules_data', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookinginitializebookingdata"></a>

## `fluent_booking/initialize_booking_data`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 2

**Source locations**

- `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:790`
- `fluent-booking/app/Http/Controllers/BookingController.php:170`

**Example**

```php
add_filter('fluent_booking/initialize_booking_data', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingpaymentcouponfield"></a>

## `fluent_booking/payment_coupon_field`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Services/Integrations/PaymentMethods/PaymentHelper.php:209`

**Example**

```php
add_filter('fluent_booking/payment_coupon_field', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingphonemaxdigits"></a>

## `fluent_booking/phone_max_digits`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1224`

**Example**

```php
add_filter('fluent_booking/phone_max_digits', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingphonemindigits"></a>

## `fluent_booking/phone_min_digits`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1223`

**Example**

```php
add_filter('fluent_booking/phone_min_digits', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingpreschedulevalidationerror"></a>

## `fluent_booking/pre_schedule_validation_error`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:654`

**Example**

```php
add_filter('fluent_booking/pre_schedule_validation_error', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingschedulecustomfielddata"></a>

## `fluent_booking/schedule_custom_field_data`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 2

**Source locations**

- `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:744`
- `fluent-booking/app/Http/Controllers/BookingController.php:154`

**Example**

```php
add_filter('fluent_booking/schedule_custom_field_data', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingschedulereceiptdata"></a>

## `fluent_booking/schedule_receipt_data`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/BookingService.php:447`

**Example**

```php
add_filter('fluent_booking/schedule_receipt_data', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingschedulevalidationrulesdata"></a>

## `fluent_booking/schedule_validation_rules_data`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 2

**Source locations**

- `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:729`
- `fluent-booking/app/Http/Controllers/BookingController.php:137`

**Example**

```php
add_filter('fluent_booking/schedule_validation_rules_data', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```
