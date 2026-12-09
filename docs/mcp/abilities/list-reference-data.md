---
title: List reference data
description: "List hosts, calendars, location providers, the booking fields of an event type, or availability schedules: the lookups that configuration work needs. Ask only for the kinds you ne…"
outline: false
---

# `fluent-booking/list-reference-data`

List hosts, calendars, location providers, the booking fields of an event type, or availability schedules: the lookups that configuration work needs. Ask only for the kinds you need.

## Ability

- **Kind:** Tool
- **Toolset:** `scheduling`
- **Edition:** Core
- **Mode:** read-only
- **Permission callback:** `PermissionGate::readGate()`
- **Requires:** MCP enabled and an authenticated application password; each tool scopes its own query to what the caller may see
- **Handler:** `SchedulingTools::listReferenceData()`
- **Source:** `fluent-booking/app/Modules/MCP/Tools/SchedulingTools.php:193`

## Input schema

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `kinds` | `array<string>` | Yes |  |
| `event_id` | `integer` | No | Required for booking_fields; they are per event type. |

## Example call

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "fluent-booking/list-reference-data",
    "arguments": {
      "kinds": []
    }
  }
}
```
