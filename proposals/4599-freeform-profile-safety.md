# MSC4599: Safety considerations for freeform profile fields
[MSC4133] introduced extensible profile fields, but the user-definable fields in
the original revision were left out due to lacking UX and safety considerations.
The former can be solved by use case specific fields rather than arbitrary
user-definable ones (e.g. bios in [MSC4440], statuses in [MSC4426], pronouns in
[MSC4247] and [MSC4592], etc), but the safety considerations haven't been
thoroughly covered anywhere yet.

[MSC4133]: https://github.com/matrix-org/matrix-spec-proposals/pull/4133
[MSC4247]: https://github.com/matrix-org/matrix-spec-proposals/pull/4247
[MSC4426]: https://github.com/matrix-org/matrix-spec-proposals/pull/4426
[MSC4440]: https://github.com/matrix-org/matrix-spec-proposals/pull/4440
[MSC4592]: https://github.com/matrix-org/matrix-spec-proposals/pull/4592

It is impossible to outright prevent abuse, so this proposal consists of various
recommendations to handle and mitigate it instead. These recommendations apply
to all profile fields where clients are meant to render raw user input, and to
the proposals that add those fields.

## Proposal
Clients MUST hide all freeform fields by default when viewing the profile of a
user who has been banned. The precise mechanism is left as an implementation
detail. For example, the fields could be blurred. Clients MAY offer some way to
override the hiding to see the fields anyway.

Room moderators SHOULD ban users with abusive content in their profiles.

Servers and server moderation tools SHOULD allow server admins to modify a local
user's profile to remove abusive content, even without deactivating the entire
account. The mechanism for this is left as an implementation detail, as there is
no unified admin API yet.

Proposals adding new freeform fields SHOULD specify constraints for them, such
as maximum length. Biographies should be a dedicated bio field (e.g. [MSC4440]),
so other fields don't need to support long bio-shaped content.

## Potential issues
The changes proposed here can't be enforced anywhere, so clients could ignore them.

Unlike displayname and avatar, other profile field changes don't notify rooms,
so it's harder for room moderation tooling to automatically scan them. However,
server admin tooling could still automatically scan profiles set by local users.

## Alternatives
### Don't add any freeform profile fields
The problems could be avoided by not having any freeform profile fields. This
would mean Matrix will be permanently lacking in features compared to most other
chat networks, which means it is not an acceptable alternative.

## Security considerations
This entire proposal consists of security/safety considerations.

## Unstable prefix
Not applicable, this proposal does not introduce new fields, it just defines behavior.

## Dependencies
None.
