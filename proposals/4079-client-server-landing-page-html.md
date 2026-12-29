# MSC4079: Passively Communicated Server Info Content (Landing Pages)

## Introduction

This proposal extends the Matrix protocol to allow servers to define custom formatted content and
links that can be rendered by clients as homeserver information. This feature introduces a
non-intrusive yet flexible manner to communicate server-specific information such as donation
requests, scheduled maintenance, updates, new features, and changelogs.

Currently, there is no standardized method in Matrix for server admins to communicate information
directly within user clients in a passive way. While rooms can serve this purpose, they lack the
persistence and prime visibility that many server administrators desire. Similarly,
[server notices](https://spec.matrix.org/v1.20/client-server-api/#server-notices) are aggressive
notifications to users that can cause unnecessary noise, and are implemented as rooms. Many
communities run their own homeserver, and their admins want one place in the client where members
can find the community's own information, without having to join a room or read an email.

Element Web already supports a vendor-specific variant of this idea:
`io.element.embedded_pages.home_url` in `/.well-known/matrix/client` points to a remote HTML page
which Element Web fetches and shows when no room is selected. This proposal differs in that it is
vendor-neutral, carries the content inline rather than by URL (see [Alternatives](#alternatives)),
and uses the stricter HTML subset that the specification already defines for messages.

## Proposal

Introduce an optional configuration for Matrix servers that allows them to specify server info
made of an optionally HTML-formatted document and/or a list of structured links. The HTML is
restricted to the current subset of HTML utilized for message formatting. Clients may choose to
render this content in a dedicated "home" view or as a placeholder page when no active conversations
are selected, a view accessible from a persistent "Server Info" button, or however they choose.

## Use Cases

- Server administrators want to communicate an upcoming maintenance window without emailing all
  users.
- A non-profit Matrix server could display donation information on the home page to encourage
  support from its users.
- Announcement of new features or user guides following an update can be nicely formatted and made
  readily available upon client login.
- Changelogs for server updates can be displayed, helping users to understand recent changes without
  external navigation.
- Links to other supported clients may be supplied in case users are looking for alternative
  interfaces.
- A community server can list its website, webmail, status page and donation page as a set of links
  in one place.

## Specification

### The `server_info` object

A new optional top-level field is defined in the
[`/.well-known/matrix/client`](https://spec.matrix.org/v1.20/client-server-api/#getwell-knownmatrixclient)
response: `m.server_info`. It is a sibling of `m.homeserver`, not nested inside it.

The value is an object with the following fields:

| Field | Type | Description |
|---|---|---|
| `m.text` | `[TextContentBlock]` | Optional. The page content, as alternative representations. |
| `links` | `[Link]` | Optional. A list of links curated by the server. |
| `updated_ts` | integer | Optional. Milliseconds since the Unix epoch of the last change. |

At least one of `m.text` and `links` MUST be present. All other fields are optional. The object is
independent of how it is transported, so the same object could be served by a different mechanism
(such as a dedicated endpoint) in the future.

### Content (`m.text`)

`m.text` is a
[`TextContentBlock`](https://spec.matrix.org/v1.20/client-server-api/#mroomtopic) (as used by
`m.room.topic`): an ordered array of `{mimetype, body}` objects. Clients MUST use the first
representation they understand. Servers SHOULD list `text/html` (if any) before `text/plain`, and
SHOULD always include a `text/plain` representation.

`text/plain` bodies are rendered literally. No Markdown is implied.

`text/html` bodies are fragments, sanitised with the same allowed tags and attributes as
`m.room.message` `formatted_body`. Document-level elements (`html`, `head`, `body`, `style`,
`script`, `link`, `meta`, `iframe`) and all attributes not in that list MUST be removed. `img` MUST
only load `mxc://` sources. If sanitisation leaves no visible content, clients use the next
representation.

HTML is not fetched from a URL: the content is carried inline in the well-known file.

### Links (`links`)

Each entry of `links` is an object with the following fields:

- `name` (required): a plain string of up to 100 characters. Clients MAY truncate it.
- `url` (required): clients MUST only render links with the `https`, `mailto` or `matrix` schemes,
  and MUST ignore entries with any other scheme.
- `icon` (optional): an `mxc://` URI. Clients fetch it through authenticated media, and only after
  login. `https` icons are not allowed, to avoid third-party fetches.
- `description` (optional): a plain string of up to 200 characters.

There are at most 20 entries; clients MAY ignore entries beyond that. The order is the server's
preference. Clients SHOULD render links natively, for example as a list or as buttons, and SHOULD
show the destination host before opening a link, or on hover. Links are only followed on an
explicit user action. An admin's external page, for example a longer announcement hosted elsewhere,
is expressed as an entry in `links`: the user opens it in a browser and the client never embeds it.

### Client behaviour

- Support for this feature is OPTIONAL for clients. Clients which support it SHOULD display the
  server info in a location the user can return to (e.g. a "Home" view, the main pane when no room
  is selected, or a dedicated "Server info" entry that opens it in a dialog). Clients MUST NOT
  display it unprompted in an interruptive way (e.g. a modal on login, or a notification or badge
  when it changes), though they MAY offer an unobtrusive indicator that the content has changed
  (see [Change signalling](#change-signalling-updated_ts)).
- Clients that support it MUST support the `text/plain` representation and `links`. Additional
  formats and mimetypes are optional but may provide a superior user experience.
- Clients SHOULD only show the server info to logged-in users.
- Clients SHOULD obtain the server info when they (re)load `/.well-known/matrix/client`, and
  SHOULD honour HTTP caching headers on that response (`Cache-Control: max-age`, `ETag` /
  `If-None-Match`), as for
  [`GET /auth_metadata`](https://spec.matrix.org/v1.20/client-server-api/#get_matrixclientv1auth_metadata).
  In the absence of caching headers, clients SHOULD refetch no more often than once per hour and at
  least once every 24 hours while running, and on application start/resume when the cached copy is
  older than that.
- If the `.well-known` fetch fails, clients keep the last good cached copy and do not clear it.

### Media

Media referenced by `mxc://` URIs (in `<img src>` and `links[].icon`) MUST be fetched with the
[authenticated media endpoints](https://spec.matrix.org/v1.20/client-server-api/#content-repository).
Consequently clients SHOULD only show the server info to logged-in users; a client showing it
before login MUST omit media. Servers SHOULD ensure that referenced media is not subject to
retention/purge policies.

### Limits and error handling

| Case | Rule |
|---|---|
| `body` size | Each `body` is at most 64 KiB (UTF-8). Clients MAY ignore larger representations. |
| Number of representations | `m.text` has at most 4 representations. |
| Invalid value | If the value of the key is not an object, ignore the whole key. |
| Invalid entries | Ignore invalid representations or link entries individually, as `TextContentBlock` does. |
| Neither content nor links | If neither `m.text` nor `links` has a usable entry, show nothing. |
| No error UI | Clients SHOULD NOT show an error page for a missing server info. |

### Change signalling (`updated_ts`)

`updated_ts` is optional. Clients MAY show a "new" indicator when it is greater than the last value
the user saw; they can store that value in account data under a client-namespaced key. Clients MUST
NOT notify or alert on change.

### Localisation

This version defines a single language per server. Localisation is deferred to a future proposal.

## Examples

Advertisement of the content for clients to use would be done via `/.well-known/matrix/client`,
as a top-level key next to `m.homeserver`.

Example using in-line HTML and links:

```json
{
  "m.homeserver": { "base_url": "https://matrix.example.org" },
  "m.server_info": {
    "m.text": [
      {
        "mimetype": "text/html",
        "body": "<h2>Welcome to example.org</h2><p>Maintenance on <b>5 Jan, 02:00 UTC</b>.</p><p><img src=\"mxc://example.org/AbCdEf\" alt=\"logo\" width=\"64\"></p>"
      },
      {
        "mimetype": "text/plain",
        "body": "Welcome to example.org\nMaintenance on 5 Jan, 02:00 UTC."
      }
    ],
    "links": [
      { "name": "Website", "url": "https://example.org", "icon": "mxc://example.org/Web123" },
      { "name": "Webmail", "url": "https://mail.example.org", "description": "Your mailbox" },
      { "name": "Donate", "url": "https://example.org/donate" },
      { "name": "Admins", "url": "matrix:r/support:example.org" }
    ],
    "updated_ts": 1767571200000
  }
}
```

Example with only links (no sanitiser needed):

```json
{
  "m.homeserver": { "base_url": "https://matrix.example.org" },
  "m.server_info": {
    "links": [
      { "name": "Announcements", "url": "https://example.org/news" }
    ]
  }
}
```

Example with only content:

```json
{
  "m.homeserver": { "base_url": "https://matrix.example.org" },
  "m.server_info": {
    "m.text": [
      {
        "mimetype": "text/html",
        "body": "<h1>Welcome to our Matrix Homeserver!</h1><p>Visit our website to make a donation.</p>"
      },
      {
        "mimetype": "text/plain",
        "body": "Welcome to our Matrix Homeserver!\nVisit our website to make a donation."
      }
    ]
  }
}
```

Only one representation is needed for clients to show the content. If more than one is presented,
clients use the first one they understand, as described for `TextContentBlock`.

## Potential issues

- The page is public: anyone can read the well-known file, so it must not contain private
  information.
- It is not always controlled by the homeserver admin when the well-known is delegated to another
  web server or team.
- It has a single language (see Localisation).
- It is passive, so it is easy to miss. `updated_ts` mitigates this.
- Spam or abuse by a malicious server is equivalent to the server sending a server notice.
- Some SDKs only keep known well-known keys, so clients built on them need a code change to read
  the new key.

## Alternatives

- *Server notices*: these are room-based and push-like, so they are invasive by design. This
  proposal wants a passive, always-available place to read server communication instead. See
  also [MSC4279](https://github.com/matrix-org/matrix-spec-proposals/pull/4279), which proposes
  changes to server notice rooms.
- *A server-info room or an `/info` endpoint*, as proposed in
  [MSC2301](https://github.com/matrix-org/matrix-spec-proposals/pull/2301). See "Relationship to
  other proposals" below.
- *Extending `/.well-known/matrix/support`* (MSC1929, and open MSCs such as MSC4266). That file is
  about support contacts and policies; a general list of services and announcements is not
  support information, so this proposal avoids duplicating it.
- *A new client-server API endpoint*, following the trend set by MSC4143 and MSC2965 of moving
  server configuration off well-known. The same schema could be served there later.
- *Embedding a remote HTML page by URL* (as Element Web's `io.element.embedded_pages.home_url`
  does) was considered and rejected for this MSC: it requires CORS on a third-party origin,
  defines no size/time limits, leaks the user's IP to that origin, and invites widget-like
  expectations (scripts, styles). Admins who need this can generate inline content from their
  page, or link to it via `links`.
- *Widgets*: they are not part of the specification and are not widely implemented by clients, so
  this proposal keeps the feature native and declarative.

## Relationship to other proposals

This proposal does not supersede any existing MSC. It complements the following ones:

- [MSC2301](https://github.com/matrix-org/matrix-spec-proposals/pull/2301) (open, work in
  progress) proposes replacing `/versions` with an unauthenticated `/info` endpoint carrying
  branding, an `m.motd` string and an admin contact, and floats a peekable "server info room" as
  an alternative. It is broader than this proposal (themes, logos, admin contact) and has not
  progressed. This proposal only covers the announcement and service-link part. It is not
  intended to block 2301: it carries structured, formatted content and links instead of a single
  `m.motd` string, and it needs no server change, because a static well-known file is enough.
  The `server_info` object is transport-independent, so if 2301 or a successor is revived, the
  same object could be served from an endpoint or a room, and `m.motd` could be expressed as an
  `m.text` block.
- [MSC1929](https://github.com/matrix-org/matrix-spec-proposals/pull/1929) (merged) and
  [MSC4266](https://github.com/matrix-org/matrix-spec-proposals/pull/4266) (open) cover support
  contacts and policies in `/.well-known/matrix/support`. Server info is not support
  information: contacts and policies belong there, announcements and links to other services
  belong here.
- [MSC4279](https://github.com/matrix-org/matrix-spec-proposals/pull/4279) (open) is about server
  notice rooms. The two are independent: server notices are for messages the admin wants users to
  see, while server info is passive and the user chooses when to look at it.
- [MSC4462](https://github.com/matrix-org/matrix-spec-proposals/pull/4462) (open) defines a
  similar list of links for user profiles (`description` and `uri`, at most 20 entries, schemes
  limited to `http`, `https`, `mailto` and `matrix`). The `links` list here uses similar limits
  (20 entries) and scheme handling, but only allows `https`, `mailto` and `matrix`. Aligning the
  field names (`description`/`uri` versus `name`/`url`) can be settled in review, so that clients
  can share rendering code.
- [MSC1767](https://github.com/matrix-org/matrix-spec-proposals/pull/1767) and
  [MSC3554](https://github.com/matrix-org/matrix-spec-proposals/pull/3554) (extensible events
  and translatable text): the `m.text` content block used here comes from the specification, so
  this proposal does not depend on the rest of 1767. If a translatable text format is ever
  adopted, it can be used for localisation (see Localisation).

## Security Considerations

To mitigate any potential security risks from malicious content:

- Clients MUST sanitize the HTML content according to the existing rules for message content
  sanitation, as described above. XSS through HTML is mitigated by this sanitiser.
- External resources (e.g., scripts, stylesheets, remote images) MUST NOT be fetched. Images may be
  rendered using mxc URIs for native Matrix media serving.
- Phishing links are mitigated by restricting link schemes and by showing the destination host.
- Link spoofing: a `name` or `description` can claim a different destination than the `url`, and
  a host can use look-alike (homoglyph) characters. Clients SHOULD make the real destination
  visible before the user follows a link. Clients are encouraged to defend against
  Internationalized Domain Name (IDN) homoglyph attacks, as
  [MSC4462](https://github.com/matrix-org/matrix-spec-proposals/pull/4462) describes: detect
  mixed-script host labels, and in that case, or when the host is in Punycode form (`xn--...`),
  display the canonical Punycode form instead of the Unicode form.
- The well-known file is an admin-controlled trust anchor in any case: compromise of the web server
  that serves it changes the page. This is already true for `base_url`.

## Privacy Considerations

As this feature may potentially be used to track user interaction with the server info content, it's
important that:

- Clients MUST NOT fetch any non-mxc resource automatically. Following a link only on an explicit
  user action is allowed.
- Clients SHOULD let users hide the server info, and MAY respect `m.media_preview_config` for
  images.
- Servers should avoid tracking parameters in links. The server can already see every mxc fetch,
  which is acceptable because it is the user's own homeserver.

## Unstable prefix

Until this proposal is accepted, implementations MUST use `org.matrix.msc4079.server_info`
instead of `m.server_info`. Clients MAY read both, preferring the stable key.

## Dependencies

None. `TextContentBlock` and authenticated media are already in the specification (as of
[v1.20](https://spec.matrix.org/v1.20/)).

