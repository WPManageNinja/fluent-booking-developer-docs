---
title: Manage availability
description: Create, rename, edit, clone, set as default or delete an availability schedule. update replaces the weekly_schedules or date_overrides it is sent; the one you omit is kept. update…
outline: false
---

# `fluent-booking/manage-availability`

Create, rename, edit, clone, set as default or delete an availability schedule. update replaces the weekly_schedules or date_overrides it is sent; the one you omit is kept. update and delete need a confirm_token from a dry_run; delete refuses a schedule in use.

## Ability

- **Kind:** Tool
- **Toolset:** `scheduling`
- **Edition:** Core
- **Mode:** write
- **Permission callback:** `PermissionGate::scheduleWriteGate()`
- **Requires:** one of `manage_own_calendar`, `manage_other_calendars`, `manage_other_availabilities`, `manage_all_data` — see [Permissions](/platform/permissions)
- **Handler:** `SchedulingTools::manageAvailability()`
- **Source:** `fluent-booking/app/Modules/MCP/Tools/SchedulingTools.php:74`

## Input schema

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes |  One of: `create`, `update`, `rename`, `clone`, `set_default`, `delete`. |
| `schedule_id` | `integer` | No | Required for everything except create. |
| `title` | `string` | No | Required for create and rename. |
| `timezone` | `string` | No | IANA zone the weekly hours and overrides are expressed in. Defaults to the schedule's own. |
| `weekly_schedules` | `object` | No | update only. Keyed sun..sat, each {enabled, slots:[{start,end}]} in 24h HH:MM. Replaces the whole weekly grid; omit it to keep the stored one. |
| `date_overrides` | `object` | No | update only. Keyed by date (YYYY-MM-DD): [] closes that whole day, [{start,end}] in 24h HH:MM sets its hours. Replaces every stored override, so send the ones to keep too; omit it to keep them all. |
| `dry_run` | `boolean` | No | Preview only; changes nothing. |
| `confirm_token` | `string` | No | From a dry run. Required for update and delete. |
| `idempotency_key` | `string` | No | Your unique key: a retry with it returns the first result. |

## Example call

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "fluent-booking/manage-availability",
    "arguments": {
      "action": "value"
    }
  }
}
```
