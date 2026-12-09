---
title: Availability & Slots Filters
description: Filters affecting availability schedules, slot computation, and fallback timezone behavior.
---

# Availability & Slots Filters

Filters affecting availability schedules, slot computation, and fallback timezone behavior.

16 unique filter hooks currently map to this category, across 20 call sites.

## Hook Inventory

| Hook | Edition | Call Sites | First Source |
| --- | --- | --- | --- |
| [`fluent_booking/availability_schedule_options`](#fluentbookingavailabilityscheduleoptions) | Core | 1 | `fluent-booking/app/Services/AvailabilityService.php:216` |
| [`fluent_booking/available_date_formats`](#fluentbookingavailabledateformats) | Core | 1 | `fluent-booking/app/Services/DateTimeHelper.php:317` |
| [`fluent_booking/available_slots_for_view`](#fluentbookingavailableslotsforview) | Core + <span class="pro-badge">PRO</span> | 3 | `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:1019` |
| [`fluent_booking/fallback_timezone`](#fluentbookingfallbacktimezone) | Core | 1 | `fluent-booking/app/Services/DateTimeHelper.php:173` |
| [`fluent_booking/local_booked_events`](#fluentbookinglocalbookedevents) | Core | 1 | `fluent-booking/app/Services/TimeSlotService.php:306` |
| [`fluent_booking/manual_offset_timezone`](#fluentbookingmanualoffsettimezone) | Core | 1 | `fluent-booking/app/Services/DateTimeHelper.php:142` |
| [`fluent_booking/max_booking_duration_minutes`](#fluentbookingmaxbookingdurationminutes) | Core | 1 | `fluent-booking/app/Services/TimeSlotService.php:284` |
| [`fluent_booking/meeting_durations_schema`](#fluentbookingmeetingdurationsschema) | Core | 1 | `fluent-booking/app/Services/Helper.php:1514` |
| [`fluent_booking/meeting_multi_durations_schema`](#fluentbookingmeetingmultidurationsschema) | Core | 1 | `fluent-booking/app/Services/Helper.php:1540` |
| [`fluent_booking/override_select_times_schema`](#fluentbookingoverrideselecttimesschema) | Core | 1 | `fluent-booking/app/Services/Helper.php:1813` |
| [`fluent_booking/recurring_default_occurrence`](#fluentbookingrecurringdefaultoccurrence) | <span class="pro-badge">PRO</span> | 1 | `fluent-booking-pro/app/Hooks/Handlers/RecurringEventHandler.php:142` |
| [`fluent_booking/remote_booked_events`](#fluentbookingremotebookedevents) | Core | 2 | `fluent-booking/app/Modules/MCP/Support/AvailabilityDiagnostics.php:536` |
| [`fluent_booking/skip_no_conflict`](#fluentbookingskipnoconflict) | Core | 2 | `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:329` |
| [`fluent_booking/slot_intervals_schema`](#fluentbookingslotintervalsschema) | Core | 1 | `fluent-booking/app/Services/Helper.php:1681` |
| [`fluent_booking/week_select_times_schema`](#fluentbookingweekselecttimesschema) | Core | 1 | `fluent-booking/app/Services/Helper.php:1804` |
| [`fluent_booking/weekly_schedule_schema`](#fluentbookingweeklyscheduleschema) | Core | 1 | `fluent-booking/app/Services/Helper.php:1822` |

<a id="fluentbookingavailabilityscheduleoptions"></a>

## `fluent_booking/availability_schedule_options`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/AvailabilityService.php:216`

**Example**

```php
add_filter('fluent_booking/availability_schedule_options', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingavailabledateformats"></a>

## `fluent_booking/available_date_formats`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/DateTimeHelper.php:317`

**Example**

```php
add_filter('fluent_booking/available_date_formats', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingavailableslotsforview"></a>

## `fluent_booking/available_slots_for_view`

- **Type:** filter
- **Edition:** Core + <span class="pro-badge">PRO</span>
- **Call sites:** 3

**Source locations**

- `fluent-booking/app/Hooks/Handlers/FrontEndHandler.php:1019`
- `fluent-booking/app/Http/Controllers/BookingController.php:374`
- `fluent-booking-pro/app/Modules/SingleEvent/SingleEventController.php:126`

**Example**

```php
add_filter('fluent_booking/available_slots_for_view', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingfallbacktimezone"></a>

## `fluent_booking/fallback_timezone`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/DateTimeHelper.php:173`

**Example**

```php
add_filter('fluent_booking/fallback_timezone', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookinglocalbookedevents"></a>

## `fluent_booking/local_booked_events`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/TimeSlotService.php:306`

**Example**

```php
add_filter('fluent_booking/local_booked_events', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingmanualoffsettimezone"></a>

## `fluent_booking/manual_offset_timezone`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/DateTimeHelper.php:142`

**Example**

```php
add_filter('fluent_booking/manual_offset_timezone', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingmaxbookingdurationminutes"></a>

## `fluent_booking/max_booking_duration_minutes`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/TimeSlotService.php:284`

**Example**

```php
add_filter('fluent_booking/max_booking_duration_minutes', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingmeetingdurationsschema"></a>

## `fluent_booking/meeting_durations_schema`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1514`

**Example**

```php
add_filter('fluent_booking/meeting_durations_schema', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingmeetingmultidurationsschema"></a>

## `fluent_booking/meeting_multi_durations_schema`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1540`

**Example**

```php
add_filter('fluent_booking/meeting_multi_durations_schema', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingoverrideselecttimesschema"></a>

## `fluent_booking/override_select_times_schema`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1813`

**Example**

```php
add_filter('fluent_booking/override_select_times_schema', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingrecurringdefaultoccurrence"></a>

## `fluent_booking/recurring_default_occurrence`

- **Type:** filter
- **Edition:** <span class="pro-badge">PRO</span>
- **Call sites:** 1

**Source locations**

- `fluent-booking-pro/app/Hooks/Handlers/RecurringEventHandler.php:142`

**Example**

```php
add_filter('fluent_booking/recurring_default_occurrence', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingremotebookedevents"></a>

## `fluent_booking/remote_booked_events`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 2

**Source locations**

- `fluent-booking/app/Modules/MCP/Support/AvailabilityDiagnostics.php:536`
- `fluent-booking/app/Services/TimeSlotService.php:308`

**Example**

```php
add_filter('fluent_booking/remote_booked_events', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingskipnoconflict"></a>

## `fluent_booking/skip_no_conflict`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 2

**Source locations**

- `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:329`
- `fluent-booking/app/Hooks/Handlers/AdminMenuHandler.php:371`

**Example**

```php
add_filter('fluent_booking/skip_no_conflict', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingslotintervalsschema"></a>

## `fluent_booking/slot_intervals_schema`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1681`

**Example**

```php
add_filter('fluent_booking/slot_intervals_schema', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingweekselecttimesschema"></a>

## `fluent_booking/week_select_times_schema`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1804`

**Example**

```php
add_filter('fluent_booking/week_select_times_schema', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingweeklyscheduleschema"></a>

## `fluent_booking/weekly_schedule_schema`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1822`

**Example**

```php
add_filter('fluent_booking/weekly_schedule_schema', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```
