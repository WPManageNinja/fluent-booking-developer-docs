---
title: Query bookings
description: Count bookings grouped by one or two dimensions (status, event, host, day, weekday, hour and more), with rates and totals. Returns totals only, never booking rows.
outline: false
---

# `fluent-booking/query-bookings`

Count bookings grouped by one or two dimensions (status, event, host, day, weekday, hour and more), with rates and totals. Returns totals only, never booking rows.

## Ability

- **Kind:** Tool
- **Toolset:** `core`
- **Edition:** Core
- **Mode:** read-only
- **Permission callback:** `PermissionGate::readGate()`
- **Requires:** MCP enabled and an authenticated application password; each tool scopes its own query to what the caller may see
- **Handler:** `ReportTools::queryBookings()`
- **Source:** `fluent-booking/app/Modules/MCP/Tools/ReportTools.php:25`

## Input schema

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `group_by` | `array<string>` | No | One or two dimensions. Omit for a single total over the whole range. |
| `metrics` | `array<string>` | No | Defaults to count. Rates are fractions of that group's bookings, 0 to 1. |
| `date_field` | `string` | No | The timestamp the range and time buckets read: start_time is when the meeting is, created_at when it was booked. Default start_time. |
| `from` | `string` | No | First day, YYYY-MM-DD, inclusive. Defaults to 29 days before to. |
| `to` | `string` | No | Last day, YYYY-MM-DD, inclusive. Defaults to today. The range is 366 days at most. |
| `timezone` | `string` | No | IANA timezone of from, to and the day, weekday and hour buckets. Default: site timezone. |
| `filters` | `object` | No | Narrow the set before grouping. Any of: status (array), event_id, calendar_id, host_id, event_type, source. |
| `having` | `object` | No | Drop small groups, e.g. {"metric":"count","op":">=","value":5}. |
| `order_by` | `string` | No | A metric or a grouped dimension. Time series default to chronological, everything else to largest first. |
| `order` | `string` | No |  One of: `asc`, `desc`. |
| `limit` | `integer` | No | Groups to return. Default 50, maximum 200. |

## Example call

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "fluent-booking/query-bookings",
    "arguments": {}
  }
}
```
