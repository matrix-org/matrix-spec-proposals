# MSC4499: Server signing key caching and key ID collision handling

Reusing a signing key ID for a different public key breaks federation: Synapse uses last-write-wins, while Conduits keep
the first body seen. Servers therefore disagree about the same event and room state. Some have used `ed25519:auto` or
`ed25519:0`; a wiped database can also reset whatever counter the generator depended on. And when a new operator takes
over a domain, they may not even know there was an old deployment or prior keys associated with their domain.

This proposal says to keep each authenticated key body that is observed and try each eligible body when verifying event
signatures. It also defines how notaries return retained history, how receivers handle missing evidence, and the order
to evict keys when storage exceeds agreed bounds. It updates key caching and request syntax in the
[Server-Server API](https://spec.matrix.org/v1.19/server-server-api/#retrieving-server-keys).

A key ID is only a label; it does not prove identity. Reusing an ID for a different key body is a protocol violation.
Keeping all keys allows verification despite that violation, but does not make reuse prudent.

## Proposal

### Scope

These rules apply to remote server signing keys obtained from `GET /_matrix/key/v2/server` or
`POST /_matrix/key/v2/query`. They cover event signature verification and the caching needed for it. They do not change
room authorization rules. They also specify which keys may authenticate an `X-Matrix` request; that
request-authentication rule is below. This MSC adds no requirements for `m.federate: false` rooms.

### Caching keys

Homeservers MUST cache authenticated key responses. They MUST persist each retained body, its provenance (direct, via a
notary, or both), its clamped `valid_until_ts`, and the greatest observed `expired_ts`. For each retained payload, they
MUST persist its `verify_keys` map, clamped `valid_until_ts`, canonical payload digest as defined below, provenance, and
most recent direct-fetch timestamp (if any). Notaries MUST persist the complete origin-signed payloads required by
[Notary queries](#notary-queries) for each body they retain. Non-notaries MAY persist complete admitted payloads instead
of separate payload-selection metadata, but MUST persist each payload's clamped `valid_until_ts` and most recent
direct-fetch timestamp alongside it.

A cached response's lifetime MUST be clamped to no more than seven days from when it was fetched. Homeservers SHOULD
refresh before that clamped deadline, for example halfway through its remaining validity window. For the same body,
receivers keep the greatest clamped `valid_until_ts` observed. If a later response places a body in `old_verify_keys`,
the receiver records its `expired_ts`.

Homeservers MUST use cached keys rather than fetch on every event or request. They MUST cache fetch failures (in-memory
is sufficient) and apply exponential backoff per remote server. Authentication demand MUST NOT trigger a retry before
the current backoff delay elapses. Once it elapses, inbound demand MAY trigger one probe. While that probe is in flight,
concurrent arrivals MAY coalesce onto it or fail fast, but MUST NOT start another outbound request. If the probe fails,
the next backoff interval begins. Implementations SHOULD coalesce overlapping fetches. If they do, they MUST key the
coalescing by both the target server and the route (direct or a specific notary). A notary batch may cover several
targets, so target-only coalescing is insufficient. All waiters MUST observe the same terminal result, and one shared
failure counts once toward backoff. A successful, authenticated fetch SHOULD clear backoff.

If an event signature fails against every retained candidate, or no retained body is eligible at the event timestamp,
the receiver SHOULD refresh the key. The second case includes a known key ID with no active body; it is `Unresolved`,
not a signature failure. Receivers SHOULD try a direct fetch and then a notary historical query. Failed `X-Matrix`
request authentication MUST also trigger a fetch under the same negative-cache and backoff rules. When new evidence
arrives, receivers MUST retry retained events that were `Unresolved` or `Failed` for that key.

Implementations SHOULD let tests shorten the minimum backoff interval so they can exercise retries without waiting for
the production delay. A production backoff might start at one minute and grow to an hour.

A single payload MUST NOT contain more than 50 active keys in `verify_keys` or 3,000 retired keys in `old_verify_keys`.
Receivers MUST reject a payload that exceeds either limit.

### Accepting key responses

A key response is usable only when all of the following are true:

1. Valid JSON, with no duplicate member names within any JSON object. Receivers MUST detect duplicates in the raw JSON
   before ordinary parsing.
2. `server_name` matches the requested server; key IDs at most 255 UTF-8 bytes; it contains at least one active key.
3. A key ID maps to at most one key body within the payload (across both `verify_keys` and `old_verify_keys`).
4. Every entry in `verify_keys` has a valid origin self-signature, checked against that key's listed body.
   `old_verify_keys` entries are covered by the origin-signed payload but do not prove private key possession.
5. For a direct fetch, federation transport authenticates the endpoint for the requested server name. For a notary
   response, the notary signature is valid and the origin-signed payload is preserved unchanged.

A payload that fails validation is not evidence that the origin has no key. When a notary response contains several
payloads, a malformed payload MUST NOT prevent valid payloads in the same response from being processed.

Operators may block a specific key body for an origin. Receivers MUST omit a blocked body from the admitted set; other
valid bodies in the same payload remain admissible. A blocked body MUST NOT be admitted again from a later response. A
relayed event, state response, or bare key supplied by another server does not add key evidence.

### Collisions and retained bodies

A key body is identified by the server name, algorithm, key ID, and decoded public-key bytes. Different base64 spellings
of the same decoded bytes are the same body. The SHA-256 digest of the decoded bytes is used for indexing, logging, and
operator actions.

When an authenticated payload presents a different body under a key ID already seen, receivers MUST retain both bodies,
subject to the storage limits below. They MUST NOT choose a winner based on arrival order or whether the response came
directly or through a notary. For each body, receivers track:

- the greatest clamped `valid_until_ts` from payloads listing it in `verify_keys`;
- the greatest `expired_ts` from payloads listing it in `old_verify_keys`;
- whether it was seen directly, through a notary, or both; and
- whether it is event-backed by retained validated history.

Implementations SHOULD log a collision with the server name, key ID, and both body digests. If a body outside the
current payload verifies an event, they SHOULD log the event ID, room ID, and verifying digest.

The canonical payload digest is the SHA-256 digest of canonical JSON with `signatures` and `unsigned` removed. The
current payload is the admitted payload with the greatest clamped `valid_until_ts`; ties go to direct provenance, then
the lowest canonical payload digest. This choice is only for retention ranking and efficiency. It does not choose which
key may verify an event. A body is direct if it has appeared in a direct fetch, and notary-only otherwise. If a direct
fetch later returns the same body, promote it to direct. Receivers SHOULD try a direct fetch after learning a body from
a notary, without delaying the current verification.

A body absent from the current payload is treated as retired for storage ranking. That inference does not set an
`expired_ts`, say when the key stopped being used, or bound event verification. A newer payload that omits a key does
not prove that the key is safe to discard. Notaries and receivers may still evict it under the storage limits; eviction
can remove the only retained copy of the origin-signed payload, leaving old events unverifiable to peers that never
cached it.

A single payload with conflicting bodies under one key ID is malformed. Separate origin-signed payloads in a historical
notary response may contain different bodies under that ID. If the same body appears in both `verify_keys` and
`old_verify_keys`, the `expired_ts` applies; its active listing does not remove the retirement bound.

### Notary queries

Notaries MUST return complete origin-signed payloads without merging or editing them, apart from adding the notary's own
signature. In particular, they MUST NOT rewrite key maps or invent `expired_ts` values. When a fetch finds a body that
conflicts with one already retained, the notary MUST retain both bodies and at least one complete signed payload for
each, subject to storage limits. This applies to observations from the time the rule is deployed; it cannot restore
payloads that a notary already discarded.

For an ordinary query that names key IDs, a notary returns at most one payload per requested ID. It chooses among
retained payloads that list a retained body for that ID, preferring the qualifying payload with the greatest
`valid_until_ts`, then the lowest canonical payload digest. An empty criteria object for a named key ID (`{}`) does not
change this selection. If the server's key-ID map is empty (no IDs were requested), the notary returns its
`current_payload`; if none is retained with `valid_until_ts` at or after the current time, it SHOULD fetch a fresh
payload. If selections for different IDs produce payloads that disagree about a shared key ID, the notary processes
distinct payloads by descending `valid_until_ts`, then the canonical payload digest defined in
[Collisions and retained bodies](#collisions-and-retained-bodies) in bytewise ascending order, and omits any payload
that conflicts with one already selected. If the requester sets `minimum_valid_until_ts`, the notary SHOULD fetch a
payload that meets it. If omitted, the notary uses the current time. If it cannot meet the requested time, it MAY return
the best retained payload that meets the key-ID criteria or omit the server. It MUST NOT alter a signed payload to meet
the requested lifetime. An omitted entry means missing evidence, not “this server has no keys.”

A requester may ask for retained history by adding either `"tk.nutra.msc4499.include_historical"` (the unstable name) or
`"include_historical"` (the stable name) to a key ID's query criteria. A request MAY include both names only when their
Boolean values agree; a notary MUST reject conflicting values with HTTP 400 and `M_INVALID_PARAM`. A supporting notary
MUST return the ordinary payload and, for each retained body under that key ID, up to two distinct historical payloads:

- the payload with the greatest `valid_until_ts` that listed the body in `verify_keys`; and
- the payload with the greatest `expired_ts` that listed it in `old_verify_keys`.

The notary MUST NOT merge these payloads and MUST omit duplicate payloads across all selections. It returns the ordinary
payload first if it was not already selected, then orders the others by descending `valid_until_ts` and body digest in
bytewise ascending order. Requesters MUST authenticate each payload independently. An expired response may still prove
that a key was valid for an event's historical timestamp. Older notaries may ignore the unknown query field. If one
explicitly rejects it, the requester MAY retry once without it, but that retry provides no historical evidence.

If an upstream payload is malformed, the notary MUST still return HTTP 200 for the query and omit only that payload. It
may return other valid payloads in the same batch. An empty result or missing historical payload is missing evidence,
not proof that the origin has no keys. Requesters MUST negative-cache that failure and apply backoff; HTTP 200 does not
make an empty result a successful key resolution.

### Event and request verification

For an event signed by a server with key ID `algorithm:key_id` at timestamp `T = origin_server_ts`, receivers MUST try
every retained body for that server and ID that is eligible at `T`. The signature verifies if any eligible body
validates it. Candidate order MUST NOT change the result. Implementations SHOULD try a body in the current payload first
for efficiency and stop after a valid signature.

A body's eligibility depends on whether it has an observed `expired_ts` and on the room version:

- If the body has `expired_ts`, it is usable when `T <= expired_ts`. It is unusable when `T > expired_ts`. This bound
  applies to the event timestamp, even if verification happens later. `valid_until_ts` does not replace this retirement
  bound.
- For an unretired body in room versions 5 and later, the receiver needs an admitted payload listing that exact body in
  `verify_keys` with `valid_until_ts >= T`. If it has no such payload, it MUST refresh before accepting the signature.
  If no covering payload can be obtained, the signer is `Unresolved`.
- In room versions 1-4, `valid_until_ts` is not a cutoff for an unretired key.

Both comparisons are inclusive and use integer milliseconds. A surprising `expired_ts` is still applied as signed;
implementations MAY log it but MUST NOT reject it just because it is unusual or later than `valid_until_ts`. If
authenticated payloads give the same body different `expired_ts` values, receivers MUST keep the greatest value. Once
observed, an `expired_ts` cannot be cleared by later listing that body as active; rotation must use a new key ID.

Request authentication is separate. An `X-Matrix` request is authenticated at receipt against the origin's live keyset,
not by trying historical bodies. Among admitted payloads for that origin whose clamped `valid_until_ts` is greater than
or equal to the receiver's current time, select the live payload as follows: if any were fetched directly from the
origin, choose the one most recently fetched directly (breaking ties by greatest clamped `valid_until_ts`, then lowest
canonical payload digest defined above); otherwise choose the unexpired notary-admitted payload with the greatest
clamped `valid_until_ts` (breaking ties by that digest). Only the body mapped to the request's `key_id` in the live
payload's `verify_keys` may authenticate the request, and only if any observed `expired_ts` for that body has not passed
(`now <= expired_ts`). Bodies from superseded payloads and bodies known only from `old_verify_keys` MUST NOT
authenticate requests. If there is no live payload, the `key_id` is absent from its `verify_keys`, or the signature
fails, the receiver MUST refresh keys under the negative-cache, backoff, and coalescing rules: try a direct fetch first,
and if that fails while no unexpired direct payload is held, query a configured notary without `include_historical`,
then re-evaluate against the resulting live payload.

The required event signers depend on the room version: the origin, the event-ID domain in room versions 1 and 2, and any
restricted-join authorizer.

Each event's signature outcome is one of:

- **Invalid:** a required signature is missing or malformed. There is no usable signature for key evidence to verify.
- **Verified:** every required signer has an eligible body that validates its signature.
- **Unresolved:** at least one signer has no eligible body, or required freshness evidence could not be fetched.
- **Failed:** every signer has candidates, but at least one required signature fails against all of them.

If one signer's signature fails but another required signer has no candidates, the event is `Unresolved`: the missing
key may still validate its signature.

`Unresolved` and `Failed` are not final rejection decisions. A receiver MUST NOT permanently reject an event or its
dependants solely for either result. It MUST re-evaluate retained events when new evidence arrives. A `Failed` event MAY
be dropped locally, but MUST be fully checked again if presented later.

A state set, state response, auth chain, or later event that names an unverified event (`Invalid`, `Unresolved`, or
`Failed`) is not evidence that the event is valid and MUST NOT cause the receiver to accept it. Such a reference MUST
NOT, by itself, abort state resolution, backfill, or ancestor-closure and state-difference computation: treat the
unverified event as absent for that computation, contributing no auth ancestors or state value, and synthesizing no auth
edge, key binding, or substitute state event. Implementations SHOULD log the room ID, event ID, and reason at warning
level, rate-limited per `(room_id, event_id)` pair.

A later event whose authorization requires the unverified event MUST NOT be accepted until that auth event is available,
`Verified`, and passes the room's auth rules. If the auth event is `Unresolved` or `Failed`, the later event MUST NOT be
permanently rejected solely for that reason: any retained copy MUST be retried when new evidence arrives, and a dropped
event MUST be fully checked again if presented later. Missing auth data for an event already accepted is a separate
local error.

Implementations that cache permanent rejections by event ID MUST exempt `Failed` events, so new evidence or a later
presentation can trigger a fresh verification.

For the same retained payloads, verification MUST give the same result regardless of arrival order, direct or notary
source, and process restart. Apart from first learning an `expired_ts`, adding a key body may move an event from
`Unresolved` or `Failed` to `Verified`, but not the reverse. Learning an `expired_ts` may make a body ineligible for
events after that time. Already accepted events are not revoked. These guarantees depend on retaining the same evidence;
storage limits can cause different servers to reach different outcomes. That is a difference in available evidence, not
a difference in verification policy.

For an offline archive or a database tool, a network call may not be possible. If a room version requires
`valid_until_ts` and no cached payload covers `T`, the verifier SHOULD still check the signature against the retained
body. A valid signature may be recorded as `verified_without_fresh_validity_response`; that result is tentative (not
full protocol verification) and does not make the body event-backed. A failed signature in a stale-cache case remains
**unverified**. This exception does NOT change the `expired_ts` cutoff: a retired body is still unusable whenever
`T > expired_ts`.

Boundary examples for a retired body:

| Event timestamp                             | Result if the signature is otherwise valid               |
| ------------------------------------------- | -------------------------------------------------------- |
| `T < valid_until_ts` and `T <= expired_ts`  | `Verified`                                               |
| `T == valid_until_ts` and `T <= expired_ts` | `Verified` (freshness is inclusive)                      |
| `valid_until_ts < T <= expired_ts`          | `Verified` (offline stale-cache rule applies on failure) |
| `T == expired_ts`                           | `Verified` (retirement is inclusive)                     |
| `T > expired_ts`                            | Body is unusable                                         |

The implementation survey that informed this draft found Synapse and Continuwuity accept `T == expired_ts`; the surveyed
Tuwunel version did not apply `expired_ts` during event verification. The latter is a compatibility bug, not the
convention specified here.

### Rotation, loss, and operator recovery

When rotating a key, an origin MUST use a new, unique key ID, publish the old key in `old_verify_keys` with an
appropriate `expired_ts`, and publish the new key in `verify_keys`. Reusing an ID for a different key body is a protocol
violation. If it happens, the administrator SHOULD switch immediately to a fresh ID.

Homeserver implementations SHOULD detect at startup when a configured key body has changed under a previously persisted
key ID, and MUST refuse to start in that case with an error explaining how to restore the old key or choose a new ID.
Implementations SHOULD generate IDs from a digest of the public key, a collision-resistant random component, or
persisted uniqueness state. A timestamp alone is not enough: a database restore or wipe can also reset the clock or its
stored state, causing the same deterministic ID to be generated again. This is how predictable IDs such as
`ed25519:auto` or `ed25519:1` used by some Conduit deployments can be reused after key loss. A startup check may also
query configured notaries. It cannot catch a collision after a total database wipe, which is why ID generation needs a
public-key digest or independent randomness (persisted uniqueness alone does not survive total state loss).

If a private key is lost, the administrator MUST create a new key with a new ID. If the old public key is known, it
SHOULD be published in `old_verify_keys` with an estimated `expired_ts`. A body listed only in `old_verify_keys` starts
unpinned under the retired-body cap, and becomes event-backed once it verifies an event retained in validated history.
If the public key is lost entirely, events signed by it cannot be recovered on servers that never cached it. If every
peer and notary that retained a payload later evicts it, a historical query cannot restore it. This proposal has no
separate origin-controlled retention signal; adding one would need its own update, replay, and compromise rules.

Implementations MUST provide an operator mechanism to evict a retained body by server name, key ID, and digest. They
SHOULD allow the operator to block that digest from future admission. Eviction and blocking MUST be logged and MUST NOT
be triggered by federation traffic or third-party attestations. Eviction does not revoke events already accepted. The
log MUST identify the server, key ID, and digest.

If missing or overwritten key material breaks event verification, an operator MAY allowlist that event ID after
independently checking it. The allowlist is local and MUST be a manual decision, not controlled by federation traffic,
room state, notaries, or peers. It may waive only `Unresolved` or `Failed` signer checks. The event MUST still pass
content-hash, reference-hash, and room auth checks; `Invalid` events MUST NOT be allowlisted. If the content hash does
not match, the event MUST be rejected, not redacted. Implementations MUST log each override at warning level, including
the event ID, room ID, and each signer and key ID waived, and MUST record the event as locally overridden rather than
`Verified`. This override MUST NOT apply to room versions 1 and 2. For version 3+, implementations MUST verify the event
ID pins the redacted event and its content hash. The override trusts that pinned content, not the event's claimed
author. The unchanged event may still be relayed over federation as usual, but the override does not travel—receivers
apply their own verification rules, and any local override metadata MUST be stripped before federating. Any
Client-Server representation of local overrides is out of scope.

### Storage limits

Implementations MUST bound retained storage across origins. An evicted body MAY be re-fetched and re-admitted if
permitted. At capacity, implementations MUST NOT evict a body needed to verify an accepted event they still retain; they
MAY decline to admit new key evidence or new events instead. Event-backed bodies are exempt from the per-key and
per-origin retired-body caps below.

1. **Per key ID:** retain at least 2 distinct unpinned bodies; 8 is RECOMMENDED. If over the configured cap, prefer, in
   order: a body in the current payload, direct provenance, earlier first-seen time, then lower digest in bytewise
   order. Discard and log the lowest-ranked body, including the server name, key ID, and digest.

2. **Per origin:** keep no more than 50 active bodies in the current payload and 3,000 retired bodies, in addition to
   bodies needed to verify accepted events the server still retains. Retired means absent from the current payload's
   `verify_keys`; inferred retirement affects storage only. Keep active bodies. Rank other retired bodies by retirement
   time descending, then key ID in bytewise ascending order, and finally body digest in bytewise ascending order. For
   explicitly retired bodies, use the greatest observed `expired_ts`; otherwise use the greatest `valid_until_ts` from
   an admitted payload listing it as active. Log evictions with the server name, key ID, and body digest.

An event-backed body is one that verifies a signature on an event retained as validated history: the event passed
signature verification and event-state authorization. This includes a soft-failed event while the server retains it as
validated history or uses it as authorization context. An ordinary outlier that has not passed both checks is not
event-backed. Servers that answer `/_matrix/key/v2/query` MUST retain that body and at least one complete origin-signed
payload containing it for as long as the event remains in validated history. Other implementations SHOULD retain a
complete payload containing the body. Such bodies do not count toward the per-key or per-origin retired-body limits.
Listing a body in `verify_keys` alone does not make it event-backed. This priority preserves evidence that is actually
needed to reverify retained history; it does not make a key eligible outside its normal timestamp and signature rules.

Pin references MUST be owned by the event and identify the exact key body. Reprocessing or promoting the same event MUST
update its references idempotently. Implementations MUST release its references if the event is later rejected or
removed from validated history and is no longer usable as authorization context. Removing an event from the timeline
alone MUST NOT release its references while it remains validated history or usable authorization context. A shared body
remains event-backed while any retained validated event still depends on it.

### Conformance tests

Conformance tests SHOULD vary payload arrival order, direct and notary sources, restarts, backoff, and storage pressure.
They SHOULD cover equality at `valid_until_ts` and `expired_ts`, retries after new evidence arrives, and multi-signer
events where one signature fails while another signer is `Unresolved`.

## Potential issues

- A peer that never saw the signing body cannot verify the event unless a notary retained its origin-signed payload. If
  every copy is evicted, history is gone. The allowlist is a local operator decision, not protocol recovery.
- An attacker who can get a forged payload accepted can introduce a poisoned body. It remains usable until an operator
  evicts and blocks it. This does not create a new authority: the same attacker can publish a fresh key ID.
- Trying multiple bodies adds cognitive and computational complexity; verification stops at first valid signature.

## Alternatives

- **First-seen wins:** peers observing different bodies split; legitimate replacement bodies may be rejected.
- **Last-write-wins:** the old body is discarded, and peers that refresh at different times can disagree.
- **Preferred binding:** serving one body leaves event verification vague and requires notary/direct promotion rules.
- **First-observed `expired_ts`:** results depend on observation order. Taking the maximum gives order-independent
  bounds, with a deliberate bias toward historical verifiability.
- **Notary consensus:** majority voting adds third-party trust assumptions; notaries can have wrong caches.

## Security considerations

A key response's self-signature proves possession of a private key, not that the key belongs to the named server. That
authority comes from authenticated federation transport or a configured notary. A compromised endpoint or trusted notary
can introduce a forged body. Retaining multiple bodies does not prevent that attack; it prevents one observed body from
silently replacing another. Operators need to evict and block a poisoned body manually.

A holder of a retired private key may backdate events within its observed `expired_ts`. The maximum rule means a later
origin-signed payload can extend that window. This is an explicit tradeoff; the current key holder or an attacker
controlling the origin's authority can already publish a new key ID.

A taken-over origin can also claim an `expired_ts` earlier than when the key actually stopped signing, making historical
events after that claimed time unverifiable to peers that never retained a later honest retirement bound. This includes
a key previously observed only in `verify_keys` when the origin moves it directly to a backdated `old_verify_keys`
entry, or when no notary retained an honest retirement payload. In either case, no receiver has an authenticated later
retirement bound for `max(expired_ts)` to preserve. Receivers MUST NOT clamp the claim to local observation time,
because that would make verification depend on fetch order. Keeping the greatest authenticated `expired_ts`, never
revoking accepted events, and treating unverified state references as absent bounds the damage without asserting an
expiry time the origin never signed.

**Notary flooding.** A rogue notary could try to fill a cache with competing bodies and evict a legitimate one. The
retention order puts direct observations above notary-only observations, and the per-key, per-origin, and total storage
bounds still apply.

**X-Matrix request auth is separate.** Retired keys verify past events in their `expired_ts` bound, not API requests.

## Backwards compatibility

The historical query field is optional and older notaries may ignore it. Implementations that do not request history
keep the legacy response shape. No room-version change is required. Servers that already rotate to unique key IDs should
see no verification change. Servers that reused IDs remain non-conformant, but peers retaining both bodies can verify
events signed by either. A `Failed` event MUST NOT remain in a permanent rejection cache.

An implementation may roll out retention before trial verification, but both phases must ultimately follow this
proposal: first retain and log all admitted bodies, then try all eligible bodies and request history after verification
failures. This is deployment guidance, not a change to the requirements above.

## Unstable prefix

While unstable, requesters use `tk.nutra.msc4499.include_historical`. Stable/accepted ID: `include_historical`. If both
names are present with conflicting Boolean values, notaries reject the request with HTTP 400 and `M_INVALID_PARAM`.

## Dependencies

This proposal is independent. It only adds the optional historical query to the wire. It does not require other MSCs or
a new room version. It complements MSC4029 and MSC3383, which clarify federation request auth. It also complements
discovery and transport work in MSC1711, MSC1708, MSC1831, and MSC4045, but it has no dependency on them.

## Open questions

The proposal still needs one decision before finalization: whether key and event signature verification accepts
non-canonical unpadded base64. Implementations differ, and different decoding rules can produce different results.

How should moderation tools treat events that remain `Unresolved` because no source can provide a signing body: as a
temporary outage, or as something to surface to operators?

## Future considerations

A future room version can use content-addressed key IDs (from public-key bytes rather than operator-assigned labels).
This prevents reuse of a key ID, but requires a new room version and does not recover previously clobbered material.
MSC4291 did this for room IDs.

Prospective hash chaining or key-transparency logs for auditing key history are separate work; they cannot recover lost
key material or prove continuity across a domain takeover.

Related proposals are below; none replaces the cache behavior needed today.

- MSC4430 on member keys,
- MSC4428 and MSC4345 on stable server identity,
- MSC4100 on scoped signing keys,
- MSC2961 on external signatures, and
- MSC4556 for notary request limits.
