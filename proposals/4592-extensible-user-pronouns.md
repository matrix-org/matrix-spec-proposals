# MSC4592: User Pronouns v2

Many users of Matrix put pronouns in display names. However, that causes screen clutter. This proposal defines a
standardized pronouns field on top of [MSC4133](https://github.com/matrix-org/matrix-spec-proposals/pull/4133). This
replaces MSC4247.

## Proposal

Profiles MAY have an optional `m.pronouns` field. Within it should be a string `summary` containing the text for clients
to display. These fields can be fetched through the [profile API
endpoints](https://spec.matrix.org/v1.19/client-server-api/#profiles). Clients MUST limit the string to 40 characters,
both when setting and when rendering the value. Clients MUST also enforce that the field is plaintext only.

`m.pronouns` SHOULD also be allowed within m.room.member events, and only rendered within the room containing said event.

### Example

```json
{ 
    "avatar_url": "…", "displayname": "…",
    "m.pronouns": {
        "summary": "it/she/they"
    }
}
```


## Potential issues

Users may be able to put abusive content in the `summary`. See
[MSC4599](https://github.com/matrix-org/matrix-spec-proposals/pull/4599) for solutions.

## Security issues

None

## Unstable prefix

Clients wishing to implement this early should use `com.girlkisserwx.pronouns`.
