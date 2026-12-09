---
title: Bookings & Scheduling Actions
description: Action hooks fired through the booking lifecycle — creation, confirmation, rescheduling, cancellation, and notes.
---

# Bookings & Scheduling Actions

Action hooks fired through the booking lifecycle — creation, confirmation, rescheduling, cancellation, and notes.

24 unique action hooks currently map to this category, across 147 call sites.

## Hook Inventory

| Hook | Edition | Call Sites | First Source |
| --- | --- | --- | --- |
| [`fluent_booking/after_booking_`](#fluentbookingafterbooking) | Core + <span class="pro-badge">PRO</span> | 7 | `fluent-booking/app/Http/Controllers/SchedulesController.php:375` |
| [`fluent_booking/after_booking_meta_update`](#fluentbookingafterbookingmetaupdate) | Core | 1 | `fluent-booking/app/Services/BookingService.php:291` |
| [`fluent_booking/after_booking_pending`](#fluentbookingafterbookingpending) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Services/Integrations/PaymentMethods/Offline/Offline.php:88` |
| [`fluent_booking/after_booking_rescheduled`](#fluentbookingafterbookingrescheduled) | Core | 1 | `fluent-booking/app/Services/RescheduleService.php:139` |
| [`fluent_booking/after_booking_scheduled`](#fluentbookingafterbookingscheduled) | Core + <span class="pro-badge">PRO</span> | 5 | `fluent-booking/app/Services/Integrations/FluentCart/Bootstrap.php:673` |
| [`fluent_booking/after_delete_booking`](#fluentbookingafterdeletebooking) | Core | 4 | `fluent-booking/app/Hooks/Handlers/CleanupHandlers/CalenderCleaner.php:81` |
| [`fluent_booking/after_patch_booking_`](#fluentbookingafterpatchbooking) | Core | 2 | `fluent-booking/app/Http/Controllers/SchedulesController.php:380` |
| [`fluent_booking/after_patch_booking_schedule`](#fluentbookingafterpatchbookingschedule) | Core | 1 | `fluent-booking/app/Http/Controllers/SchedulesController.php:378` |
| [`fluent_booking/before_booking`](#fluentbookingbeforebooking) | Core | 1 | `fluent-booking/app/Services/BookingService.php:57` |
| [`fluent_booking/before_delete_booking`](#fluentbookingbeforedeletebooking) | Core | 4 | `fluent-booking/app/Hooks/Handlers/CleanupHandlers/CalenderCleaner.php:79` |
| [`fluent_booking/before_patch_booking_schedule`](#fluentbookingbeforepatchbookingschedule) | Core | 1 | `fluent-booking/app/Http/Controllers/SchedulesController.php:236` |
| [`fluent_booking/booking_schedule`](#fluentbookingbookingschedule) | Core | 1 | `fluent-booking/app/Http/Controllers/SchedulesController.php:421` |
| [`fluent_booking/booking_schedule_`](#fluentbookingbookingschedule) | Core | 4 | `fluent-booking/app/Http/Controllers/SchedulesController.php:337` |
| [`fluent_booking/booking_schedule_auto_cancelled`](#fluentbookingbookingscheduleautocancelled) | Core | 2 | `fluent-booking/app/Hooks/Scheduler/FiveMinuteScheduler.php:81` |
| [`fluent_booking/booking_schedule_cancelled`](#fluentbookingbookingschedulecancelled) | Core | 2 | `fluent-booking/app/Models/Booking.php:862` |
| [`fluent_booking/booking_schedule_completed`](#fluentbookingbookingschedulecompleted) | Core | 1 | `fluent-booking/app/Hooks/Scheduler/FiveMinuteScheduler.php:49` |
| [`fluent_booking/booking_schedule_rejected`](#fluentbookingbookingschedulerejected) | Core | 1 | `fluent-booking/app/Models/Booking.php:898` |
| [`fluent_booking/log_booking_activity`](#fluentbookinglogbookingactivity) | Core + <span class="pro-badge">PRO</span> | 82 | `fluent-booking/app/Http/Controllers/SchedulesController.php:277` |
| [`fluent_booking/log_booking_note`](#fluentbookinglogbookingnote) | Core + <span class="pro-badge">PRO</span> | 11 | `fluent-booking/app/Http/Controllers/IntegrationManagerController.php:230` |
| [`fluent_booking/pre_after_booking_`](#fluentbookingpreafterbooking) | Core + <span class="pro-badge">PRO</span> | 7 | `fluent-booking/app/Http/Controllers/SchedulesController.php:371` |
| [`fluent_booking/pre_after_booking_scheduled`](#fluentbookingpreafterbookingscheduled) | Core + <span class="pro-badge">PRO</span> | 5 | `fluent-booking/app/Services/Integrations/FluentCart/Bootstrap.php:669` |
| [`fluent_booking/saving_addons`](#fluentbookingsavingaddons) | Core | 1 | `fluent-booking/app/Http/Controllers/SettingsController.php:255` |
| [`fluent_booking/short_code_render`](#fluentbookingshortcoderender) | Core | 1 | `fluent-booking/app/Views/public/calendar.php:21` |
| [`fluent_booking/starting_scheduling_ajax`](#fluentbookingstartingschedulingajax) | Core | 1 | `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:641` |

<a id="fluentbookingafterbooking"></a>

## `fluent_booking/after_booking_`

- **Type:** action
- **Edition:** Core + <span class="pro-badge">PRO</span>
- **Call sites:** 7

**Source locations**

- `fluent-booking/app/Http/Controllers/SchedulesController.php:375`
- `fluent-booking/app/Modules/MCP/Support/BookingWriter.php:744`
- `fluent-booking/app/Services/BookingService.php:84`
- `fluent-booking/app/Services/Integrations/FluentCart/Bootstrap.php:521`
- `fluent-booking/app/Services/Integrations/FluentForms/FluentFormInit.php:774`
- `fluent-booking-pro/app/Services/Integrations/PaymentMethods/BasePaymentMethod.php:639`
- `fluent-booking-pro/app/Services/Integrations/Woo/Bootstrap.php:311`

**Example**

```php
add_action('fluent_booking/after_booking_', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingafterbookingmetaupdate"></a>

## `fluent_booking/after_booking_meta_update`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/BookingService.php:291`

**Example**

```php
add_action('fluent_booking/after_booking_meta_update', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingafterbookingpending"></a>

## `fluent_booking/after_booking_pending`

- **Type:** action
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Services/Integrations/PaymentMethods/Offline/Offline.php:88`

**Example**

```php
add_action('fluent_booking/after_booking_pending', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingafterbookingrescheduled"></a>

## `fluent_booking/after_booking_rescheduled`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/RescheduleService.php:139`

**Example**

```php
add_action('fluent_booking/after_booking_rescheduled', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingafterbookingscheduled"></a>

## `fluent_booking/after_booking_scheduled`

- **Type:** action
- **Edition:** Core + <span class="pro-badge">PRO</span>
- **Call sites:** 5

**Source locations**

- `fluent-booking/app/Services/Integrations/FluentCart/Bootstrap.php:673`
- `fluent-booking-pro/app/Services/Integrations/PaymentMethods/BasePaymentMethod.php:728`
- `fluent-booking-pro/app/Services/Integrations/PaymentMethods/Offline/Offline.php:84`
- `fluent-booking-pro/app/Services/Integrations/PaymentMethods/Offline/Offline.php:190`
- `fluent-booking-pro/app/Services/Integrations/Woo/Bootstrap.php:467`

**Example**

```php
add_action('fluent_booking/after_booking_scheduled', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingafterdeletebooking"></a>

## `fluent_booking/after_delete_booking`

- **Type:** action
- **Edition:** Core
- **Call sites:** 4

**Source locations**

- `fluent-booking/app/Hooks/Handlers/CleanupHandlers/CalenderCleaner.php:81`
- `fluent-booking/app/Hooks/Handlers/CleanupHandlers/CalenderEventCleaner.php:33`
- `fluent-booking/app/Http/Controllers/SchedulesController.php:442`
- `fluent-booking/app/Http/Controllers/SchedulesController.php:451`

**Example**

```php
add_action('fluent_booking/after_delete_booking', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingafterpatchbooking"></a>

## `fluent_booking/after_patch_booking_`

- **Type:** action
- **Edition:** Core
- **Call sites:** 2

**Source locations**

- `fluent-booking/app/Http/Controllers/SchedulesController.php:380`
- `fluent-booking/app/Modules/MCP/Support/BookingWriter.php:988`

**Example**

```php
add_action('fluent_booking/after_patch_booking_', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingafterpatchbookingschedule"></a>

## `fluent_booking/after_patch_booking_schedule`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Http/Controllers/SchedulesController.php:378`

**Example**

```php
add_action('fluent_booking/after_patch_booking_schedule', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingbeforebooking"></a>

## `fluent_booking/before_booking`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/BookingService.php:57`

**Example**

```php
add_action('fluent_booking/before_booking', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingbeforedeletebooking"></a>

## `fluent_booking/before_delete_booking`

- **Type:** action
- **Edition:** Core
- **Call sites:** 4

**Source locations**

- `fluent-booking/app/Hooks/Handlers/CleanupHandlers/CalenderCleaner.php:79`
- `fluent-booking/app/Hooks/Handlers/CleanupHandlers/CalenderEventCleaner.php:31`
- `fluent-booking/app/Http/Controllers/SchedulesController.php:438`
- `fluent-booking/app/Http/Controllers/SchedulesController.php:449`

**Example**

```php
add_action('fluent_booking/before_delete_booking', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingbeforepatchbookingschedule"></a>

## `fluent_booking/before_patch_booking_schedule`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Http/Controllers/SchedulesController.php:236`

**Example**

```php
add_action('fluent_booking/before_patch_booking_schedule', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingbookingschedule"></a>

## `fluent_booking/booking_schedule`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Http/Controllers/SchedulesController.php:421`

**Example**

```php
add_action('fluent_booking/booking_schedule', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingbookingschedule"></a>

## `fluent_booking/booking_schedule_`

- **Type:** action
- **Edition:** Core
- **Call sites:** 4

**Source locations**

- `fluent-booking/app/Http/Controllers/SchedulesController.php:337`
- `fluent-booking/app/Http/Controllers/SchedulesController.php:369`
- `fluent-booking/app/Http/Controllers/SchedulesController.php:812`
- `fluent-booking/app/Modules/MCP/Support/BookingWriter.php:738`

**Example**

```php
add_action('fluent_booking/booking_schedule_', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingbookingscheduleautocancelled"></a>

## `fluent_booking/booking_schedule_auto_cancelled`

- **Type:** action
- **Edition:** Core
- **Call sites:** 2

**Source locations**

- `fluent-booking/app/Hooks/Scheduler/FiveMinuteScheduler.php:81`
- `fluent-booking/app/Hooks/Scheduler/FiveMinuteScheduler.php:124`

**Example**

```php
add_action('fluent_booking/booking_schedule_auto_cancelled', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingbookingschedulecancelled"></a>

## `fluent_booking/booking_schedule_cancelled`

- **Type:** action
- **Edition:** Core
- **Call sites:** 2

**Source locations**

- `fluent-booking/app/Models/Booking.php:862`
- `fluent-booking/app/Models/Booking.php:875`

**Example**

```php
add_action('fluent_booking/booking_schedule_cancelled', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingbookingschedulecompleted"></a>

## `fluent_booking/booking_schedule_completed`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Scheduler/FiveMinuteScheduler.php:49`

**Example**

```php
add_action('fluent_booking/booking_schedule_completed', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingbookingschedulerejected"></a>

## `fluent_booking/booking_schedule_rejected`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Models/Booking.php:898`

**Example**

```php
add_action('fluent_booking/booking_schedule_rejected', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookinglogbookingactivity"></a>

## `fluent_booking/log_booking_activity`

- **Type:** action
- **Edition:** Core + <span class="pro-badge">PRO</span>
- **Call sites:** 82

**Source locations**

- `fluent-booking/app/Http/Controllers/SchedulesController.php:277`
- `fluent-booking/app/Http/Controllers/SchedulesController.php:282`
- `fluent-booking/app/Http/Controllers/SchedulesController.php:352`
- `fluent-booking/app/Http/Controllers/SchedulesController.php:356`
- `fluent-booking/app/Modules/MCP/Support/BookingWriter.php:723`
- `fluent-booking/app/Modules/MCP/Support/BookingWriter.php:1453`
- `fluent-booking/app/Services/Integrations/FluentCart/Bootstrap.php:207`
- `fluent-booking/app/Services/Integrations/FluentCart/Bootstrap.php:393`
- `fluent-booking/app/Services/Integrations/FluentCart/Bootstrap.php:433`
- `fluent-booking/app/Services/Integrations/FluentCart/Bootstrap.php:468`
- _… and 72 more_

**Example**

```php
add_action('fluent_booking/log_booking_activity', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookinglogbookingnote"></a>

## `fluent_booking/log_booking_note`

- **Type:** action
- **Edition:** Core + <span class="pro-badge">PRO</span>
- **Call sites:** 11

**Source locations**

- `fluent-booking/app/Http/Controllers/IntegrationManagerController.php:230`
- `fluent-booking/app/Services/EmailNotificationService.php:605`
- `fluent-booking-pro/app/Services/Integrations/Twilio/Bootstrap.php:336`
- `fluent-booking-pro/app/Services/Integrations/Twilio/Bootstrap.php:357`
- `fluent-booking-pro/app/Services/Integrations/Twilio/Bootstrap.php:397`
- `fluent-booking-pro/app/Services/Integrations/Twilio/Bootstrap.php:417`
- `fluent-booking-pro/app/Services/Integrations/Twilio/Bootstrap.php:502`
- `fluent-booking-pro/app/Services/Integrations/Twilio/Bootstrap.php:579`
- `fluent-booking-pro/app/Services/Integrations/Twilio/Bootstrap.php:602`
- `fluent-booking-pro/app/Services/Integrations/Twilio/Bootstrap.php:699`
- _… and 1 more_

**Example**

```php
add_action('fluent_booking/log_booking_note', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingpreafterbooking"></a>

## `fluent_booking/pre_after_booking_`

- **Type:** action
- **Edition:** Core + <span class="pro-badge">PRO</span>
- **Call sites:** 7

**Source locations**

- `fluent-booking/app/Http/Controllers/SchedulesController.php:371`
- `fluent-booking/app/Modules/MCP/Support/BookingWriter.php:740`
- `fluent-booking/app/Services/BookingService.php:75`
- `fluent-booking/app/Services/Integrations/FluentCart/Bootstrap.php:519`
- `fluent-booking/app/Services/Integrations/FluentForms/FluentFormInit.php:770`
- `fluent-booking-pro/app/Services/Integrations/PaymentMethods/BasePaymentMethod.php:635`
- `fluent-booking-pro/app/Services/Integrations/Woo/Bootstrap.php:309`

**Example**

```php
add_action('fluent_booking/pre_after_booking_', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingpreafterbookingscheduled"></a>

## `fluent_booking/pre_after_booking_scheduled`

- **Type:** action
- **Edition:** Core + <span class="pro-badge">PRO</span>
- **Call sites:** 5

**Source locations**

- `fluent-booking/app/Services/Integrations/FluentCart/Bootstrap.php:669`
- `fluent-booking-pro/app/Services/Integrations/PaymentMethods/BasePaymentMethod.php:724`
- `fluent-booking-pro/app/Services/Integrations/PaymentMethods/Offline/Offline.php:80`
- `fluent-booking-pro/app/Services/Integrations/PaymentMethods/Offline/Offline.php:186`
- `fluent-booking-pro/app/Services/Integrations/Woo/Bootstrap.php:463`

**Example**

```php
add_action('fluent_booking/pre_after_booking_scheduled', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingsavingaddons"></a>

## `fluent_booking/saving_addons`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Http/Controllers/SettingsController.php:255`

**Example**

```php
add_action('fluent_booking/saving_addons', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingshortcoderender"></a>

## `fluent_booking/short_code_render`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Views/public/calendar.php:21`

**Example**

```php
add_action('fluent_booking/short_code_render', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingstartingschedulingajax"></a>

## `fluent_booking/starting_scheduling_ajax`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:641`

**Example**

```php
add_action('fluent_booking/starting_scheduling_ajax', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```
