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

1. An encrypted Global Account Data event `m.cross_signing.tofu_pins` storing a map of pinned cross-signing master keys
   per contact, encrypted with a symmetric secret key (`m.cross_signing.tofu_key`) managed via Secret Storage.
2. Automatic silent pinning of previously unseen contacts upon first encrypted communication, combined with a
   generation-based merge rule across devices.
3. A warning rule that triggers strictly when a previously pinned contact's `master_key` changes without a
   `user_signing_key` signature, or when the pin store itself is withheld or corrupted.

## Proposal

### 1. Encrypted TOFU Pin Store

A 256-bit symmetric key (unpadded base64) is stored in
[Secret Storage](https://spec.matrix.org/v1.19/client-server-api/#secret-storage) under event type
`m.cross_signing.tofu_key` and shared among the user's verified cross-signed devices via encrypted to-device messages
(`m.secret.request` / `m.secret.send`), identically to e. g. `m.cross_signing.user_signing`.

Using `m.cross_signing.tofu_key`, clients encrypt a Global Account Data event `m.cross_signing.tofu_pins` with the
[`m.secret_storage.v1.aes-hmac-sha2`](https://spec.matrix.org/v1.19/client-server-api/#msecret_storagev1aes-hmac-sha2)
algorithm.

Decrypted `m.cross_signing.tofu_pins` payload example:

```json
{
  "pins": {
    "@bob:example.com": {
      "keys": {
        "ed25519:BOB_MASTER_PUB_KEY": "BOB_MASTER_PUB_KEY"
      },
      "gen": 1
    }
  }
}
```

Payload fields:

- `pins` (required): Map from Matrix `user_id` to a pin object containing:
    - `keys` (required): Map of `<algorithm>:<key_id>` to unpadded base64 public key copied from the contact's
      `master_key.keys` (or `{}` when invalidated by a same-generation conflict). Using a multi-key map rather than a
      single Ed25519 string supports future hybrid or post-quantum cross-signing master keys (e.g., an ML-DSA key
      alongside `ed25519`).
    - `gen` (required): Pin generation counter. Set to `1` on automatic first-contact pinning, and incremented
      (`gen + 1`) when the user explicitly acknowledges a key change or when merging conflicting `keys` at the same
      `gen`.

### 2. Bootstrap, Automatic Pinning, and Merging

TOFU is considered active on a device once it possesses `m.cross_signing.tofu_key` (via Secret Storage or
`m.secret.send`) or observes `m.cross_signing.tofu_key` or `m.cross_signing.tofu_pins` in Global Account Data.

When a verified cross-signed device has Secret Storage unlocked (during initial cross-signing setup or when unlocking
Secret Storage on an existing account) and TOFU is not yet active, the client generates `m.cross_signing.tofu_key`,
stores it in Secret Storage, creates `m.cross_signing.tofu_pins` to Global Account Data.

During normal operation (once `m.cross_signing.tofu_key` is available and the current `m.cross_signing.tofu_pins` has
been loaded and verified):

- Whenever the client first encrypts room keys for `target_user_id` or decrypts an event sent by `target_user_id`, if
  `target_user_id` has a `master_key` and is not yet in `pins`, the client silently inserts `target_user_id` into
  `pins` with `keys` set to `target_user_id`'s `master_key.keys` and `gen: 1`, and uploads `m.cross_signing.tofu_pins`.
- Automatic pinning MUST NEVER overwrite an existing entry in `pins` or increment `gen`.

Whenever a device receives `m.cross_signing.tofu_pins` from `/sync`, before replacing its locally cached
`m.cross_signing.tofu_pins` event, it merges the incoming `pins` map with its cached `pins` map per `user_id`:

- If `user_id` exists on only one side, keep that entry.
- If one side has a higher `gen`, keep the higher-`gen` entry.
- If both sides have the same `gen` and identical `keys`, keep that entry.
- If both sides have the same `gen` and different `keys`, produce `{ "keys": {}, "gen": gen + 1 }`.

The client stores the merged event in its local Account Data cache and, if the merged `pins` map differs from the
received `pins` map, uploads the merged `m.cross_signing.tofu_pins`. Even if two devices detect a conflict
simultaneously and both upload `{ "keys": {}, "gen": gen + 1 }`, they converge immediately on the next sync because
their `gen` and empty `keys` (`{}`) now match.

### 3. Mandatory Warning Rule

When TOFU is active on a device, the client MUST display a warning and require explicit acknowledgement
before sending encrypted messages when the `target_user_id` is present in `pins`, but his `master_key` is not signed by
`user_signing_key` or differs from the pinned keys.

Clients SHOULD allow the user to resolve a per-user warning either by out-of-band verification (signing with
`user_signing_key` and updating `pins[target_user_id]`) or by explicit acknowledgement, which updates
`pins[target_user_id]` to the contact's current `master_key.keys`, sets `gen` to `old_gen + 1`.

## Security Considerations

### Malicious Homeserver Threat Model

#### Strip or modify contacts inside `m.cross_signing.tofu_pins`

Cryptographically impossible without `m.cross_signing.tofu_key`: the entire `pins` dictionary is authenticated as a
single `m.secret_storage.v1.aes-hmac-sha2` ciphertext. Neither a remote homeserver nor a compromised local homeserver
can forge, alter, or selectively remove a contact's entry from `m.cross_signing.tofu_pins`.

#### Historical snapshot replay, deletion on fresh login, and permanent split-brain

Like the rest of Matrix's server-stored E2EE state (Secret Storage, `m.megolm_backup.v1`, and cross-signing key
rotations), `m.cross_signing.tofu_pins` does not have an external state-continuity witness. While a homeserver that is
compromised *after* contacts were pinned (without having archived historical overwritten Account Data revisions) cannot
forge or strip pins from the current ciphertext, a persistently malicious own homeserver can:

- Replay an earlier valid `m.cross_signing.tofu_pins` snapshot (such as an initial empty `pins: {}` blob) or delete
  `m.cross_signing.tofu_key` and `m.cross_signing.tofu_pins` when a newly logged-in device initializes.
- Withhold `m.cross_signing.tofu_pins` updates between devices (permanent split-brain) so a device does not learn about
  contacts pinned later on another device. Note that even in this case, automatic pinning only writes `gen: 1`, so one
  device cannot act as an account-wide signing oracle to overwrite pins or clear warnings on sibling devices
  (re-synchronizing merges conflicting `gen: 1` pins to `{ "keys": {}, "gen": 2 }`, triggering warnings across all
  devices).

Defeating historical replay and split-brain by a user's own homeserver requires external witnessing or Key Transparency
(see Alternatives).

### Social Graph Privacy

`m.cross_signing.tofu_pins` is stored encrypted in Global Account Data, so even the user's own homeserver cannot read
which contacts are pinned or which `master_key`s were observed (improving privacy over plaintext cross-signing signature
uploads), and nothing is federated to remote servers or exposed to other users.

## Alternatives

### External state-continuity witnesses and Key Transparency

Eliminating historical snapshot replay, deletion on fresh login, and Account Data withholding by a persistently
malicious own homeserver requires information from outside the user's homeserver (either a lightweight witness
co-signing the user's latest state MAC/epoch, or a federated Key Transparency / Auditable Key Directory for
cross-signing keys). Partial client-only mitigations such as passing sequence numbers in
`m.secret.send` or signing a `has_tofu_pins` flag on `user_signing_key` were omitted because they neither protect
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

- `m.cross_signing.tofu_key` (Secret Storage & `m.secret.*`): `de.connect2x.msc4602.cross_signing.tofu_key`
- `m.cross_signing.tofu_pins` (Global Account Data & HKDF info): `de.connect2x.msc4602.cross_signing.tofu_pins`
