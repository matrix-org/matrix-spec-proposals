# MSC4546: Circles

Voice messages give Matrix a fast, conversational way to send short audio without leaving the app.
The same desire exists for video: users often want to send a brief camera clip within the app
and play it quickly, rather than opening another app, recording it, sending, then playing it in a
media viewer.

This is an established UX in other messengers: Telegram's [video messages][telegram-video-messages]
are short, round videos which are automatically downloaded/autoplayed and generally feel and
act similar to voice messages; WhatsApp's [instant video notes][whatsapp-video-notes] are recorded
by holding the camera button and play automatically in the chat.
This feature has also been [requested by the Element users][element-circles-request].

Circles implement this. A Circle is a 1:1 video with recording and playback UX modelled on voice messages
([MSC3245]). Clients that do not implement this proposal still parse
a normal [`m.video`](https://spec.matrix.org/v1.16/client-server-api/#mvideo) event and fallback to their
existing video rendering.

## Proposal

A Circle is an [`m.room.message`](https://spec.matrix.org/v1.16/client-server-api/#mroommessage)
event with `msgtype` `m.video` whose `content` includes:

```json
"m.circle": true
```

The flag is only a rendering and UX hint. When a client encounters a valid `m.circle` event, it SHOULD
treat the event with a similar voice message UX but with video, for example:
autoplay, autoload, simple player, and so on.

All existing `m.video` fields continue to apply.
The key MUST be omitted when the video is not a Circle.
Any other value, including `false`, MUST be treated as if the key were absent.

Clients MUST ignore `m.circle` on events that are not `m.video` messages.

The recommended video resolution is 512x512. The video aspect ratio MUST be 1:1.
Clients MAY send the video in other 1:1 resolutions.

## Potential issues

Senders can set `m.circle` on a video that is not 1:1.
Receivers MAY still treat the event as a Circle and MAY use crop-to-fit to mitigate this.

## Alternatives

A dedicated `msgtype` (for example `m.circle`) would make the intent obvious, but unknown `msgtype`
values are often rendered poorly or hidden entirely. Annotating `m.video` preserves a working
fallback, which is the same reason voice messages are sent as annotated `m.audio`.

Putting the flag on `info` (for example `info.circle`) would mix a UX hint with file metadata.
`info` already describes the bitstream (`w`, `h`, `duration`, `mimetype`); the circle marker belongs
with other content-level annotations such as [MSC3245]'s voice marker.

For naming, I believe "Circles" is the most natural way to call this feature.
"Video messages" is easy to confuse with a normal video message.
"Video Notes" is [WhatsApp's term][whatsapp-video-notes] and personally doesn't sound right to me.

The 1:1 aspect ratio is the core function of this feature. Circles are expected to be small, square videos.
If the aspect ratio will be unspecified, clients won't be able to render the content expectedly:
* if we crop, the center of the video might not be something meaningful without the full aspect ratio
* apps will be downloading unnecessary data as it'll be cropped to 1:1 anyway

## Security considerations

Circles are ordinary video attachments plus a display hint. Clients MUST apply and consider the same
safeguards they already use for `m.video`, voice messages, and any other media event.

## Unstable prefix

While this proposal is unstable, implementations MUST use `org.interferolog.circle` in place of
`m.circle`:

```json
"org.interferolog.circle": true
```

After the proposal is stable, the key is `m.circle`.

## Dependencies

None.

[telegram-video-messages]: https://telegram.org/blog/video-messages-and-telescope
[whatsapp-video-notes]: https://blog.whatsapp.com/introducing-instant-video-messages
[element-circles-request]: https://github.com/element-hq/element-meta/issues/3373
[MSC3245]: https://github.com/matrix-org/matrix-spec-proposals/pull/3245
