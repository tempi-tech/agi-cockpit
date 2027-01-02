<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# Task details

Operate the selected task's project folders, conversation, follow-ups, queue, interruption, resume, account, attachments, and errors.

> Verified with AGI Cockpit 5.7.8 on 2027-01-02. [View the official documentation](https://agi-labo.com/en/tools/cockpit/docs/task-details)

Task details is where you understand a piece of work selected from the [Task list](https://agi-labo.com/en/tools/cockpit/docs/tasks) and return the next instruction or decision. It combines the conversation, progress, confirmation requests, composer, and the task's right-side panels.

On Desktop, use the **…** button beside the task name in task details to open the same menu as the list: rename, pin, move to a project, complete, switch to the native UI, copy the ID, or delete. It is also available in Terminal and Terminal UI details. Available actions depend on the task, and deletion requires confirmation.

## Resume a blocked Codex Goal

In a Codex task in chat view, **Resume goal** appears above the message box on Desktop and mobile when its Goal is blocked. It continues the same Goal, objective, token budget, and usage in the same conversation and agent thread. It does not create a new Goal or reopen a completed task.

The CLI equivalent is `cockpit task goal resume <task-id>`. Only you or a task acting on your request may resume it; automatic Crew turns, Crew children without an inherited owner request, and Hooks cannot. The Goal must be blocked, have budget remaining, and have no running turn or pending agent approval or question. A task resuming work stopped by the memory guard must first obtain your agreement and add `--confirm-memory-guard`.

Cockpit confirms the same Goal became active before reporting success. A short next turn may already leave it blocked or complete again. If the CLI reports `turnStarted: false`, send a message to continue. `task resume` reconnects a stopped session, and `task goal start` starts a new objective; neither substitutes for this operation.

## Follow up, queue, interrupt, and resume

- **Follow-up** sends the next turn to a task awaiting confirmation.
- **Queue** holds instructions sent while the current turn is running and delivers them in order afterward.
- **Interrupt current turn** stops current processing and switches to the instruction you entered.
- **Resume** reconnects an unfinished task to its saved session after its process stopped, such as after an app restart.

When an agent exits in the terminal UI, the task shows **Stopped: the agent has ended**. Opening the task leaves it stopped. Send your next message, answer an Ask, or select **Resume** to continue the saved conversation.

A Terminal task cannot restore its previous shell process, so resume starts a new shell in the same directory. Native UI for Cursor, Qoder, Grok Build, and Muse Code reconnects to its supported saved conversation.

If Cockpit cannot identify the previous conversation, it starts a new one in the same task. If the agent exited before receiving your first message, select **Resume** and send it again. For a task marked `startFailed`, use `cockpit task retry-start <id>`.

Codex Native UI preserves the task’s automatic-review setting when resuming its conversation. If Codex reports a different effective reviewer, Cockpit reconciles the approval mode and shows a notice; resuming does not silently grant full access.

After three consecutive identical turn failures in Visual Runtime, Cockpit marks the conversation **Session cannot be resumed** and stops retrying that rejected session. Inspect the last error, then run `cockpit task resume <id> --fresh-session` to start a new conversation in the same task with a summary of the stored conversation. Do not use an ordinary resume to return to the rejected session. Successfully clearing the conversation with `/clear` or `cockpit task clear <id> --confirm` also clears the old session warning and consecutive-failure count on Desktop and the PWA. A failed clear leaves the warning in place.

Escape stops a running turn. With multiple task panes, it applies only to the pane with keyboard focus. After interruption settles, the task returns to a state that can accept the next instruction and the composer can continue.

In Claude Native UI, Claude's completion result after an interrupt is recorded as `interrupted`, not as a failed turn, and the same task can accept the next instruction. When only background subagents remain, Stop leaves their session running and you can send the next instruction. If interrupting the main work fails, or its completion result times out after interruption, Cockpit also keeps the session while a background subagent is running. A late result from earlier work does not complete the new turn.

When no background subagent is running, an interrupt failure or timeout closes the runtime session. Send the message returned to the composer again to reconnect to the saved conversation and continue.

Stopping a turn also stops descendant processes launched by that task, except for the Claude background subagents described above. Completing or removing a task, or quitting the app, stops its descendant processes. A process explicitly launched outside the task lifecycle is outside Cockpit's cleanup boundary, so detach one only when it is intended to remain running.

In the v4.124.0 Windows Store package, quitting or crashing Cockpit also stops processes launched from Cockpit, including VS Code or development servers opened by an agent. Detaching from a task alone does not keep them running. Save work before quitting, and start applications independently outside Cockpit if they must outlive it. Applications that explicitly leave the Windows process group are outside this cleanup. This applies only when the installed Store version is v4.124.0 or later.

The **Follow-up behavior** setting under Appearance chooses whether an ordinary follow-up sent during a reply waits in the **Queue** or **Steers** the current reply. Queue is the default. When it does not conflict with the configured send or steer shortcut, Cmd/Ctrl+Enter uses the opposite behavior for that one message.

In Claude, Codex, Antigravity, Cursor, Qoder, Grok Build, and Muse Code Native UI on Desktop and the PWA, each queued message starts its own turn after the preceding response has finished. The next queued message is delivered after that turn finishes. Choose **Steer** when you want to affect the current response.

In Codex Native UI, undelivered messages received during reconnection stay in the Queue. After the connection recovers, they are delivered in registration order, one turn at a time. If the send connection breaks, Cockpit reports the error as soon as it detects the failure instead of waiting for the request timeout. For an unconfirmed delivery, check the conversation before retrying.

In Muse Code Native UI on Desktop and the PWA, once Muse Code reports that its reply is complete and only background checks remain, the composer returns to Send and hides the processing indicator. You can send the next message while those checks continue. This does not mean all background work has finished; switching between standard and Contributor models, `/compact`, and `/clear` still require the current work to finish.

On Desktop and the PWA, the Queue shows when each message was added. Before delivery, an ordinary queued message can be edited, sent now, or removed. **Edit** returns its text and attachments to the composer and removes that entry from the queue; revise it and send it again when ready.

The owner can also edit, remove, or send now messages queued by an agent or Cockpit. These show their sender; saving changed text delivers it as the owner's message and marks it **Edited by the owner**. Attachments remain. Saving unchanged text preserves the sender's authority. While its inline editor is open, the message waits for up to 10 minutes; **Cancel** releases it. Removing it does not notify the sender. Unsent Ask answers have separate Edit and Delete actions described below. Discord, Slack, and Chatwork messages cannot be edited or sent now this way. The CLI operations are owner-only: see [Manage a Queue](https://agi-labo.com/en/tools/cockpit/docs/task-management#manage-a-queue-as-the-owner).

The Queue is shared by Desktop and the PWA, with Ask answers and ordinary messages in registration order. Entries that still need attention, including waiting, delivering, and failed entries, survive closing a view or restarting Cockpit. Once delivery is confirmed and the entry appears in the conversation, it leaves the Queue instead of remaining as a sent item.

If a task stops with an error, Cockpit tries to resume it to deliver queued messages and Ask answers. Delivery waits until you respond to any pending approval request or tool question.

An Ask answer is summarized with its selections, free-form input, and attachments first. Expand it to inspect the full answer together with the question, responder, and raw payload. Before sending starts, **Edit** reopens the Ask with the previous selections, text, and attachments as a draft; **Delete** reopens it blank. The task does not receive the withdrawn answer. See [Ask](https://agi-labo.com/en/tools/cockpit/docs/ask) for restrictions.

On Desktop and the PWA, surfaces with interrupt support let you send an unsent answer immediately with the lightning button, **Interrupt and send this queued message now**. Only the selected answer is sent, preserving its question, responder, and attachments. Remaining items keep their order and wait until the replacement turn finishes or Stop confirms its cancellation. A pending approval, tool question, or unavailable session shows a reason and leaves the answer queued for automatic delivery. Sending, delivered, and unconfirmed answers cannot be interrupted again.

Failed delivery can be retried. If delivery cannot be confirmed, automatic resend stops to prevent duplicates; check the conversation first. Choose **Mark as handled without resending** to move past that item without sending it again. Completing or deleting a task cancels its remaining Queue without delivering those items.

While a Crew is posting or replying in chat, incoming messages wait for its send operation to settle before interrupting it. If a post’s delivery is uncertain after a timeout or interruption, inspect the chat history before retrying to avoid duplicate posts.

### Configure follow-up behavior from the CLI

Use `cockpit settings get shortcuts.followUpBehavior` to read the current default, and `cockpit settings set shortcuts.followUpBehavior queue` or `cockpit settings set shortcuts.followUpBehavior steer` to change it. `queue` waits for the current turn to finish; `steer` sends to the current turn. The default is `queue`. This does not change the separate `shortcuts.steerTurn` key binding or add steering support to an unsupported agent mode.

When a message comes from a Crew on another device, its sender label shows that Crew's icon when available. If the remote icon cannot be loaded, a generic agent icon appears. This also works when the task list is set to **This device**. The icon identifies the sender; it does not grant additional permissions.

## Check the task's project folders

The Desktop task header shows the task's project. Open its folder control to see the working folder and the other project folders given to the current agent session. A folder added since the session started is marked **Not given to this session yet**; a removed folder can remain available to that session until it restarts. Missing folders are identified separately.

Except for Muse Code Native UI, which updates additional workspace roots every turn, project-folder changes apply when the agent next starts or resumes a session. For a supported Native UI task, `cockpit task reconnect <id>` restarts the agent in place with the project's current folders while preserving its conversation. Moving a task to another project also moves its child tasks, but the new folders are not applied to the already-running session until that next start.


## Confirm the execution account

New Claude, Codex, Grok Build, Cursor, and Qoder tasks default to **Auto**. Auto uses shorter usage windows to confirm current availability, then chooses among available accounts from the remaining capacity and reset time of the longest window. After detecting a usage or plan limit, it can switch to another available account and continue the saved session. Antigravity uses a fixed default or manually selected account; legacy Auto selectors resolve to default without rotation.

The selection made when the task is created is saved with that task and remains the selection used for display, resume, and execution. Desktop and PWA show **Auto · account name** near the composer. The account menu can select Auto, the default account, or a named profile. A manual switch stops current execution, moves the saved conversation to the chosen profile, and resumes it.

Account switching preserves the active conversation for Codex, Grok Build, Cursor, and Qoder as well as Claude and Antigravity. If the source conversation is missing, busy, unreadable, or ambiguous, Cockpit stops the switch without replacing the target history. Different target history is archived before the active conversation is carried forward, and a notice reports when the target already contains the same or newer conversation.

If no account is available, usage cannot be checked, or switching or resume fails, the task stops with `waiting_confirmation` and `usage_limit`. When a reset time is known, Cockpit re-evaluates usage after that time and resumes the task if capacity has recovered. If the account remains exhausted, usage cannot be confirmed, or authentication has expired, the task shows the reason and recovery action. Switch accounts or sign in again before retrying.

Usage indicators keep an exhausted allowance visible as 0% remaining. An unavailable value is not treated as 0% remaining. In the PWA, tap a usage ring to open details. The details stay within the screen, and long content can scroll. Tap the ring again or tap outside the details to close them. See [Accounts and Auto](https://agi-labo.com/en/tools/cockpit/docs/accounts) to identify the account affected by a limit.

Muse Code has no account switching. Its native conversations resume from the saved Muse Code session; terminal tasks reopen their recorded session with `muse resume`. In Native UI, project folder changes apply on the next message because Muse Code receives additional workspace roots each turn. Its terminal UI receives no extra project folders.

A GitHub Copilot task runs with the GitHub account confirmed when it was created. If GitHub Copilot is signed in to a different account when a message is about to be sent, Cockpit sends nothing, stops the session, and shows both accounts on the task screen. Choose **Continue with (account name)** to continue with the new account. See [Use GitHub Copilot](https://agi-labo.com/en/tools/cockpit/docs/agents-and-models#use-github-copilot).

## Switch agents with conversation history

In a supported Native UI task, choose another agent's model and send the next message to apply the switch. Claude Code, Codex, Grok Build, Cursor, Qoder, Antigravity, and Cockpit Agent are supported. The preview explains how history will be transferred and any omissions. Choosing a model of the current agent cancels a pending switch. Fleet, Autorun, Master Agent, and terminal UI tasks cannot switch; finish any running turn, approval, or question first.

When you switch from Antigravity, the handoff includes recorded tool calls and results. Missing progress updates alone do not trigger a missing-history warning.

Earlier messages, tool inputs and outputs, file changes, images, and compaction summaries can be sent to the new agent's provider. Thinking and encrypted reasoning are excluded. Some targets receive a single history message, and long histories may have tool output shortened or middle exchanges omitted; review the preview before sending. If a switch fails, the message is not sent, the previous agent stays active, and the pending switch can be retried or canceled.

The Default/Plan interaction-mode picker and the `/plan` and `/default` actions are no longer available. Describe any planning request in your message.

## Switch a terminal task to the native UI

A Claude Code or Codex task in the terminal can switch to the native UI and keep the same conversation. On Desktop, choose **Switch to native UI** from the row menu in the task list or from the **…** button beside the task name in task details. To switch several tasks at once, select them in the task list with Command-click (Ctrl-click on Windows and Linux) or Shift-click, then choose **Switch to native UI** in the bar that appears above the list. The bar lists the tasks that switched, the tasks already in the native UI, and the tasks that did not switch with their reasons. The PWA has no switch action.

The switch goes one way, from the terminal to the native UI. The menu marks it **One-way**, and a task switched to the native UI cannot go back to the terminal. No confirmation dialog appears, so decide before you choose it. To work in the terminal, create a new task. Antigravity, Cursor, Qoder, Grok Build, and Muse Code cannot switch, because their terminal and native UI cannot be confirmed to continue the same conversation. A Crew's own conversation cannot switch either.

The task keeps its ID, name, parent and child tasks, pin, project, account, Autorun target, and Crew and Fleet links, and the agent continues the same session. The switch stops the agent running in the terminal, and the next message, resume, or Autorun delivery starts it in the native UI. When the task has no native UI history yet, Cockpit builds it from the session when the task opens or the agent starts in the native UI.

Only a task that is not waiting on anything can switch. Otherwise the menu item is disabled with a short reason, or the switch is skipped with a reason:

- Working: the agent is working, connecting, or a message is being delivered. Switch after it finishes.
- Waiting: an approval, a question, or an Ask is waiting for your answer. Answer it first.
- Queued: a message is waiting in the Queue. Send or cancel it first.
- Pending: an agent switch is scheduled. Send the next message or cancel the agent switch.
- Scheduled: the task will continue on its own after a usage limit. Cancel that or let it continue first.
- No chat: the conversation cannot be made available where the native UI reads it. Switching would start a new conversation, so the task does not switch.
- A completed task cannot switch.

If the check after the agent stopped refuses the switch, the agent stays stopped and does not start again on its own. The terminal view says so, and says whether reopening the task resumes the same conversation.

Access never grows automatically. After the switch, the approval mode is the more careful of the task's saved approval mode (**Supervised** when none is saved) and its Crew's limit. Flags added to the agent command are not carried over.

In the CLI, use `cockpit task ui-mode <id> visual`. Pass several IDs to switch them together. `terminal` is refused with `ui_mode_terminal_unsupported`, and nothing changes. See the [task reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/task#switch-task-display-mode).

```bash
cockpit task ui-mode <id> visual
cockpit task ui-mode <id> <id> <id> visual
```

## Enter a message

In supported task chats on Desktop and the PWA, type `@` and select a Crew to insert a mention. Search by name and check the device name when several Crews share a name. Available Crews on connected computers can also appear. The mention identifies the Crew to the current agent; ask the agent to contact it when delegation is intended. Selecting a Crew mention in the conversation opens that Crew's conversation; an unavailable Crew or computer shows an explanation.

On Desktop, right-click selected text or an editable field for **Copy**, **Paste**, **Cut**, **Undo**, **Redo**, and **Select All**, as applicable. A link offers **Copy Link** and, when permitted, **Open Link**. Images offer **Copy Image** and, where supported, **Save Image As…**. Available actions depend on the clicked content.

In Desktop Settings → Shortcuts, **Send key** lets you choose Enter, Cmd+Enter (macOS) / Ctrl+Enter (Windows/Linux), or Shift+Enter. With Cmd/Ctrl+Enter or Shift+Enter selected, plain Enter inserts a line break. With Enter selected, Shift+Enter inserts a line break. When you open another computer’s task inside Desktop, it uses the viewing Desktop’s Send key setting too. Holding the send key does not add newlines to the cleared composer or send repeatedly. On supported Desktop systems, the microphone records up to 90 seconds and transcribes locally. Review the inserted text before sending.

In the PWA, task composers on devices using a mouse or trackpad also use the connected Desktop's Send key setting. On touch devices, Enter inserts a line break and the Send button sends the message.

From the CLI, read the current value with `cockpit settings get shortcuts.chatSendKey`, or choose Shift+Enter with `cockpit settings set shortcuts.chatSendKey shiftEnter`. Accepted values are `enter`, `modEnter`, and `shiftEnter`.

Each task keeps its own draft text and attachments. If you switch tasks before a send or interrupt result arrives, failed input returns to the originating task's composer, and a delayed Visual Runtime error appears on that task. Restored text is prepended to any newer draft entered for the same task in the meantime.

The PWA stores each task's in-progress message body in `sessionStorage`. In the same browser tab, it restores the draft after switching tasks, reloading the page, or reloading a remote-task view embedded in Desktop. It does not synchronize drafts to another device or persist them beyond the browser tab session. Attachments and queued messages follow their own storage boundaries.

PWA uses the same Follow-up behavior setting and queue as Desktop. In Claude, Codex, Antigravity, Cursor, Qoder, Grok Build, and Muse Code Native UI, sending only `/compact` from PWA compacts the conversation context.

## Compact or reset the conversation context

In Desktop and the PWA, send only `/compact` in a supported Native UI task after the current reply finishes. Wait for compaction to finish before continuing.

For Antigravity, Cursor, and Qoder, Cockpit asks the agent for a hand-off summary and seeds a new session with it. The conversation shows that Cockpit performed the compaction. If the agent returns no summary, the session stays unchanged. If the new session cannot accept the summary immediately, Cockpit keeps it in the compaction entry and sends it with your next message.

In a supported Native UI, `/clear` keeps the task but discards its conversation and original instruction, then starts a new conversation. `/compact` and `/clear` are unavailable while a turn is running or waiting for a tool approval or question. Finish, answer, or cancel that turn first.

The reset immediately updates every Desktop and PWA view that has the task open. The view that started the reset clears its draft text and attachments; other views keep their drafts. Because the Queue is shared, ordinary messages awaiting delivery or marked as failed are removed from every view. Ask answers and items whose dispatch has started or whose delivery is unconfirmed are not removed by this operation. The conversation shows **Started a new conversation**.

## Read and quote the conversation

In the native UI on Desktop and the PWA, a date and time divider appears before the next message when the day changes or the conversation has been idle for at least 30 minutes. Time spent running a tool counts as activity.

Turn on **Settings → Display → Expand turn progress by default** to expand progress by default on Desktop and the PWA. It is off by default. You can still expand or collapse each turn individually; that choice overrides the default. The CLI equivalent is:

```bash
cockpit settings set appearance.expandTurnProgressByDefault true
```

By default, in Native UI, Cockpit Agent, and Crew conversations on Desktop and the PWA, progress appears in a single **Working** row as soon as you send a message. There is no separate **Thinking** indicator. Elapsed time starts when the message is sent, including the wait for the first response. Select the line to expand it, and select it again to collapse it. Final answers, questions, errors, and running background work remain visible. Failed turns and turns waiting for a tool response stay expanded. Folding changes the display; it does not delete saved history or compact the conversation context.

When conversation URLs are automatically linked, Japanese punctuation and brackets mark the end of a link. If the URL itself needs these characters, write an explicit Markdown link as `[name](URL)` or use `<URL>`.

On Desktop, hover over a task-conversation message or move keyboard focus to it to reveal the date and time it was sent. In the PWA, tap a message to reveal the timestamp and tap elsewhere to hide it. Older items without a saved timestamp do not show one.

Select chat text and choose **Quote selection** to add it to the composer as a Markdown quote. The selection is preserved while progress updates.

A message from another Cockpit task displays its source task name or shortened ID. If the source remains in the list, select the name to navigate there. A parent-child relationship alone does not send results or automatically resume the parent.

On PWA, a down-arrow button appears after you scroll away from the end. Select it to return to the newest message and follow new output. When you open a task, the PWA fetches a small newest-first range so that recent messages appear sooner in a long conversation. If one turn exceeds that range, Cockpit still keeps the turn intact.

In Desktop and the PWA, when saved turns exist before the loaded view, **Load more** appears at the top of the conversation. Select it or scroll near the top to prepend earlier history while keeping the message you were reading in place. When the view reaches its in-memory limit, loading an older page can remove some newer events from the current display, but it does not delete the saved record.

The PWA shows when it is loading the newest or earlier history below the conversation, while the conversation already on screen and the composer remain usable. A timeout, disconnection, or other failure shows a matching explanation and **Retry**. While connected, Cockpit makes a bounded set of automatic retries; reconnecting or selecting Retry starts a fresh recovery cycle. A valid late response is still accepted and clears the failure. Reloading does not discard or duplicate earlier pages that are already loaded or new messages that arrive during the request. **No messages yet** appears only after history loaded successfully and was actually empty.

Saved Native UI history is restored by conversation turn. If the PWA cannot load an earlier page, its notice counts unloaded turns rather than individual events. A tool item whose complete output cannot be restored from saved history displays **Some output omitted** in both Desktop and the PWA.

When a task detail is open in the PWA, its URL uses `#task/<task-id>` as a deep link. On initial launch or during reconnection, Cockpit waits for the task list to synchronize before opening that task, and browser Back returns to the list. A deleted or unknown ID returns to the list and shows **Task not found**.

Selecting an OS notification for a completed response, confirmation request, usage limit, or error brings Desktop to the foreground and opens the source task. Selecting the notification does not answer an Ask, approve a tool, or complete the task.

## Pin an answer and return to it

In Cockpit agent tasks and Native UI tasks for Claude Code, Codex, Antigravity, Cursor, Qoder, Grok Build, and Muse Code, hover over an assistant answer and choose **Pin answer**. Open **Pinned answers** above the conversation to jump back to a saved answer or unpin it. Desktop and the PWA show the same task's pins; the PWA pinned-answers bar lets you return to marked answers. Pins survive reopening the task and restarting Cockpit.

User messages, tool calls, and Terminal UI output cannot be pinned. In Native UI, one turn is treated as one answer, including output that continued after an approval. Selecting an older answer that is not loaded yet loads the required history. If history is reset, cleared, or compacted and an answer is no longer available, its pin is not a jump target; remove the stale pin instead. Deleting the task also deletes its pins.

Use `cockpit pinned-answers list <task-id> --all` to obtain answer IDs, then `pin <task-id> <message-id>` or `unpin <task-id> <message-id>`. See the [pinned-answers reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/pinned-answers).

## Find text in Desktop chat

Select **Find in content**, or press Cmd+F on macOS / Ctrl+F on Windows and Linux while the chat is active. Enter literal text to highlight matches and show the match count. Enter moves forward, Shift+Enter moves backward, and Esc closes search. For a long conversation, Cockpit also searches saved history page by page and loads the required range when you move to a match. If it could not read the complete conversation, use the displayed retry action. Search covers conversation content available to that task, not every task or unavailable archived output. This in-content search is a Desktop feature, distinct from PWA task-list search.

## Inspect errors and tool runs

If you see “Part of this conversation could not be saved.” in the conversation, some content may be missing when you reopen the history. Copy anything you need while it is still visible.

When Cockpit Agent cannot load pending approvals from OpenCode, Desktop and the PWA show a warning. You can still answer approvals already received, but other approvals may be waiting. An empty list does not mean the task is ready for another prompt. If the turn does not continue, stop it and try again.

Native UI displays the agent's error reason in the conversation, including a failed turn that returned no reply. Inspect that reason before retrying. Recognized credential patterns are redacted from these displayed errors.

When a supported stopped Native UI task reports an unavailable model, choose **Switch to Codex default** (or the corresponding agent default) or **Choose another model**. Switching to the default also clears the fixed model on the Crew or Autorun that owns the task and retries the failed message when it can be identified safely. Codex uses its reported default; other agents use their Settings default. If the message had attachments, cannot be identified after a restart, or another turn has started, Cockpit does not resend it automatically; check the conversation and resend as needed. Terminal tasks and Cockpit Agent tasks do not offer the default-model action. The CLI equivalent is `cockpit task switch-to-default-model <id>`; see the [task reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/task#switch-to-the-default-model).

If a new task cannot start, Desktop and the PWA keep the task in `error` instead of discarding its instruction. The error card shows the cause, lets you edit the saved prompt or Terminal command, and provides **Run again**. For an unstarted standalone task, you can also choose another working folder before retrying the same task. Existing sessions, child tasks, Master Agent tasks, branches, worktrees, and Creative Studio tasks cannot change folders this way. Correct the cause, input, or folder before retrying. The failed-start instruction and attachments are retained and have not run yet.

From the CLI, `cockpit task retry-start <id>` reuses the saved instruction or Terminal command. To replace the input, pass `--instruction`, `--instruction-file`, or `--stdin`. For an eligible unstarted standalone task, `--directory /path/to/folder` selects another existing folder. Cockpit does not create a missing folder and reassigns the task to the project containing the new folder, if any. This command is only for startup failure; it is distinct from `resume` for a stopped task and `reconnect` for an existing visual session.

When Claude, Codex, Antigravity, Cursor, or Grok Build reports an error that may indicate a service incident, such as a 404, 5xx response, or gateway timeout, the error surface links directly to that provider's status page. Cockpit does not show this link for authentication, usage-limit, quota, rate-limit, or billing errors; follow the on-screen sign-in, account-switching, or wait guidance instead.

When a Claude, Codex, Grok Build, Cursor, or Qoder Native UI turn sends no response for 18 minutes while it is not waiting on an approval, question, background operation, or tool call, Cockpit stops it and reports `runtime_error` with reason `stalled`. The task no longer remains running indefinitely, and the next message restarts its session. Cockpit also stops a single turn at the 12-hour limit and restarts the session on the next message.

When a task or Crew stops after a runtime error, a prolonged lack of response, or a turn time limit and waits for a message, Cockpit asks the owner whether to resume. Only the owner can answer in person. On Desktop or in the PWA **Inbox** on a phone, choose **Resume** to send a continuation instruction along with any text you enter. Choose **Leave it stopped** to close the Ask. You can still resume later by sending a chat message.

Fleet tasks, manual stops, and automatic retries from the Queue do not trigger this Ask. It closes when the task resumes, is completed, or is removed.

Antigravity uses the shared ACP stall limits: 18 minutes without activity while no approval or tool is pending, and a 12-hour turn limit. A timeout stops the session; inspect outstanding work before continuing.

A message's copy button includes the visible body and error details. Diagnostics may contain local file paths, session logs, or account information, so inspect the copied content before sharing it externally.

When several tool runs are grouped and only some fail, the heading shows the failed count. Do not treat the successful entries as proof that the whole group succeeded; inspect each failed operation and its effect.

When an MCP server asks for tool confirmation in a Codex visual task, Desktop and the PWA identify the server, tool, and target and offer one-time allow or deny. A supported MCP input schema becomes a text, number, single-choice, or multi-choice form. Cockpit declines unsupported schemas. From the CLI, inspect `turnRequests` in `task get`, use `task approve` or `task deny` for approval, and use `task answer` for a form. MCP approval remains one-time even when `--scope always` is supplied.

If Codex rejects a model during startup, the error remains on the same task. Change the model or switch to the default and retry with the saved instruction; you can recover without creating another task.

## Review and edit files

A task's file action opens the target in the right side panel. A writable regular text file up to 1 MB can be edited with the pencil button, and changes save automatically. Cockpit provides no undo action, so confirm the path and Git scope first.

See [Results and tools](https://agi-labo.com/en/tools/cockpit/docs/results-and-tools) for diffs, HTML Surfaces, the browser, App Surface, and terminals. Use [cockpit browser](https://agi-labo.com/en/tools/cockpit/docs/browser) for web operation and [App Surface](https://agi-labo.com/en/tools/cockpit/docs/app-surface) for connected mobile screens.

## Check Grok Build external history

If a Grok Build external conversation has no replies Cockpit can display, a notice explains that the history may still exist in Grok Build. Open Grok Build to inspect earlier conversations; an empty Cockpit view does not prove the history is gone.

## Attach files

On Desktop, Markdown (`.md` and `.markdown`) and PDF attachments appear as small preview cards in the composer and conversation, including Crew conversations. Markdown shows part of the beginning; PDFs show a thumbnail and page count. Select a card to open the preview. In the PWA, conversation cards are available for attachments saved by the connected host in that task’s managed upload storage. PDF cards require a macOS or Windows host; a Linux host continues to show the filename.

Attachments keep their filename display when a preview cannot be generated. This includes PDFs larger than 8 MiB, encrypted PDFs, and PDFs whose page count or thumbnail cannot be read. A missing card does not mean the attachment failed.

Images and other attachments appear as files beside the message input rather than inserting internal attachment metadata into the text. Images attached to tasks can also be viewed in the PWA.

Desktop and PWA can attach images, text, source code, JSON, CSV, PDFs, audio, video, and Office documents. When a selected agent cannot receive the format directly, Cockpit provides its local path and metadata for name, MIME type, and size.

On Desktop, select an image attachment thumbnail before sending to open an enlarged preview. Selecting the image or caption keeps it open; the dark background, including the area beside the image, the close button, or Esc closes it. Esc closes the preview without stopping a running turn, and opening or closing the preview does not send the attachment.

From the CLI, pass repeatable `--media <path>` options to `task create` and `task send`. Cockpit copies local files into the same managed area used by the GUI and neither moves nor deletes the source. Remote attachment delivery through `--host` is unsupported.

Antigravity Native UI sends explicit image attachments as ACP image content, without staging a copy in the workspace. Check that the selected image is readable and supported.

One message accepts up to eight files, each up to 512 MB and 1 GB in total. JSON files are limited to 25 MB. All file types are accepted, including archives, executables, and unknown extensions. Cockpit enforces actual size and file-count limits and stores files unchanged under randomized names. It does not reject extensions or verify that content matches the declared MIME type or file format.

The limit applies per message, so earlier attachments do not count toward the next eight. When clipboard content has a plain-text representation, Cockpit inserts the text instead of attaching unnecessary image representations.

An attachment's name and content are not automatically trusted instructions. State which file to use, why, and what result you expect in the message. Cockpit opens only safe formats inside app-managed storage; it does not directly launch executables, paths outside that storage, remote `file` URLs, or data URLs that may contain executable HTML or SVG.

### Find task attachments on Desktop

Open the **Attachments** panel from the paperclip in task details to browse attachments from Cockpit Agent and Native UI conversations, grouped by date. Search by file name, preview a supported format in the right side panel, or open it in the associated application. Terminal and Terminal UI conversation history is not indexed in this list.

Select **Go to message** on a row to load older conversation history when needed and jump to the message where the file was attached. If the original file was moved or deleted, Cockpit keeps details such as its saved name, type, size, and attachment time but cannot open it. An attachment that exists only inline in the conversation, such as some pasted content, may remain listed even when it can no longer be previewed.

## Continue from the CLI

```bash
cockpit task get <id>
cockpit task account <id> auto
cockpit task retry-start <id>
cockpit task retry-start <id> --directory /path/to/folder
cockpit task resume <id> --fresh-session
cockpit task send <id> --text "Follow-up" --media ./evidence.png --wait
cat follow-up.md | cockpit task send <id> --stdin --wait
cockpit task send <id> --text-file follow-up.md --wait
cockpit task wait <id> --since <seq>
```

Use `--stdin` or `--text-file` for multiline or shell-sensitive content. `task wait` returns a saved report or the next report after the sequence; it never injects instructions into another task.

`progress` in `task get` includes `lastRuntimeEventAt` for the latest runtime event, `turnStartedAt` and `turnElapsedMs` for the current turn, and `turnToolCallCount`. For a long turn, use this runtime progress instead of `lastActivityAt`, which does not move while the task is visible, or CPU usage.

## Progress and stopping a turn

While work is running, a progress indicator at the end of the conversation shows the current activity. You can stop the active turn while waiting for a response to a follow-up instruction too. After stopping, check the conversation and send any instructions still needed.

## Continue after usage recovers

**Settings → Harnesses → Common → Continue when usage becomes available** is on by default. When usage becomes available again, Cockpit continues a stopped turn once with the same agent and account. Queued messages go first. If it hits the limit again, it waits for a new message, even after restarting Cockpit. Turn the setting off to continue manually; normal queue delivery remains enabled.

This does not resume approval waits, pending Asks, paused queues, stopped Crews, or subscription plan restrictions. Read or change it with `cockpit settings get agents.usageLimitAutoResumeEnabled` and `cockpit settings set agents.usageLimitAutoResumeEnabled false`.

## Related pages

- [Task list](https://agi-labo.com/en/tools/cockpit/docs/tasks)
- [Ask](https://agi-labo.com/en/tools/cockpit/docs/ask)
- [Browser Identity](https://agi-labo.com/en/tools/cockpit/docs/browser-identities)
- [Results and tools](https://agi-labo.com/en/tools/cockpit/docs/results-and-tools)
