---
title: Get availability
description: List availability schedules (the weekly hours and date overrides event types draw on), or return one in full by schedule_id. Hours are returned in the schedule's own timezone unle…
outline: false
---

# `fluent-booking/get-availability`

List availability schedules (the weekly hours and date overrides event types draw on), or return one in full by schedule_id. Hours are returned in the schedule's own timezone unless you ask for another.

## Ability

- **Kind:** Tool
- **Toolset:** `scheduling`
- **Edition:** Core
- **Mode:** read-only
- **Permission callback:** `PermissionGate::readGate()`
- **Requires:** MCP enabled and an authenticated application password; each tool scopes its own query to what the caller may see
- **Handler:** `SchedulingTools::getAvailability()`
- **Source:** `fluent-booking/app/Modules/MCP/Tools/SchedulingTools.php:46`

## Input schema

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `schedule_id` | `integer` | No | Return this one schedule in full instead of the list. |
| `host_id` | `integer` | No | Only schedules belonging to this host. |
| `timezone` | `string` | No | Express the weekly hours in this IANA zone. Defaults to each schedule's own. |

## Example call

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "fluent-booking/get-availability",
    "arguments": {}
  }
}
```
