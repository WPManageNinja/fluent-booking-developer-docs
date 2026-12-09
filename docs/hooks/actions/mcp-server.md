---
title: MCP Server Actions
description: Action hooks fired by the MCP server while it registers abilities and runs tool writes.
---

# MCP Server Actions

Action hooks fired by the MCP server while it registers abilities and runs tool writes.

3 unique action hooks currently map to this category, across 3 call sites.

## Hook Inventory

| Hook | Edition | Call Sites | First Source |
| --- | --- | --- | --- |
| [`fluent_booking/mcp_ability_registration_failed`](#fluentbookingmcpabilityregistrationfailed) | Core | 1 | `fluent-booking/app/Modules/MCP/AbilitiesRegistrar.php:194` |
| [`fluent_booking/mcp_loaded`](#fluentbookingmcploaded) | Core | 1 | `fluent-booking/app/Modules/MCP/MCPInit.php:93` |
| [`fluent_booking/mcp_write_exception`](#fluentbookingmcpwriteexception) | Core | 1 | `fluent-booking/app/Modules/MCP/Support/BookingWriter.php:1233` |

<a id="fluentbookingmcpabilityregistrationfailed"></a>

## `fluent_booking/mcp_ability_registration_failed`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Modules/MCP/AbilitiesRegistrar.php:194`

**Example**

```php
add_action('fluent_booking/mcp_ability_registration_failed', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingmcploaded"></a>

## `fluent_booking/mcp_loaded`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Modules/MCP/MCPInit.php:93`

**Example**

```php
add_action('fluent_booking/mcp_loaded', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```

<a id="fluentbookingmcpwriteexception"></a>

## `fluent_booking/mcp_write_exception`

- **Type:** action
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Modules/MCP/Support/BookingWriter.php:1233`

**Example**

```php
add_action('fluent_booking/mcp_write_exception', function (...$args) {
    // Your custom logic here.
}, 10, count($args ?? []));
```
