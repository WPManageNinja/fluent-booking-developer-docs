---
title: Miscellaneous Actions
description: Hooks that did not match a more specific action category.
---

# Miscellaneous Actions

Hooks that did not match a more specific action category.

12 unique action hooks currently map to this category, across 14 call sites.

## Hook Inventory

| Hook | Edition | Call Sites | First Source |
| --- | --- | --- | --- |
| [`fluent_booking/availability_schedules_query`](#fluentbookingavailabilityschedulesquery) | Core | 1 | `fluent-booking/app/Http/Controllers/AvailabilityController.php:38` |
| [`fluent_booking/bookings_query`](#fluentbookingbookingsquery) | Core | 1 | `fluent-booking/app/Http/Controllers/BookingController.php:410` |
| [`fluent_booking/calendar`](#fluentbookingcalendar) | Core | 2 | `fluent-booking/app/Http/Controllers/CalendarController.php:134` |
| [`fluent_booking/calendar_slot`](#fluentbookingcalendarslot) | Core | 2 | `fluent-booking/app/Http/Controllers/CalendarController.php:126` |
| [`fluent_booking/format_booking_schedule`](#fluentbookingformatbookingschedule) | Core | 1 | `fluent-booking/app/Http/Controllers/SchedulesController.php:836` |
| [`fluent_booking/landing_page_event`](#fluentbookinglandingpageevent) | Core | 1 | `fluent-booking/app/Services/LandingPage/LandingPageHandler.php:157` |
| [`fluent_booking/processed_event`](#fluentbookingprocessedevent) | Core | 1 | `fluent-booking/app/Services/CalendarEventService.php:22` |
| [`fluent_booking/schedules_query`](#fluentbookingschedulesquery) | Core | 1 | `fluent-booking/app/Http/Controllers/SchedulesController.php:178` |
| [`fluent_booking/update_verification_failed`](#fluentbookingupdateverificationfailed) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Services/PluginManager/UpdateVerifier.php:443` |
| [`fluent_toolkit/auto_install_failed`](#fluenttoolkitautoinstallfailed) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Modules/MCP/ToolkitInstaller.php:103` |
| [`fluent_toolkit/do_auto_install`](#fluenttoolkitdoautoinstall) | Core | 1 | `fluent-booking/app/Http/Controllers/McpController.php:121` |
| [`fluent_toolkit/toolkit_installing`](#fluenttoolkittoolkitinstalling) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Modules/MCP/ToolkitInstaller.php:42` |

<a id="fluentbookingavailabilityschedulesquery"></a>

## `fluent_booking/availability_schedules_query`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Http/Controllers/AvailabilityController.php:38`

**Example**

```php
add_action('fluent_booking/availability_schedules_query', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingbookingsquery"></a>

## `fluent_booking/bookings_query`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Http/Controllers/BookingController.php:410`

**Example**

```php
add_action('fluent_booking/bookings_query', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingcalendar"></a>

## `fluent_booking/calendar`

- **Type:** action
- **Edition:** Core
- **Call sites:** 2

**Source locations**

- `fluent-booking/app/Http/Controllers/CalendarController.php:134`
- `fluent-booking/app/Http/Controllers/CalendarController.php:644`

**Example**

```php
add_action('fluent_booking/calendar', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingcalendarslot"></a>

## `fluent_booking/calendar_slot`

- **Type:** action
- **Edition:** Core
- **Call sites:** 2

**Source locations**

- `fluent-booking/app/Http/Controllers/CalendarController.php:126`
- `fluent-booking/app/Http/Controllers/CalendarController.php:504`

**Example**

```php
add_action('fluent_booking/calendar_slot', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingformatbookingschedule"></a>

## `fluent_booking/format_booking_schedule`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Http/Controllers/SchedulesController.php:836`

**Example**

```php
add_action('fluent_booking/format_booking_schedule', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookinglandingpageevent"></a>

## `fluent_booking/landing_page_event`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/LandingPage/LandingPageHandler.php:157`

**Example**

```php
add_action('fluent_booking/landing_page_event', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingprocessedevent"></a>

## `fluent_booking/processed_event`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/CalendarEventService.php:22`

**Example**

```php
add_action('fluent_booking/processed_event', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingschedulesquery"></a>

## `fluent_booking/schedules_query`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Http/Controllers/SchedulesController.php:178`

**Example**

```php
add_action('fluent_booking/schedules_query', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingupdateverificationfailed"></a>

## `fluent_booking/update_verification_failed`

- **Type:** action
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Services/PluginManager/UpdateVerifier.php:443`

**Example**

```php
add_action('fluent_booking/update_verification_failed', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluenttoolkitautoinstallfailed"></a>

## `fluent_toolkit/auto_install_failed`

- **Type:** action
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Modules/MCP/ToolkitInstaller.php:103`

**Example**

```php
add_action('fluent_toolkit/auto_install_failed', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluenttoolkitdoautoinstall"></a>

## `fluent_toolkit/do_auto_install`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Http/Controllers/McpController.php:121`

**Example**

```php
add_action('fluent_toolkit/do_auto_install', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluenttoolkittoolkitinstalling"></a>

## `fluent_toolkit/toolkit_installing`

- **Type:** action
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Modules/MCP/ToolkitInstaller.php:42`

**Example**

```php
add_action('fluent_toolkit/toolkit_installing', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```
