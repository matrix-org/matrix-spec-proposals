# MSC4600: Requiring remote signatures on invites

Since the introduction of invites to Matrix, the `/_matrix/federation/*/invite/{room_id}/{event_id}` endpoint has served
two purposes: it informs non-resident servers that one of their users has received an invite, and it allows invitee
servers to [provide a
signature](https://spec.matrix.org/v1.19/server-server-api/#put_matrixfederationv1inviteroomideventid:~:text=when%20a%20user%20invites%20another%20user%20on%20a%20different%20homeserver%2C%20a%20request%20to%20that%20homeserver%20to%20have%20the%20event%20signed%20and%20verified%20must%20be%20made)
on invite events. Therefore, in theory, a server may block remote invites at its discretion by refusing to provide its
signature on the invite event. However, this signature is not required to be present by the event authorization rules,
making it effectively useless – even if a remote server declines to sign an origin server’s invite, the origin can
federate the invite event anyway with no problems. This proposal adjusts the event authorization rules to make this
signature required in a future room version.

## Proposal

### Auth rule changes

This proposal adjusts event auth rules and thus requires a new room version. The latest room version at the time of
writing is version 12, so this version is used as a base for the new version.

A new auth rule is inserted after auth rule 5.4.1 (“If `content` has a `third_party_invite` property”). The contents of
this auth rule are as follows:

2.  If `content` does *not* have a `third_party_invite` property:
    1.  If the event does *not* have a valid signature from the server to which the `state_key` user belongs, reject.

This auth rule is trivially satisfied for invites sent to users on the same server as the sender. For invites sent to a
user on a different server, this auth rule requires that server to sign the event, as servers have been expected to do
for some time.

### Clarifications regarding the v2 invite endpoint

This proposal clarifies how and when to use `PUT /_matrix/federation/v2/invite/{roomId}/{eventId}` ([v2
spec](https://spec.matrix.org/v1.19/server-server-api/#put_matrixfederationv2inviteroomideventid)):

- When a server wishes to send an invite in a room to a remote server, it MUST use `/v2/invite` to obtain the remote
  server’s signature before it attempts to federate the invite event.
  - This is required even if the room version’s auth rules do not check this signature.
  - This is required even if the remote server is a resident of the room and will receive the invite event in a
    transaction.
- When a server receives a request to `/v2/invite`, it MUST NOT treat the provided invite event as valid and
  authenticated after signing it, or attempt to federate the invite event to other servers, even if it is a resident of
  the room. However, it SHOULD store the invite event (and other information such as the `invite_room_state`) somewhere
  separate from the normal event storage, to allow it to sync the invite to interested devices. If it is a resident of
  the room, it MUST persist the invite event as normal when it receives the event in a transaction.
  - This protects against server developers being tempted to write insecure logic. Invite events received from
    `/v2/invite` cannot be authorized if a server is not a resident of the room, so for the sake of consistency servers
    should never try to authorize them – if the server is a resident it will get the event in a transaction shortly
    afterwards.

### Deprecating the v1 invite endpoint

`PUT /_matrix/federation/v1/invite/{roomId}/{eventId}` ([v1
spec](https://spec.matrix.org/v1.19/server-server-api/#put_matrixfederationv1inviteroomideventid)) is deprecated by this
proposal, for removal in a future spec version. It has been *de facto* deprecated since the introduction of the v2
endpoint, so homeservers have had plenty of time to switch away from it.

## Potential issues

Making the invitee server’s signature required for authorization creates a circular dependency when sending invites.
Inviting servers cannot send invite events that are not authorized, but they cannot authorize an invite without asking
the invited user’s server for a signature using the `/v2/invite` endpoint. Unfortunately, the act of sending a request
to this endpoint will also trigger the invited user’s server to sync the invite to the invited user, *even if* the
invite is discovered to not pass authorization by the inviting server once it has the signature it needs. Furthermore,
the invited user’s server cannot attempt to authorize the invite itself before signing the event, because it may not be
a resident of the room. This means that the invited user’s server and the other servers in the room may temporarily
disagree on whether or not a user is invited. A proper solution to this problem will require a future MSC to split
“signing an invite” and “sending an invite to a non-resident server” across two distinct endpoints, but for the time
being servers MAY choose to mitigate this by continuing to check authorization before sending the signing request and
simply skipping this MSC’s new auth rule when doing so.

## Alternatives

The event-signing requirement could be removed from `/v2/invite`. This removes remote servers’ agency over invites to
their users, however, and is thus seen as undesirable.

## Security considerations

As mentioned in the `/v2/invite` endpoint’s current documentation, servers must thoroughly validate invite events they
are asked to sign before signing them. Additionally, servers requesting signatures must be careful with the returned
event, as the signing server may make modifications to the event data beyond adding its signature.

## Unstable prefix

Servers wishing to implement this proposal may add support for the unstable room version `org.continuwuity.msc4600`,
which incorporates this proposal’s new auth rule but is otherwise identical to room version 12 in all respects.

## Dependencies

None.
