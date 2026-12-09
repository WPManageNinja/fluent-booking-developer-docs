---
title: Get booking
description: "Get one booking in full by id or hash: attendee contact details, start and end, location, status, payment status and cancellation reason. Use include to add form answers, guests,…"
outline: false
---

# `fluent-booking/get-booking`

Get one booking in full by id or hash: attendee contact details, start and end, location, status, payment status and cancellation reason. Use include to add form answers, guests, hosts or the activity timeline.

## Ability

- **Kind:** Tool
- **Toolset:** `core`
- **Edition:** Core
- **Mode:** read-only
- **Permission callback:** `PermissionGate::readGate()`
- **Requires:** MCP enabled and an authenticated application password; each tool scopes its own query to what the caller may see
- **Handler:** `BookingTools::getBooking()`
- **Source:** `fluent-booking/app/Modules/MCP/Tools/BookingTools.php:105`

## Input schema

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `booking_id` | `integer` | No |  |
| `hash` | `string` | No | The booking hash, as an alternative to booking_id. |
| `include` | `array<string>` | No | Extra sections to load. Each one costs an additional query. |
| `timezone` | `string` | No | IANA timezone for the times in the result. Default: site timezone. |

## Example call

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "fluent-booking/get-booking",
    "arguments": {}
  }
}
```
