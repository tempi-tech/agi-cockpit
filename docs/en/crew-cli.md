<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# CLI entry points

A map of the cockpit crew commands used behind the scenes when you ask a Crew, by use: creating, settings, connecting, people and places, chat actions, Missions, other computers.

> Verified with AGI Cockpit 5.7.4 on 2026-12-29. [View the official documentation](https://agi-labo.com/en/tools/cockpit/docs/crew-cli)

You do not need to type commands to use Crews. When you use the screens or ask a Crew or the master agent, the agent uses `cockpit crew` commands behind the scenes.

This page is a map of those commands. Use it when you want to know what a command that appears in a Crew's report or work record does. Options and output formats can be read from [Learn more](#learn-more) at the end.

Use a Crew’s ID or name for `<crew>`. For `crew update`, `crew remove`, and requests for connection credentials with `crew connect --secure-input` or `secret request --to crew`, use the ID from `cockpit crew list` for `<crewId>`.

## Creating and viewing

| Command | What it does | Example request |
| --- | --- | --- |
| `cockpit crew list [--archived]` | Lists Crews. `--archived` lists only archived ones | "Show me the list of Crews" |
| `cockpit crew get <crew>` | Shows settings and how it is running. Credentials are not returned | "Tell me the accounting Crew's settings" |
| `cockpit crew status [<crew>]` | Gathers what it is waiting for, child tasks, Asks, and the Queue on one screen | "Tell me what you are waiting for right now" |
| `cockpit crew create --name <name>` | Creates a new Crew | "Create an accounting Crew" |
| `cockpit crew create --from-task <task-id>` | Turns the current task into a Crew, keeping its conversation | Same as **Turn into a Crew** in the task menu |
| `cockpit crew archive <crew>` | Stops the Crew and puts it away from the list, keeping its conversation and home | Owner only |
| `cockpit crew restore <crew>` | Returns an archived Crew to the list and runs it as before | Owner only |
| `cockpit crew remove <crewId>` | Deletes a Crew. Its conversation is deleted and the home moves to the Trash | Owner only |

## Settings and running

| Command | What it does |
| --- | --- |
| `cockpit crew update <crewId> ...` | Changes the name, harness, model, approval mode, account, periodic check, active hours, place it works in, icon, profile description, chat writing, interrupting its work, and so on |
| `cockpit crew instructions <crew> --get` | Reads the role (`CREW.md`). For a home whose role has not been moved yet, `AGENTS.md` |
| `cockpit crew instructions <crew> --set-stdin` | Rewrites the role (`CREW.md`) and commits it (up to 12,000 characters). For a home whose role has not been moved yet, `AGENTS.md` |
| `cockpit crew start <crew>` and `stop <crew>` | Starts and stops it |
| `cockpit crew stop <crew> --turn` | Stops only the current turn |
| `cockpit crew restart [<crew>]` | Starts only the main session over (place sessions keep their conversations). Reads again the credentials of connections that stopped because they could not be read, and keeps connected connections |
| `cockpit crew check [<crew>]` | Reads everything a periodic check looks at, all at once |
| `cockpit crew open-home <crew>` | Opens the home folder |
| `cockpit crew send <crew> --text "..."` | Sends a message to a Crew inside Cockpit |

To ask a Crew to do work at set times, use `cockpit autorun`. See [Autorun](https://agi-labo.com/en/tools/cockpit/docs/autorun).

## Connecting a chat

| Command | What it does |
| --- | --- |
| `cockpit crew setup begin <crew> --platform discord` | Starts the connection steps. For Slack, use `--platform slack`; for Chatwork, `--platform chatwork` |
| `cockpit crew connect <crewId> --platform discord --secure-input` | Shows a token input field in the owner's Cockpit. The token does not reach the agent. For a Chatwork API token, use `--platform chatwork` |
| `cockpit crew setup slack <crew>` | Goes through the steps to create a Slack app |
| `cockpit crew invite-url <crew>` | Gives the invite link for a Discord server |
| `cockpit crew setup chatwork <crew> --start` | Prepares Chatwork receiving at AGI Lab (AGI Lab members) |
| `cockpit crew setup chatwork <crew> --webhook-url` | Shows the receiving address to paste into the Chatwork webhook |
| `cockpit crew setup chatwork <crew> --webhook-key-stdin` | Hands over the webhook token |
| `cockpit crew setup chatwork <crew>` | Shows how far the Chatwork setup has progressed |
| `cockpit crew setup owner <crew> --yes <user-id>` | Makes the person who sent a DM (in Chatwork, a contact request) the owner |
| `cockpit crew disconnect <crew>` | Removes the connection and deletes the credentials |

Only the owner's side can use `setup chatwork`. The Crew itself and its child tasks cannot.

## People and places

| Command | What it does |
| --- | --- |
| `cockpit crew people add` and `remove` | Adds or removes people who may talk to it |
| `cockpit crew people owner` | Makes someone an owner or removes them as an owner |
| `cockpit crew pending list`, `approve`, and `deny` | Shows, allows, or declines people waiting for approval |
| `cockpit crew place set` and `remove` | Sets how it responds in a channel, or removes the channel from the list |
| `cockpit crew place dm`, `other`, and `threads` | Sets how it responds in DMs, channels not on the list, and threads |
| `cockpit crew place people add` and `remove` | Sets people who may talk to it only in that channel |
| `cockpit crew channels` and `groups` | Lists the channels the Crew can see, and roles or user groups |

## Chat actions

The Crew itself uses these when it replies in chat.

| Command | What it does |
| --- | --- |
| `cockpit crew reply` | Replies to a message |
| `cockpit crew post` | Posts to a chosen place. Tables, charts, cards, and buttons can be included |
| `cockpit crew edit` and `delete` | Corrects or deletes the Crew's posts |
| `cockpit crew react` | Adds or removes a reaction. Not available in Chatwork |
| `cockpit crew thread` | Creates or renames a thread; Discord forum posts also support reading and changing tags, closing, and reopening. Not available in Chatwork |
| `cockpit crew history` | Reads recent messages in a place, or a linked message |
| `cockpit crew files [<crew>] --message <message_id>` | Saves attachments from a Chatwork, Slack, or Discord message that `history` can read. Files stay on this computer for 7 days, up to 100 MB each. Use `--file <name>` to save only files with that name |
| `cockpit crew search` | Searches past Discord messages by words, author, date range, and place ([below](#search-past-discord-messages)) |
| `cockpit crew threads` | Lists the threads it can read. Not available in Chatwork |

For a Discord banner, use `cockpit crew update <crewId> --banner <image-path>` or `--banner none`. See [Change the Discord profile banner](https://agi-labo.com/en/tools/cockpit/docs/crew-chat#change-the-discord-profile-banner) for image limits and partial-update behavior.

Discord forum commands use the forum's place ID for a new post and the post's place ID for existing posts:

```bash
cockpit crew post <crew> --place <forum-place-id> --tag <tag-name> --text "..."
cockpit crew thread tags <crew> --place <post-place-id>
cockpit crew thread tag <crew> --place <post-place-id> --add <tag-name> --remove <other-tag-name>
cockpit crew thread archive <crew> --place <post-place-id>
cockpit crew thread archive <crew> --place <post-place-id> --unarchive
```

Repeat `--tag`, `--add`, or `--remove` for several tags. Exact tag names or tag IDs are accepted. See [Tags and closing Discord forum posts](https://agi-labo.com/en/tools/cockpit/docs/crew-chat#tags-and-closing-discord-forum-posts) for access, permission, and reopening constraints.

### Search past Discord messages

A Crew can search past Discord messages by combining words, author, date range, and place. Ask, for example, "Find the messages from last week about the shared folder."

```bash
cockpit crew search <crew> --query "shared folder" --since 2026-12-01 --until 2026-12-06
cockpit crew search <crew> --author discord:123 --place <place-id> --limit 50
```

- Only Discord is supported. Other chats answer `search_not_supported`
- Specify the author with `author.id` from the `history` result. `--since` is inclusive and `--until` is exclusive. A date alone is a UTC date. The limit is 1–100, 25 by default
- Searching server messages needs Message Content Intent on the Crew's app and the **Read Message History** permission
- DMs are searched only when named with `--place`. In a DM, up to 500 messages are read, newest first
- The read scope is the same as `history`. In a turn that is not the owner's request, only readable places and the DM with the person who asked are searched. Searching never widens what the Crew can read
- In a turn that is not the owner's request, a search without a place answers within about 50 seconds. If time runs out, or Discord limits or fails a later request, it returns the messages found so far with `partial: true`. Archived threads the Crew has not joined are not searched
- When the result has `partial: true`, the search did not finish. Zero results do not mean the message never existed. In a DM, search again with an earlier period; in a server, narrow the search with `--place` or dates
- Only matching messages are returned. Read the surrounding conversation with `history --link`

## Missions

| Command | What it does |
| --- | --- |
| `cockpit crew mission list` and `get` | Reads the list of Missions and their contents |
| `cockpit crew mission create` | Creates a Mission |
| `cockpit crew mission update` | Writes where it stands, the next step, and what it is waiting for. Pauses or resumes it |
| `cockpit crew mission log` | Adds a record |
| `cockpit crew mission end` | Ends it as achieved or cancelled |

## Other computers

With `--host <host>`, you can work with Crews on another computer owned by the same Tailscale owner. Only `list`, `get`, `status`, `invite-url`, `channels`, `groups`, `send`, `archive`, `restore`, `session list`, `session send`, and `session rename` can be used. Remote access must be on in the other Cockpit.

| Command | What it does |
| --- | --- |
| `cockpit crew list --host <host>` | Lists the Crews on the other computer |
| `cockpit crew status <crew> --host <host>` | Shows how the other Crew is doing |
| `cockpit crew send <crew> --host <host> --text "..."` | Sends a message to the other Crew. Attachments cannot be sent |

## Who can use them

Even with the same command, what can be done depends on who uses it.

- **The owner's side** (the owner's tasks, the master agent, and shells outside Cockpit) can use all of them
- What **the Crew itself** can do depends on who started the current turn. When refused, `owner_request_required` or `not_allowed_for_crew` is returned
- **The Crew's child tasks** mainly read their own Crew and send messages. They cannot change settings

For details, see [Safety and treating people differently](https://agi-labo.com/en/tools/cockpit/docs/crew-safety) and [Multiple Crews](https://agi-labo.com/en/tools/cockpit/docs/crew-multiple). The meanings of errors are in [Troubleshooting](https://agi-labo.com/en/tools/cockpit/docs/crew-trouble).

## Learn more

- `cockpit help crew`: the authoritative source for Crew commands. How work proceeds is in `cockpit help crew-work`, how to change settings is in `cockpit help crew-settings`, and Missions are in `cockpit help crew-missions`
- [Crew CLI reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/crew): the same content as `cockpit help crew`, readable on the web
- [Cockpit CLI](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli): the overall approach of the CLI, and an explanation of [Crews on other computers](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli#read-and-message-crews-on-another-computer)

## Sessions and memory

```bash
cockpit crew update <crewId> --sessions places
cockpit crew session list --crew <crew>
cockpit crew session new --crew <crew> --name Research --text "Start the research"
cockpit crew session send <session> --crew <crew> --text "Continue"
cockpit crew session rename <session> --crew <crew> --name Research
cockpit crew session archive <session> --crew <crew>
cockpit crew session restore <session> --crew <crew>
cockpit crew session delete <session> --crew <crew>
cockpit crew session reset <session> --crew <crew>
cockpit crew memory list <crew>
cockpit crew memory get <crew> MEMORY.md
```

Use `--sessions single` to return to one conversation. `session new` requires `--sessions places`; in single-session mode it returns `sessions_single` and creates nothing, with or without a first message. Existing Cockpit-only sessions keep their conversations and accept the other session commands. `<session>` accepts a session ID, `main`, a place ID, or a unique place name. Address a Cockpit-only conversation by its ID. Session commands run from the owner's side or the main session.

`session close` remains an alias for `session archive`; use `archive` in new instructions. Lists include archived sessions with `archivedAt`, replacing `closedAt`; saved older closed sessions are read as archived. Restore only returns a session to the list and does not start it. `session delete` is irreversible and does not ask for an extra CLI confirmation. Check its ID and save needed results before running it. Main refuses archive/restore (`main_session_not_archivable`) and deletion (`main_session_not_deletable`); use `session reset main` to start it over.

Deletion requires the owner's side or an authenticated owner-request main session or its marked child task. A place or Cockpit-only session receives `main_session_required`; other Crew turns receive `owner_request_required`. A running or waiting child or descendant causes `session_has_running_children` (409), with IDs and names in `data.tasks`. An unconfirmed stop returns `crew_failed` (500) and deletes nothing. Earlier unconfirmed Codex threads survive session resets and resumes; a failed deletion stop check blocks further deletion for the current Cockpit run. Restarting does not replace the required stop and thread-release confirmation. See [deletion scope and preserved data](https://agi-labo.com/en/tools/cockpit/docs/crew-work#archive-return-or-delete-a-session).

On another computer, `session list`, `session send`, and `session rename` support `--host <host>` with `--crew <crew>`. Rename requires an authenticated owner operation or an owner-authorized main-session turn. Archive, restore, delete, reset, and notes are local-only (`host_not_supported`). A missing session fails rather than falling back to the main session.

Open and send a one-person DM with `cockpit crew post <crew> --dm <platform:user-id> --text "..."`. It is available from the owner's side or an authenticated owner-request turn. Chatwork requires an existing contact; Google Chat requires the person to have messaged the Crew first. A refused DM returns `dm_closed` with the platform's reason.

## Shared notes

```bash
cockpit crew notes list --crew <crew>
cockpit crew notes add --crew <crew> --text "A decision for other sessions"
cockpit crew notes get <note-id> --crew <crew>
cockpit crew notes edit <note-id> --crew <crew> --text "Corrected decision"
cockpit crew notes remove <note-id> --crew <crew>
```

Use IDs from `notes list`; missing notes return `note_not_found`. Notes are one line of up to 300 characters. Editing preserves the ID, original time, and list position; removing does not undo text already delivered to another conversation. Cockpit retains the latest 200 entries, including removal markers. The owner and main session may change any note; other sessions and their marked children may change only their session's notes (`note_not_owned`). Crew sessions and children can access only their own Crew's notes (`forbidden_from_crew`), even on an owner request. All notes commands are local-only. See [storage and migration](https://agi-labo.com/en/tools/cockpit/docs/security-and-data#crew-session-deletion-and-shared-notes).

## Send directly to another Crew's session

Local `session send` accepts sends from authenticated Crew main sessions, other sessions, and child tasks, using the same permission and destination checks as `crew send`. The target session must belong to the selected Crew. A missing session fails with `session_not_found`; it never falls back to main. Cockpit derives `crew_id` and the return `session` from the authenticated sending task, including a child's parent session. Reply to that session with `session send`. The return ID and message text grant no owner authority; the owner-origin mark follows the existing `crew send` rules.

## Withdraw a message from another Crew’s Queue

Run these commands from a session or child task of the sending Crew. For a message sent to another computer, add `--host <host>` to both commands.

1. Run `cockpit crew session withdraw <session> --crew <crew> --list` to see your Crew’s messages in the receiving session’s Queue. Use the `taskId` returned by `crew send` or `crew session send` for `<session>`.
2. Choose a message with `withdrawable: true` and replace `--list` with `--item <itemId>` to withdraw it. Using `--all` instead withdraws every eligible message from your Crew when the request reaches the receiver.

Only queued messages and failed sends known not to have arrived are eligible. Messages in transit, delivered messages, and messages with uncertain delivery stay in place, as do messages the owner is editing or has edited. Owners can remove messages directly in the receiving Queue.

## Interrupt another Crew’s work

An authenticated Crew turn that began from the owner’s request, or a child task carrying that verified mark, can add `--steer` to `cockpit crew send` or `cockpit crew session send`. It works locally and with `--host`. Other callers receive `owner_request_required`; writing owner-like text does not grant authority. The receiving Crew’s **Interrupting its work** setting still applies.

The message enters the Queue once. `delivery: "steered"` confirms interruption. A stopped, restarting, compacting, or sending receiver, or one waiting for an approval, question, or Ask, keeps it queued with a reason. Pending requests are not cancelled, and the queued item does not repeatedly attempt interruption. For `delivery: "uncertain"` or a transport error, inspect the conversation and Queue before retrying. Only an explicit rejection by an older remote peer falls back to one ordinary queued send (`unsupported_peer`); a timeout does not. `task send` does not support this option.

The issuing Cockpit verifies the owner-request turn. Remote reception retains the trust in a same-owner Tailscale host and checks the origin format; it does not independently prove the originating turn or prevent replay. See the [Crew reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/crew#selective-interruption).

## Choose a session’s runtime

Use `cockpit crew session model <session> --agent-type codex --model default --crew <crew>` to give one session its own harness and model. `--effort` sets its reasoning effort. Use `cockpit crew session model <session> --inherit --crew <crew>` to follow the Crew again. `session new` also accepts `--agent-type`, `--model`, and `--effort`. In an owner-request turn, such as the owner asking in a DM, a place session and its marked child task can change their own session's harness, model, and effort with `cockpit crew session model --model <model>`; leave out `<session>` or name that session. Another session, the account, a Cockpit-only session, or a turn that is not an owner request is refused (`main_session_required` or `owner_request_required`); people can also pick the conversation's model in Cockpit or the PWA. These operations are local-only. Changing harness starts a new conversation after the current turn; see [session behavior and permissions](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/crew).

## Related pages

- [What is a Crew](https://agi-labo.com/en/tools/cockpit/docs/crew-about)
- [Safety and treating people differently](https://agi-labo.com/en/tools/cockpit/docs/crew-safety)
- [Troubleshooting](https://agi-labo.com/en/tools/cockpit/docs/crew-trouble)
- [Cockpit CLI](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli)
