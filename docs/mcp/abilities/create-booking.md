---
title: Create booking
description: Book a slot of an event type for an attendee, who is emailed a confirmation as for a self-service booking. Availability is re-checked when the booking is made. Call with dry_run f…
outline: false
---

# `fluent-booking/create-booking`

Book a slot of an event type for an attendee, who is emailed a confirmation as for a self-service booking. Availability is re-checked when the booking is made. Call with dry_run first, then repeat the same call with the confirm_token.

## Ability

- **Kind:** Tool
- **Toolset:** `core`
- **Edition:** Core
- **Mode:** write
- **Permission callback:** `PermissionGate::bookingWriteGate()`
- **Requires:** one of `manage_own_calendar`, `manage_all_bookings`, `manage_all_data` — see [Permissions](/platform/permissions)
- **Handler:** `BookingWriteTools::createBooking()`
- **Source:** `fluent-booking/app/Modules/MCP/Tools/BookingWriteTools.php:45`

## Input schema

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `event_id` | `integer` | Yes | The event type to book. Required. |
| `start_time` | `string` | Yes | Start: YYYY-MM-DD HH:MM in timezone, or with an offset or Z for an exact instant. Required. |
| `timezone` | `string` | No | IANA timezone of the attendee: start_time is read in it and their emails use it. Default: site timezone. |
| `name` | `string` | Yes | Attendee full name. Required. |
| `email` | `string` | Yes | Attendee email. Required. |
| `phone` | `string` | No |  |
| `message` | `string` | No | The attendee's note, shown to the host. |
| `internal_note` | `string` | No | Host-only note. Never shown to the attendee. |
| `duration` | `integer` | No | Minutes, when the event type offers a choice. Defaults to its default duration. |
| `host_id` | `integer` | No | Pin a specific host. Round-robin events pick one automatically when this is omitted. |
| `location_type` | `string` | No | Only when the event type offers several. get-event-types lists them. |
| `location_description` | `string` | No | Required for phone_guest and in_person_guest: the attendee's number or address. |
| `custom_fields` | `object` | No | Answers to the event type's booking fields, keyed by field name. |
| `guests` | `array` | No | Extra guests: emails, or {name, email} objects. Group events need a name. |
| `send_notifications` | `boolean` | No | Default true. false sends no email or SMS now; reminders are still scheduled. |
| `dry_run` | `boolean` | No | Preview only; returns a confirm_token. |
| `confirm_token` | `string` | No | From the dry run. Required to create the booking. |
| `idempotency_key` | `string` | No | Your unique key: a retry with it returns the first result, not a second booking. |

## Example call

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "fluent-booking/create-booking",
    "arguments": {
      "event_id": 1,
      "start_time": "value",
      "name": "value",
      "email": "value"
    }
  }
}
```
