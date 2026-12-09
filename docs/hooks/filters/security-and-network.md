---
title: Security & Network Filters
description: Filters over client IP resolution, trusted proxies, public request rate limits, and remote URL checks.
---

# Security & Network Filters

Filters over client IP resolution, trusted proxies, public request rate limits, and remote URL checks.

5 unique filter hooks currently map to this category, across 5 call sites.

## Hook Inventory

| Hook | Edition | Call Sites | First Source |
| --- | --- | --- | --- |
| [`fluent_booking/cloudflare_ip_ranges`](#fluentbookingcloudflareipranges) | Core | 1 | `fluent-booking/app/Services/Helper.php:1238` |
| [`fluent_booking/public_ajax_ratelimit`](#fluentbookingpublicajaxratelimit) | Core | 1 | `fluent-booking/app/Services/Helper.php:2874` |
| [`fluent_booking/reject_unsafe_remote_urls`](#fluentbookingrejectunsaferemoteurls) | Core | 1 | `fluent-booking/app/Services/Integrations/Calendars/RemoteCalendarHelper.php:25` |
| [`fluent_booking/trusted_proxies`](#fluentbookingtrustedproxies) | Core | 1 | `fluent-booking/app/Services/Helper.php:1166` |
| [`fluent_booking/user_ip`](#fluentbookinguserip) | Core | 1 | `fluent-booking/app/Services/Helper.php:1146` |

<a id="fluentbookingcloudflareipranges"></a>

## `fluent_booking/cloudflare_ip_ranges`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1238`

**Example**

```php
add_filter('fluent_booking/cloudflare_ip_ranges', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingpublicajaxratelimit"></a>

## `fluent_booking/public_ajax_ratelimit`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:2874`

**Example**

```php
add_filter('fluent_booking/public_ajax_ratelimit', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingrejectunsaferemoteurls"></a>

## `fluent_booking/reject_unsafe_remote_urls`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Integrations/Calendars/RemoteCalendarHelper.php:25`

**Example**

```php
add_filter('fluent_booking/reject_unsafe_remote_urls', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingtrustedproxies"></a>

## `fluent_booking/trusted_proxies`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1166`

**Example**

```php
add_filter('fluent_booking/trusted_proxies', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookinguserip"></a>

## `fluent_booking/user_ip`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Services/Helper.php:1146`

**Example**

```php
add_filter('fluent_booking/user_ip', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```
