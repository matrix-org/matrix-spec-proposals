# MSC4603: Server signing key versions as hashes

Server signing key IDs are composed of two parts: the algorithm, which is currently always `ed25519`, and the version,
which is a string matching the regex `/[a-zA-Z0-9_]+/`. The key ID is used in events’ `signature` field to identify the
public key used to sign the event. Because the version is an arbitrary string, though, a server can change the public
key associated with a key ID in its event signatures and `/keys/query` response without changing the key ID itself. This
means that server implementations cannot store other servers’ signing keys as a map from a key ID to its associated
public key, because one key ID may have *multiple* associated public keys, and may switch between them at any time.
Servers are thus required to store every valid public key every server has ever used. Additionally, events signed with a
public key that was replaced without changing its ID will never be verifiable by servers that receive the event after
the key was changed, as they will only be able to ask notaries and the origin server for its current key.

This MSC solves this problem by requiring key versions to be a SHA256 hash of their corresponding public key, making it
impossible to change a public key without changing its version. It also introduces a new room version that enforces this
requirement.

## Proposal

To remove any ambiguity: Servers MUST NOT reuse a signing key ID for multiple signing keypairs. Therefore, servers MUST
always advertise the *same* public key for a particular key ID in responses to `GET /_matrix/key/v2/server`, and MUST
always use the *same* public key when generating a signature for a particular key ID when signing events or other data.
The remainder of this MSC describes the changes necessary to allow servers to enforce this requirement.

### New room version

This proposal adjusts the signature verification rules, and therefore requires a new room version. This new room
version, and subsequent room versions that include this proposal’s adjustments, will henceforth be referred to as
“vNext” for brevity.

### New server signing key ID format

This proposal introduces a new format for the key identifiers of server signing keys. This format is henceforth referred
to as “key ID format 2”, with the existing format being “key ID format 1”. Key ID format 2 is based off of key ID format
1, as defined in [Appendix 3.2 “Signing Details”](https://spec.matrix.org/v1.19/appendices/#signing-details), with the
following additional provisions:

1.  The *key identifer* part of the *signing key identifier* is no longer an arbitrary string. It MUST be produced using
    the algorithm [described below](#Key-identifiers-in-key-ID-format-2).
2.  The *key identifier* part of the *signing key identifier* MUST now match the regular expression `/[a-zA-Z0-9+/_]+/`.

<div class="info">

The *key identifier* is referred to elsewhere in the Matrix specification, and throughout the rest of this MSC, as the
“key version”.

</div>

#### When to use key ID format 2

Key ID format 2 must be used for the key IDs of signing keys used to sign the following objects:

- Events in vNext rooms. This includes all of these signatures, as well as other signatures added by future MSCs:
  - Signatures from the event’s origin server.
  - Signatures from the invite recipient’s homeserver, if the event is an invite.
  - Signatures from the join-authorizing server, if the event is a join and has a `join_authorized_via_users_server`
    key.
  - Signatures from the policy server, if the room has a policy server configured.
- [`SignedThirdPartyInvite`
  objects](https://spec.matrix.org/v1.19/server-server-api/#post_matrixkeyv2query_request_query-criteria:~:text=SignedThirdPartyInvite,-Name)
  in the following cases:
  - The object is part of a request to
    [`PUT /_matrix/federation/v1/3pid/onbind`](https://spec.matrix.org/v1.19/server-server-api/#put_matrixfederationv13pidonbind),
    and its parent [“Third-party Invite”
    object](https://spec.matrix.org/v1.19/server-server-api/#put_matrixfederationv13pidonbind:~:text=Third%2Dparty%20Invite,-Name)’s
    `room_id` refers to a vNext room.
  - The object is part of a request to
    [`PUT /_matrix/federation/v1/exchange_third_party_invite/{roomId}`](https://spec.matrix.org/v1.19/server-server-api/#put_matrixfederationv1exchange_third_party_inviteroomid),
    and the `roomId` in the request path refers to a vNext room.

In all other cases, signing keys using key ID format 1 MUST be used.

#### Enforcing key ID format 1

Servers MUST strictly validate that key versions of server signing keys using key ID format 1 match the regular
expression `/[a-zA-Z0-9_]+/`. This is necessary to avoid events signed with noncompliant key IDs being dropped by
servers that perform this validation but accepted by servers that do not.

#### Enforcing key ID format 2

In vNext rooms, servers MUST ensure that key IDs comply with key ID format 2 when checking signatures on
[applicable](#When-to-use-key-ID-format-2) JSON objects. To do this, they MUST independently derive the key version from
the public key using the algorithm [described below](#Key-identifiers-in-key-ID-format-2), and ensure that it is exactly
equivalent to the version used by the key that signed the relevant object. If this check fails, the signature MUST be
treated as invalid and the object must be handled appropriately. For example, this would mean dropping an event if its
origin signature fails the check, or asking a policy server about an event if its policy server signature fails the
check.

#### Key identifiers in key ID format 2

1.  Generate a SHA-256 hash of the public key. The public key is the data that is encoded as [unpadded
    base64](https://spec.matrix.org/v1.19/appendices/#unpadded-base64) and included in the `key` property of [“Verify
    Key”
    objects](https://spec.matrix.org/v1.19/server-server-api/#get_matrixkeyv2server_response-200_verify-key:~:text=key%2E-,Verify%20Key).
2.  Encode the bytes of the hash as unpadded base64.
3.  The resulting base64 string is the *key identifier* part of the *signing key identifier*.

#### Creating a key using key ID format 2

Servers must necessarily have one or more signing keys using key ID format 2 available in order to participate in vNext
rooms. Servers MAY generate and advertise a brand-new key for this purpose, or they MAY generate a fresh key ID for one
of their existing keys using format 2. Although one key ID MUST NOT map to multiple keys (regardless of its format),
multiple distinct key IDs using format 1 MAY map to the same key, so this is perfectly acceptable as long as servers
continue to advertise the key under its format 1 key ID as well.

### New server key endpoints

To allow unpadded base64 to be used in signing key IDs, the regular expression of allowed characters in key versions is
changed to `/[a-zA-Z0-9+/_]+/` by key ID format 2. This change is not backwards-compatible with servers that strictly
verify the previous allowed character set used by key ID format 1. To avoid breaking those servers, this proposal
introduces the following endpoints:

- `GET /_matrix/key/v3/server`
- `POST /_matrix/key/v3/query`
- `GET /_matrix/key/v3/query/{server_name}`

Keys using key ID format 2 MUST only be returned in requests to these `v3` endpoints, and MUST NOT be returned in
requests to the existing `v2` endpoints. The request and response formats for the `v3` endpoints are identical to those
for the `v2` endpoints, excepting the changes made by key ID format 2.

The v2 versions of these endpoints are deprecated by this proposal for removal in a future spec version. Homeserver
developers should update their validation logic if necessary and immediately begin supporting and using the v3
endpoints, even if they do not intend to implement support for vNext right away.

## Alternatives

### Avoiding backwards-incompatibility

Instead of using unpadded base64 in key ID format 2, an alternative encoding strategy could be used for public key
hashes that would fit within the current allowed character set. This would remove the need for new versions of the
server key endpoints, and allow keys using key ID format 2 to potentially be used in old rooms.

This approach was not taken for reasons of consistency and practicality. Unpadded base64 is used across the
specification to store binary data in a JSON-compatible format, and introducing a new encoding scheme just for key
versions would break from precedent and introduce additional complexity. As well, any alternative scheme would
necessarily be less space-efficient, which is an important consideration in light of MSCs like
[MSC4597](https://github.com/matrix-org/matrix-spec-proposals/pull/4597) that significantly increase the size of the
security-relevant data associated with an event. Finally, since the new server key endpoints have nearly identical
behavior to their predecessors, the author anticipates that implementing them will not be a difficult task for most
homeservers.

## Security considerations

As mentioned above, servers MUST strictly validate key ID format 1 if they do not already do so, to avoid the
possibility of splitting rooms between server implementations.

This proposal adds additional validation to the signature format, and makes no alterations to where signatures are used.
Key ID format 2 has no security implications on its own. Using a key ID following key ID format 2 in a room that does
not support it can only produce two outcomes: either the hash of the public key happens to fit within the allowed
character set for key ID format 1, in which case the event will be accepted and the room’s servers will treat it no
differently, or the hash includes disallowed characters, causing servers to drop the event.

## Unstable prefix

While this proposal is unstable, the following paths should be used for the `v3` server key endpoints:

| Stable                                | Unstable                                                             |
|---------------------------------------|----------------------------------------------------------------------|
| `/_matrix/key/v3/server`              | `/_matrix/key/unstable/org.continuwuity.msc4603/server`              |
| `/_matrix/key/v3/query`               | `/_matrix/key/unstable/org.continuwuity.msc4603/query`               |
| `/_matrix/key/v3/query/{server_name}` | `/_matrix/key/unstable/org.continuwuity.msc4603/query/{server_name}` |

Servers wishing to implement this proposal may additionally add support for the unstable room version
`org.continuwuity.msc4603`, which incorporates this proposal’s new signature checking rules but is otherwise identical
to room version 12 in all respects.

## Dependencies

None.
