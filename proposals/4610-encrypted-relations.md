# MSC4610: Encrypted Relations

End-to-end encrypted messages in Matrix have the event type m.room.encrypted and are unreadable for servers. This also makes different types of encrypted events indistinguishable for server-side power level checks and push rules. This is already a problem for poll responses and will become one for reactions once we decide to encrypt them as well (as proposed in MSC4392).

We want to hide the content of reactions, poll responses and possibly other types from the server, while still being able to handle their power levels differently. For example, in a read-only room where only moderators or admins with a power level >= 50 can send default timeline events, we effectively also prohibit reactions and poll responses, even though it might be desirable to allow them for normal users.

Such events would also normally not trigger a push notification in an unencrypted room. But once they are wrapped in an m.room.encrypted event, the server is not able to distinguish them from other messages and sends out a push notification. This wakes up all participating devices in the room, only for the clients to discard the notification and do nothing. This not only drains the battery but can also lead to problems, especially with APNs.

Simplified sliding sync also counts every m.room.encrypted event as activity that moves a room up in the list, which could be prevented by using a different type.

The server's calculation of unread counts, both in the sync response and in push notifications, also becomes less reliable.

## Proposal

Introduce a new event type m.room.encrypted_relation, which works the same as m.room.encrypted but does not trigger a push notification and can be handled differently in the power levels.

This type is used instead of m.room.encrypted for the following event types:

- m.reaction
- m.poll.response (unstable: org.matrix.msc3381.poll.response)

Unlike with m.room.encrypted, the encrypted payload of m.room.encrypted_relation MUST include m.relates_to. For m.reaction, m.relates_to MUST NOT be included in the unencrypted content. For m.poll.response, it SHOULD also be included there, so that clients can still fetch all responses using the /relations endpoint.

Clients MUST ignore m.room.encrypted_relation events whose decrypted type is not in this list. Otherwise, users could bypass the power level of m.room.encrypted by sending e.g. an m.room.message this way.

Later MSCs may extend this list, for example with:

- m.beacon
- m.thread.name (unstable: moe.crafty.matrix.thread_name)

### Power levels

Clients can set events_default to e.g. 50 and events\["m.room.encrypted_relation"\] to 0 to create a read-only room in which users are still able to participate in polls and send reactions.

### Push rules

The default rule .m.rule.encrypted only matches m.room.encrypted events, however to not trigger notifications in rooms which are configured to notify for all events, we introduce a new override push rule .m.rule.encrypted_relation: 

```json
{
  "rule_id": ".m.rule.encrypted_relation",
  "default": true,
  "enabled": true,
  "conditions": [
    {
      "kind": "event_property_is",
      "key": "type",
      "value": "m.room.encrypted_relation"
    }
  ],
  "actions": []
}
```

## Potential issues

### Backwards compatibility

m.room.encrypted_relation events are unknown to all existing clients and cannot be parsed by them at all.

Clients MUST still accept m.poll.response events sent as m.room.encrypted, and SHOULD only start sending the new type once support is sufficiently widespread.

### Metadata leak

Adding a different type leaks a small amount of metadata. An attacker can now distinguish between a normal message and a relation to a message, and could guess whether it is a reaction or a poll response. For reactions this is still an improvement as the key is now encrypted.

## Security considerations

Servers can not verified the encrypted event type. Restricting the allowed types only relies on correct client behavior.

## Alternatives

A flag in the m.room.encrypted content, such as "m.priority": "low", could also be evaluated by push rules, but power levels only check the event type. Supporting it there would require changes on the server side and might require a new room version.

Edits must have the same type as the original event and can therefor not be sent as m.room.encrypted_relation.

## Unstable prefix

|                              |                                                |
|------------------------------|------------------------------------------------|
| Stable                       | Unstable                                       |
| `m.room.encrypted_relation`  | `com.famedly.msc4610.encrypted_relation`       |
| `.m.rule.encrypted_relation` | `.com.famedly.msc4610.rule.encrypted_relation` |

## Dependencies

None.
