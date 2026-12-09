---
title: Manage booking
description: "Act on an existing booking: reschedule, cancel, confirm, reject, complete, mark no-show, edit attendee details, or resend the confirmation email. reschedule, cancel and reject nee…"
outline: false
---

# `fluent-booking/manage-booking`

Act on an existing booking: reschedule, cancel, confirm, reject, complete, mark no-show, edit attendee details, or resend the confirmation email. reschedule, cancel and reject need a dry_run first, then the same call with the confirm_token.

## Ability

- **Kind:** Tool
- **Toolset:** `core`
- **Edition:** Core
- **Mode:** write
- **Permission callback:** `PermissionGate::bookingWriteGate()`
- **Requires:** one of `manage_own_calendar`, `manage_all_bookings`, `manage_all_data` — see [Permissions](/platform/permissions)
- **Handler:** `BookingWriteTools::manageBooking()`
- **Source:** `fluent-booking/app/Modules/MCP/Tools/BookingWriteTools.php:143`

## Input schema

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `booking_id` | `integer` | Yes | The booking to act on. Required. |
| `action` | `string` | Yes | reschedule needs start_time. cancel and reject take a reason shown to the attendee. update_details needs fields. resend_email takes recipient. Required. One of: `reschedule`, `cancel`, `confirm`, `reject`, `complete`, `no_show`, `update_details`, `resend_email`. |
| `start_time` | `string` | No | reschedule only. New start: YYYY-MM-DD HH:MM in timezone, or with an offset or Z. |
| `timezone` | `string` | No | IANA timezone for start_time and the times in the result. Default: site timezone. The attendee keeps their own. |
| `host_id` | `integer` | No | reschedule only. Pin a host on a round-robin event. |
| `reason` | `string` | No | Why. Stored on the booking and included in the cancellation, rejection or reschedule email. |
| `fields` | `object` | No | update_details only. Any of: first_name, last_name, email, phone, internal_note. |
| `recipient` | `string` | No | resend_email only. Who to send the confirmation to. Defaults to guest. One of: `guest`, `host`. |
| `refund_payment` | `boolean` | No | cancel and reject only. Refund through the original gateway. Default false. |
| `send_notifications` | `boolean` | No | Default true. false sends no email or SMS now; reminders are still scheduled. |
| `dry_run` | `boolean` | No | Preview only; returns a confirm_token. |
| `confirm_token` | `string` | No | From the dry run. Required for reschedule, cancel and reject. |
| `idempotency_key` | `string` | No | Your unique key: a retry with it returns the first result. |

## Example call

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "fluent-booking/manage-booking",
    "arguments": {
      "booking_id": 1,
      "action": "value"
    }
  }
}
```
