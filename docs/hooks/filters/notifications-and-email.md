---
title: Notifications & Email Filters
description: Filters over the notification feeds, the mailer, the sender addresses, and the rules that mute a notification.
---

# Notifications & Email Filters

Filters over the notification feeds, the mailer, the sender addresses, and the rules that mute a notification.

8 unique filter hooks currently map to this category, across 8 call sites.

## Hook Inventory

| Hook | Edition | Call Sites | First Source |
| --- | --- | --- | --- |
| [`fluent_booking/global_notification_active_types`](#fluentbookingglobalnotificationactivetypes) | Core | 1 | `fluent-booking/app/Hooks/Handlers/GlobalNotificationHandler.php:87` |
| [`fluent_booking/global_notification_feed_`](#fluentbookingglobalnotificationfeed) | Core | 1 | `fluent-booking/app/Services/Integrations/CalendarIntegrationService.php:196` |
| [`fluent_booking/global_notification_types`](#fluentbookingglobalnotificationtypes) | Core | 1 | `fluent-booking/app/Services/Integrations/CalendarIntegrationService.php:166` |
| [`fluent_booking/late_payment_email`](#fluentbookinglatepaymentemail) | Core | 1 | `fluent-booking/app/Services/Helper.php:1975` |
| [`fluent_booking/mail`](#fluentbookingmail) | Core | 1 | `fluent-booking/app/Services/Mailer.php:56` |
| [`fluent_booking/notifying_async_`](#fluentbookingnotifyingasync) | Core | 1 | `fluent-booking/app/Hooks/Handlers/GlobalNotificationHandler.php:117` |
| [`fluent_booking/suppress_notifications`](#fluentbookingsuppressnotifications) | Core | 1 | `fluent-booking/app/Services/NotificationGate.php:65` |
| [`fluent_booking/verfied_email_senders`](#fluentbookingverfiedemailsenders) | Core | 1 | `fluent-booking/app/Services/Helper.php:2637` |

<a id="fluentbookingglobalnotificationactivetypes"></a>

## `fluent_booking/global_notification_active_types`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Handlers/GlobalNotificationHandler.php:87`

**Example**

```php
add_filter('fluent_booking/global_notification_active_types', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingglobalnotificationfeed"></a>

## `fluent_booking/global_notification_feed_`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Integrations/CalendarIntegrationService.php:196`

**Example**

```php
add_filter('fluent_booking/global_notification_feed_', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingglobalnotificationtypes"></a>

## `fluent_booking/global_notification_types`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Integrations/CalendarIntegrationService.php:166`

**Example**

```php
add_filter('fluent_booking/global_notification_types', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookinglatepaymentemail"></a>

## `fluent_booking/late_payment_email`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1975`

**Example**

```php
add_filter('fluent_booking/late_payment_email', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingmail"></a>

## `fluent_booking/mail`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Mailer.php:56`

**Example**

```php
add_filter('fluent_booking/mail', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingnotifyingasync"></a>

## `fluent_booking/notifying_async_`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Hooks/Handlers/GlobalNotificationHandler.php:117`

**Example**

```php
add_filter('fluent_booking/notifying_async_', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingsuppressnotifications"></a>

## `fluent_booking/suppress_notifications`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/NotificationGate.php:65`

**Example**

```php
add_filter('fluent_booking/suppress_notifications', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingverfiedemailsenders"></a>

## `fluent_booking/verfied_email_senders`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:2637`

**Example**

```php
add_filter('fluent_booking/verfied_email_senders', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```
