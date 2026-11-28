# MSCXXXX: User Pronouns v2

Many users of Matrix put pronouns in display names. However, that causes screen clutter. This proposal defines a
standardized pronouns field on top of [MSC4133](https://github.com/matrix-org/matrix-spec-proposals/pull/4133). This
replaces MSC4247.

## Proposal

Profiles MAY have an optional `m.pronouns` field. Within it should be a string `summary` containing the text for clients
to display. These fields can be fetched through the [profile API
endpoints](https://spec.matrix.org/unstable/client-server-api/#profiles).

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

Some users may not want to publish pronouns to others, though this is out of scope.

## Security issues

Potential for abusive content in the `summary` of pronouns.

## Unstable prefix

Clients wishing to implement this early should use `com.girlkisserwx.pronouns`.
