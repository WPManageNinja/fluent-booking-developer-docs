---
title: List bookings
description: List bookings filtered by period, status, date range, event type, host or attendee, one compact row per booking. Times are ISO 8601 with the offset; attendee emails are masked unl…
outline: false
---

# `fluent-booking/list-bookings`

List bookings filtered by period, status, date range, event type, host or attendee, one compact row per booking. Times are ISO 8601 with the offset; attendee emails are masked unless include_pii is set. Use get-booking for one booking in full.

## Ability

- **Kind:** Tool
- **Toolset:** `core`
- **Edition:** Core
- **Mode:** read-only
- **Permission callback:** `PermissionGate::readGate()`
- **Requires:** MCP enabled and an authenticated application password; each tool scopes its own query to what the caller may see
- **Handler:** `BookingTools::listBookings()`
- **Source:** `fluent-booking/app/Modules/MCP/Tools/BookingTools.php:32`

## Input schema

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `period` | `string` | No | Computed bucket. Defaults to upcoming, or to all when from or to is set. |
| `status` | `array<string>` | No | Filter by raw status values instead of a period bucket. |
| `calendar_id` | `integer` | No |  |
| `event_id` | `integer` | No |  |
| `event_type` | `string` | No |  |
| `host_id` | `integer` | No |  |
| `email` | `string` | No | Exact attendee email match. |
| `search` | `string` | No | Free-text search across attendee name, email and phone. |
| `from` | `string` | No | First day of the range, YYYY-MM-DD, a day in timezone. Filters on the booking start. |
| `to` | `string` | No | Last day of the range, YYYY-MM-DD, inclusive. |
| `timezone` | `string` | No | IANA timezone for from, to and the times in the result. Default: site timezone. |
| `group_bookings` | `boolean` | No | Collapse group bookings to one row, matching the admin list. Default true. |
| `include_pii` | `boolean` | No | Return unmasked attendee emails. Requires read access to all bookings. |
| `page` | `integer` | No |  |
| `per_page` | `integer` | No |  |

## Example call

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "fluent-booking/list-bookings",
    "arguments": {}
  }
}
```
