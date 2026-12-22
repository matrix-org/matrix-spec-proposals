# MSC4604: Buttons in messages
Matrix bots sometimes want to offer certain actions that users can take. Most
bot interaction currently happens by having the user type commands as plaintext
messages. [MSC4391] introduces structured commands to help with that, but
sometimes it would be easier if the bot offered options directly in a message
rather than requiring the user to type a command.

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
* `style` - a string describing the style of button.
* `row` - an integer for suggested layout of the buttons.
* `action` - an object describing what the client should do when the user
  presses the button. See below for details.
* `target_users` - a list of user IDs who are allowed to click the buttons.

`id` is always required. One of `label` or `icon` MUST also be present. Buttons
which are missing required fields SHOULD be ignored.

The `label` field is intentionally plain text rather than an `m.text` mixin with
formatting, as most formatting is unnecessary and would significantly complicate
rendering of buttons. Clients MAY limit the length of the label when rendering.
Bots SHOULD keep labels short (below 40 characters), but no hard limit is defined.

The `url`, `file` and `info` fields of `icon` work as in normal image messages,
which means only `mxc://` URIs are allowed, `file` is used for encrypted images,
and `info` contains optional image info. Non-square icons SHOULD include
dimensions in `info`. Clients MAY assume icons with no dimensions are squares in
order to pre-calculate the button layout.

`emoji` in `icon` is a single emoji grapheme cluster. Clients MAY ignore or cut
off the string if it is not an emoji or contains more than one cluster. If both
`emoji` and an image are specified as icons, the image takes priority, but the
emoji MAY be used as a fallback before loading the image and in contexts where
images can't be rendered.

`style` is an enum. The values defined by this MSC are `primary`, `secondary`,
`success`, `warning` and `danger`. As a baseline, `success` is green, `warning`
is yellow/orange and `danger` is red. However, clients MAY choose completely
different colors for accessibility reasons. The shades are also left as client
implementation details. If `style` is unset or the value of `style` is not
recognized, clients should use a neutral style.

`row` is the 1-indexed number of the row the button should be placed on. If the
value is used, it MUST be included in every button in that message. The first
button's row value MUST be 1. In each consecutive button, the value MUST be
either equal to or exactly 1 higher than the previous value. Buttons within the
same row are rendered in the order of the array. Clients MAY ignore the row
hints entirely.

`target_users` is used to avoid noise from buttons that are only meant for a
specific user. If the field is specified, clients of users whose ID is not
listed SHOULD hide or disable all buttons in the message. If the field is
omitted entirely, all users are allowed to press the buttons.

Messages with buttons MAY be edited as usual. Only the buttons included in the
latest revision of a message are considered valid. Clients SHOULD NOT allow
pressing buttons in views like edit history.

### Button actions
Buttons can have different kinds of actions. When present, the `action` object
MUST have a `type` field indicating the type of action. Other fields depend on
the type. The `action` field MAY be omitted entirely to indicate that the button
is disabled and can't be clicked.

#### `link`
The `link` type is used for buttons that open a URL, as if the user had clicked
a link in a message. The `url` field is required and MUST be a string. Clients
SHOULD show a prompt with the full URL before navigating to it. Any internal
handling applied to links in messages (such as jumping to a room when clicking
a `matrix.to` URL) SHOULD be applied to button links as well.

No feedback is sent to the room when a link button is clicked.

```json
{
  "type": "link",
  "url": "https://matrix.org"
}
```

#### `copy`
The `copy` type copies the string in the `text` field to the system clipboard.
The `text` field is required and MUST be a string. Clients SHOULD show a prompt
with the text being copied before actually sending it to the clipboard.

No feedback is sent to the room when a copy button is clicked.

```json
{
  "type": "copy",
  "text": "123456"
}
```

#### `command`
The `command` type is used for invoking [MSC4391] commands. The action object
contains a command description defined by MSC4391. In other words, a `command`
string is required, and a `parameters` array and `hide_invocation` boolean are
allowed.

```json
{
  "type": "command",
  "command": "meow",
  "parameters": [
    {
      "key": "count",
      "schema": { "schema_type": "primitive", "type": "integer" },
      "description": { "m.text": [{ "body": "Number of meows to send" }] }
    }
  ],
  "hide_invocation": true
}
```

If the command description has any parameters, then the client MUST prompt the
user to enter values for those parameters when the button is clicked. Clients
MAY show a confirmation prompt even for parameterless commands.

After clicking and filling parameters if applicable, a command invocation event
is sent. Depending on the value of the `hide_invocation` field, the event type is
either `m.room.message` (visible) or `m.bot.command_invocation` (hidden).

For both hidden and visible invocations, the event content MUST have the
following fields:

* `m.mentions` with the user ID of the sender of the message that contained
  the button and nothing else.
* `m.button_press` with the event ID and button ID of the pressed button.
* `m.bot.command` with the command name and arguments (if any), as per [MSC4391].

For example, clicking the command above and entering 5 in the argument prompt
would result in the following event:

```json
{
  "type": "m.bot.command_invocation",
  "content": {
    "m.mentions": {
      "user_ids": ["@cat:maunium.net"],
    },
    "m.button_press": {
      "event_id": "$GJJhwK0M1kjpLD4cl0DoIfISC9IGzAcL3586Qrv8-KA",
      "button_id": "meowbtn"
    },
    "m.bot.command": {
      "command": "meow",
      "arguments": {
        "count": 5
      }
    }
  }
}
```

For visible invocations only, the event also contains `"msgtype": "m.text"` and
an appropriate `body` describing the button press and/or command. The exact
contents of the body are not defined and MUST NOT be relied on by bots handling
button presses.

One possible format for the body is `Clicked "<button label>"` plus the values
of the parameters, e.g. `Clicked "Meow" with count=5`.

If the button being clicked is in a thread, the invoke event MUST include a
`m.thread` relation to be sent in the same thread.

#### Future types
A future MSC could add a more generic `event` action to send freeform events.
However, that is harder to do safely, so this MSC only defines the `command`
action.

### Example
<details>
<summary>Button kitchen sink message</summary>

```json
{
  "msgtype": "m.text",
  "body": "Button example",
  "m.mentions": {},
  "m.buttons": [
    {
      "action": {
        "type": "command",
        "command": "click visible"
      },
      "id": "click-visible",
      "label": "Send a visible click",
      "row": 1,
      "style": "primary"
    },
    {
      "action": {
        "type": "command",
        "command": "click invisible",
        "hide_invocation": true
      },
      "id": "click-invisible",
      "label": "Send an invisible click",
      "row": 1,
      "style": "secondary"
    },
    {
      "action": {
        "type": "command",
        "command": "click parameters",
        "parameters": [
          {
            "key": "meows",
            "schema": {
              "schema_type": "primitive",
              "type": "integer"
            }
          }
        ]
      },
      "id": "send-params",
      "label": "Send with parameters",
      "row": 1,
      "style": "success"
    },
    {
      "action": {
        "type": "copy",
        "text": "meow"
      },
      "id": "copy-meow",
      "label": "Copy text",
      "icon": {
        "emoji": "🤔",
        "url": "mxc://maunium.net/uZewlCYOukCsKbWADwlPkadD"
      },
      "row": 2,
      "style": "warning"
    },
    {
      "id": "disabled-button",
      "label": "Disabled",
      "icon": {
        "emoji": "❌️"
      },
      "row": 2,
      "style": "danger"
    },
    {
      "action": {
        "type": "command",
        "command": "issue",
        "parameters": [
          {
            "key": "title",
            "schema": {
              "schema_type": "primitive",
              "type": "string"
            }
          },
          {
            "key": "description",
            "schema": {
              "schema_type": "primitive",
              "type": "string"
            }
          }
        ]
      },
      "id": "open-issue",
      "icon": {
        "url": "mxc://erwanleboucher.dev/ADXnGFcQGPSKHUK3FjPRqnHbB7zc8aTp",
        "info": { "w": 111, "h": 58 }
      },
      "row": 2
    },
    {
      "action": {
        "type": "link",
        "url": "https://matrix.org"
      },
      "id": "with-link",
      "label": "Open link",
      "icon": {
        "url": "mxc://maunium.net/kKGrQUNNBIJofkbXdzorwGjj"
      },
      "row": 2
    }
  ]
}
```

</details>

Clicks for the above example message:

<details>
<summary>Click of <code>click-visible</code></summary>

```json
{
  "type": "m.room.message",
  "content": {
    "msgtype": "m.text",
    "body": "Clicked \"Send a visible click\"",
    "m.mentions": {
      "user_ids": [ "@bot:example.com" ]
    },
    "m.bot.command": {
      "command": "click visible"
    },
    "m.button_press": {
      "button_id": "click-visible",
      "event_id": "$gsNRX30UMq7BEGyEWIeoz6zPibvqNlRr7rSMNdqv2Ps"
    }
  }
}
```

</details>
<details>
<summary>Click of <code>click-invisible</code></summary>

```json
{
  "type": "m.bot.command_invocation",
  "content": {
    "m.mentions": {
      "user_ids": [ "@bot:example.com" ]
    },
    "m.bot.command": {
      "command": "click invisible"
    },
    "m.button_press": {
      "button_id": "click-invisible",
      "event_id": "$gsNRX30UMq7BEGyEWIeoz6zPibvqNlRr7rSMNdqv2Ps"
    }
  }
}
```

</details>
<details>
<summary>Click of <code>open-issue</code></summary>

```json
{
  "type": "m.room.message",
  "content": {
    "msgtype": "m.text",
    "body": "Clicked `open-issue` with title=meow and description=\"the examples in MSC4604 have too few meows\"",
    "m.mentions": {
      "user_ids": [ "@bot:example.com" ]
    },
    "m.bot.command": {
      "command": "issue",
      "arguments": {
        "title": "meow",
        "description": "the examples in MSC4604 have too few meows"
      }
    },
    "m.button_press": {
      "button_id": "open-issue",
      "event_id": "$gsNRX30UMq7BEGyEWIeoz6zPibvqNlRr7rSMNdqv2Ps"
    }
  }
}
```

</details>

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
arbitrary event types nor custom top-level content fields.

## Unstable prefix
The following unstable prefixes can be used while this MSC is not accepted:

* `m.buttons` -> `com.beeper.msc4604.buttons`
* `m.button_press` -> `com.beeper.msc4604.button_press`
* `m.bot.command` and `m.bot.command_invocation` are inherited from [MSC4391]
  and use `org.matrix.msc4391.command` and `org.matrix.msc4391.command_invocation`
  respectively.

## Dependencies
The command action is built on [MSC4391], which has not been accepted into the
spec at the time of writing.
