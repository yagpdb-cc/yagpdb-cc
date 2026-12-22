---
title: Move Message
---

This command allows moderators to move a message from one channel to another.

It does the following:
- forwards the original message to the new destination
- pings the message's author to that location
- deletes the original message
- posts a new message in the original location stating "[A message](message link) was moved to #destination."
- Optionally: 
  - logs the move in a modlog channel
  - allows for a custom "Your message was moved" message in the new location

:::note

There are 2 different commands you must install.

:::


## Trigger for command 1

**Type:** `Message Context Menu`<br />
**Command Name:** `Move message`<br />
**Additional options:**     
Dashboard options:

__Role restrictions__     
`Require` your moderator role(s).

__Channel restrictions__     
`Ignore the channels` you do not want messages to be moved away from (like private moderator channels).


## Configuration for command 1

- `$permission`<br />
  Can you move messages from people with roles ranked the same or higher than your own? (e.g. can mods move messages from other mods or admins?) <br />
  `0` for no, `1` for yes.<br />
  By default, it is `0` (no).


## Code for command 1

```gotmpl file=../../../src/moderation/move_message/move_mcmenu.go.tmpl

```

## Trigger for command 2

**Type:** `Modal Submission`<br />
**Component Custom ID Regex** `^movemsg-`<br />
**Additional options:** n/a

## Configuration for command 2

- 📌 `$log_channel`<br/>
  If you want to keep logs of moved messages, replace `0` with the log channel ID.
- `$prefix`<br />
  This text will display before any "Your message was moved" text in the new destination. If you don't want anything additional, use `""`.
- `$default`<br />
  This is the default "Your message was moved, continue here" text if the moderator did not provide a custom message when using the command. Some type of text is required.

## Code for command 2

```gotmpl file=../../../src/moderation/move_message/move_msubmission.go.tmpl

```

## Command Usage

Right click or long press on any message, select "Apps," then "YAGPDB," then "Move message".<br />
If you have permission to the move the message, a modal (form pop-up) will appear. Fill out the fields, hit the submit button, and the message will be moved.

If you don't have permission to move the message, you will receive an ephemeral error.

## Author

This custom command was written by [@mothka](https://github.com/mothka).
