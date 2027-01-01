<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# How a Crew works

Learn how a Crew goes from a request to a reply, how it handles messages that arrive while it works, how it hands work to child tasks, and how to stop it or start over.

> Verified with AGI Cockpit 5.7.7 on 2027-01-01. [View the official documentation](https://agi-labo.com/en/tools/cockpit/docs/crew-work)

A Crew treats a request as one piece of work: it takes the request, works on it itself or hands it to a child task, and returns the result to the person who asked.

On this page, a "turn" is one stretch of work in which the Crew acts in response to one request or notice.

## From request to reply

A request from chat goes like this.

1. When a message reaches the Crew, it gets a 👀 reaction. This means "received, not answered yet." It is not added in Chatwork, which has no reactions.
2. When the Crew is mentioned in a channel, it replies in a thread. In Discord, Cockpit creates a thread from that message. In Chatwork, which has no threads, it replies to that message.
3. While it works, "typing" appears where the reply will go.
4. For a request that looks like it will take more than a few minutes, the Crew first replies with one sentence saying what it will do, then goes ahead.
5. The Crew sends its reply. The 👀 is removed.
6. **✓ Sent** appears in the Crew's conversation in Cockpit.

Before asking a person to do some work, the Crew checks whether it can do it itself.

On Desktop and the PWA, a Discord thread’s conversation in Cockpit shows the request that started it and the Crew’s posts in that thread. Replies show a short quote of the message being answered when that message is available to Cockpit in the same place. Otherwise, the quote says **The quoted message can’t be shown**. This does not import all earlier Discord history.

## Replies reach the chat only when sent

**Text the Crew writes in its conversation does not reach the people in the chat.** Even if you can see text in the conversation in Cockpit, it has not necessarily reached the chat.

To reply in the chat, the Crew performs a send action. The conversation shows **✓ Sent** when the reply arrived. If it shows **✕ Failed**, the reason appears with it.

If the answer is written in the conversation in Cockpit but never shows up in the chat, ask the Crew to "send it to the chat."

Long replies are split and sent automatically, up to 10 messages at a time. Beyond that, the Crew writes a short summary and attaches the full text as a file.

### Rereading new messages before sending

If someone else or another Crew has written in a channel or thread since the Crew last looked, Cockpit does not send the Crew's reply there. The Crew reads the new messages first, then decides whether to send the reply as is, revise it, or drop it. This prevents replies that no longer fit the conversation. The reply may arrive a little later. In Chatwork, it checks only the newest 100 messages in the room. Also, Chatwork records send times only to the second, so a message written in the same second the Crew last looked may not stop the reply.

## While "typing" appears

"Typing" appears only in places where the Crew has not replied yet. In Discord it is the typing indicator; in Slack it is the work status inside the thread (thinking, looking things up, and so on). Chatwork has neither a typing indicator nor reactions.

It disappears when:

- The Crew replies in that place. The one-sentence "what I'll do" reply does not make it disappear
- The Crew reacts to a message in that place
- The turn ends
- 30 minutes have passed since the message
- You stop the Crew, start it over, or its connection to the chat drops

It pauses while the Crew waits for an approval or an answer to an Ask.

Once the Crew has replied in a place, "typing" does not appear there again, even when the Crew acts later on an Ask answer or a child task notice. It appears again when a new message arrives in that place.

Even if "typing" cannot be shown, for example because of permissions, the reply still arrives.

## When another message arrives while it works

**Chat messages interrupt the current work.** Cockpit stops the current turn and delivers the message right away. After answering the message, the Crew continues from where it stopped. Even if it looks stopped, the request has not been canceled.

### Choosing who can interrupt

In the Crew's settings, **Interrupting its work** lets you choose who can interrupt.

| Choice | Behavior |
| --- | --- |
| **Everyone** | Messages from anyone who may talk to it interrupt. This is the default |
| **Owners only** | Only the owner's messages and button presses interrupt. Messages from other people and Crews wait in the Queue and arrive in order after the current work ends |

With **Owners only**, waiting messages show **Only owners can interrupt**. You can also change this setting by asking the Crew in chat. It changes only when the owner personally asks.

### What waits instead of interrupting

The following messages do not interrupt; they wait in the Queue until the turn ends.

- Messages sent from the Cockpit message box
- Autorun instructions
- Notices from child tasks

Chat messages also wait in the Queue:

- While the Crew is starting over or stopped
- While the Crew is compacting its conversation
- While the Crew is in the middle of sending a reply
- When Cockpit could not stop the turn. The Crew's settings show **At (time), a chat message could not interrupt the turn in progress, because the turn did not stop.**

If a message from the owner arrives while the Crew is waiting for an approval or an Ask answer, Cockpit sets the waiting approval to **Deny** and cancels the question, then delivers the message. After answering the message, the Crew asks again if it still needs to.

### Sending a queued message now

The Queue shows when each message was added. Messages you send from the Cockpit message box while the Crew is working wait in the Queue of the Crew's conversation. Each queued message has these buttons, in both Desktop and the PWA.

- **Edit queued message**: lets you revise the text before it arrives
- **Send now**: stops the current turn and delivers the selected waiting message right away
- **Remove queued message**: deletes it without delivering it

An item with unconfirmed delivery does not by itself block a new interruption or **Send now** for a waiting message. The unconfirmed item itself is never resent automatically. If interruption fails, Cockpit shows the reason and keeps the message queued.

If you press **Send now** while an approval or question is waiting, Cockpit asks whether it may cancel the waiting approval or question.

For a Codex Crew, when its conversation is open in another app (the ChatGPT or Codex app, codex in a terminal, and so on), Cockpit cannot resume it. After 3 tries, Cockpit marks the message **Delivery failed** and shows the reason and what to do in the Queue. The messages behind it wait meanwhile, also across a Cockpit restart. Close the other app and press **Retry delivery**, or choose **Mark as handled without resending** or **Remove queued message**. If you cannot close the other app, start the session over. The failed message goes back to its place, but the new conversation does not carry over the old one.

When a chat message from someone or a child task notice is waiting in the Queue, the owner can also edit or remove it. If you edit and save it, it arrives as your message. The sender's name stays. Removing it does not tell the sender.

## Continue work after Cockpit restarts

If quitting, updating, restarting the computer, or a crash interrupts a Crew’s work, Cockpit asks the affected conversation to continue once after startup. This applies to main and individual sessions. Cockpit sends the first request 20 seconds after Crews start, then one every 20 seconds.

Cockpit skips work that was waiting for approval or an answer, that someone stopped, or whose requester it cannot verify. It also skips a stopped Crew, a paused Queue, or a conversation with a newer or queued message. For usage limits and memory guard stops, see [Crew troubleshooting](https://agi-labo.com/en/tools/cockpit/docs/crew-trouble).

This is on by default. To leave interrupted work stopped until the next message, open **Settings → Harnesses → Common** and turn off **Continue Crew work cut off by a Cockpit restart**.

## How to make a request

A Crew answers most easily when the request says:

- What you want
- By when. Include a deadline if there is one
- Where to reply. You can leave this out if the place you asked is fine

The Crew can also receive attachments, up to 100 MB each. Received attachments are deleted after 7 days. For anything you want to keep, ask it to "keep this in the work record."

If you give it a link to a Discord, Slack, or Chatwork message, the Crew can read that message and the ones around it, as far as it has access. To get an attachment from an earlier Chatwork or Slack message, send the link and ask, “Save the estimate attached to this message.” If the chat service has a lower download limit than 100 MB, that limit applies.

To change or cancel a request, say so in a new message. Editing or deleting the original message after it arrived does not reach the Crew.

Discord card-style messages also deliver their text to the Crew, including text in embeds. The same people and place rules apply to that content.

## How replies are written

In the Crew's settings, **Chat writing** lets you choose how replies are written.

| Choice | Style |
| --- | --- |
| **Readable** | The conclusion first, organized with bullets, bold, and blank lines. This is the default |
| **Concise** | Only the conclusion, briefly |

A changed style is used from the Crew's next session. It can be changed by asking in chat only when the owner personally asks.

### Replying with tables, charts, and cards

When comparing options or listing numbers, the Crew can post tables, charts, and cards to Discord, Slack, Chatwork, and LINE. You can ask "compare them in a table" or "make it a chart." In Discord and Slack they appear as images or blocks, in Chatwork as images and framed text, in LINE as images and cards side by side, and in the Cockpit conversation they appear as, for example, **1 table**. When text is enough, the Crew replies in text.

### When it corrects its own posts

When the Crew corrects or adds to an earlier post, it sends the change as a reply to the original post. For a typo only, it edits that post.

Crew settings calls the runtime choice **Harness** (and **Harness type**). Changing the harness restarts the Crew after its current turn ends; model, effort, and approval mode are changed from the conversation composer.

### Review settings changes in the conversation

On Desktop and the PWA, expand a settings-change notice in the Crew’s conversation to review the previous and new values, or the people and places added or removed. Consecutive changes by the same person to the same settings within one minute are combined, showing the first and final values. Start, stop, and restart notices remain separate. Older notices may identify only which settings changed.

## Handing work to child tasks

The Crew hands time-consuming work to child tasks. The Crew decides how to hand it off, but you can also ask:

- "Hand this to a child task"
- "Do this in a Codex child task"

Handed-off tasks appear in the Crew's conversation. **Open** takes you to that task. The task list hides them by default. Turn on **Show Crew child tasks** in the filter to list them under the Crew; even with it off, pinned tasks and search matches appear. You can also inspect them in the Crew's **Child tasks** panel.

**Child tasks do not see the Crew's conversation.** The Crew writes the information they need into the request, including the instruction to use `cockpit ask` when they need a decision from the parent Crew, rather than burying a question in a result report.

**Only the Crew writes in the chat.** The Crew receives a child task's posts or drafts to send, then replies itself.

The Crew follows a child task until it receives the result. Being told "I'll check later" is not enough for it to treat the work as done. A notice reaches the Crew's conversation when a child task completes, asks a question, waits for approval, stops with an error, or stops at a usage limit or because of the memory guard.

For the approval mode of child tasks, see [Approval modes and permissions](https://agi-labo.com/en/tools/cockpit/docs/crew-approval).

The Crew also receives one notice when a descendant below a direct child starts waiting for approval or an answer, including an unanswered Ask, and one when that wait ends. The direct parent still receives its notice. An ended wait does not mean approval, an answer, or success: interruption, error, or completion can also end it. Tasks owned by another Crew notify that Crew instead; Fleet nodes use Fleet notifications. `cockpit crew check` exposes wait duration through `childTasks.waitingSince` and `waitingMs`.

## Actions that go outside

The Crew does not ask for confirmation for replies inside the conversation it was asked in. Actions that go outside that conversation are handled by type.

| Action | Examples | Handling |
| --- | --- | --- |
| Inside the conversation it was asked in | Replies, attachments, correcting or deleting its own posts | Done without asking |
| Elsewhere in the same chat | Asked in a DM to post in another channel | Done as is if the request names the destination and content. If it is unclear, the Crew asks the person who made the request |
| Services outside the chat | Email, social media, GitHub, invitations, permission changes, production deployment | Always confirmed with the owner through an Ask |
| Publishing | Publishing to the web, share links | Always confirmed with the owner through an Ask |
| Money, deleting data | Payments, deleting files | Confirmed with the owner through an Ask |

For actions outside the chat, the Crew confirms through an Ask even when the owner asks for them in chat. When no Ask DM arrives, as on LINE, or Ask DMs are off, the Crew also says in that conversation that it sent an Ask.

These are instructions to the Crew. The agent may not always follow them. For details, see [Asks and Crews](https://agi-labo.com/en/tools/cockpit/docs/crew-ask) and [Safety and treating people differently](https://agi-labo.com/en/tools/cockpit/docs/crew-safety).

## Stopping and starting over

There are four ways to stop. They differ in what they keep.

| Action | Where | What stops | What stays |
| --- | --- | --- | --- |
| **Stop** in the message box | The Crew's conversation | Only the current turn | The connection, the session, and the Queue. The next message arrives as usual |
| **Stop** | The Crew's settings | The connection to the chat and the session | The conversation record and context, and the Queue. **Start** picks up where it left off |
| **Start a new session** (**Start over** in the row menu) | The Crew's settings | Ends only the main session and starts a new one | The conversation record, the home, the Queue, and the conversations of the place sessions |
| **Delete Crew** | The Crew's settings | Everything | The home moves to the Trash. The Discord or Slack app and the Crew's Chatwork account stay. Delete the Chatwork webhook in Chatwork |

- **Use Stop in the message box for a turn that does not end.** Starting over waits for the current turn to end before it begins
- **Messages sent while the Crew is stopped are not delivered later.** Cockpit does not go back for messages from the time it was stopped
- **Starting over clears the context.** The Crew continues by reading the records in its home. Have the Crew write down anything you want kept first. You can ask, "Record the current work before you start over"

When you ask the Crew to "start over," it tidies up finished work and brings its records and Mission status up to date before starting over.

## When it hits a usage limit

When the Crew's agent reaches a usage limit, the Crew stops and a notice appears in the conversation in Cockpit. If **Send Asks to the owners by DM** is on, the notice also reaches the owner's Discord, Slack, or Chatwork DM, where the owner can choose how to continue, such as **Continue with another account** or **Wait for the reset**. For details, see [Troubleshooting](https://agi-labo.com/en/tools/cockpit/docs/crew-trouble).

## Choose a session mode

In the Crew's settings, choose **Separate for each place** (multi-session) or **All in one** (single session) under **Conversations**. New Crews start with multiple sessions. Crews created before this setting existed keep a single session until you change it.

With multiple sessions, channels, threads, and DMs each have a separate conversation and can receive answers at the same time. Threads inside a DM use that DM's conversation. The main session receives requests from Cockpit, periodic checks, Autoruns without a specified destination session, and Cockpit notices. An Autorun can instead target an active subsession; see [Periodic checks and Autoruns](https://agi-labo.com/en/tools/cockpit/docs/crew-schedule). Only the main session writes memory, the role, periodic-check rules, and skills. Place sessions record work under `work/` and share information through shared notes. Child-task reports and Ask answers return to the session that created them. Place and Cockpit-only sessions stop after an idle hour and resume the same conversation at the next message.

If the owner asks in a DM, another place session, or a Cockpit-only session for work only the main session can do, such as changing the Crew’s memory or role, the Crew passes that work to the main session. The result comes back to the conversation where the owner asked. A request in a shared note carries no owner authority.

With a single session, messages from every place go to the main session. Creating a Cockpit-only session requires **Separate for each place** (multi-session). In single-session mode, `cockpit crew session new` returns `sessions_single` without creating a session. Existing Cockpit-only sessions keep their conversations and remain accessible through the other session commands. Switching keeps the place conversations and closes them after their current turns finish. Waiting messages move to the main queue. Switching back resumes each place's conversation at its next message.

### Choose for the places you use

For one place to talk, choose **All in one**. It answers one message at a time and remembers the conversation across places. For several places, choose **Separate for each place** so they can work concurrently; other places' conversations reach a session only through shared notes. You can change the choice later; the conversations are kept as described above.

### Open a conversation from the list

The Crew screen and main session label their operation menu **Crew actions**. Place and Cockpit-only conversations use their individual session actions.

In multi-session mode, choose a conversation in the Crew screen's session list. Reopening the Crew returns to the conversation you last opened. Single-session mode opens the main conversation. On Desktop, drag the list's edge to resize, collapse, or expand it. On a narrow screen, open the session list to choose a conversation. A session's menu offers pinning, unpinning, and copying its session ID.

In the multi-session list, **New session** starts a conversation only in Cockpit, without an external chat place. Sending its first message creates it, and that first message can include file attachments. The new session also appears in connected PWAs. Text in that conversation is not automatically posted outside Cockpit. It uses memory and shared notes like a place session.

### Archive, return, or delete a session

On Desktop and the PWA, a place session or a Cockpit-only session has **Archive**, **Return to the list**, and **Delete** in its menu. **Archived (count)** folds archived sessions away from the open list. The main session cannot be archived, returned, or deleted.

- **Archive**: Stops the current turn and keeps the conversation, task, and Queue. The next chat message, session send, Ask answer, child-task report, or already queued message reopens it and continues the same conversation
- **Return to the list**: Removes the archive mark without starting the agent. The next message starts it
- **Delete**: Permanently deletes this session's Cockpit conversation and records, task, Queue including messages arriving while it stops, and link to its chat place; closes its unanswered Asks. This cannot be undone

Deletion waits for Cockpit to confirm that the turn stopped. It preserves `work/`, shared notes including those written by this session, the role, memory, the Crew's home and Git history, other sessions, finished child tasks, and the provider's own conversation files, such as Claude Code or Codex files. Only this session's baseline ref under `refs/agi-cockpit/baselines/` is removed from Git. Deleting a session does not delete the Crew or its home. The next message in its former chat place creates a new session with a new ID. A deleted Cockpit-only session has no place to recreate it; use **New session**.

Deletion is refused while any child or descendant task is running or waiting for an approval, a question, or an Ask answer. Idle, failed, or completed child tasks without outstanding requests do not block it. If a child starts while the session stops, deletion is refused and the conversation, task, Queue, and place remain, although the turn has stopped. If Cockpit cannot confirm the stop, nothing is deleted. Earlier unconfirmed Codex threads remain tracked across session resets and resumes, including after a newer turn finishes. A failed deletion stop check keeps deletion blocked for the current Cockpit run. Restarting is not proof that execution stopped: deletion still requires a confirmed stop and release of the relevant threads.

Only the owner's side, or the Crew's main session or its owner-request child task acting on an authenticated owner request, may delete. Other Crew turns are refused; a place or Cockpit-only session cannot delete sessions. These are Cockpit command checks, not OS isolation; see [Safety](https://agi-labo.com/en/tools/cockpit/docs/crew-safety).

**Start this session over** discards its conversation and starts a new one at the next message, preserving work records, shared notes, and memory; an archived session stays archived. The main session can be reset. Starting the whole Crew over replaces only its main conversation.

### Rename and share notes

**Rename** changes only the displayed name of a place or Cockpit-only session. Its conversation and reply destination stay the same. The main session cannot be renamed. Use the session ID when names are duplicated; a unique displayed name is resolved before a place-name alias.

Shared notes are stored in Cockpit's data folder, outside the Crew's home. The owner and main session may edit or remove any note; other sessions and their owner-request child tasks may change only notes that session wrote. Crew sessions and their children cannot access another Crew's notes, even on an owner request. Changes reach other sessions on their next turn; removed notes are not delivered again. A child-task report returns only to its originating session and is not automatically added to shared notes. If notes cannot be read, saved, or safely set aside for Crew deletion, the operation fails without deleting the Crew. See the [CLI reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/crew) for recovery details.

## Choose a session’s harness and model

In a place session or a Cockpit-only session, open the composer’s model menu to choose its harness and model. When starting **New session**, choose them, and the reasoning effort as well, before sending the first message. The effort starts at the Crew's setting and falls back to the model's default when the chosen harness or model cannot use it. The new session starts at the effort shown. Without a separate choice, the session follows the Crew’s settings. The main conversation’s model menu changes the Crew’s settings; other sessions with their own choices keep them.

A model change applies from the next turn. A harness change waits for the current turn to finish and starts a new conversation with shared notes; the full previous context is not carried over. The session keeps the Crew’s account and approval constraints. The menu supports Claude Code, Codex, Grok Build, Cursor, Qoder, Antigravity, and Cockpit. Muse Code can run a Crew but is not offered as a destination in this switch menu.

If you chose a different harness for just one conversation, wait for the switch to finish. If the harness supports account switching, you can then choose its account in the composer. This changes only that conversation and leaves the Crew’s default account unchanged.

On Desktop, hovering over a multi-session Crew’s row opens its session list beside the row. Select a conversation there to open it. DM rows show the contact’s profile picture when available.

In Desktop and PWA session lists, running sessions show their state without relative times such as “seconds ago.” Relative times appear for sessions that are no longer running.


## Related pages

- [People and places](https://agi-labo.com/en/tools/cockpit/docs/crew-people)
- [Asks and Crews](https://agi-labo.com/en/tools/cockpit/docs/crew-ask)
- [Home and memory](https://agi-labo.com/en/tools/cockpit/docs/crew-home)
- [Troubleshooting](https://agi-labo.com/en/tools/cockpit/docs/crew-trouble)
