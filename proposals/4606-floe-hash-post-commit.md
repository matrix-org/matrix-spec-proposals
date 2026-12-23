# MSC4606: Hash post-commitment for streamed attachments
Proposals such as [MSC4571] and [MSC4016] introduce new authenticated encryption
schemes, which allow safely streaming downloads without the risk of storing data
that a malicious server has modified. This is also useful for streaming uploads
where the entire file isn't available when the message is sent. However, sending
before the file exists also means the full file data isn't committed, which
means anyone with the keys can encrypt could replace the file with something
entirely different.

[MSC4016]: https://github.com/matrix-org/matrix-spec-proposals/pull/4016
[MSC4571]: https://github.com/matrix-org/matrix-spec-proposals/pull/4571

## Proposal
A new `m.hash_commitment` event is introduced. It has two fields: `hashes`
which contains the same data as in an encrypted `file` object and an
`m.reference` relation pointing at the message event with the file.

```json
{
  "type": "m.hash_commitment",
  "content": {
    "hashes": {
      "sha256": "Yb1ZnFrVyRHQYKz4MIRyJG9vFIrjdCrBGCXR9wBmlLo"
    },
    "m.relates_to": {
      "rel_type": "m.reference",
      "event_id": "$DqslgEyis5ZvPsJzHEdsB4JxClwbA8tg752JppZ2ZLQ"
    }
  }
}
```

Clients downloading encrypted media without hashes SHOULD store the ciphertext
hash, then verify it when they receive a hash commitment event from the original
message sender. If the hash doesn't match, the file MUST be deleted and treated
as corrupted. Commitment events from other users MUST be ignored. The event MUST
be encrypted if the original message was encrypted.

## Potential issues
Authenticated encryption schemes like FLOE include random IVs in the ciphertext,
which means hash commitment won't work for components that dynamically encrypt
data on demand (like a proxy that fetches external media and encrypts it). Such
cases would need deterministic encryption, inline signatures, or just ignoring
the problem entirely.

## Alternatives
### Inline signatures
Inline signatures for the encrypted data would prevent other room members from
creating valid ciphertexts. However, that would likely require inventing a new
encryption scheme, as the existing ones like FLOE and STREAM don't include
asymmetric signatures.

### Edits
The message could just be edited to include the hash after the stream is
completed. This has the downside of requiring the sender to have the entire
message content available.

## Security considerations
A malicious server could withhold the commitment event from clients to prevent
them from detecting modified payloads.

## Unstable prefix
`fi.mau.msc4606.hash_commitment` can be used as the event type instead of `m.hash_commitment`.

## Dependencies
This MSC only makes sense when combined with an authenticated encryption MSC
that removes the requirement for hashes to be included in the original event.
However, this should work with any such MSC, so there's no dependency on a
particular one.
