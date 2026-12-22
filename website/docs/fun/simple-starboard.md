---
title: Simple Starboard
---

Users react to messages with a "star" emoji. After reaching a custom threshold, the message is sent in the starboard channel.

**Features:**<br />
- Never pings anyone
- Replies to the original message with a link to its spot on the starboard
- Forwards the original message to the starboard channel, preserving all attachments, files, and/or components
- Posts a "credit embed" below the forwarded message with the original message's author and post information
- If the starred message is from a thread, the credit embed uses a text link to the thread instead of mentioning it, preventing anyone from seeing `#unknown` when the thread closes
- Has an expiration: messages that are too old will never be added to the starboard

## Trigger

**Type:** `Reaction`<br />
**Trigger:** `Added reactions only`<br />
**Additional options:**<br />
Control panel options:

__Channel restrictions__<br />
`ignore the channels` with messages you never want to go to the starboard.


## Configuration

- 📌 `$starChannel`<br />
  Your starboard's channel ID.

- `$starEmoji`<br />
  The emoji you want to use to "star" things. Use the unicode symbol. It is `"⭐"` by default.<br />
  If you want to use a custom emoji, it should be in "name:id" format.<br />
  It will look something like `emojiName:1538021708051775518`.<br />
  You can get this by posting your custom emoji with a `\` in front of it in discord and copying the output. 

- `$threshold`<br />
  The amount of stars it will take to be put on the starboard. It is 5 by default.

- `$maxAge`<br />
  How old a message can be before it cannot be added to the starboard anymore.<br />
  The time structure is (mo)nth, (w)eek, (d)ay, (h)our. For the default, `"2w"` is 2 weeks.<br />
  You *must* have a max age. Making it too long may cause problems with your database, especially if you have a very active starboard.

- `$color`<br />
  If you want to change the color of the embeds that are posted, replace this value with your new color's decimal value.<br />
  Use [Spycolor](https://spycolor.com) to get the decimal value. The default color is [Orange Juice](https://spycolor.com/ff7f00).

## Code

```gotmpl file=../../../src/fun/simple_starboard.go.tmpl

```

## Cleanup from previous Starboard custom commands

If you used the custom commands "Starboard V1" or "Starboard V2" that were previously available on this site, you may wish to clean up its database entries.

To do this, use the `/customcommands eval` slash command with the following input:

```
{{dbDel 0 "starboardMessages"}}
{{dbDel 0 "starboardReactions"}}
Finished!
```

## Author

This custom command was written by [@mothka](https://github.com/mothka).