# MSC4605: Ephemeral Timeline Messaging ("Whispers")

The Discord API provides a mechanism for bots to send so-called "ephemeral messages" to users in response to
interactions. These messages appear in the timeline as normal, but are lost after they are dismissed. This proposal
introduces ephemeral timeline events (also known as "Whispers") using optionally Olm-encrypted to-device messages.
Whispers can be utilized by bots to share command responses, and even by users for small inline messaging.

## Proposal

### `m.whisper` event type

The `m.whisper` event type encapsulates a standard room event, which is then sent as a [to-device event][TDM] (TDM).

The contained event SHOULD be a `m.room.message`. Other event types are not forbidden, so clients should be cautious and
only render whispers that lack side effects (for example, a whispered `m.reaction` MAY be ignored). Clients SHOULD
ensure whispered events are visually distinct when rendering them in the timeline.

In end-to-end encrypted rooms, `m.whisper` SHOULD be encrypted as an [`m.room.encrypted`] event using [Olm] before being
sent. For encrypted whispers, the `room_id` is removed from the contents and instead moved to the top level in
plaintext. This is required so servers can [authorize](#authorizing-whispers) whispers.

When referencing rooms with encryption disabled, whispers SHOULD NOT be encrypted.

For messages contained within whispers, clients MAY honor `m.mentions`.

#### Properties

| Name               | Type         | Description                                                                                |
| ------------------ | ------------ | ------------------------------------------------------------------------------------------ |
| `origin_client_ts` | `integer`    | **Required:** Timestamp (in milliseconds) on originating client when this event was sent.  |
| `room_id`          | `Room ID`    | The ID of the room this whisper is intended to be displayed in. Required when unencrypted. |
| `type`             | `string`     | **Required:** The type of the encapsulated event.                                          |
| `content`          | `object`     | **Required:** The body of the encapsulated event.                                          |

#### Example

Plaintext whisper:

```jsonc
{
    "sender": "@logn:zirco.dev",
    "type": "m.whisper",
    "content": {
        "origin_client_ts": 1797903802495,
        "room_id": "!nexy-EHE-ZDufJbaJZwNc4OpwMkjIR3Jcwp90ylObV4",
        "type": "m.room.message",
        "content": {
            "body": "example whisper",
            "m.mentions": {},
            "msgtype": "m.text"
        }
    }
}
```

Encrypted whisper:

```jsonc
{
    "sender": "@logn:zirco.dev",
    "type": "m.whisper",
    "content": {
        "algorithm": "m.olm.v1.curve25519-aes-sha2",
        "sender_key": "<sender_curve25519_key>",
        "ciphertext": {
            "<device_curve25519_key>": {
                "type": 0,
                "body": "<base64_encoded_olm_message>"
            }
        },
        "room_id": "!nexy-EHE-ZDufJbaJZwNc4OpwMkjIR3Jcwp90ylObV4" // added to whispers only
    }
}
```

### Device selection

Generally, whispers should be sent to all devices on the target user using [`/sendToDevice`]. The special device ID `*`
may be used in place of a device ID for whispers sent in unencrypted rooms. However, in end-to-end encrypted rooms,
senders SHOULD only send the whisper TDM to [cross-signed devices][xsig].

### Timeline ordering

When a client receives a whisper, it SHOULD determine an appropriate location within the timeline. Often, this is at the
end of the timeline. However, when a client starts up after a break from syncing, it will receive a batch of both
whispers and events with no proper way to order them.

Clients SHOULD consider the following factors when ordering whispers in the timeline:
- The whisper's `origin_client_ts`
- Relations (`m.relates_to`) within the wrapped event, if any

For example, if a whisper is `m.in_reply_to` another event, clients MAY wish to display the whisper no earlier than that
replied-to event.

### Authorizing whispers

To prevent users from receiving abusive content in whispers, sending them is restricted to the `events["m.whisper"]`
power level.

> [!WARNING]
> When handling encrypted whispers, clients must be sure to use the top-level `room_id` and not any room ID specified
> within the ciphertext, which was inaccessible to the server during this check. Whispers MUST NOT be displayed in any
> other room.

When the sender calls [`/sendToDevice`] with the `m.whisper` event type, the server SHOULD evaluate the following.
- The sending user is a member of the listed `room_id`, and
- The sending user would have sufficient power to send `m.whisper` events, given the current state of the room

If one of the above conditions is false, the sending server SHOULD reject the request.

When a client receives a whisper, the client MUST perform the same checks at the time of receipt, dropping the whisper
if either of the above conditions are false.

### Ignored users

Servers SHOULD NOT sync to clients whispers received from users that the target has [ignored][ignores]. Clients SHOULD
additionally hide whispers from ignored users if any are received.

## Potential issues

### Limited ordering guarantees

To-device messages are not part of the standard timeline. Because whispers are EDUs, they lack server-assigned ordering
relative to normal room events.

`origin_client_ts` is an untrusted field, sent by the sending client. Additionally, relations to events not available to
the recipient may be impossible to order reliably.

Like all other timeline ordering in Matrix, it is up to the client to determine a heuristic which adequately determines
where to place whispers in the timeline, including when receiving a large batch of events on first sync.

### No delivery guarantees

Because to-device messages are not durable room history, whispers may easily be lost or expired if the recipient has no
active devices or federation is intermittent. Because whispers are intended to be used in response to bot interactions
and not to be used as a form of asynchronous messaging, this is considered acceptable.

Likewise, a client unaware of this proposal will not receive whispers, and will simply ignore the to-device message. 

### Independence of devices

Because whispers are delivered to all of a user's devices, a whisper dismissed by a user on one device may still appear
on another, and dismissals do not automatically sync across devices. Servers may wish to expire old whispers to help
eliminate this problem for devices not actively syncing when a whisper was sent.

### Arbitrary event types

Because any event may be wrapped in `m.whisper`, not just `m.room.message`, it is left to the clients to determine what
events have undesirable side-effects and hide them.

### Computational expense

Establishing multiple Olm sessions and encrypting whispers to users who potentially have dozens of devices is
computationally expensive. For this reason, encryption is optional, and clients may use additional heuristics
restricting the target device list (such as only sending to the device ID being replied to).

### Trust and safety

Whispers create a major concern for room moderators, as they provide a potential for mass spam that the moderators
cannot see. For this reason, this proposal ties sending whispers to the `events["m.whisper"]` power level, allowing room
moderators to restrict the sending and visibility of whispers to only trusted users.

Additionally, this proposal does not provide a mechanism for users to report whispers. Further work on reporting, such
as reporting to communities, is expected to potentially aid here.

## Alternatives

### Doing none of this

Bots could continue to send messages in the open, to all users of a room. This clutters the room's timeline to users who
may not need certain information. Room-wide persistent events are not always desirable, which is why this proposal was
written.

### Trusted senders list

The power-level backed authorization method could be substituted by hiding whispers by default, and restricting received
whispers to an `account_data`-backed trusted user list. This was rejected because whispers are likely to be most useful
to bots that are trusted by room moderators. Rooms that want to allow user-to-user whispers may leave the power level at
`events_default`.

### Top-level power levels key for whispers

The `m.room.power_levels` schema could be updated to have a top level key for `whisper`, but this would require a room
version breaking change. For this reason, this proposal restricts the required authorization changes inside the already
existing `events`.

### Custom EDU type

A custom EDU type could be created, and clients could be allowed to send it directly in a manner similar to [MSC2477].
Additionally, EDUs in general could be encrypted, as specified by [MSC3673]. However, neither of these proposals
directly address the ephemeral messaging use case, so this proposal stands independently.

## Security considerations

### Untrusted recipient devices

Olm protects against servers from viewing the contents of the whisper, but does not prevent an undesired device from
receiving the whisper. For this reason, this proposal recommends clients restrict the delivery of encrypted whispers to
only cross-signed clients. This behavior is similar to other to-device messages, such as Megolm room keys.

### Metadata leakage

When sending encrypted whispers, the server is aware of the target room ID, the recipient, and the approximate time of
delivery. No other metadata is exposed. The room ID is preserved in plaintext in encrypted whispers to allow servers
more moderation capability, and because room IDs are already known information in E2EE rooms, it is considered
acceptable.

## Unstable prefix

Until this proposal is merged, the following identifiers should be used in place of their stable names:

| Stable identifier | Unstable identifier         | Description                                 |
| ----------------- | --------------------------- | ------------------------------------------- |
| `m.whisper`       | `dev.zirco.msc4605.whisper` | Whisper TDM event type and power levels key |

Servers may advertise support for authorizing sent whispers by listing `dev.zirco.msc4605` in the `unstable_features`
section of the response to [`GET /_matrix/client/versions`]. Once this proposal completes FCP, servers may advertise
support for the stable identifiers by listing `dev.zirco.msc4605.stable` in `unstable_features`; clients may use this
while they are waiting for the server to adopt a version of the spec that includes this MSC.

Clients may still choose to send whispers even if the server lacks support for this proposal, because recipients
evaluate authorization themselves.

## Dependencies

None.

[TDM]: https://spec.matrix.org/v1.20/client-server-api/#send-to-device-messaging
[Olm]: https://spec.matrix.org/v1.20/client-server-api/#molmv1curve25519-aes-sha2
[`m.room.encrypted`]: https://spec.matrix.org/v1.20/client-server-api/#mroomencrypted
[xsig]: https://spec.matrix.org/v1.20/client-server-api/#cross-signing
[`/sendToDevice`]: https://spec.matrix.org/v1.20/client-server-api/#put_matrixclientv3sendtodeviceeventtypetxnid
[`GET /_matrix/client/versions`]: https://spec.matrix.org/v1.18/client-server-api/#get_matrixclientversions
[MSC2477]: https://github.com/matrix-org/matrix-spec-proposals/pull/2477
[MSC3673]: https://github.com/matrix-org/matrix-spec-proposals/pull/3673
[ignores]: https://spec.matrix.org/v1.20/client-server-api/#ignoring-users

