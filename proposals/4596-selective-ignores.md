# MSC4596: Selective Ignores

Currently, ignoring a user is a pretty blunt tool. When a user is ignored, the homeserver no longer
sends any events from the ignored user through `/sync`, their messages are hidden from `/messages`,
and you cannot fetch individual events from them, nor view context of events they sent.

[MSC4406: `M_SENDER_IGNORED` error code][MSC4406] improved a situation where an ignored user is
replied to by another user, and [MSC4584: Soft-ignoring][MSC4584] introduces a new mechanism
that resolves the "self-blinded moderator" problem, but is rather broad in scope
(but more powerful).

This proposal introduces a middle-ground: "selective ignores". When a user is ignored, there is now
an option for the "ignore level", and "exclusion rooms". This grants most of the desired granular
control presented by [MSC4384], but without requiring a whole new ignore processing system.

[MSC4406]: https://github.com/matrix-org/matrix-spec-proposals/pull/4406
[MSC4584]: https://github.com/matrix-org/matrix-spec-proposals/pull/4584

## Proposal

The [`m.ignored_user_list` account data event][ignore-spec] is extended such that each object in
`ignored_users` gains the following fields:

```jsonc
{
  // string (optional): One of "hard", "soft".
  // Defaults to "hard" if omitted or empty.
  //
  // When the mode is "hard", the traditional ignore behaviour is applied (i.e. events are
  // completely hidden).
  // When the mode is soft, events are still sent to clients by the server.
  //
  // If unrecognised, the value is treated as "hard",
  // to avoid unintentionally over-relaxing the ignore.
  "mode": "soft",
  // Any overrides to "mode" (or any future ignore metadata) on a per-room basis.
  // If a room's ID is not a key of this object, it should use the top-level metadata.
  // In this case, it'd only use the "mode".
  "overrides": {
    "!example-room": {
      // Any top-level keys that want to be overridden.
      // Obviously, only "mode" introduced by this proposal will be overridable, as
      // overriding overrides within overrides is too complicated.
      // If a field is missing from this object, its top-level value is used instead.
      "mode": "hard"
    }
  }
}
```

With the above illustration, `@alice:example.com` would be:

- "soft" ignored globally.
- "hard" ignored in the room `!example-room`.

No mechanism is provided to change the default `mode`, it is strictly per-user.

The [server behaviour for ignores][ignore-spec-server] is modified such that **events** sent by
users with a `soft` `mode` are still sent to clients via the normal mechanisms
(`/sync`, `/messages`, `/event`, `/context`, etc.). Invites are still withheld regardless of the
setting.

The [client behaviour for ignores][ignore-spec-client] is modified such that events received by
users with a `soft` `mode` are still shown in the relevant room's timeline, but SHOULD be hidden
in some capacity by default (for example, collapsing the message, or forcing a spoiler on the text).

The `mode` is determined by checking `m.ignored_user_list[user_id]["overrides"][room_id]["mode"]`,
falling back to `m.ignored_user_list[user_id]["mode"]`, and then defaulting to `hard` if there's no
explicitly defined mode.

[ignore-spec]: https://spec.matrix.org/v1.19/client-server-api/#mignored_user_list
[ignore-spec-server]: https://spec.matrix.org/v1.19/client-server-api/#server-behaviour-17
[ignore-spec-client]: https://spec.matrix.org/v1.19/client-server-api/#client-behaviour-25

## Potential issues

None.

## Alternatives

[MSC4584: Soft-ignoring][MSC4584] is a significantly stronger proposal that brings
more powerful controls, akin to that of [MSC4155: Invite filtering][MSC4155], however is
consequently more complex.

[MSC4155]: https://github.com/matrix-org/matrix-spec-proposals/pull/4155

## Security considerations

None.

## Unstable prefix

- `mode` -> `uk.timedout.msc4596.mode`
- `overrides` -> `uk.timedout.msc4596.overrides`

Servers SHOULD advertise `uk.timedout.msc4596` via `/versions` `unstable_features`
to signal to clients that soft-ignores are supported, as otherwise the presence of the user
in the ignore object will enforce a hard ignore even with a soft mode set.

`uk.timedout.msc4596.stable` should be advertised when the proposal is accepted but not yet in a
release of the specification, to encourage a migration to stable identifiers.

## Dependencies

None.
