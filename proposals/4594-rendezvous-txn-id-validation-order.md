# MSC4594: Relax the transaction ID ordering requirement for rendezvous sessions

[MSC4388] introduced the rendezvous session API. Payloads are sent to a session using
`PUT /_matrix/client/v1/rendezvous/{rendezvousId}/{txnId}`, where the `{txnId}` makes retries
idempotent. [MSC4388] requires the following of the server:

> The server MUST check for a recorded `{txnId}` before validating the request body, so the `400`,
> `409` and `413` errors below do not apply to such a request.

This sentence is not needed:

- The `409` part repeats an existing requirement. [MSC4388] already says that a server which
  receives a `PUT` with a recorded `{txnId}` "MUST return the recorded response, including the same
  `sequence_token`". A retry of a successful `PUT` carries a stale `sequence_token`, and that
  requirement is what stops it from failing with `M_CONCURRENT_WRITE`.
- The `400` and `413` parts have no effect for a compliant client, as [MSC4388] requires a retry to
  reuse the same request body.

The `400` and `413` parts do, however, require special-casing in servers which validate the body of
every request before any endpoint-specific logic runs, as was [raised in review] of the spec PR.

Therefore, the present proposal removes the sentence.

## Proposal

The sentence quoted above is removed.

The order in which the server validates the request body and checks for a recorded `{txnId}` is
then not specified. This matches the [transaction identifiers] section of the Client-Server API,
which does not specify the order either.

The order is only observable by a client which re-uses a `{txnId}` with a different request body,
which [MSC4388] forbids. Such a client receives the recorded response if the new body is valid. If
the new body is not valid, it receives either the recorded response or the applicable `400` or
`413` error, depending on the server.

## Potential issues

None. Servers which implement [MSC4388] as currently written comply with this proposal unchanged.

## Alternatives

The sentence could instead be replaced with one which keeps the `409` part and states that the
server MAY respond with a `400` or `413` error. However, the `409` part would still repeat an
existing requirement, and the rest would spell out behaviour which the Client-Server API leaves
unspecified for every other endpoint which takes a transaction ID.

Only the `400` part could be removed. However, the `413` part is no more useful, as both concern
the validation of a request body which a compliant retry never changes.

## Security considerations

None. The fail-closed behaviour of the secure channel in [MSC4388] depends on `M_CONCURRENT_WRITE`,
and the conditions under which the server returns that error are unchanged.

## Unstable prefix

None.

## Dependencies

None.

[MSC4388]: https://github.com/matrix-org/matrix-spec-proposals/pull/4388
[raised in review]: https://github.com/matrix-org/matrix-spec/pull/2481#discussion_r4671219149
[transaction identifiers]: https://spec.matrix.org/v1.19/client-server-api/#transaction-identifiers
