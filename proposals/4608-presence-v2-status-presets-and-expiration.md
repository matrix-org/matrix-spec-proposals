# MSC4608: Presence v2 Status Presets and Expiration

The current Presence v2 proposals have set a great foundation for improving the standard of presence within the Matrix protocol. However, there are still a couple of minor improvements that could be done for end-user UX. This proposal tackles two of them: storing presence override presets in account data, and adding an expiration date for presence overrides. This is an extension of [MSC4532](https://github.com/matrix-org/matrix-spec-proposals/pull/4532).

## Proposal

Accounts MAY include a `m.presence.presets` event in their global [Account Data](https://spec.matrix.org/v1.19/client-server-api/#client-config). This event contains one array property `presets` which stores a list of presence override objects including `state_override` and `status` properties as defined for the `m.presence.persistent` global Account Data event. A client MAY display the entries of this list as "presets" the user can select between, allow the user to modify these presets through the client's GUI, and OPTIONALLY create the event with pre-populated data upon login if the event does not exist (a client that does this SHOULD NOT override an existing event with their own default presets without consent of the user).

Additionally, `m.presence.persistent` events MAY contain an additional property named `expiration` populated with a 53-bit integer representing the Unix timestamp in which the presence override is set to expire. If the current timestamp meets or exceeds the expiration timestamp, clients and servers SHOULD ignore the presence override and fall back to default behavior. Clients MAY set this property with consent of the user to signal that a recently set override SHOULD expire and no longer become active after a certain amount of time (usually intervals like 30 minutes, an hour, 24 hours, etc). `m.presence.persistent` events without the `expiration` property or one with an invalid value MUST NOT expire, as the property MUST then be treated as if it is unset. Clients readjusting their presence to account for an expired override MUST trigger an immediate presence update for the user.

### Example: `m.presence.presets`
```json
{
	"presets": [
		{
			"state_override": "busy",
			"status": {
				"msg": "Out to lunch 🍱"
			}
		},
		{
			"state_override": "busy",
			"status": {
				"msg": "Conjuring 🔮"
			}
		}
	]
}
```

### Example: `m.presence.persistent`
```json
{
	"state_override": "busy",
	"status": {
		"msg": "Full moon 🐺"
	},
	"expiration": 1798442645744
}
```

## Potential Issues

Users may forget that they had set a presence to expire and get confused when their presence suddenly changes after their override expires.

Users may believe that their client's default presence presets are the *only* status messages they can use instead of being able to use any string they want.

Users may be able to store abusive content in their presence override presets, and clients may be able to store abusive content in their default presets without the user's knowledge (e. hiding the first or last element of the array that contains abusive content).

## Security Issues

An expiration timestamp set beyond the safe limit in canonical JSON, causing unexpected behavior if clients and/or servers do not handle it properly.

## Unstable Prefix

Clients and servers wishing to implement these features early may use the following unstable prefixes:

- **Presence Presets**: Use `moe.millie.msc4608.presence-presets` for the event name.
- **Presence Override Expiration**: Use `moe.millie.msc4608.expiration` for the property name.


