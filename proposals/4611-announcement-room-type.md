# MSC4611: Announcement room type

It is not uncommon to want a room in Matrix to be read-only to all but administrators for the
purposes of broadcasting messages. This is frequently exploited by software projects to use these
"announcement" rooms to broadcast messages to notify all room participants of, for example:
new releases, upcoming releases, meta changes, etc.
Examples of this would be the Synapse Announcements room, which is used by the Element team to
announce when new versions of Synapse are available, as well as communicate any potential hiccups
(like packaging delays) in a clear and high-visibility fashion.

However, this approach has a problem: even when a room is read-only, users can still send events.
Most commonly, these consist of membership changes, like joins, profile updates, leaves, and bans.
These public rooms are also typically protected by a moderation bot that synchronises server ACLs.
Many of these such rooms also permit all users to react to messages, which contributes to "hidden"
events that need paginating. There can be hundreds or even thousands of these such events between
important messages, which means these rooms often end up with a signal to noise ratio so high that
they aren't much better than regular public rooms with pinned messages.

This proposal seeks to introduce a new [room type](https://spec.matrix.org/v1.20/client-server-api/#types),
`m.announcement`, which has certain implications for how clients should interface with and present
rooms denoted with this type.

## Proposal

The new room type `m.announcement` is introduced. Clients supporting this room type are expected
to present the option to make a new room an "announcement" room while creating rooms, and doing
so will set the `type` in the `creation_content` object of the
[`POST /_matrix/client/v3/createRoom`](https://spec.matrix.org/v1.20/client-server-api/#post_matrixclientv3createroom)
to `m.announcement`.

Upon receiving a room create request with this `type`, servers MUST create power levels with default
values that deny regular users the ability to send messages. This could be done (for example) by
raising `events_default` to that of `state_default`,
or lowering `users_default` to `events_default - 1`.
Power level overrides specified by the client should still be applied as normal.

When viewing a room with the type of `m.announcement`, clients MUST hide non-message events from
users who cannot send events. This means that read consumers of the room will only see messages,
even if the client received other events under the hood. This also means state events are hidden
from read-only users, as those state events usually will not be relevant.
Ultimately, this means read-only users should ONLY see `m.room.message` and `m.sticker` messages,
potentially with annotations. Moderators are able to see non-message events in case there is
offensive content that needs to be dealt with.

Clients MAY wish to use a different filter when paginating the history of announcement rooms.
Using a room filter that only asks for the mentioned event types, such as
`{"types":["m.room.message","m.sticker","m.reaction","m.room.redaction"]}`, will permit faster
pagination of content the user wishes to see, reducing the time spent loading more pages that
are potentially just hidden events.

The new room type has no bearing on notifications - writers who wish to notify the entire room
to an announcement must continue doing so via `@room` mentions.

## Potential issues

Hiding all but select events may cause incompatibilities in the future, and may be arbitrarily
too restrictive in a way that annoys use-cases not considered in this proposal.
Resolving such may require amending proposals in the future.

## Alternatives

Clients may apply the semantics of the room type to rooms that are already read-only, potentially
accounting for other heuristics like member count. This ultimately however will not be reliable and
will just be attempting to guess the same information this proposal explicitly defines.

A new message type could be used instead of a dedicated room type that brings specific prominence to
more important messages like announcements, but this does not tackle the noise problem introduced by
other events like membership changes and ACL changes.

## Security considerations

Announcement rooms could be used by malicious unprivileged actors to smuggle illicit content that
most users are unable to see due to the hide-by-default behaviour.
This is remediated with the power levels adjustment, and the clause that disables the
hide-by-default behaviour for users who can write to the room (typically moderators).

## Unstable prefix

| Stable           | Unstable                           |
| ---------------- | ---------------------------------- |
| `m.announcement` | `uk.timedout.msc4611.announcement` |

If this proposal is accepted, clients SHOULD alias the unstable type to the stable type,
so that rooms created with this unstable type will continue to function even after stable adoption.

## Dependencies

None.
