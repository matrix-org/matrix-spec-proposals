# MSC4604: Buttons in messages
Matrix bots sometimes want to offer certain actions that users can take.
Most bot interaction currently happens by having the user type commands as
plaintext messages.

[MSC4391]: https://github.com/matrix-org/matrix-spec-proposals/pull/4391

## Proposal
`m.room.message` events gain a new optional `m.buttons` field, which contains
a list of buttons to be shown below the message. Each item in the list can have
the following fields:

* `id` - an [opaque identifier](https://spec.matrix.org/v1.20/appendices/#opaque-identifiers)
  that identifies the button in click events. Only unique within a given message.
* `label` - an arbitrary plain text string to be used as the text in the button.
* `icon` - an object that has `emoji` and/or `url`/`file` fields to be used as a
  graphical icon in the button. An `info` object with image info MAY be included
  if `url` is specified.
* `color` - the background color for the button as a 6-character hex color
  prefixed with `#`.
* `disabled` - a boolean indicating the button can't be pressed.
  Defaults to `false`.
* `row` - an integer for suggested layout of the buttons.
* `action` - an object describing what the client should do when the user
  presses the button. See below for details.

`id` and `action` are always required. One of `label` or `icon` MUST also be
present. Buttons which are missing required fields or have invalid types for
known fields SHOULD be ignored.

The `label` field is intentionally plain text rather than an `m.text` mixin with
formatting, as most formatting is unnecessary and would significantly complicate
rendering of buttons.

The `url`, `file` and `info` fields of `icon` work as in normal image messages,
which means only `mxc://` URIs are allowed. Non-square icons SHOULD include
dimensions in `info`. Clients MAY assume icons with no dimensions are squares in
order to pre-calculate the button layout.

`emoji` in `icon` is a single emoji grapheme cluster. Clients MAY ignore or cut
off the string if it contains unexpected strings.

The buttons in a message MAY be edited with normal edits. Only the buttons
included in the latest revision of a message are considered valid. Clients
SHOULD NOT allow pressing buttons in views like edit history.

Buttons MAY specify an integer `row` value to suggest a layout for the buttons.
Following the suggested layout is not required: clients MAY simply render the
buttons in order and wrap whenever they want. Clients SHOULD limit the maximum
number of rows.

### Button actions
Buttons can have different kinds of actions. The `action` object MUST have a
`type` field indicating the type of action. Other fields depend on the type.

#### `link`
The `link` type is used for buttons that open a URL, as if the user had clicked
a link in a message. The `url` field is required and MUST be a string. Clients
SHOULD show a prompt with the full URL before navigating to it. Any internal
handling applied to links in messages (such as jumping to a room when clicking
a `matrix.to` URL) SHOULD be applied to button links as well.

No feedback is sent to the room when a link button is clicked.

#### `copy`
The `copy` type copies the string in the `text` field to the system clipboard.
The `text` field is required and MUST be a string. Clients SHOULD show a prompt
with the text being copied before actually sending it to the clipboard.

No feedback is sent to the room when a copy button is clicked.

#### `command`
The `command` type is used for invoking [MSC4391] commands.

* `schema` (required) contains a MSC4391 command description, which means an
  object with a `command` string and optionally a `parameters` array.
* `default_arguments` (optional) contains an object with default values for the
  parameters defined in the schema.
* `hide_invoke` (optional) is a boolean indicating whether to use a special
  event type for the invocation rather than a normal `m.room.message`.

When clicked, a command invocation event is sent. Depending on the value of
the `hide_invoke` field, the event type is either `m.room.message` (visible)
or `m.bot.command.invoke` (hidden).

For both hidden and visible invocations:

* `m.mentions` contains the user ID of the button message sender and nothing else.
* `m.button_press` is an object with the event ID and button ID of the pressed button,
  e.g. `{"event_id": "$base64eventid", "button_id": "opaquestring"}`
* `m.bot.command` contains the command name and arguments (if any), as per [MSC4391].

For visible invocations only, the event also contains `"msgtype": "m.text"` and
an appropriate `body` describing the button press and/or command. The exact
contents of the body are not defined and MUST NOT be relied on by bots handling
button presses.

Clients MAY show a prompt with the command and arguments being sent before
sending the event to the room.

#### Future types
A future MSC could add a more generic `event` action to send freeform events.
However, that is harder to do safely, so this MSC only defines the `command`
action.

## Potential issues
None identified yet.

## Alternatives
Prior MSCs in this area include:

* [MSC1485: Hint buttons in messages](https://github.com/matrix-org/matrix-spec-proposals/issues/1485)
* [MSC2192: Inline widgets](https://github.com/matrix-org/matrix-spec-proposals/pull/2192)
* [MSC3006: Bot Interactions](https://github.com/matrix-org/matrix-spec-proposals/pull/3006)
* [MSC4139: Bot buttons & conversations](https://github.com/matrix-org/matrix-spec-proposals/pull/4139)

None of them have gained traction so far.

Some bots already use reactions as buttons. It works, but it's rather clunky
as it requires sending a separate reaction event for each button, then redacting
each event if the bot wants to hide the buttons. Reactions also can't have any
other actions than sending a new reaction.

## Security considerations
This MSC creates a way for users and bots to trigger other users to send new
events to a room. This is considered safe enough, as the events are limited to
command invocations with specific fields. The buttons do not enable sending
arbitrary event types not custom top-level content fields.

## Unstable prefix
The following unstable prefixes can be used while this MSC is not accepted:

* `m.buttons` -> `com.beeper.msc4604.buttons`
* `m.button_press` -> `com.beeper.msc4604.button_press`
* `m.bot.command.invoke` -> `com.beeper.msc4604.command.invoke`
* `m.bot.command` is inherited from [MSC4391] and uses `org.matrix.msc4391.command`.

## Dependencies
The command action is built on [MSC4391], which has not been accepted into the
spec at the time of writing.
