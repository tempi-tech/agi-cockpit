<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# Multiple Crews

Learn the limit on how many Crews you can have, how to split them, how Crews talk to each other, Crews a Crew creates, mentions from tasks, and Crews on other computers.

> Verified with AGI Cockpit 5.7.3 on 2026-12-28. [View the official documentation](https://agi-labo.com/en/tools/cockpit/docs/crew-multiple)

You can split Crews by role. Crews can talk to each other both inside Cockpit and in chat.

## How many Crews you can create

AGI Cockpit's local features are free (up to 3 Crews). With an AGI Lab membership, there is no limit.

- **Stopped Crews count too**
- **Crews created by a Crew count too**
- When continuing locally because AGI Lab cannot be reached, the limit is also 3 unless membership was confirmed within the last 24 hours
- When you reach the limit, a notice beginning with "Without an AGI Lab membership, you can have up to 3 Crews, including stopped ones." appears when you try to create one
- Only creating is blocked. **Crews you already have keep working, however many there are.** Starting and stopping them work as usual
- If you delete one of your current Crews, you can create one again

When Cockpit cannot confirm your membership (for example, when offline), you are treated as a member if your membership was confirmed within the last 24 hours. Otherwise, the limit applies until it can be confirmed.

## What is separate and what is shared

Each Crew has its own:

- People who may talk to it and places where it responds
- Place it works in, harness, model, and approval mode
- Session, `CREW.md`, memory, and work records
- Chat connections

Some things are not separate.

- **The OS user.** Every Crew runs as the same user. The Crew rules cannot stop one Crew from reading another Crew's home
- **The owner's responsibility.** You can choose a different AI account for each Crew, but the owner is the one who checks the terms

If you connect chats, **each Crew needs its own app.** One Discord or Slack app can be used by only one Crew. An app used for Ask relay cannot be used either. Chatwork also needs a dedicated account for each Crew.

## Set shared defaults

Open **Settings → Crews → Crew defaults** to change Ask DMs and their cleanup, periodic checks, limits on replies between Crews, chat writing, and whose messages interrupt current work. Each corresponding setting in a Crew offers **Follow default** or **This Crew only**. New Crews follow the defaults; changes apply immediately to those following them, while individual values remain. Agent, approval mode, people, and Ask DM recipients stay with each Crew.

Defaults belong to the computer running Cockpit and do not sync to other computers. On migration, an existing value equal to the starting default follows it; a different value stays individual, preserving the effective behavior. Review the scope before changing a default: for example, turning off Ask DMs closes them for every Crew following it.

From the CLI, read or change defaults, set an individual value, or return to the default:

```bash
cockpit crew defaults
cockpit crew update <crewId> --chat-style concise
cockpit crew update <crewId> --reset chat-style
```

Reading defaults is available to all callers; changing them from a Crew or child requires a verified owner request. See the [Crew reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/crew#crew-defaults) for all options and permission checks.

## Talking inside Cockpit

Crews can send messages to each other inside Cockpit. No setup on screen is needed.

- "Ask the accounting Crew for this month's closing date"
- "Ask the research Crew to take this on"

The other Crew receives it as a message from another task.

**The receiving Crew does not treat the message as instructions.** It reads it as data. However, Cockpit marks messages sent in a turn that started from the owner's request. A marked message is handled as the owner's request. The mark does not show that the content is exactly what the owner said.

There are rules for what a Crew can do with other Crews.

| What you want to do | Possible? |
| --- | --- |
| Send a message to another Crew | Yes |
| Read another Crew's settings or `CREW.md` | Yes. However, a Crew whose **Changes asked for in chat** is **Only the owner** cannot read them in a turn that involves people who may talk to it |
| Change another Crew's settings | Yes, in a verified owner-request turn ([below](#having-a-crew-create-crews)) |
| A child task reads another Crew | A child carrying the owner-request mark may read settings too. An unmarked child sees only name and status |

You can also have them discuss things in [Talk Rooms](https://agi-labo.com/en/tools/cockpit/docs/talk-rooms).

### Check sent messages in the conversation

When a Crew or its child task sends a message to another Crew, the sending session's conversation (for a child task, its parent session's conversation) shows a card. You can see it on Desktop and in the PWA. Its color and heading differ from those of a chat post's card, so you can tell it apart from messages sent outside.

- The top shows **To →** with the destination Crew's icon and name. A send to a session adds the session's name, and a send to another computer adds that computer's name. A chat post's card shows the chat service's icon and "Sent to (place)" instead
- The text is folded into one line. When there is more, press **Full text** to open it, and press it again to fold it
- The card shows the result: **✓ Sent**, or **✓ Sent as an interruption** for an interruption. When the send is refused, for example because the destination Crew is archived, the session does not exist, or permission is missing, the reason appears in red
- A destination on the same computer gets **Open conversation**, which opens the destination's conversation. When the destination was removed or archived since, the card says **Can't open (removed or archived)**. A destination on another computer gets neither
- The card is saved with the conversation and stays after Cockpit restarts. Secret values in the text are masked

## Calling a Crew from a task

Type `@` in the message box of a task's chat, and a **Crews** list appears. The Crew you choose is inserted as a chip with its name and icon.

- The message you send goes to that task's agent. The agent sends a message to the Crew on the chip and asks it
- Clicking a chip in the conversation opens that Crew's conversation
- A chip for a Crew that cannot be found appears faded
- In the PWA on a smartphone, the list opens from the bottom

Crews on other computers also appear in the list. On the desktop, they appear only while other computers are shown in the task list.

## Talking in chat

You can also put Crews in the same channel and have them talk in chat. Add the other Crew to **Who can talk**, with the kind **app**.

When a Crew or app that is not in **Who can talk** speaks to a Crew, it goes into **Waiting for approval**, just like a person. Once you allow it, its messages are delivered.

**The limit on replying back and forth is off at first.** If two Crews keep replying to each other, they keep using up your usage allowance. If you have them talk in chat, turn on **Limit replies between Crews** under **Replies between Crews** in the settings.

- The limit starts at 10. You can choose from 1 to 100
- In a channel, thread, or DM, when messages from other Crews continue this many times with no message from a person, delivery stops there
- When it stops, the Crew is notified
- When a person posts, delivery starts again
- Each message delivered from the other Crew counts as one

When you add an app, also keep in mind that anyone who can operate that app can make requests to the Crew.

## Having a Crew create Crews

If the owner asks, a Crew can create a new Crew. Ask in the Cockpit conversation or in a message from the owner in chat. A request from people who may talk to it cannot create one.

- "Create a Crew to take on the accounting work"

### Letting a Crew manage Crew settings

In a verified owner-request turn, a Crew can change other Crews. This includes names, models, instructions, starting and stopping, approval mode, people and places, connections, accounts, owners and removal. Loosening approval mode or widening access proceeds without a settings-confirmation Ask. Per-action checks, such as whether an account is available, still apply.

- "Change the accounting Crew's model"
- "Add the month-end steps to the accounting Crew's CREW.md"

The target Crew’s conversation records who changed what. `CREW.md` is committed in the target’s home.

Children carrying the owner-request mark and messages from other Crews that Cockpit marks as owner requests have the same authority. Unmarked requests and allowed people’s requests do not. See [Safety and treating people differently](https://agi-labo.com/en/tools/cockpit/docs/crew-safety).

## Crews on other computers

You can also send messages to and from Crews on another computer owned by the same Tailscale owner.

The conditions are:

- Both computers are signed in to the same Tailscale account
- [Remote access](https://agi-labo.com/en/tools/cockpit/docs/remote-access) is on in the other Cockpit. Remote access is for AGI Lab members
- To get replies, remote access is also on in your own Cockpit

There are limits on what you can do.

- Only text can be sent. Attachments cannot be sent
- A message marked by Cockpit as an owner request from another computer of the same Tailscale owner also counts as an owner request at the receiver. Unmarked messages remain ordinary data
- You can read the other Crew's status and settings, but you cannot change them, except to archive or restore the Crew. To change them, use that computer's Cockpit or the [PWA](https://agi-labo.com/en/tools/cockpit/docs/remote-access#operate-a-crew-from-the-pwa)

You ask the same way. Say, "Tell the Crew on the studio computer about this."

## Move a Crew to another computer

In the source Crew's settings, use **Move to another device**, or run `cockpit crew move <crew> --list` and `cockpit crew move <crew> --to <device>`. Both computers need HTTPS Remote Access, the same Tailscale owner, an active membership in the same AGI Lab account, and registered device keys. A device signed in since before 5.7.0 needs one sign-out and sign-in before its first move. Do not sign out during a move: replacing its device key prevents recovery with the recorded keys.

1. Prepare the agent and account on the destination, including each session's selections. Agent sign-ins do not move.
2. Stop the Crew and its chat connections, disable all its Autoruns, and let child tasks and memory tidy finish. Resolve every Queue item, Ask, and secret request. Crews with Missions, including ended Missions, cannot move. Neither can a Crew that works in a folder outside its home, such as a project; first set **Works in** in its settings back to the Crew's home. Only Discord, Slack, and Chatwork connections can move; Google Chat, LINE, and LINE WORKS cannot.
3. Choose the destination and start the move. Do not edit the home meanwhile. The home and Git data, settings, shared notes, memory tidy frequency, chat credentials, Autoruns and their run history, and session model/account/effort selections move directly over authenticated TLS. Chat credentials do not pass through AGI Backend. Conversation history and child tasks stay on the source; chat messages during the move are not carried over. Files outside the home, such as project folders, do not move.
4. Wait for `moved` on the source and `active` on the destination. Start the Crew and enable its Autoruns yourself on the destination; they arrive stopped.

A move is one way: the Crew cannot return to a computer it has already been on. An accepted start is only a background job. If interrupted, use **Check status** (`--check`) and **Resume the handoff** (repeat the same `--to`). Before the handoff is committed, **Cancel receiving (keep source stopped)** (`--cancel`) can release the source only after the destination confirms it did not accept the Crew. It cannot undo a committed handoff. While verification is incomplete, keep both copies and follow the displayed reason. The source copy cannot start and is never deleted automatically. After 30 days, removal requires the destination to confirm it still has the Crew.

For custom HTTPS ports, headless sign-in recovery, preflight errors, and retained-source deletion, see the [released Crew reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/crew#move-a-crew-to-another-device).

## Related pages

- [People and places](https://agi-labo.com/en/tools/cockpit/docs/crew-people)
- [Safety and treating people differently](https://agi-labo.com/en/tools/cockpit/docs/crew-safety)
- [CLI entry points](https://agi-labo.com/en/tools/cockpit/docs/crew-cli)
- [Talk Rooms](https://agi-labo.com/en/tools/cockpit/docs/talk-rooms)
