---
title: MCP Server Filters
description: Filters over the MCP tool registry, the ability and prompt lists, and the server instructions.
---

# MCP Server Filters

Filters over the MCP tool registry, the ability and prompt lists, and the server instructions.

9 unique filter hooks currently map to this category, across 11 call sites.

## Hook Inventory

| Hook | Edition | Call Sites | First Source |
| --- | --- | --- | --- |
| [`fluent_booking/mcp_ability_names`](#fluentbookingmcpabilitynames) | Core | 3 | `fluent-booking/app/Modules/MCP/MCPInit.php:118` |
| [`fluent_booking/mcp_booking_full`](#fluentbookingmcpbookingfull) | Core | 1 | `fluent-booking/app/Modules/MCP/Tools/BookingTools.php:264` |
| [`fluent_booking/mcp_is_local_dev`](#fluentbookingmcpislocaldev) | Core | 1 | `fluent-booking/app/Http/Controllers/McpController.php:348` |
| [`fluent_booking/mcp_prompt_names`](#fluentbookingmcppromptnames) | Core | 1 | `fluent-booking/app/Modules/MCP/MCPInit.php:131` |
| [`fluent_booking/mcp_server_instructions`](#fluentbookingmcpserverinstructions) | Core | 1 | `fluent-booking/app/Modules/MCP/MCPInit.php:208` |
| [`fluent_booking/mcp_single_result_copy`](#fluentbookingmcpsingleresultcopy) | Core | 1 | `fluent-booking/app/Modules/MCP/MCPInit.php:299` |
| [`fluent_booking/mcp_tool_classes`](#fluentbookingmcptoolclasses) | Core | 1 | `fluent-booking/app/Modules/MCP/AbilitiesRegistrar.php:72` |
| [`fluent_kit/mcp_hub_enable`](#fluentkitmcphubenable) | Core | 1 | `fluent-booking/app/Modules/MCP/Support/HubConnect.php:143` |
| [`fluent_kit/mcp_hub_state`](#fluentkitmcphubstate) | Core | 1 | `fluent-booking/app/Modules/MCP/Support/HubConnect.php:52` |

<a id="fluentbookingmcpabilitynames"></a>

## `fluent_booking/mcp_ability_names`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 3

**Source locations**

- `fluent-booking/app/Modules/MCP/MCPInit.php:118`
- `fluent-booking/app/Modules/MCP/MCPInit.php:437`
- `fluent-booking/app/Modules/MCP/Support/HubConnect.php:248`

**Example**

```php
add_filter('fluent_booking/mcp_ability_names', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingmcpbookingfull"></a>

## `fluent_booking/mcp_booking_full`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Modules/MCP/Tools/BookingTools.php:264`

**Example**

```php
add_filter('fluent_booking/mcp_booking_full', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingmcpislocaldev"></a>

## `fluent_booking/mcp_is_local_dev`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Http/Controllers/McpController.php:348`

**Example**

```php
add_filter('fluent_booking/mcp_is_local_dev', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingmcppromptnames"></a>

## `fluent_booking/mcp_prompt_names`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Modules/MCP/MCPInit.php:131`

**Example**

```php
add_filter('fluent_booking/mcp_prompt_names', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingmcpserverinstructions"></a>

## `fluent_booking/mcp_server_instructions`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Modules/MCP/MCPInit.php:208`

**Example**

```php
add_filter('fluent_booking/mcp_server_instructions', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingmcpsingleresultcopy"></a>

## `fluent_booking/mcp_single_result_copy`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Modules/MCP/MCPInit.php:299`

**Example**

```php
add_filter('fluent_booking/mcp_single_result_copy', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentbookingmcptoolclasses"></a>

## `fluent_booking/mcp_tool_classes`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Modules/MCP/AbilitiesRegistrar.php:72`

**Example**

```php
add_filter('fluent_booking/mcp_tool_classes', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentkitmcphubenable"></a>

## `fluent_kit/mcp_hub_enable`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Modules/MCP/Support/HubConnect.php:143`

**Example**

```php
add_filter('fluent_kit/mcp_hub_enable', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```

<a id="fluentkitmcphubstate"></a>

## `fluent_kit/mcp_hub_state`

- **Type:** filter
- **Edition:** Core
- **Call sites:** 1

**Source locations**

- `fluent-booking/app/Modules/MCP/Support/HubConnect.php:52`

**Example**

```php
add_filter('fluent_kit/mcp_hub_state', function ($value, ...$rest) {
    return $value;
}, 10, 1 + count($rest ?? []));
```
