---
title: Get available slots
description: "List the bookable start times of an event type, as times of day (HH:MM) keyed by date, both in timezone. Send a date and time to create-booking as start_time with the same timezon…"
outline: false
---

# `fluent-booking/get-available-slots`

List the bookable start times of an event type, as times of day (HH:MM) keyed by date, both in timezone. Send a date and time to create-booking as start_time with the same timezone. Pass start_time to check one slot.

## Ability

- **Kind:** Tool
- **Toolset:** `core`
- **Edition:** Core
- **Mode:** read-only
- **Permission callback:** `PermissionGate::readGate()`
- **Requires:** MCP enabled and an authenticated application password; each tool scopes its own query to what the caller may see
- **Handler:** `SlotTools::getSlots()`
- **Source:** `fluent-booking/app/Modules/MCP/Tools/SlotTools.php:24`

## Input schema

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `event_id` | `integer` | Yes | The event type to check. |
| `from` | `string` | No | First day to check, YYYY-MM-DD. Defaults to today. |
| `to` | `string` | No | Last day to check, YYYY-MM-DD. Defaults to 13 days after from; the range is 62 days at most. |
| `start_time` | `string` | No | Check one slot instead of a range: YYYY-MM-DD HH:MM in timezone, or with an offset or Z. |
| `timezone` | `string` | No | IANA timezone of from, to and the returned times of day, e.g. the guest's. Default: site timezone. |
| `duration` | `integer` | No | Minutes, for events that offer several durations. Defaults to the event default. |
| `host_id` | `integer` | No | Restrict to one host on a team event. |

## Example call

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "fluent-booking/get-available-slots",
    "arguments": {
      "event_id": 1
    }
  }
}
```
