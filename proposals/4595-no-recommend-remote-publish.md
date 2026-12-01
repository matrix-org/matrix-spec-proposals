# MSC4595: Don't recommend allowing remote users to publish on a server's own SFU

[MSC4195] included a RECOMMENDATION for servers to allow users from other servers to publish RTC
media on the server's own SFU.

> `video.canPublish`: MUST be true when the requesting user belongs to the home server creating the
> token to allow local users to publish RTC data. SHOULD also be true if the requesting user is from
> a different server but servers MAY decide to restrict publishing rights.

This is helpful because users on servers that don't provide an SFU themselves, can still join
RTC sessions started by users from other servers that permit remote publishing. At the same time,
this feature introduces an abuse vector. If a server enables remote publishing, any remote user
can use the server's SFU as long as they are joined to a room known to the server.

As per [MSC4195], implementations are able to assess this risk and decide whether to allow remote
publishing or not. However, the SHOULD in that proposal's text bears the risk that most implementations
will just enable the feature by default. As an example, [lk-jwt-service] defaults its
`LIVEKIT_REMOTE_CAN_PUBLISH_HOMESERVERS` setting to `*`, meaning any remote server is allow-listed.

To mitigate the risk of implementations being too permissive by default, the present proposal
downgrades remote publishing to be OPTIONAL.

[MSC4195]: https://github.com/matrix-org/matrix-spec-proposals/pull/4195
[lk-jwt-service]: https://github.com/element-hq/lk-jwt-service/blob/13b6d9c9f21f40025389f457f5f1e792b62efb91/README.md?plain=1#L119

## Proposal

Servers MAY set `video.canPublish` to true for remote users. The previous RECOMMENDATION to do
this is lifted.

## Potential issues

Implementing this proposal may lead to a breaking change for implementations as they switch
their default settings from being permissive to being restrictive.

## Alternatives

None.

## Security considerations

Making remote publishing OPTIONAL rather than a RECOMMENDATION follows the principle of least
privilege and reduces the abuse potential.

## Unstable prefix

None.

## Dependencies

None.
