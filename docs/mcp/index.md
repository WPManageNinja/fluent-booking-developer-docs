---
title: MCP Server
description: Source-verified reference for the FluentBooking MCP server — abilities, toolsets, and permissions.
---

# MCP Server

FluentBooking ships an MCP (Model Context Protocol) server so AI agents can read and write scheduling data through typed abilities instead of scraping the admin REST API. It is a parallel stack to the `fluent-booking/v2` controllers: abilities are registered with the WordPress Abilities API, they are not routes, and they carry no `Policy` — authorization is the MCP `PermissionGate` plus each tool's own ownership checks.

## Endpoint

- **URL:** `https://your-site.com/wp-json/fluent-booking/mcp`
- **Server id:** `fluent-booking`
- **Transport:** HTTP (`\WP\MCP\Transport\HttpTransport`)
- **Authentication:** WordPress Application Passwords (Basic auth). The server sits outside the `fluent-booking/v2` policy stack deliberately, so the v2 nonce flow does not apply.
- **Requirements:** an MCP adapter and the Abilities API must be present, and MCP must be switched on in FluentBooking → Settings → MCP for AI Agents.

## Toolsets

Abilities are grouped into toolsets an operator switches on individually — schemas an operator never uses should not cost context in every request.

| Toolset | Edition | Abilities | Description |
| --- | --- | --- | --- |
| `core` | Core | 12 | Bookings, event types, slots, context and reports. On by default. |
| `scheduling` | Core | 4 | Availability schedules — reading them and writing weekly hours and date overrides. |
| `payments` | <span class="pro-badge">PRO</span> | 1 | Orders and transactions (Pro). Read only; refunds stay in the admin. |

## Tools

| Ability | Edition | Toolset | Mode | Description |
| --- | --- | --- | --- | --- |
| [`fluent-booking/create-booking`](/mcp/abilities/create-booking) | Core | `core` | write | Book a slot of an event type for an attendee, who is emailed a confirmation as for a self-service booking. Availability is re-checked when the booking is made.… |
| [`fluent-booking/diagnose-availability`](/mcp/abilities/diagnose-availability) | Core | `core` | read-only | Explain why an event type is or is not offering slots. Returns every rule that can remove slots with its configured value, and attributes each empty date to th… |
| [`fluent-booking/get-availability`](/mcp/abilities/get-availability) | Core | `scheduling` | read-only | List availability schedules (the weekly hours and date overrides event types draw on), or return one in full by schedule_id. Hours are returned in the schedule… |
| [`fluent-booking/get-available-slots`](/mcp/abilities/get-available-slots) | Core | `core` | read-only | List the bookable start times of an event type, as times of day (HH:MM) keyed by date, both in timezone. Send a date and time to create-booking as start_time w… |
| [`fluent-booking/get-booking`](/mcp/abilities/get-booking) | Core | `core` | read-only | Get one booking in full by id or hash: attendee contact details, start and end, location, status, payment status and cancellation reason. Use include to add fo… |
| [`fluent-booking/get-booking-context`](/mcp/abilities/get-booking-context) | Core | `core` | read-only, idempotent | Call this first: it returns who you are, your permissions, the site timezone and current time, calendar and event type ids, filter values and the server rules. |
| [`fluent-booking/get-event-types`](/mcp/abilities/get-event-types) | Core | `core` | read-only | List bookable event types, or pass event_id for one event's full configuration: durations, location, availability, booking limits, buffers and questions. |
| [`fluent-booking/get-payments`](/mcp/abilities/get-payments) | <span class="pro-badge">PRO</span> | `payments` | read-only | List booking orders with their totals and status, or return one order in full with its transactions by order_id. Amounts are decimals in major units beside cur… |
| [`fluent-booking/list-bookings`](/mcp/abilities/list-bookings) | Core | `core` | read-only | List bookings filtered by period, status, date range, event type, host or attendee, one compact row per booking. Times are ISO 8601 with the offset; attendee e… |
| [`fluent-booking/list-reference-data`](/mcp/abilities/list-reference-data) | Core | `scheduling` | read-only | List hosts, calendars, location providers, the booking fields of an event type, or availability schedules: the lookups that configuration work needs. Ask only… |
| [`fluent-booking/manage-availability`](/mcp/abilities/manage-availability) | Core | `scheduling` | write | Create, rename, edit, clone, set as default or delete an availability schedule. update replaces the weekly_schedules or date_overrides it is sent; the one you… |
| [`fluent-booking/manage-booking`](/mcp/abilities/manage-booking) | Core | `core` | write | Act on an existing booking: reschedule, cancel, confirm, reject, complete, mark no-show, edit attendee details, or resend the confirmation email. reschedule, c… |
| [`fluent-booking/manage-event-type`](/mcp/abilities/manage-event-type) | Core | `scheduling` | write | Create, edit, duplicate, activate, deactivate or delete an event type. update takes one section at a time: keys you leave out keep their values, except weekly_… |
| [`fluent-booking/query-bookings`](/mcp/abilities/query-bookings) | Core | `core` | read-only | Count bookings grouped by one or two dimensions (status, event, host, day, weekday, hour and more), with rates and totals. Returns totals only, never booking r… |

## Prompts

Prompts are registered as a separate argument to the server, not as tools — listed as tools they would show up in `tools/list` carrying a body of instructions.

| Prompt | Edition | Description |
| --- | --- | --- |
| [`fluent-booking/daily-briefing`](/mcp/abilities/daily-briefing) | Core | Summarise a day's schedule: what is booked, what needs a decision, and what changed. |
| [`fluent-booking/troubleshoot-event`](/mcp/abilities/troubleshoot-event) | Core | Work out why an event type is showing no slots, or the wrong ones, and say what to change. |
| [`fluent-booking/weekly-report`](/mcp/abilities/weekly-report) | Core | A week's booking numbers, with the comparison and the caveats that make them trustworthy. |

## Extending the server

Add-ons register into the same namespace and server through these hooks:

| Hook | Type | Purpose |
| --- | --- | --- |
| [`fluent_booking/mcp_loaded`](/hooks/actions/mcp-server#fluentbookingmcploaded) | action | Fires after the core abilities register — the place to register your own. |
| [`fluent_booking/mcp_tool_classes`](/hooks/filters/mcp-server#fluentbookingmcptoolclasses) | filter | Add a class to a toolset so it inherits that toolset's on/off switch and context budget. |
| [`fluent_booking/mcp_ability_names`](/hooks/filters/mcp-server#fluentbookingmcpabilitynames) | filter | Ability names exposed as tools on the server. |
| [`fluent_booking/mcp_prompt_names`](/hooks/filters/mcp-server#fluentbookingmcppromptnames) | filter | Ability names exposed as prompts. |

A class added through `fluent_booking/mcp_tool_classes` must expose a static `definitions()` returning `ability name => definition`, in the same shape as the core tool classes.

## Calling an ability

```bash
curl -X POST https://your-site.com/wp-json/fluent-booking/mcp \
  --user "admin:xxxx xxxx xxxx xxxx xxxx xxxx" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```
