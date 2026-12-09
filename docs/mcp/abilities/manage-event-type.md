---
title: Manage event type
description: "Create, edit, duplicate, activate, deactivate or delete an event type. update takes one section at a time: keys you leave out keep their values, except weekly_schedules and date_o…"
outline: false
---

# `fluent-booking/manage-event-type`

Create, edit, duplicate, activate, deactivate or delete an event type. update takes one section at a time: keys you leave out keep their values, except weekly_schedules and date_overrides, which are replaced whole. update on availability or limits, and delete, need a confirm_token from a dry_run. delete refuses while any booking exists, past or cancelled included, unless you pass force.

## Ability

- **Kind:** Tool
- **Toolset:** `scheduling`
- **Edition:** Core
- **Mode:** write
- **Permission callback:** `PermissionGate::scheduleWriteGate()`
- **Requires:** one of `manage_own_calendar`, `manage_other_calendars`, `manage_other_availabilities`, `manage_all_data` — see [Permissions](/platform/permissions)
- **Handler:** `SchedulingTools::manageEventType()`
- **Source:** `fluent-booking/app/Modules/MCP/Tools/SchedulingTools.php:133`

## Input schema

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `action` | `string` | Yes |  One of: `create`, `update`, `duplicate`, `activate`, `deactivate`, `delete`. |
| `event_id` | `integer` | No | Required for everything except create. |
| `calendar_id` | `integer` | No | Required for create; the calendar the event type belongs to. |
| `section` | `string` | No | update only. Which group of settings the fields belong to. One of: `details`, `availability`, `limits`, `booking_fields`. |
| `fields` | `object` | No | The settings to write. create: title, duration, event_type, status, location_settings. update: keys of that section; get-event-types with event_id shows them. |
| `force` | `boolean` | No | delete only. Also deletes every booking of the event type, past and upcoming, with its history and payment records. |
| `dry_run` | `boolean` | No | Preview only; changes nothing. |
| `confirm_token` | `string` | No | From a dry run. Required for delete and for update on the availability and limits sections. |
| `idempotency_key` | `string` | No | Your unique key: a retry with it returns the first result. |

## Example call

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "fluent-booking/manage-event-type",
    "arguments": {
      "action": "value"
    }
  }
}
```
