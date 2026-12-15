# MSC4602: Synchronized Trust-On-First-Use (TOFU) Cross-Signing

In [Matrix Client-Server API v1.19 (
`#recommended-client-behaviour`)](https://spec.matrix.org/v1.19/client-server-api/#recommended-client-behaviour)
(introduced via [MSC4153](https://github.com/matrix-org/matrix-spec-proposals/pull/4153)), clients are recommended to
flag when another user's cross-signing `master_key` changes and
require acknowledgement before sending encrypted messages. However, v1.19 provides no cross-device synchronization
for pinned identities. This leads to two issues:

- Broken multi-device UX: When Bob resets his cross-signing identity and Alice acknowledges the change on her phone,
  Alice's laptop, desktop, and web sessions still display blocking identity-change errors and require redundant manual
  acknowledgements.
- No protection of new devices: When Alice logs into a new device, that device has an empty local pin database. A
  malicious homeserver can substitute a fake `master_key` for any existing contact during initial sync on the new device
  without triggering any warning.

## Summary

This proposal introduces a purely client-side, synchronized, zero-click Trust-On-First-Use (TOFU) identity-pinning
mechanism for Matrix Cross-Signing based
on [Matrix Client-Server API v1.19](https://spec.matrix.org/v1.19/client-server-api/#cross-signing).

It defines:

1. An encrypted Global Account Data event `m.cross_signing.pins` storing a map of pinned cross-signing master key
   hashes per contact, encrypted with a symmetric secret key (`m.cross_signing.pins_key`) managed via Secret Storage.
2. Automatic silent pinning of previously unseen users when their `master_key` is first seen, combined with a
   generation-based merge rule across devices.
3. A warning rule that triggers strictly when a previously pinned contact's `master_key` changes without a
   `user_signing_key` signature, or when the pin store itself is withheld or corrupted.

## Proposal

### 1. Encrypted Cross Signing Pin Store

A 256-bit symmetric key (unpadded base64) is stored in
[Secret Storage](https://spec.matrix.org/v1.19/client-server-api/#secret-storage) under event type
`m.cross_signing.pins_key` and shared among the user's verified cross-signed devices via encrypted to-device messages
(`m.secret.request` / `m.secret.send`), identically to e. g. `m.cross_signing.user_signing`.

Using `m.cross_signing.pins_key`, clients encrypt a Global Account Data event `m.cross_signing.pins` with the
[`m.secret_storage.v1.aes-hmac-sha2`](https://spec.matrix.org/v1.19/client-server-api/#msecret_storagev1aes-hmac-sha2)
algorithm.

Encrypted `m.cross_signing.pins` payload example:

```json
{
  "iv": "IV",
  "mac": "MAC",
  "ciphertext": "CIPHERTEXT"
}
```

Decrypted `m.cross_signing.pins` payload example:

```json
{
  "master_key_pins": {
    "@bob:example.com": {
      "hash": "SHA256_OF_CANONICAL_MASTER_KEY_JSON",
      "gen": 1
    }
  }
}
```

Payload fields:

- `master_key_pins` (required): Map from Matrix `user_id` to a pin object containing:
    - `hash`: Unpadded base64-encoded SHA-256 digest of the contact's `master_key` (`CrossSigningKey` JSON
      object) after removing top-level `signatures` and `unsigned` properties and encoding as UTF-8
      [Canonical JSON](https://spec.matrix.org/v1.19/appendices/#canonical-json) (identical to
      [Signing JSON](https://spec.matrix.org/v1.19/appendices/#signing-json)), or `null`/absent when invalidated
      by a same-generation conflict.
    - `gen` (required): Pin generation counter. Set to `1` on automatic first-contact pinning, and incremented
      (`gen + 1`) when the user explicitly acknowledges a key change or when merging conflicting `hash` values at the
      same `gen`.

### 2. Bootstrap, Automatic Pinning, and Merging

Pinning is considered active on a device once it possesses `m.cross_signing.pins_key` (via Secret Storage or
`m.secret.send`) or observes `m.cross_signing.pins_key` or `m.cross_signing.pins` in Global Account Data.

When a verified cross-signed device has Secret Storage unlocked (during initial cross-signing setup or when unlocking
Secret Storage on an existing account) and pinning is not yet active, the client generates `m.cross_signing.pins_key`
and stores it in Secret Storage.

Clients MUST NOT perform automatic pinning before both `m.cross_signing.pins_key` and any existing
`m.cross_signing.pins` Global Account Data are available and decrypted on the device (usually after initial
bootstrap, or after device verification and initial `/sync` have completed). Pinning earlier would treat already-pinned
users as unseen and cause false merge conflicts. Because pinning or device verification may be enabled at a later point
in usage (so after keys have already been fetched) once `m.cross_signing.pins_key` and `m.cross_signing.pins` become
available, clients SHOULD initially pin any already locally cached `master_key`s for users not yet present in
`master_key_pins`.

Once ready, during normal operation:

- Whenever the client first sees a `master_key` for `target_user_id` (usually when `/keys/query` is called) and
  `target_user_id` is not yet in `master_key_pins`, the client silently inserts `target_user_id` into `master_key_pins`
  with `hash` set to the SHA-256 hash of `target_user_id`'s `master_key` and `gen: 1`, and uploads
  `m.cross_signing.pins`.
- Automatic pinning MUST NEVER overwrite an existing entry in `master_key_pins` or increment `gen`.

Whenever a device receives `m.cross_signing.pins` from `/sync`, before replacing its locally cached
`m.cross_signing.pins` event, it merges the incoming `master_key_pins` map with its cached `master_key_pins` map per
`user_id`:

- If `user_id` exists on only one side, keep that entry.
- If one side has a higher `gen`, keep the higher-`gen` entry.
- If both sides have the same `gen` and identical `hash`, keep that entry.
- If both sides have the same `gen` and different `hash`, produce `{ "hash": null, "gen": gen + 1 }`.

The client stores the merged event in its local Account Data cache and, if the merged `master_key_pins` map differs from
the received `master_key_pins` map, uploads the merged `m.cross_signing.pins`. Even if two devices detect a conflict
simultaneously and both upload `{ "hash": null, "gen": gen + 1 }`, they converge immediately on the next sync because
their `gen` and `null` `hash` values now match.

### 3. Mandatory Warning Rule

When pinning is active on a device, the client MUST display a warning and require explicit acknowledgement
before sending encrypted messages when the `target_user_id` is present in `master_key_pins`, but his `master_key` is not
signed by `user_signing_key` or differs from the pinned `hash`.

Clients SHOULD allow the user to resolve a per-user warning either by out-of-band verification (signing with
`user_signing_key` and updating `master_key_pins[target_user_id]`) or by explicit acknowledgement, which updates
`master_key_pins[target_user_id].hash` to the hash of the contact's current `master_key`, sets `gen` to `old_gen + 1`.

## Security Considerations

### Malicious Homeserver Threat Model

#### Strip or modify contacts inside `m.cross_signing.pins`

Cryptographically impossible without `m.cross_signing.pins_key`: the entire `master_key_pins` dictionary is
authenticated as a single `m.secret_storage.v1.aes-hmac-sha2` ciphertext. Neither a remote homeserver nor a compromised
local homeserver can forge, alter, or selectively remove a contact's entry from `m.cross_signing.pins`.

#### Historical snapshot replay, deletion on fresh login, and permanent split-brain

Like the rest of Matrix's server-stored E2EE state (Secret Storage, `m.megolm_backup.v1`, and cross-signing key
rotations), `m.cross_signing.pins` does not have an external state-continuity witness. While a homeserver that is
compromised *after* contacts were pinned (without having archived historical overwritten Account Data revisions) cannot
forge or strip pins from the current ciphertext, a persistently malicious own homeserver can:

- Replay an earlier valid `m.cross_signing.pins` snapshot (such as an initial empty `pins: {}` blob) or delete
  `m.cross_signing.pins_key` and `m.cross_signing.pins` when a newly logged-in device initializes.
- Withhold `m.cross_signing.pins` updates between devices (permanent split-brain) so a device does not learn about
  contacts pinned later on another device. Note that even in this case, automatic pinning only writes `gen: 1`, so one
  device cannot act as an account-wide signing oracle to overwrite pins or clear warnings on sibling devices
  (re-synchronizing merges conflicting `gen: 1` pins to `{ "hash": null, "gen": 2 }`, triggering warnings across all
  devices).

Defeating historical replay and split-brain by a user's own homeserver requires external witnessing or Key Transparency
(see Alternatives).

### Social Graph Privacy

`m.cross_signing.pins` is stored encrypted in Global Account Data, so even the user's own homeserver cannot read
which contacts are pinned or which `master_key`s were observed (improving privacy over plaintext cross-signing signature
uploads), and nothing is federated to remote servers or exposed to other users.

## Alternatives

### External state-continuity witnesses and Key Transparency

Eliminating historical snapshot replay, deletion on fresh login, and Account Data withholding by a persistently
malicious own homeserver requires information from outside the user's homeserver (either a lightweight witness
co-signing the user's latest state MAC/epoch, or a federated Key Transparency / Auditable Key Directory for
cross-signing keys). Partial client-only mitigations such as passing sequence numbers in
`m.secret.send` or signing a `has_pins` flag on `user_signing_key` were omitted because they neither protect
recovery-key logins against Day-1 snapshot replay nor prevent post-login Account Data withholding. Because this
state-continuity gap applies generally to all shared identity and secret state in Matrix (including `/keys/query`
responses, `master_key` / `self_signing_key` rotations, and Secret Storage itself), external witnessing / Key
Transparency is better addressed as an orthogonal follow-up MSC that hardens Matrix cross-signing and Secret Storage as
a whole.

### Signing contacts' `master_key`s with a fourth cross-signing key (`tofu_signing_key`)

An alternative design introduces a fourth Ed25519 cross-signing key (`usage: ["tofu_signing"]`) and pins contacts by
uploading `tofu_signing_key` signatures on their `master_key`s via `/keys/signatures/upload`. Because `/keys/query`
only returns a contact's *current* `master_key` (discarding previous `master_key`s and their signatures when a contact
rotates keys), devices only observe a single bit whether the current `master_key` is signed—and cannot distinguish a
brand-new contact from an existing contact whose key changed or whose signature was stripped by a malicious homeserver:

- If clients *silently auto-sign* unsigned contacts on incremental `/sync`, a malicious homeserver can omit a contact
  from a new device's initial `/sync`, strip existing signatures, and inject a fake room join/invite to use the new
  device as a signing oracle—producing a valid `tofu_signing_key` signature that clears warnings across all devices.
  Preventing this
  in [MSC3834](https://github.com/matrix-org/matrix-spec-proposals/blob/fayed/tofu/proposals/3834-tofu.md)
  required a complex peer-to-peer signature-set hash gossip protocol (`m.signatures_hash_request` /
  `m.signatures_hash`).
- If clients *forbid auto-signing* after initial bootstrap, every new contact triggers a manual warning prompt (losing
  zero-click TOFU UX and causing warning fatigue in large rooms), while still requiring homeserver changes across
  `/keys/device_signing/upload`, `/keys/query`, and `/keys/signatures/upload`.

## Unstable Prefix

While this MSC is experimental, client implementations MUST use the following unstable identifiers:

- `m.cross_signing.pins_key` (Secret Storage): `de.connect2x.msc4602.cross_signing.pins_key`
- `m.cross_signing.pins` (Global Account Data): `de.connect2x.msc4602.cross_signing.pins`
