---
title: Diagnose availability
description: Explain why an event type is or is not offering slots. Returns every rule that can remove slots with its configured value, and attributes each empty date to the specific rule resp…
outline: false
---

# `fluent-booking/diagnose-availability`

Explain why an event type is or is not offering slots. Returns every rule that can remove slots with its configured value, and attributes each empty date to the specific rule responsible.

## Ability

- **Kind:** Tool
- **Toolset:** `core`
- **Edition:** Core
- **Mode:** read-only
- **Permission callback:** `PermissionGate::readGate()`
- **Requires:** MCP enabled and an authenticated application password; each tool scopes its own query to what the caller may see
- **Handler:** `SlotTools::diagnose()`
- **Source:** `fluent-booking/app/Modules/MCP/Tools/SlotTools.php:69`

## Input schema

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `event_id` | `integer` | Yes | The event type to investigate. |
| `from` | `string` | No | First day to investigate, YYYY-MM-DD. Defaults to today. |
| `to` | `string` | No | Last day to investigate, YYYY-MM-DD. Defaults to 13 days after from; the range is 62 days at most. |
| `timezone` | `string` | No | IANA timezone the dates are interpreted in. |
| `host_id` | `integer` | No | Investigate one host on a team event. |

## Example call

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "fluent-booking/diagnose-availability",
    "arguments": {
      "event_id": 1
    }
  }
}
```
