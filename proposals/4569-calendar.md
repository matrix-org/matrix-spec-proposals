# MSC4569: Calendar

Matrix is currently optimized for real-time chat and native calls (via MatrixRTC). However, the protocol lacks
first-class support for organizing people to meet at specific times, managing invitations, and sending alerts for
upcoming events. Currently, such coordination relies on informal text messages or external, non-federated tools.

Modern digital calendars often suffer from friction when interacting across different vendors. When users from different
ecosystems are invited to an event, coordination often relies on email-based copies of calendar entries. This leads
to several synchronization and usability issues:

- **Sync Issues:** Calendar events can fall out of sync if email notifications are missed or ignored.
- **Fragmentation:** Users often need external links to bridge chat rooms with scheduled video calls.
- **Discovery/Sharing Difficulties:** Sharing entire calendars (including updates) is often cumbersome or impossible
  without third-party tools.
- **Scheduling Friction:** Finding mutually available time slots requires manual communication or external polling
  tools.

This proposal introduces a lightweight model for calendars and events directly within the Matrix
protocol. By utilizing a standardized data model, Matrix can provide federated, synchronized calendar functionality that
remains backwards compatible with existing ecosystems via email and guest access.

This MSC provides the foundational primitives required for calendar-based features.

## Proposal

This MSC adopts [IETF JSCalendar 2.0](https://datatracker.ietf.org/doc/draft-ietf-calext-jscalendarbis/) as the basis
for the calendar data model. Using an established specification allows for easier implementation of UI components,
import/export functionality, and bridging to existing services (that might use CalDAV/iCalendar).

JSCalendar 2.0 defines two primary objects: `Event` and `Group` (reserving `Task` for future work). To distinguish them
from standard Matrix events, these are referred to as `@type:Event` and `@type:Group` from now on.

The following sections define various Matrix components for mapping JSCalendar data to Matrix. Here is a table for a
better overview.

| Matrix component                                   | Purpose                                                     |
|----------------------------------------------------|-------------------------------------------------------------|
| `m.calendar` room type                             | Optional container for a single `@type:Group`               |
| `m.jscalendar.group` state event                   | Stores the `@type:Group`, such as its title and description |
| `m.jscalendar.event` state event                   | Stores an individual `@type:Event`                          |
| `m.jscalendar.patch` message event                 | Updates participant information within `@type:Event`        |
| `m.jscalendar.patch.<state_key>` room account data | Stores private changes within `@type:Event`                 |

### New room type

A new room type `m.calendar` is introduced.

An `m.calendar` room MUST contain a single `m.jscalendar.group` state event. If this state event is missing, the room is
considered "empty," and any other calendar-related events MUST NOT be processed as part of a valid group.

Effectively, an `m.calendar` room acts as a container for a `@type:Group`.

This room type does not act as a calendar unconditionally itself. Instead, it just marks the room's main purpose to
contain calendar events. In contrast to room type `m.space`, `m.calendar` does not limit the usage of the room. For
example, it can still be used for sending messages.

Clients MUST NOT rely on `m.room.name` or `m.room.topic` for these rooms. Instead, they should use the `title` and
`description` provided in the `m.jscalendar.group` state event.

### New state events

#### `m.jscalendar.group`

A new state event `m.jscalendar.group` is introduced.
This event MUST have an empty `state_key`.
Consequently, a room can only host one `@type:Group` at a time.
Any room hosting `m.jscalendar.event` state events (including non-`m.calendar` rooms such as `m.space` or ordinary
rooms)
MUST also contain an `m.jscalendar.group` state event. Otherwise, `m.jscalendar.event` events in that room MUST NOT be
processed.

The content of this state event MUST contain a `m.jscalendar.group` content block of the JSCalendar type `@type:Group`.
The following properties MUST NOT be included in this content block:

- `@type`: This is inferred from the event type.
- `entries`: This array is derived from `m.jscalendar.event` events.

**Example `m.jscalendar.group` state event:**

```json
{
  "content": {
    "m.jscalendar.group": {
      "version": "2.0",
      "uid": "bf0ac22b-4989-4caf-9ebd-54301b4ee51a",
      "updated": "2020-01-15T18:00:00Z",
      "title": "A simple group",
      "description": "Let's have fun!"
    }
  },
  "event_id": "$h29s0aK2xLmN4pQrStUvWxYz0123456789AbCdEfGhI",
  "origin_server_ts": 1432735824242,
  "sender": "@example:example.org",
  "state_key": "",
  "type": "m.jscalendar.group"
}
```

**JSCalendar reconstruction:**

To produce a full JSCalendar-compliant `@type:Group` object (e.g., for export), clients MUST:

1. Add `"@type": "Group"`.
2. Include all `@type:Event`s (via `m.jscalendar.event`) into the `entries` array.

#### `m.jscalendar.event`

A new state event `m.jscalendar.event` is introduced.
The `state_key` MUST be a random string representing the object's `uid`.

The content of the state event MUST contain a `m.jscalendar.event` content block of the JSCalendar type `@type:Event`.
This content block MUST NOT contain the following JSON properties:

- `@type`: Inferred from the event type.
- `uid`: Inferred from the `state_key`.
- `version`: This is derived from the parent `@type:Group`.
- `participants/<id>`: When `<id>` starts with `mx_`, or when the participant's `calendarAddress` is a
  [Matrix user URI](https://spec.matrix.org/latest/appendices/#matrix-uri-scheme) (`matrix:u/<localpart>:<domain>`).
  Matrix participants are derived from `m.jscalendar.patch` message events (this also applies within
  `recurrenceOverrides`). Other participant entries are allowed. This maintains the ability to add participants via
  email invites (e.g., using `mailto:` `calendarAddress` URIs).

When updating the content, the `sequence` SHOULD be incremented according to the rules linked in JSCalendar.

**Example `m.jscalendar.event` state event:**

```json
{
  "content": {
    "m.jscalendar.event": {
      "updated": "2020-01-02T18:23:04Z",
      "title": "Some event",
      "start": "2020-01-15T13:00:00",
      "timeZone": "America/New_York",
      "duration": "PT1H",
      "sequence": 3
    }
  },
  "event_id": "$k7xM9qR2vLpN5sTwXyZaBcDeFgHiJkLmNoPqRsTuVwX",
  "origin_server_ts": 1432735824242,
  "sender": "@example:example.org",
  "state_key": "a8df6573-0474-496d-8496-033ad45d7fea",
  "type": "m.jscalendar.event"
}
```

**JSCalendar reconstruction:**

1. Add properties:
    1. `"@type": "Event"`.
    2. `uid` using the value from `state_key`.
    3. If reconstructing a standalone `@type:Event` outside an enclosing `@type:Group` (e.g., for export or email
       bridging), add `version` using the value from the room's `m.jscalendar.group` state event.
2. Apply patches. Per JSCalendar 2.0, `PatchObject` pointers require all reference tokens prior to the last to already
   exist in the target object. When applying `m.jscalendar.patch` and `m.jscalendar.patch.<state_key>` events, clients
   MUST initialize missing intermediate maps (e.g. `participants`, `alerts`, `recurrenceOverrides`, ...) as `{}` if they
   are not yet present in the target event.
    1. From `m.jscalendar.patch` message events. After applying patches for a `sender`, set
       `participants/<participant_id>/calendarAddress` on the base `@type:Event` to that `sender`
       's [Matrix user URI](https://spec.matrix.org/latest/appendices/#matrix-uri-scheme).
    2. From `m.jscalendar.patch.<state_key>` room account data events.
3. Satisfy JSCalendar 2.0's mutual requirement between `organizerCalendarAddress` and `participants`:
    - If any participant in `participants` has `calendarAddress` set and `organizerCalendarAddress` is not set, set
      `organizerCalendarAddress` to the Matrix user URI (`matrix:u/<localpart>:<domain>`) of the `m.jscalendar.event`
      state event's `sender`.
    - If `organizerCalendarAddress` is set and no participant in `participants` has `calendarAddress` set, add a
      `Participant` entry in `participants` with `calendarAddress` set to `organizerCalendarAddress` (keyed by
      `<participant_id>` of the corresponding MXID if `organizerCalendarAddress` is a `matrix:u/` URI, or by the
      unpadded base64url encoding of the SHA-256 hash of the `organizerCalendarAddress` otherwise).

Redacting an `m.jscalendar.event` removes it from the `@type:Group`.

### Patching participants via message events

To update participant information (e.g., `participationStatus`) with some room-accessible information, a new message
event `m.jscalendar.patch` is introduced.

The content of the message event MUST contain a `m.jscalendar.patch` content block of the JSCalendar type `PatchObject`.

This event MUST include a `m.relates_to` relation of type `m.jscalendar.patch` pointing to the target state event. The
additionally mandatory parameter `sequence` MUST be set based on the patched `@type:Event`.

JSCalendar requires map keys in `participants` to be of type `Id`, which only allows 1 to 255 octets from the unpadded
base64url alphabet (`A-Za-z0-9`, `-`, `_`; [RFC 4648 Section 5](https://datatracker.ietf.org/doc/html/rfc4648#section-5)
excluding `=`). Because raw MXIDs contain disallowed characters (`@`, `:`, `.`) and can themselves be up to 255 bytes
long, `<participant_id>` MUST be `mx_` followed by the unpadded base64url encoding of the SHA-256 hash of the MXID.

A pointer within the `PatchObject` MUST only modify the following properties:

- `participants/<participant_id>` or `participants/<participant_id>/*`
- `recurrenceOverrides/*/participants~1<participant_id>` or
  `recurrenceOverrides/*/participants~1<participant_id>~1*`

Because each entry in `recurrenceOverrides` is itself a `PatchObject` whose keys are JSON Pointers, `/` inside those
keys MUST be escaped as `~1` per [RFC 6901](https://datatracker.ietf.org/doc/html/rfc6901). When updating a participant
property for a single occurrence (such as `participationStatus`), clients SHOULD patch the specific sub-property
(`recurrenceOverrides/<recurrence_id>/participants~1<participant_id>~1participationStatus`) rather than replacing
`participants~1<participant_id>`, so inherited properties like `calendarAddress` on the base
`participants/<participant_id>`
are preserved.

The `calendarAddress` property MUST NOT be included in `m.jscalendar.patch` (if present on the base `Participant`, it
is overwritten by the `sender`'s Matrix user URI during reconstruction; per JSCalendar 2.0, `calendarAddress` MUST NOT
be
patched within `recurrenceOverrides`).

In JSCalendar 2.0, any key in `recurrenceOverrides` that is not generated by `recurrenceRule` is treated as an
additional occurrence (`RDATE`). To prevent regular participants from adding new occurrences, a pointer targeting
`recurrenceOverrides/<recurrence_id>/...` MUST only reference a `<recurrence_id>` that corresponds to a valid,
non-excluded occurrence of the base `m.jscalendar.event` (either generated by `recurrenceRule` and not excluded, or
already present in the base event's `recurrenceOverrides` without `excluded: true`).

> [!WARNING]
> Clients MUST ignore any `m.jscalendar.patch` events where `<participant_id>` does not match `mx_` followed by the
> unpadded base64url encoding of the SHA-256 hash of the `sender`, or where a `recurrenceOverrides` pointer targets a
> `<recurrence_id>` that is not a valid, non-excluded occurrence of the base event.

**Example `m.jscalendar.patch` message event:**

```json
{
  "content": {
    "m.jscalendar.patch": {
      "participants/mx_WUbRzOkLuxA9RmgqEKxkpo-pIQTKaEHCVRQp-WNqaww": {
        "participationStatus": "accepted"
      },
      "recurrenceOverrides/2020-01-15T13:00:00/participants~1mx_WUbRzOkLuxA9RmgqEKxkpo-pIQTKaEHCVRQp-WNqaww~1participationStatus": "declined"
    },
    "m.relates_to": {
      "rel_type": "m.jscalendar.patch",
      "event_id": "$k7xM9qR2vLpN5sTwXyZaBcDeFgHiJkLmNoPqRsTuVwX",
      "sequence": 3
    }
  },
  "event_id": "$m3nP8rT1wYzC4vBnMlKjIhGfEdCbA987654321ZyXwV",
  "origin_server_ts": 1432735824242,
  "sender": "@example:example.org",
  "type": "m.jscalendar.patch"
}
```

Patches target specific state versions. To find all valid patches, clients SHOULD follow the `replaces_state` history of
the currently active `m.jscalendar.event` state event (as long as the `sequence` is the same) to
find valid `m.jscalendar.patch` relations.

When multiple valid `m.jscalendar.patch` events exist for the same `(event, sequence)` (for example, when a user
updates their `participationStatus`), clients MUST apply them in ascending order of `origin_server_ts`, breaking ties by
lexicographical code-point order of `event_id` (matching Matrix `m.replace` aggregation).

When a user is invited to the room and the client is able to see a single `m.jscalendar.event`
(needs [MSC4565: Share additional invite state](https://github.com/matrix-org/matrix-spec-proposals/pull/4565)), the
client SHOULD allow the user to set their `participationStatus` by automatically joining and sending the patch event.
The
client SHOULD leave the room after that action when `participationStatus` has been set to `declined`.

When a user is no longer a member of a room, their `m.jscalendar.patch` is still considered valid as long as it is not
redacted.

### Patching privately via room account data events

For private metadata (e.g., `alerts` or snoozed notifications), a room account data event
`m.jscalendar.patch.<state_key>` is introduced. The `<state_key>` corresponds to the `state_key` of the target event.
It contains the content block `m.jscalendar.patch` of the JSCalendar type `PatchObject`.


> [!WARNING]
> A pointer in the PatchObject MUST NOT change:
>
> - `@type`
> - `uid`
> - `version`
> - `participants`
> - `organizerCalendarAddress`
> - `sentBy`
> - `recurrenceId`
> - `recurrenceIdTimeZone`
> - `recurrenceRule`

If a `recurrenceOverrides/<recurrence_id>/...` pointer in `m.jscalendar.patch.<state_key>` targets a `<recurrence_id>`
that no longer corresponds to a valid, non-excluded occurrence of the base `m.jscalendar.event` (e.g., after an event is
rescheduled), clients SHOULD ignore that pointer rather than creating a phantom occurrence.

**Example `m.jscalendar.patch` account data event:**

```json
{
  "content": {
    "m.jscalendar.patch": {
      "recurrenceOverrides/2020-01-15T13:00:00/alerts~1snooze-id": {
        "@type": "Alert",
        "trigger": {
          "@type": "AbsoluteTrigger",
          "when": "2026-10-12T09:55:00Z"
        },
        "relatedTo": {
          "reminder-id": {
            "relation": {
              "snooze": true
            }
          }
        }
      }
    }
  },
  "type": "m.jscalendar.patch.a8df6573-0474-496d-8496-033ad45d7fea"
}
```

### Calendar

While rooms with calendar events can exist independently, users may want to group them. Usually, this is referred to
as a calendar. This is possible by adding rooms with a `m.jscalendar.group` state event into a Matrix space. All data of
`@type:Group` still lies within these rooms. This is intentional, because being a member of a space (e.g., a
company) does not mean that one has access to all calendar data. If, for example, a company wants to share events for
all members, these JSCalendar data could be put directly into the space room.

## Appendix

### Use cases

To better understand the use cases this proposal covers, here are a few examples and how they could
be mapped:

* **Business Meeting:** A single `m.calendar` room containing one `@type:Event` object and a MatrixRTC call.
* **Team Calendar:** A single `m.space` room containing multiple `@type:Event` objects for daily standups or weekly
  meetings and multiple children for external business meetings.
* **Hybrid Conferences:** A single `m.space` with multiple children, where each room represents a different track
  or session including a widget for live-streaming.
* **Friend Group:** A single `m.room` room containing multiple `@type:Event` objects.
* **Public Holiday Subscription List:** A single `m.calendar` room containing multiple `@type:Event` objects.

There are a few other use cases that would require further MSCs based on this proposal:

* **TODO List / Tasks:** Supporting task objects (e.g., via an `m.jscalendar.task` state event) once IETF defines the
  JSCalendar `Task` extension (currently reserved for future work in JSCalendar 2.0).
* **Event Scheduling:** A mediator-like feature within a room to automatically share free time-slots.
* **Shadow Copies:** Using a specialized room to act as a bridge for "family" or "work" calendars.

### Compatibility with existing systems

For calendars based on Matrix to have a future, compatibility must be considered from the very beginning. While
JSCalendar already addresses this for the data model, the issue of communication remains unresolved. Since nearly all
existing systems use email to exchange copies of calendar entries, the following section examines various approaches to
backward compatibility. These are merely suggestions. What all these ideas have in common is that Matrix rooms should be
guest accessible (via a link) so that external users can also join video calls, for example.

#### Matrix client with integrated email client

For sending and receiving emails with iCal-based calendar event copies, a Matrix client could integrate an email client.
This works best when the user has only one Matrix-email-bridged client, is receiving calendar events, and there is no
other Matrix user involved. As soon as the event is managed in Matrix and other Matrix users are involved, there are
many open questions, such as who is sending the email.

#### Matrix Bot

A Matrix bot gets its own email address. A user can delegate email sending to a bot by inviting it to Matrix calendar
event rooms. The bot can then send email copies of the exported JSCalendar event by reading the participants field and
changing the participants field based on received emails. It could even further bridge regular chat messages. When a
user receives an email calendar event copy, they can forward it to the bot's email address to have it bridged to Matrix.

#### Matrix Appservice

Based on the ideas in the Matrix bot section, an appservice could be more integrative. For example, a company could
connect the appservice to an email backend to filter, send, and receive email calendar event copies on behalf of a
user via a double-puppeting bridge. This would make integration almost invisible for both sides.

## Potential issues

### Using JSCalendar 2.0 specification

The JSCalendar 2.0 specification was designed around a "copy-and-share" model. Matrix, however, uses a
"state-synchronization" model. This transition requires the adaptations detailed in this proposal (such as the `entries`
reconstruction) to ensure that the distributed state remains consistent and functional across federated servers.

### Collecting patches via `replaces_state`

Currently, clients are expected to follow `unsigned.replaces_state` across prior `m.jscalendar.event` state events with
the same `sequence` to collect `m.jscalendar.patch` relations. However, `unsigned.replaces_state` is optional and may
be absent over federation, after state resolution, or in `/sync` state for newly joined users, and the `/relations`
endpoint only queries relations against one `event_id` at a time. A more robust approach may be needed.

### Auto-leaving invite-only rooms after declining

Automatically joining an invite-only room to send a `m.jscalendar.patch` with `"participationStatus": "declined"` and
immediately leaving consumes the room invite. As a result, the user can no longer update their `participationStatus`
later, nor respond if the organizer updates the event and increments `sequence`, without being re-invited.

### Redacting `m.jscalendar.event` vs. state event permissions

Removing an `@type:Event` by redacting the `m.jscalendar.event` state event requires the sender to hold the room's
`redact` power level (typically 50). A user who has been granted permission to send and update `m.jscalendar.event`
state events may lack moderator `redact` permissions.

## Alternatives

### One room as one calendar

Instead of a calendar being a view of various rooms containing synchronized calendar events, a calendar could always be
exactly one room and the updates are sent and received via copy-share, similar to email. This approach is used
in [MSC4496](https://github.com/matrix-org/matrix-spec-proposals/pull/4496). While this mimics the way
calendar events are shared today via email, it also inherits all the problems discussed in the introduction of this
proposal.

### Matrix native events

Designing a new, custom data structure specifically for Matrix would avoid the need for JSCalendar. However, this would
sacrifice the interoperability, import/export capabilities, and the massive ecosystem of existing tools that a
standardized specification provides.

### Re-use Matrix relations

Both Matrix and JSCalendar define a relation system. Because Matrix only allows one relation per event and JSCalendar
requires multiple relations, JSCalendar relations are re-used. This also makes it easier to form the final obtained
`@type:Group`.

## Security considerations

### Encrypted state and account data

This proposal introduces additional metadata to Matrix rooms. All data defined in this proposal is intended to be
compatible with current encryption standards. However, because current Matrix implementations do not support the
encryption of state events or a general way to encrypt account data without new secrets, some data remains
unencrypted. Implementers should be aware that calendar metadata (titles, times, participants) are mostly visible to and
forgeable by the home server. This is especially an issue for public homeservers while it may
be negligible for corporate environments. [MSC4362](https://github.com/matrix-org/matrix-spec-proposals/pull/4362) would
be a candidate for encrypting state events.

### Permissions

This proposal does not explicitly define rules who can send an `m.jscalendar.*` event. Instead, standard Matrix power
levels can be used to give certain users the right to create, edit and moderate `m.jscalendar.*` events.

## Unstable prefix

To ensure compatibility during development, the following prefixes MUST be used:

- room type `m.calendar` → `de.connect2x.msc4569.calendar`
- state event type `m.jscalendar.group` → `de.connect2x.msc4569.jscalendar.group`
- state event type `m.jscalendar.event` → `de.connect2x.msc4569.jscalendar.event`
- message event type `m.jscalendar.patch` → `de.connect2x.msc4569.jscalendar.patch`
- room account data type `m.jscalendar.patch.*` → `de.connect2x.msc4569.jscalendar.patch.*`
- content block type `m.jscalendar.group` → `de.connect2x.msc4569.jscalendar.group`
- content block type `m.jscalendar.event` → `de.connect2x.msc4569.jscalendar.event`
- content block type `m.jscalendar.patch` → `de.connect2x.msc4569.jscalendar.patch`
- event relation type `m.jscalendar.patch` → `de.connect2x.msc4569.jscalendar.patch`

## Dependencies

This MSC builds on:

- [MSC4565: Share additional invite state](https://github.com/matrix-org/matrix-spec-proposals/pull/4565)
