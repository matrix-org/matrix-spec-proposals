# MSC4597: Post-Quantum Hybrid Server Signing Keys

Server signing keys currently [only support Ed25519 keys](https://spec.matrix.org/v1.19/appendices/#signing-details).
These keys are used to sign Matrix event PDUs via EdDSA.
EdDSA is [not secure](https://epubs.siam.org/doi/10.1137/S0097539795293172) against quantum computers.
Consequently, NIST [recommend](https://doi.org/10.6028/NIST.IR.8547) transitioning to a quantum secure alternative:
[ML-DSA](https://csrc.nist.gov/pubs/fips/204/final).
The European Commission [recommends](https://digital-strategy.ec.europa.eu/en/news/eu-reinforces-its-cybersecurity-post-quantum-cryptography)
that this transition begin "by the end of 2026", with critical infrastructure transitioned "no later than by the end of 2030".
The NCSC [recommends](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines) this transition is complete "by 2031" for high priority systems.

## Proposal

Homeservers adopt pure ML-DSA-65 in addition to Ed25519.

Homeservers create and expose the new Post-Quantum (PQ) public key:
- A new [_signing algorithm_](https://spec.matrix.org/v1.19/appendices/#signing-details) is added: `mldsa65`.
- Servers MUST expose the new key via the
[`GET /_matrix/key/v2/server`](https://spec.matrix.org/v1.19/server-server-api/#get_matrixkeyv2server) endpoint.

Starting in a new room version, homeservers sign PDUs with the new key, _in addition to_ the existing `ed25519` key.
The ML-DSA [context string](https://www.ietf.org/archive/id/draft-connolly-cfrg-ml-dsa-security-considerations-02.html#name-context-strings) used when signing PDUs is `matrix.pdu.v1`.

### Verifying signatures

The [Validating hashes and signatures on received events](https://spec.matrix.org/v1.19/server-server-api/#validating-hashes-and-signatures-on-received-events) section is updated:
 - Each room version defines a set of _required algorithms_: a list of _signing algorithms_.
   For Room Versions 1-12 this is `["ed25519"]`. For room version vNext, this is `["ed25519", "mldsa65"]`.
 - For the signature check to succeed, there MUST be a valid signature for ALL _required algorithms_.
 - Signatures using algorithms not in the room version's _required algorithms_ MUST be ignored.

This creates a non-composite hybrid signing scheme.

This assumes that each signing algorithm maps to exactly one key and hence one signature. In the unlikely event that
there are multiple signatures for the same algorithm by the same entity, ALL signatures must be valid for the check to pass.

In room version vNext, [Rule 5.2.1](https://spec.matrix.org/v1.19/rooms/v12/#authorisation-rules) is changed:
the server denoted by `join_authorised_via_users_server` must sign the event with all _required algorithms_.


### Server key changes

[Notary servers](https://spec.matrix.org/v1.19/server-server-api/#querying-keys-through-another-server) exist outside of rooms
and so are not covered by the changes above. To cover them, notary servers MUST sign their responses with BOTH ed25519 and mldsa65 keys,
otherwise an attacker who has broken ed25519 would be able to spoof the keys returned in notary server responses. Homeservers
which have notary server options e.g. [`trusted_key_servers`](https://element-hq.github.io/synapse/latest/usage/configuration/config_documentation.html#trusted_key_servers)
should be updated to include this extra key. The behaviour of this configuration option may need to change to require valid signatures
from BOTH keys rather than EITHER key. If a configuration does not pin keys but instead specifies a domain name,
notary servers MUST ensure their TLS certificates are PQ.
The ML-DSA context string used when signing key responses is `matrix.keys.v1`: this covers both notary and self-signed key responses.

In addition, the `signatures` in the [`GET /_matrix/key/v2/server`](https://spec.matrix.org/v1.19/server-server-api/#get_matrixkeyv2server)
response MUST include 1x ed25519 key AND 1x mldsa65 key that are present in `verify_keys` and valid within `valid_until_ts`.

### Federation requests

[Federation requests](https://spec.matrix.org/v1.19/server-server-api/#request-authentication) are signed with the server signing key.
Servers MUST specify the required federation request signing algorithms in a new field `request_algorithms` in the
[`GET /_matrix/key/v2/server`](https://spec.matrix.org/v1.19/server-server-api/#get_matrixkeyv2server) response
e.g. `request_algorithms: ["ed25519", "mldsa65"]`. This enables each server to announce when it supports PQ keys for federation requests.
When both algorithms are present, incoming requests from this server MUST be authenticated with a signature
from 1x ed25519 key AND 1x mldsa65 key that are present in `verify_keys` and valid within `valid_until_ts`. 

Starting at some point in the future (See "Proposed rollout"), servers will begin signing requests with both keys.
This involves adding new parameters to the [X-Matrix value](https://spec.matrix.org/v1.19/server-server-api/#request-authentication):
 - `mldsa_key`: The ML-DSA-65 key ID e.g. `mldsa65:abc123`
 - `mldsa_sig`: The signature produced by `mldsa_key`.

This remains backwards compatible because there will still be a `key` and `sig` parameter for the Ed25519 key/signature and unknown parameters are ignored.
The ML-DSA context string used when signing federation requests is `matrix.request.v1`.

## Potential issues

### Sizes

The size of ML-DSA-65 keys and signatures are larger than Ed25519 signatures:

| Algorithm | Signature (bytes) | Public key (bytes) | Private key (bytes) |
|---|---|---|---|
| Ed25519 | 64 | 32 | 32 |
| ML-DSA-65 | 3,309 | 1,952 | 4,032 |

This reduces the headroom for useful message payload in PDUs, which has a limit of 65,536 bytes including signatures.

This also increases the chances that intermediate HTTP proxies refuse federation requests as the `Authorization` header becomes much larger,
though still under the default 8KB limit set in [nginx](https://nginx.org/en/docs/http/ngx_http_core_module.html#large_client_header_buffers)
and [Apache](https://httpd.apache.org/docs/current/mod/core.html#limitrequestfieldsize).


## Other Ed25519 keys

Policy servers and 3PID invites also use Ed25519 keys for signing. Changing this is out of scope of this proposal.

## Alternatives

We could remove Ed25519 signatures entirely and only use ML-DSA-65. This is less error-prone
but it means any discovered vulnerability in lattice cryptography could compromise the new system.

We could use ML-DSA-44 instead of ML-DSA-65, as it has smaller public key (1312 bytes) and signature sizes (2420 bytes).
However, it is less secure than ML-DSA-65 because the effective key size is smaller.
This matters because there have been [structural attacks on other lattice-based signature schemes (HAWK)](https://www.anthropic.com/research/discovering-cryptographic-weaknesses) which have roughly halved the effective key size.
If a similar attack was found in ML-DSA then ML-DSA-44 would be potentially too weak to use.
Conversely, we could use ML-DSA-87 or SLH-DSA, but this increases signature sizes even more. ML-DSA-65 is a tradeoff between the two.

We could use a composite signing scheme which combines Ed25519 and ML-DSA into a single _signing algorithm_ e.g. `mldsa65-ed25519`.
However, composite signing schemes lack widespread support in programming languages compared to each signing scheme in isolation.
This is why the proposal combines them at the PDU checking layer instead. It also makes the transition less risky because
existing homeserver implementations already have Ed25519 signing and verification code which would remain untouched by this proposal.
If we mandated a composite signing scheme then this code would need to be adjusted, new libraries used, and the risk of
implementation bugs increases.
This also provides some amount of cryptographic agility because a new room version could just define ML-DSA-65 as the
only required algorithm to transition away from hybrid schemes entirely.
Finally, this also supports gradual rollouts where servers can pre-emptively additionally sign all PDUs with ML-DSA-65 signatures even
if no one checks them yet to test implementations in the wild.


## Security considerations

### WebPKI

The federation ecosystem relies on the underlying security of DNS and WebPKI. If this is compromised, an attacker controlled PQ key can be inserted
into [`GET /_matrix/key/v2/server`](https://spec.matrix.org/v1.19/server-server-api/#get_matrixkeyv2server) responses. If the TLS certificates
used on a domain are not PQ then this MSC **provides no additional security**.

### Key stripping

Servers MUST verify there are signatures from ALL _required algorithms_. If they only verify there is
a signature from _one_, an attacker can strip the signature for the stronger algorithm and
leave the weaker algorithm in place.

### ML-DSA gets broken

The hybrid signing scheme ensures that either ML-DSA or EdDSA can be broken without compromising the network. Both would need to be broken.

### Existing rooms

Existing rooms continue to solely use Ed25519. If Ed25519 is broken, rooms will need to be upgraded, though it would be possible for an attacker
to spoof the creator upgrading to an attacker-controlled room. Sensitive rooms SHOULD be upgraded as soon as possible.

### Downgrade attacks

It should not be possible for an attacker to downgrade the protocol to use only Ed25519, if the server supports ML-DSA-65:
 - The attacker may try to downgrade PDU signature checks, but the room version defines the expected signing algorithms for signing PDUs. The attacker cannot change this without changing the room ID itself.
 - The attacker may try to downgrade federation request signature checks, but the [`GET /_matrix/key/v2/server`](https://spec.matrix.org/v1.19/server-server-api/#get_matrixkeyv2server) response defines the expected signing algorithms for signing federation requests. The attacker cannot change this without compromising DNS and WebPKI.
 - The attacker may try to downgrade notary server response signature checks, but each homeserver has a config option for the pinned set of trusted notary server keys. The attacker cannot change this without compromising the machine running the homeserver.

## Proposed rollout

Once this MSC has passed FCP, the following ecosystem rollout is proposed. This exists separately to being able to create new PQ rooms:
 - Key discovery phase: Notary servers start signing their responses with both ed25519 and mldsa65 keys. Homeservers start publishing mldsa65 keys. Homeservers add the notary's mldsa65 key to their configuration files.
     * Risks: homeservers fail to process key fetch requests from notaries/directly due to the additional key.
     * Why: these live outside of room versions so servers can't opt-in, it's ecosystem-wide.
 - Room version phase: Servers support this MSC in a new unstable room version.
     * Risks: homeservers fail to verify signatures on PDUs due to the additional key. Rooms split state due to how the extra signature is handled.
     * Why: this checks that homeservers in the wild support the room version and can verify PQ PDU signatures.
 - Request signing with fallback phase: Homeservers who advertise an mldsa65 key in [`GET /_matrix/key/v2/server`](https://spec.matrix.org/v1.19/server-server-api/#get_matrixkeyv2server) will be sent federation requests signed with BOTH ed25519 and mldsa65 keys.
     * Risks: federation between homeservers breaks because the HTTP headers are large (~5KB). Downgrade attacks possible in this phase by intentionally only advertising ed25519, so other servers downgrade themselves to ed25519 only.
     * Why: federation requests live outside of room versions so servers can't opt-in, it's ecosystem wide.
 - Remove fallback for request signing
     * Risks: federation between homeservers break.
     * Why: To remove the downgrade attack.
    

## Unstable prefix

Until this lands into an official room version, the room version `org.matrix.msc4597.12`, based on Room Version 12 is used.
The ML-DSA context strings are:
 - `unstable.matrix.keys.v1`
 - `unstable.matrix.request.v1`
 - NB: PDUs do not need an unstable context string as the context is determined by the room version which is already unstable.

The JSON key `request_algorithms` in the [`GET /_matrix/key/v2/server`](https://spec.matrix.org/v1.19/server-server-api/#get_matrixkeyv2server) response is `org.matrix.msc4597.request_algorithms`.


## Dependencies

None.


## Citations

- [_NIST IR 8547, Transition to Post-Quantum Cryptography Standards, October 2026_](https://doi.org/10.6028/NIST.IR.8547) 
- [_NIST FIPS 204, Module-Lattice-Based Digital Signature Standard_](https://csrc.nist.gov/pubs/fips/204/final)
- [_European Commission (2025) EU reinforces its cybersecurity with post-quantum cryptography. Press release, 23 June 2025._](https://digital-strategy.ec.europa.eu/en/news/eu-reinforces-its-cybersecurity-post-quantum-cryptography)
- [_National Cyber Security Centre (2026) NCSC statement on recent post-quantum cryptography research, 1 December 2026_](https://www.ncsc.gov.uk/news/ncsc-statement-on-recent-post-quantum-cryptography-research)
- [_Cryptography Incident Review Group (2026) Initial Assessment of Anthropic's Findings on Lattice Cryptography, 30 November 2026_](https://cirg.org/statements/1/)
- [_RFC 10073: Composite Module-Lattice-Based Digital Signature Algorithm (ML-DSA) for Use in X.509 Public Key Infrastructure, November 2026,_](https://www.rfc-editor.org/info/rfc10073/)
