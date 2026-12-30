# MSC4609: Threaded typing notifications

[Typing notifications](https://spec.matrix.org/latest/client-server-api/#typing-notifications) are
scoped to a room. Since [threads](https://spec.matrix.org/latest/client-server-api/#threading) were
added, a user writing a reply in a thread appears to be typing in the main timeline, and users
reading the thread cannot tell who is typing there. Some clients and bridges avoid this by not
sending typing notifications from threads at all.

Read receipts and notification counts are already thread aware
([MSC3771](https://github.com/matrix-org/matrix-spec-proposals/pull/3771),
[MSC3773](https://github.com/matrix-org/matrix-spec-proposals/pull/3773)). This proposal does the
same for typing notifications by adding an optional thread ID.

## Proposal

### Client-Server API: sending

`PUT /_matrix/client/v3/rooms/{roomId}/typing/{userId}` gains an optional `thread_id` string in the
request body, containing the event ID of the thread root:

```json
{
  "typing": true,
  "timeout": 30000,
  "thread_id": "$thread_root"
}
```

If `thread_id` is absent, the user is typing in the main timeline, or the client does not support
this feature.

A user has at most one typing state per room. Each request with `typing: true` replaces the previous
state, including the thread: moving from a thread to another thread, or to the main timeline, needs
only one request. `typing: false` stops the user typing in the room, and any `thread_id` sent with it
is ignored.

A `thread_id` which is not a string, or is an empty string, is rejected with `400 M_INVALID_PARAM`.
Servers do not need to check that it refers to a known event or thread root.

A change of thread counts as a change of typing state, so servers notify local clients and remote
servers even though the set of typing users is unchanged.

### Client-Server API: receiving

The `m.typing` ephemeral event gains an optional `threads` object, mapping user IDs to thread root
event IDs:

```json
{
  "type": "m.typing",
  "content": {
    "user_ids": ["@alice:example.org", "@bob:example.org"],
    "threads": {
      "@alice:example.org": "$thread_root"
    }
  }
}
```

`user_ids` is unchanged and still lists every typing user. A user in `user_ids` with an entry in
`threads` is typing in that thread; all others are typing in the main timeline. Entries for users not
in `user_ids` are ignored. Like `user_ids`, `threads` replaces whatever the client knew before.

Application services receiving ephemeral events get the same content.

### Server-Server API

The `m.typing` EDU content gains the same optional `thread_id`:

```json
{
  "edu_type": "m.typing",
  "content": {
    "room_id": "!room:example.org",
    "user_id": "@alice:example.org",
    "typing": true,
    "thread_id": "$thread_root"
  }
}
```

The receiving server stores it with the user's typing state and uses it to build `threads`. An EDU
without `thread_id` clears any thread previously recorded for that user. An invalid `thread_id` is
ignored, and the EDU is otherwise processed as normal.

## Potential issues

Clients and servers which do not support this proposal keep today's behaviour: thread typing shows
as room typing. A server which drops `thread_id`, either the sender's or the receiver's, has the same
effect.

A user typing in two places at once, for example on two devices, is only shown in the most recent
one. Typing state is already per user rather than per device, so this is accepted.

## Alternatives

* **Separate typing state per thread.** This would handle a user typing in several places at once,
  but each thread would need its own timeout and stop handling, and a `typing: false` without a
  `thread_id` would become ambiguous.
* **Only list main timeline users in `user_ids`.** Older clients would no longer show thread typing
  in the main timeline, but would not see it at all, including those which show thread replies in the
  main timeline.
* **[MSC3038](https://github.com/matrix-org/matrix-spec-proposals/pull/3038), typed typing
  notifications.** It could carry an `m.thread` relation in its partial event. It covers a much wider
  problem, and this proposal is small enough to land on its own. The two are compatible.

## Security considerations

Users in a room, and their servers, learn which thread a user is typing in. They would learn this
anyway once the message is sent, but not if it is never sent. Clients already choosing not to send
typing notifications are unaffected.

`thread_id` is an arbitrary client-supplied string which is relayed to others, so servers should
limit it to the maximum event ID length (255 bytes), treating longer values as invalid.

## Unstable prefix

While this proposal is unstable:

| Stable | Unstable |
| ------ | -------- |
| `thread_id` (request body and EDU) | `com.beeper.thread_id` |
| `threads` (`m.typing` event) | `com.beeper.threads` |

Servers advertise support with `com.beeper.threaded_typing` in the `unstable_features` of
`/_matrix/client/versions`.

## Dependencies

None.
