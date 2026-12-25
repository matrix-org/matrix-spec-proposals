# MSC4607: Icons, display text and formatting for profile connections

[MSC4462](https://github.com/matrix-org/matrix-spec-proposals/pull/4462) adds `m.connections`, a
profile field listing links a user wants to show on their profile: their website, Fediverse account,
email address, and so on. Each entry has a free-text `description` (the label) and a `uri`.

That covers the link itself, but not how people expect a list of accounts to look on other platforms:

* **The label has no icon.** Users want a Fediverse, Bluesky or Nostr logo next to the matching
  account, not just the word "mastodon".
* **The link has no display text.** A Fediverse account is known by its handle,
  `@alice@mastodon.social`, not by its profile URL. Without display text, clients have to show the
  raw URI or guess a handle from it.
* **Nothing can be formatted.** Fediverse users commonly put custom emoji in profile field labels and
  values, and [MSC4589](https://github.com/matrix-org/matrix-spec-proposals/pull/4589) already
  defines restricted HTML with inline custom emoji for display names.

This proposal adds optional fields to each `m.connections` entry for an icon, display text, a
platform identifier, and formatted versions of the label and display text. Entries without them work
exactly as in MSC4462.

Bridges are a motivating case. A bridge that represents a remote user as a ghost Matrix user can list
that user's account on the remote network as a connection, with the network's logo and the user's
real handle, which the ghost's Matrix ID often can't contain (localparts can't include `@`, so a
bridge might have to use `@fedi_alice_mastodon.social:example.org`). This replaces
[MSC4503](https://github.com/matrix-org/matrix-spec-proposals/pull/4503)'s `m.external_handle`.

## Proposal

### New fields in `m.connections` entries

Each object in `m.connections` MAY contain the following fields, in addition to MSC4462's
`description` and `uri`. All of them are optional.

| Field | Type | Description |
|---|---|---|
| `platform` | string | An identifier for the network or service the connection belongs to, for example `activitypub`, `atproto`, `nostr`, `xmpp`. |
| `icon` | string | An `mxc://` URI of an image representing the connection, for example the network's logo. |
| `value` | string | Plain text for clients to show in place of the raw `uri`, for example `@alice@mastodon.social`. |
| `formatted_description` | object | A formatted version of `description`. |
| `formatted_value` | object | A formatted version of `value`. |

`formatted_description` and `formatted_value` have the same schema as MSC4589's
`m.formatted_displayname`:

| Field | Type | Required | Description |
|---|---|---|---|
| `format` | string | Yes | The format of `formatted_body`. Only `org.matrix.custom.html` is defined. |
| `formatted_body` | string | Yes | The formatted text, using MSC4589's restricted HTML subset. |

A formatted field is ignored if its plain counterpart (`description` or `value`) is absent or empty.

### Example

A bridged Fediverse user, as set by the bridge on its ghost user:

```json
{
  "m.connections": [
    {
      "description": "Fediverse",
      "uri": "https://mastodon.social/@alice",
      "platform": "activitypub",
      "icon": "mxc://example.org/fediverse-logo",
      "value": "@alice@mastodon.social"
    }
  ]
}
```

A user listing their own accounts, with custom emoji in a label:

```json
{
  "m.connections": [
    {
      "description": "Art",
      "formatted_description": {
        "format": "org.matrix.custom.html",
        "formatted_body": "<b>Art</b> <img data-mx-emoticon src=\"mxc://example.org/palette\" alt=\"\" title=\":palette:\">"
      },
      "uri": "https://example.org/gallery",
      "value": "example.org/gallery"
    },
    {
      "description": "Bluesky",
      "uri": "https://bsky.app/profile/alice.example.org",
      "platform": "atproto",
      "icon": "mxc://example.org/bluesky-logo",
      "value": "@alice.example.org"
    }
  ]
}
```

### Rules shared with MSC4589

The following rules from MSC4589 apply to `formatted_description` (against `description`) and
`formatted_value` (against `value`):

* **Consistency with the plain text.** Clients MUST compute the text content of `formatted_body`
  (each permitted `<img>` replaced by its `alt`, all tags ignored), normalize whitespace in both it
  and the plain field (runs collapsed to a single space, ends trimmed), and ignore the formatted field
  unless the two are equal.
* **Custom emoji in the plain text.** Each image's `alt` may be its `:shortcode:` or empty, as the
  user chooses. Clients SHOULD set `title` to the shortcode either way.
* **Permitted HTML.** Only `b`/`strong`, `i`/`em`, `u`, `s`/`del`, and `img` with `data-mx-emoticon`
  and an `mxc://` source. No color, no fonts, no links, no block elements. Inline images are rendered
  at the height of the surrounding text.

Because a profile can have up to 20 connections, the limits are lower than MSC4589's: each
`formatted_body` is at most 512 bytes and contains at most 5 images, with tags nested at most 10
levels deep. `value` is at most 200 characters, the same as MSC4462's limit for `description`.

### Display form of `value`

When a connection is an account on another network, `value` SHOULD be the account's handle in the
form that network's own apps show it, so that clients can show it as-is without knowing each
network's conventions. For example:

| Platform | `value` |
|---|---|
| `activitypub` | `@alice@mastodon.social` |
| `atproto` | `@alice.bsky.social` |
| `nostr` | `alice@example.com` (a verified NIP-05 identifier, with no leading `@`), or the `npub` when there is none |

Clients SHOULD NOT add, remove or rewrite prefixes such as `@` in `value`.

### Platform identifiers

`platform` is an open set of identifiers, like `protocol.id` in
[MSC2346](https://github.com/matrix-org/matrix-spec-proposals/pull/2346)'s `m.bridge` state event,
and bridges SHOULD use the same identifier in both places. This proposal doesn't define a registry.
Identifiers SHOULD be lowercase and name the protocol where one exists (`activitypub`, not
`mastodon`), since one protocol can have many server implementations.

`platform` lets clients recognize a connection without guessing from its `uri`, for example to show
their own trusted logo, to group a user's accounts, or to offer a "message on this network" action.
Clients MUST NOT treat it as proof that the `uri` belongs to that platform.

### Rendering

For each connection, clients SHOULD show:

1. **An icon:** if the client recognizes `platform`, it MAY show its own built-in icon and SHOULD
   prefer it over `icon`. Otherwise it MAY show `icon`. Clients SHOULD NOT fetch favicons or other
   images from the `uri`'s host, since that reveals the viewer's IP address to it.
2. **A label:** `formatted_description` if present and valid, otherwise `description`, as in MSC4462.
3. **The connection itself:** `formatted_value` if present and valid, otherwise `value`, otherwise
   `uri`, as in MSC4462.

Whenever a client shows `value` or `formatted_value` instead of the `uri`, it MUST still let the user
see the actual destination before following it, for example in a tooltip, a confirmation dialog, or
the host name shown next to the value. For `http` and `https` URIs, clients SHOULD show the host
name directly, so that display text like `@alice@mastodon.social` can't hide a link to an unrelated
site. MSC4462's rules on URI schemes and homoglyph domains apply unchanged.

### Setting connections

Connections are set with MSC4462's profile field, so this proposal adds no new endpoints. Clients
that don't support this proposal and edit `m.connections` SHOULD preserve fields they don't recognize
in each entry, but may not. A user who edits their connections from such a client can lose icons,
display text and formatting. As with MSC4591's formatted room names, the plain fields stay correct,
since a client that drops the formatted fields can't leave them out of date.

## Potential issues

### Self-asserted

As in MSC4462, a connection is a claim by whoever set the profile. The new fields make a false claim
look more convincing: someone can show a Bluesky logo and a well-known handle next to a link to a
phishing site. The rendering rules above address this by preferring client-chosen icons for known
platforms and keeping the real destination visible.

Verification (such as [MSC4464](https://github.com/matrix-org/matrix-spec-proposals/pull/4464))
applies to the `uri`, not to `value`, `icon` or `platform`. A client showing a connection as verified
SHOULD make clear that the link was verified, not the display text. Clients MAY check that `value`
plausibly matches the `uri` for platforms they recognize, but this proposal doesn't define how.

For bridged users, a client may want stronger assurance that a connection was set by the bridge, for
example in rooms the bridge manages. That is out of scope for this proposal.

### Profile size

Twenty connections, each with two formatted fields at the maximum size, add about 20KiB to a profile,
against MSC4133's 64KiB limit. Most profiles will use far less.

### Freeform content

All of the new text fields are freeform user content.
[MSC4599](https://github.com/matrix-org/matrix-spec-proposals/pull/4599)'s recommendations apply,
including hiding them on the profiles of banned users. Profile field changes don't notify rooms, so
room moderators can't easily see changes to them.

### URI schemes

MSC4462 recommends that clients hide URIs with schemes other than `http`, `https`, `mailto` and
`matrix`, so networks with their own schemes (such as `nostr:`) must use a web link to the account
for now. Allowing more schemes is left to MSC4462.

## Alternatives

### A profile field per network

Each network could have its own MSC4133 key (`activitypub`, `atproto`, ...) holding a structured
value. This allows only one account per network, makes every client learn a growing list of keys, and
duplicates MSC4462.

### A formatted wrapper for any profile field

A general convention letting any profile field hold a block with plain text, formatted text and an
icon. Existing fields already have their own schemas (`m.tz` is a string, `m.pronouns` an object),
so this can't apply to every field, and in practice the need is for lists of labeled accounts, which
MSC4462 already models.

### Keeping MSC4503's `m.external_handle`

MSC4503 defined a separate profile field and event content key for a bridged user's handle. As a
profile field it duplicates a connection with `platform` and `value`. Its event-level copy kept old
messages showing the handle the user had when they were sent, for example after a Fediverse account
migration. That use case is dropped here; a future extension to
[MSC4144](https://github.com/matrix-org/matrix-spec-proposals/pull/4144) per-message profiles could
cover it.

### No icon field

MSC4462 deliberately left out platform and logo fields, because they can make a misleading link look
trustworthy. This proposal includes them because users and bridges expect them, and addresses the
risk through the rendering rules: built-in icons for known platforms take priority, and the real
destination stays visible. Clients that consider user-supplied icons too risky can ignore `icon`.

### Fetching icons from the linked site

Clients could show the linked site's favicon instead. This leaks the viewer's IP address to every
linked site, only works for `http` URIs, and shows a single instance's icon instead of the network's
(for example a Mastodon server's own logo).

## Security considerations

* `icon` is an `mxc://` URI and is fetched through the viewer's homeserver like any other Matrix
  media, so it doesn't reveal the viewer to the linked site.
* Display text and icons can be used for phishing; see Potential issues. Clients MUST keep the actual
  destination visible as described in Rendering.
* The formatted fields carry the same HTML risks as message formatting and MUST be sanitized to the
  subset above.

## Unstable prefix

Until this proposal is accepted, the new fields use the following keys inside each entry of
MSC4462's unstable `fyi.cisnt.connections` field:

| Stable | Unstable |
|---|---|
| `platform` | `org.matrix.msc4607.platform` |
| `icon` | `org.matrix.msc4607.icon` |
| `value` | `org.matrix.msc4607.value` |
| `formatted_description` | `org.matrix.msc4607.formatted_description` |
| `formatted_value` | `org.matrix.msc4607.formatted_value` |

## Dependencies

This proposal extends [MSC4462](https://github.com/matrix-org/matrix-spec-proposals/pull/4462) and
depends on it. The formatted fields reuse the rules of
[MSC4589](https://github.com/matrix-org/matrix-spec-proposals/pull/4589); the other fields don't
depend on it.
