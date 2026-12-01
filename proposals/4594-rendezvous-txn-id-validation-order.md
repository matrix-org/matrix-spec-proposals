# MSC4594: Relax the transaction ID ordering requirement for rendezvous sessions

[MSC4388] introduced the rendezvous session API. Payloads are sent to a session using
`PUT /_matrix/client/v1/rendezvous/{rendezvousId}/{txnId}`, where the `{txnId}` makes retries
idempotent. [MSC4388] requires the following of the server:

> The server MUST check for a recorded `{txnId}` before validating the request body, so the `400`,
> `409` and `413` errors below do not apply to such a request.

Only the `409` part of this is needed: a retry of a successful `PUT` carries a stale
`sequence_token`, and would otherwise fail with `M_CONCURRENT_WRITE`. The `400` and `413` parts have
no effect for a compliant client, as [MSC4388] requires a retry to reuse the same request body.
They do, however, require special-casing in servers which validate the body of every request before
any endpoint-specific logic runs, as was [raised in review] of the spec PR.

Therefore, the present proposal keeps the requirement for `409` and removes it for `400` and `413`.

## Proposal

The sentence quoted above is replaced with:

> The server MUST check for a recorded `{txnId}` before performing the compare-and-swap, so the
> `409` error below does not apply to such a request. It is not specified whether the server
> validates the request body before checking for a recorded `{txnId}`, so the server MAY respond to
> such a request with the applicable `400` (`M_NOT_JSON` or `M_BAD_JSON`) or `413` error if its body
> is not valid.

This matches the [transaction identifiers] section of the Client-Server API, which does not specify
the order either.

## Potential issues

None. Servers which implement [MSC4388] as currently written comply with this proposal unchanged.

## Alternatives

Only the `400` requirement could be removed. However, the `413` requirement is no more useful, as
both concern the validation of a request body which a compliant retry never changes.

## Security considerations

None. The fail-closed behaviour of the secure channel in [MSC4388] depends on `M_CONCURRENT_WRITE`,
and the `409` requirement is unchanged.

## Unstable prefix

None.

## Dependencies

None.

[MSC4388]: https://github.com/matrix-org/matrix-spec-proposals/pull/4388
[raised in review]: https://github.com/matrix-org/matrix-spec/pull/2481#discussion_r4671219149
[transaction identifiers]: https://spec.matrix.org/v1.19/client-server-api/#transaction-identifiers
