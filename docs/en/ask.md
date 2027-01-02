<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# Ask

Learn how Ask safely hands a confirmation or decision from an AI agent to a person and resumes the same task after the answer.

> Verified with AGI Cockpit 5.7.8 on 2027-01-02. [View the official documentation](https://agi-labo.com/en/tools/cockpit/docs/ask)

Ask lets an AI agent pause its work and hand a confirmation or decision to a person. Cockpit returns the answer to the original task as a structured event, then resumes that same task from where it stopped.

## When to use Ask

- A person must make the final decision before publishing, deleting, purchasing, or taking another consequential action.
- Several approaches have clear trade-offs.
- A person needs to inspect an image, listen to audio, or watch a video before deciding.
- Several related decisions should be reviewed together.

Ask is more than a notification. The question remains available until it is answered, closed, or reaches its deadline, and a person can respond in the dedicated Desktop Ask window or the right-side-panel Ask tab, from **Inbox** in the PWA, or through a configured Discord or Slack relay.

The PWA **Inbox** combines Asks, read-only Display notices, and one-time password input requests. An Ask returns an answer to its original task and resumes that task. Closing a Display notice sends nothing and resumes no task. A secure input request is not an Ask; it delivers a password once to the specified browser field, HTTP authentication challenge, or managed task terminal, or saves a Crew connection token through the dedicated Crew flow. All three let you open the originating task while that task is still available.

When the PWA Inbox has multiple cards, the previous and next controls and position appear in the card header. Answer controls and closing actions are inside the card, leaving more room for its content.

## Answer later

Choose the **Later** clock button in the Ask window, the side panel’s Ask tab, or the PWA **Inbox**. Choose 1, 2, 4, 8, or 24 hours from now, or choose **Pick a date and time**, select a future time, and press **Set**. If the Ask has a deadline, choose a time before it.

The task keeps waiting and the deadline stays the same. The Ask drops out of pending counts and badges. You can still answer it under **Later** in the side panel or below the other Asks in the Ask window or Inbox. **Bring back now** returns it without a notification.

At the chosen time, Cockpit notifies you again according to your settings. If the computer was asleep or Cockpit was closed, you get one reminder when Cockpit runs again. Desktop and the PWA share the reminder time, which survives a restart.

## Open an Ask from a chat notification

When Remote Access is available, follow the link in a Discord, Slack, Google Chat, or Chatwork Ask notification. After the usual authentication and pairing checks, the PWA selects that Ask in the Inbox. On the computer that issued it, choose **Open in AGI Cockpit** to see it in the Ask window. Opening the link sends no answer. If the Ask is missing, check the Inbox after it syncs. Someone may already have answered or closed it.

## How Ask differs from other confirmations

| Mechanism | Purpose | After the response |
| --- | --- | --- |
| Ask | An agent explicitly hands a decision to a person | The answer returns to the original task and resumes it automatically |
| Normal reply | A person sends the next instruction to a task | The task starts a new turn |
| Agent-specific question | The running agent asks for input | The response answers that agent's question |
| Tool approval | Decides whether a file change, command, or other tool action may run | Returns an allow, always allow, or reject decision |
| `cockpit display` | Puts information in front of the person | Does not wait for a response or resume the task |

An Ask answer is not itself permission to operate on the OS or an external service. An action that needs permission can still trigger a separate tool approval after the person confirms the direction through Ask.

## Review an additional folder in Claude Code

When you create or resume a Claude Code task in the terminal UI, Claude may ask whether you trust additional project folders. Check each path in Ask on Desktop or in the PWA **Inbox**.

- **Trust and add it** lets Claude read, modify, and run files in that folder.
- **Start without it** continues the conversation without that folder.
- If you create a task with an initial instruction, the alternative is **Don't start**. Claude exits without receiving that instruction. Resuming the task does not resend it, so send it again if needed.

On resume, Cockpit automatically accepts folders you already allowed for that conversation. Messages sent during the prompt wait in the Queue until Claude can accept input. Answer in the terminal if Cockpit cannot read the prompt or an older Claude Code offers no way to resume without the folder. You cannot answer this prompt with `cockpit ask answer`.

## How password input requests differ

A request from `cockpit secret request` appears in a dedicated Desktop window, the right side panel's Ask tab, and the PWA **Inbox**. Its dedicated window opens automatically under the same setting as the Ask window, and **Open in a separate window** in the Ask tab opens it even when that setting is off. The request uses the Ask notification sound and counts as Normal priority, so no priority badge is shown. As soon as input completes, fails, is cancelled, or expires, its input surface disappears everywhere. Check the result through `cockpit secret status` or the notification sent to the requesting task.

Use the source-task button in the secure input screen to open the requesting task or Crew without submitting the secret. It becomes unavailable if the source has been removed.

Sharing presentation does not make it an Ask. It is absent from `cockpit ask list`, cannot be answered with `cockpit ask answer`, and is never sent to Discord or Slack. It also does not fire an `ask.*` Hook or `cockpit.ask.resolved` event and accepts no attachments. Never put a password or another secret in an Ask answer; use the dedicated input request. See [Security and data](https://agi-labo.com/en/tools/cockpit/docs/security-and-data#enter-a-password-once) for destination and storage boundaries.

## Crew questions in Discord and Slack DMs

A Crew sends its own and its child tasks' Asks to owners of its Discord or Slack connection through its own app. All owners receive them by default. Choose recipients in Crew settings, or repeat `cockpit crew update <crewId> --ask-dm-to <user-id>` for the intended owners. Use `--ask-dm-to all` to restore all owners. An empty chosen list sends to nobody. This is on by default; use `cockpit crew update <crewId> --ask-dm off` to disable it. Ask text and supported media leave Cockpit for those owners' DMs. Only the recipient, while still an owner, may answer that DM. Answering or closing anywhere updates the other copies; removing an owner, excluding a recipient, or disabling Ask DMs closes their copies and clears withdrawn question text, choices, and attachments. The recipient selection also applies to new-person approval Asks and secret-input notices. An agent may change recipients only during an owner-started turn.

For the whole picture of how a Crew asks for decisions, see [Asks and Crews](https://agi-labo.com/en/tools/cockpit/docs/crew-ask).

Cockpit also asks whether to approve a new person waiting to talk to the Crew. Only an owner can answer, including in their DM. Approval allows that person in DMs and every channel the Crew listens to, not just the place where they requested access. Approval delivers the first request marked ⏳ after rechecking permissions, place, and attachment availability. Other messages sent while waiting are not delivered. If delivery is impossible, for example because the Crew is stopped, ask the person to resend after approval. Owner-only Asks never go to the general Discord or Slack relay. Requests to approve Crew settings changes, device approvals, and Fleet gates stay in Cockpit.

A Crew's secret input request is never sent to chat. When HTTPS Remote Access is running, owners receive only a notice and the PWA address, without a token, request ID, label, summary, destination, or secret value. Enter the secret in Cockpit's dedicated input surface. This notice also follows the Ask DM setting.


For Crew questions on Chatwork, reply to the numbered Ask message in the Crew's DM. See [Chatwork setup and answers](https://agi-labo.com/en/tools/cockpit/docs#connect-chatwork) for the connection and reply procedure. This is separate from the general Discord and Slack Ask relays.

## Choose the harness, model, and effort before answering

On Desktop (the Ask window and side-panel Ask tab) and in the PWA, a task's Ask shows its current harness, model, and effort above Submit. Select that line, choose the available settings, then choose **Switch this task** or **Specify for child tasks**.

**Switch this task** is the default. It reserves the setting for the next send, just like the task composer: changing the harness schedules a switch, while changing only the model or effort updates that task's setting. The answer uses that reservation when it is sent, including after waiting in the queue. Choosing the current setting leaves it unchanged. Re-choosing or cancelling in the composer changes the same reservation. If a change is refused, the answer stays filled in and is not sent; check the displayed reason. Editing a queued answer restores its selection.

For a Crew's task, **Switch this task** switches the Crew, or the Crew session that asked, when you answer, with the same refusals as switching it in the composer. The answer then waits in the queue and is sent with that setting once the switch has finished. If the switch fails, or the Crew's harness, model, or effort changes again before the answer is sent, the answer is not sent and the queued answer shows why; use **Edit answer in the Ask** to answer again.

**Specify for child tasks** leaves the asking task unchanged and adds an instruction to its answer asking it to use the chosen harness, model, and effort for child tasks. It does not create a child task or enforce its settings automatically. Review the sentence before submitting; use X to remove it. Tasks that cannot switch offer only this mode, with the reason shown.

Only an owner can include these settings. Device approvals, Fleet gates, Crew owner questions, Remote Access reconnect questions, and Asks that do not deliver an answer to a task do not support them. Discord, Slack, and Crew owner DMs do not offer the picker.

To specify settings for child tasks from the CLI, answer with `--child-agent-type <type> --child-model <model>` and optional `--child-effort <effort>`. Both required options must be supplied together. The instruction arrives as `note` beside `answers` in the resolved event. These values are not checked against the model catalog.

To switch the asking task from the CLI, answer with `--agent-type <type> --model <model>` and optional `--effort <effort>`. Both required options must be supplied together, and they cannot be combined with `--child-agent-type`. The switch is checked when you answer, under the same rules as `cockpit task model`: a model or effort that is not in the agent's list, or a switch the composer would refuse now (such as moving a running task to another harness), is refused. A refused answer is not recorded, and the Ask stays open. The answer is delivered only after the switch, with that setting. A Crew's task switches when you answer; any other task switches when the answer's turn comes in the queue. **Send now** cannot interrupt with an answer that switches its task. See the [Ask reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/ask) for authentication and validation.

## Question and answer formats

Ask can combine:

- single choice
- multiple choice
- free-form input
- several related questions
- an outcome or trade-off description for each choice
- clickable HTTP or HTTPS URLs in the Ask summary or an individual question
- image, audio, or video attached to the question
- images, text, source code, JSON, CSV, PDFs, audio, video, or office documents attached to an answer

Free-form input is available by default even when choices are provided. Write the question so it can stand on its own: identify the subject, the current state, and the result of each choice.

For one question, a person can select an option and add free text as a condition, reason, or supplement before sending. Cockpit keeps the selection and text as separate structured fields in the same answer. For an Ask with two or more questions, a person can answer individual questions and add one reply addressed to the whole Ask in the same submission. A whole-Ask reply can also stand alone; when it is present, questions left blank remain unanswered instead of receiving an invented value. Without a whole-Ask reply, every question still requires an answer.

Desktop opens a clicked Ask URL in the system browser without navigating the Ask window. The PWA opens it in a new browser tab. Desktop accepts only `http` and `https` links from the Ask surface; other URL schemes are not opened.

Desktop and PWA Ask surfaces include a button that opens the task that created the question. Navigating there does not answer or close the Ask. The button is unavailable after the source task has been deleted.

In the PWA task list, a question bubble labelled **Waiting for an Ask answer** identifies a task with an unanswered Ask outside **Later**. It follows the open Ask itself rather than an ordinary task question state, and disappears after the Ask is answered or closed. The task row still opens task details; answer the Ask directly in the task chat or from **Inbox** in the PWA. The chat shows the full question and answer form, including choices, free text, attachments, and explanations; answering or closing it updates the other Ask surfaces.

When switching to another Ask in the PWA, the question starts at the top and the media strip starts at its left edge. An update to the same Ask does not reset your reading position. Attachments still being processed for the previous Ask do not enter the new answer.

In the PWA, choices use the same presentation as Desktop without a surrounding question frame. Free-text fields start as one line and expand as you type. The send button stays at the bottom, and **Close Ask** is on the right side of the header.

Closing an enlarged image leaves the Ask list open.

In the Desktop Ask window, the trash icon (**Delete**) deletes the Ask without answering it. It first asks "Delete this Ask? It will be removed without sending an answer." Cancel keeps the Ask and the answer you were writing.

Enlarged Ask images fit within the viewport on Desktop and the PWA. Close and navigation buttons stay inside the screen, including on narrow displays.

### Read Markdown in an Ask

On the dedicated Desktop Ask window, the side-panel Ask tab, and the PWA **Inbox**, the Ask summary, individual questions, and choice descriptions render Markdown: headings, emphasis, lists, quotes, HTTP/HTTPS links, inline code, code blocks, and tables. Plain text and single line breaks remain readable without special formatting or a CLI flag.

Choice labels support inline emphasis and code. Block formatting and links in a label stay as text, so clicking the label selects the choice. Opening a link in a summary, question, or description neither selects a choice nor sends an answer.

Formatting changes only the display. Stored text, choice values, and the answer returned to the task retain the original text, including Markdown syntax. Hooks and `cockpit ask list` also receive the text unchanged. Chat relays replace placed-media references with readable descriptions. HTML written in these text fields appears as text and does not run; use an HTML explanation for richer layouts.

### Place media and HTML in an Ask

An agent can place images, video, audio, and HTML within the summary, individual questions, or choice descriptions, and attach one item to each choice. On Desktop, choices with attached items form cards that arrange themselves to fit the available width. Clicking a card or its image selects the choice; the separate enlarge button opens an image without selecting it. Media controls and links do not select a choice or submit an answer.

In 5.2.3, the PWA also displays named images, video, and audio at their specified positions in the text or choice cards. Unplaced media remains in the top strip. Scroll the display area to read tall HTML explanations to the end.

For CLI authors, register a file with `--media <path> --media-ref <name>` or HTML with `--html-file <path> --html-ref <name>`. In the summary, question, or choice description, join `![description]` directly to `(ask-media:name)` or `(ask-html:name)` to place the item. Put `--choice-media <name>` or `--choice-html <name>` after the choice it belongs to. References are case-sensitive; each named item can be placed once, and choice labels cannot contain references. Unplaced media stays in the media strip and unplaced HTML follows the explanation. See the [`cockpit ask` reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/ask) for limits and validation.

In Discord, Slack, Chatwork, and Google Chat, placed items are identified with numbered text references and choice labels. Supported files may be attached subject to each service's limits. Google Chat attaches no files and directs the owner to Cockpit; HTML bodies are never sent to these services. Keep essential decision information in the text too.

An image or HTML attached to a choice (`--choice-media`, `--choice-html`) is shown whole on Discord, Slack, and Chatwork as a figure with a heading of the choice number and label, such as `1. A` (`Q2 · 1. A` for a later question). HTML arrives as a PNG image, at most 900 pixels wide, drawn under the same limits as the Ask window, with no scripts and nothing loaded from outside. Discord puts the figures in the Ask message above the buttons, Slack adds titled images to the Ask message, and Chatwork posts each image separately with its heading as the message. An image that is not a still image, a figure that does not fit the message or the service's attachment limit, a figure that cannot be drawn in time, and every figure on a relay that does not send Ask images keep the numbered text reference. Google Chat always keeps the text reference. Items placed in the summary, a question, or a choice description are still sent as references and attachments.

### Review an HTML explanation

An Ask can include an HTML explanation when a comparison table, design options, or a before-and-after preview makes the choice easier to understand. The dedicated Desktop Ask window, the right-side-panel Ask tab, and the PWA **Inbox** show unplaced HTML in a bounded, independently scrolling area between the summary and choices; named HTML can also appear at its specified position. If loading fails, the question and answer controls remain available and the explanation can be retried.

The explanation is not an answer surface. Scripts, forms, and `data-cockpit-action` do not run, CSS stays isolated, and only HTTP or HTTPS links open in the system browser. Submit the answer through the existing Ask choices and inputs. Discord, Slack, Hooks, and `cockpit ask list` do not receive the HTML body (only HTML attached to a choice reaches Discord and Slack, as an image). Put anything essential to the decision in the summary or choice descriptions too.

From the CLI, use `--html`, `--html-file`, or `--html-stdin`. HTML has a combined 512 KiB UTF-8 limit per Ask; use `--html-ref` to register multiple named items. Cockpit copies the content when the Ask is created, and keeps it with the open Ask across restarts. After the Ask is answered, the HTML and media are kept as long as its answered record (30 days, at most the latest 500 finished Asks) and are deleted at the next start after the record is gone. A closed Ask's copies are deleted when it closes; an expired Ask's are deleted once the expiry notice is delivered to the task. See the [`cockpit ask` reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/ask) for exact input rules.

## Check urgency and display order

Each Ask has a priority that describes how urgently its answer is needed, not how important the task itself is. Omitting it uses `medium`.

| Value | Label | Use when |
| --- | --- | --- |
| `low` | Low | A suggestion, optional check, or question that can wait or be worked around |
| `medium` | Normal | An ordinary decision. This is the default |
| `high` | High | A late answer misses a deadline or holds up several tasks or people |
| `xhigh` | Urgent | A late answer lets an outage, data loss, or financial loss grow |

The Desktop Ask tab and shared Ask window, the PWA **Inbox**, and a task's Ask in the PWA show a priority label left of the title only for High and Urgent Asks; Normal and Low have no label. Discord, Slack, Chatwork, and Google Chat show the priority every time, Normal included. The Ask window lists questions by priority, newest first within the same priority. The side-panel Ask tab and the PWA **Inbox** use the same **Priority first** order by default and can switch to **Newest first** or **Oldest first**. The PWA Inbox orders Display notices and password input requests the same way. Low never skips or auto-answers an Ask and does not change how the task resumes.

Do not use High or Urgent merely because the agent's own task is waiting. For either level, begin the question with a short reason such as the deadline or the impact of delay.

## Review Asks on Desktop

Choose **Ask** in the task list to open pending Asks and secure input requests across all tasks. Hover over a task or Crew session row to inspect and answer its Asks in place. You can answer without opening its conversation. On macOS, the Dock badge counts pending Asks plus secure input requests, rather than ordinary agent questions or unread messages.

The right-side-panel Ask tab lists every Ask waiting for an answer on this device. Open it from its count badge to answer or close an Ask with the same choices, free-form input, multi-question and whole-Ask replies, attachments, and media as the dedicated window. From the CLI, use `cockpit side-panel ask`.

By default, Cockpit also combines all pending Asks in one dedicated window. Use **Previous** and **Next** to switch between questions; the header shows your position and the pending count. Switching preserves each Ask’s selected choices and draft answer. New questions join the same window without replacing the answer you are editing. Answering or closing removes only that Ask; the window closes when none remain. Password input requests and Display notices keep their own separate windows.

Turn off **Open Ask windows automatically on this device** under **Settings → Notifications** to stop opening the window automatically for new Asks, including `high` and `xhigh` ones, and to close a window that opened automatically, without closing its Asks or changing relay and answer delivery. While it is off, **Open in a separate window** in the side-panel Ask tab still opens the window. A window you open that way stays through new Asks and setting changes until you close or hide it or no Asks remain; one you opened while the setting was on also stays after you turn it off. You can also keep answering from the side-panel Ask tab, PWA, CLI, Discord, or Slack. The preference is stored per device. Turning it back on reopens the shared window for Asks that are still waiting. From the CLI, use `cockpit settings set notifications.askWindow false` or `true`.

**Hide for now** hides the shared window and leaves every Ask pending. The window stays hidden while new Asks arrive, until you open an Ask again from the side panel or restart AGI Cockpit. While the setting is on, only a new Ask with `high` or `xhigh` priority shows it sooner. Asks that arrive while it is hidden appear in the side-panel Ask tab and its count. It does not close the Ask or resume its task. Whether the setting is on or off, use **Open in a separate window** in the side panel to show it again. **Close Ask** is a separate operation that removes the Ask itself.

Selections, free-form input, a whole-Ask reply, and attachments are shared between the dedicated window and the side panel before submission. Editing either view updates the latest draft for that Ask in the other. This sharing is limited to an unanswered Ask inside the same Desktop app; it does not synchronize an unsent draft to the PWA, CLI, Discord, Slack, or another device. Answering or closing the Ask discards the draft, and it does not persist after the app exits.

**Open in a separate window** in the side panel selects that Ask in the shared window. Priority itself does not move keyboard focus. It changes window visibility only when a new `high` or `xhigh` Ask arrives while the setting is on and the window is hidden: the window shows again and is no longer hidden.

### Find an Ask in the Desktop right sidebar

The Ask tab starts with a compact list ordered by priority, newest first within each priority. Use **Sort order** to choose **Priority first**, **Newest first**, or **Oldest first**; the choice is saved per device. Each row shows the title, with a priority label to its left for High and Urgent, the sender, the date and time the Ask arrived with the elapsed time in parentheses, and whether the Ask was updated. The elapsed time keeps updating while it is shown. An open Ask's heading, the Desktop Ask window, and the PWA **Inbox** show the same date, time, and elapsed time. Select a row to open it without answering or closing it. Multiple Asks can stay open at once; select an open Ask’s heading to collapse it. Use **Expand all** and **Collapse all** to open or close the list together. You can still expand or collapse each Ask individually.

**Search Asks** matches the sender name, title, summary, questions, choices, and choice descriptions as one phrase, ignoring case. It does not search HTML explanations, attachments, drafts, or secure input requests. Combine search with **Sender** and **Priority** filters. Search and filters last until Cockpit restarts and do not hide secure input requests or Display notices.

The list, search, and filter controls are available in the Desktop right sidebar and the panel opened from **Ask** in the task list. The PWA Inbox continues to show one Ask at a time with previous/next controls and a position indicator. The PWA also lets you choose and save the sort order on that device.

## Update an unanswered Ask

The creating task, or another task of the same Crew, can use `cockpit ask update <askId>` to replace an unanswered Ask's content or change its `--priority` (`low`, `medium`, `high`, `xhigh`). Supply the full summary, questions, choices, media, and HTML to keep when replacing content: omitted content is removed. Pass `--priority` alone to update only the priority without replacing existing content. Its ID, creation time, title, and folder stay the same (and its priority stays the same unless `--priority` is given). Cockpit's own approval Asks cannot be updated this way. Updating does not allow an agent to answer its own Ask.

Desktop and the PWA update the Ask in place and show **Updated** with the time. Draft text and attachments remain; a removed choice is unselected and a removed question's draft is not sent. If the Ask changes while an answer is being submitted, review the new content and send again. An update makes no new chime and does not reopen a hidden window. Answered, closed, or expired Asks cannot be updated.

Discord and Slack edit compatible messages in place; otherwise the updated Ask is posted again and old controls stop working. Chatwork and Google Chat always post a new copy. See the [Ask CLI reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/ask) for authentication and replacement rules.

## Set an Ask deadline

Use `--expires-in 90m` (a positive whole number with `m`, `h`, or `d`) or `--expires-at 2026-12-03T18:00+09:00` (ISO 8601 with a time zone). Choose one; the deadline must be in the future and within 30 days. Without a deadline, the Ask waits until answered or closed. Explain in the summary what should happen if no answer arrives.

The Ask window, sidebar, and PWA show the deadline in the device's time zone. At expiry, the Ask closes without an answer and its task or Crew receives `cockpit.ask.expired` through the queue. **Expiry grants no approval or consent.** Late answers are refused. A deadline passed while Cockpit was quit or the computer asleep is handled when Cockpit next runs or wakes.

An update can replace the deadline with either expiry option or remove it with `--clear-expiry`; omitting these preserves it. A deadline already passed cannot be extended or cleared. An answer accepted before expiry remains valid, but cannot be withdrawn from the queue to edit after the deadline. `cockpit ask get <askId>` reports `expired` and the expiry event's delivery state.

## Clean up Crew Ask DMs

By default, a Crew keeps its answered or closed Discord and Slack Ask DMs with the result and no answer buttons. Set `cockpit crew update <crewId> --ask-dm-cleanup delete` to delete their header and question messages after the Ask is answered, closed, or withdrawn; use `keep` to restore the default. Deleted chat messages cannot be recovered, but Cockpit retains the Ask and answer. If deletion fails, remaining messages show the result. A Crew can change this setting only during an owner-started turn.

## Adjust the Ask window

Drag the handle in the lower-right corner of a Desktop Ask window to change its width and height. Cockpit saves that size for the next Ask window and constrains it to the screen's working area.

The text size of questions, choices, descriptions, and input fields follows the chat text size under **Settings → Display**, which you can also change with `cockpit settings set appearance.chatFontSizePx <11-18>`. The same size applies to the side-panel Ask tab and the main conversation view.

In the PWA **Inbox**, the Ask summary, questions, choices, descriptions, and the HTML explanation's base text follow that same chat text size. A font size explicitly authored in the HTML remains unchanged. Text inputs keep a 16 px minimum to prevent mobile browser focus zoom. Long choices and unbroken strings wrap inside their answer cards instead of overflowing horizontally.

## What happens before and after an answer

1. The agent creates an Ask.
2. Cockpit saves the question and displays it in the Desktop Ask tab, in an Ask window when enabled, and in the PWA. When an Ask relay is enabled, it also posts to the configured Discord or Slack channel.
3. A person answers with a choice, optional supplementary text, an optional whole-Ask reply for a multi-question Ask, and supported file attachments as needed.
4. Cockpit delivers a `cockpit.ask.resolved` event to the original task.
5. The agent receives the answer and continues the same work.

Until the answer reaches the task, the queue labels it as an Ask and summarizes its selections, free-form input, and attachments first. After delivery, the conversation history also presents the answer first; expand **Question and details** to inspect the original question, responder, and raw payload.

If the task is running, the answer enters the shared Queue as **Answered · waiting to send** and leaves the open Ask list. On Desktop and the PWA, surfaces with interrupt support offer the lightning button, **Interrupt and send this queued message now**, to send the selected answer immediately. Its structured answer, responder, and attachments stay intact, and the remaining queue order is preserved. A pending approval, tool question, or unavailable session shows a reason and leaves the answer queued for automatic delivery.

If the original task stops with an error before it receives your answer, Cockpit tries to resume the task and deliver the queued answer. If an approval or tool question is pending, respond to it first.

Before sending starts, **Edit answer in the Ask** withdraws the queued answer and reopens the Ask with its selections, text, and attachments as a shared draft. **Delete answer** withdraws it and reopens the Ask blank. Neither delivers the old answer. Editing does not reserve the Ask for you: another client can answer it. Reopening closes the old Discord and Slack copies, whose buttons and forms no longer work. Device-connection approvals take effect when answered and cannot be withdrawn. Sending, delivered, and unconfirmed answers cannot be edited, deleted, or interrupted again. See [Task details](https://agi-labo.com/en/tools/cockpit/docs/task-details#follow-up-queue-interrupt-and-resume) for recovery after failed or unconfirmed delivery.

Closing an Ask without answering removes the Ask, but it does not resume the original task automatically. A person can resume the task later with a normal message if needed.

Answer attachments can be added with the paperclip or by dragging files onto the answer surface. With multiple questions, a drop attaches to the question under the pointer; a drop in the surrounding space attaches to the nearest answer field. A drop on the footer attaches to the whole-Ask reply when available, otherwise to the last question. Cockpit highlights the destination while dragging and reveals it after attachment. Dropping files never submits the answer.

## Relay Asks to Discord and Slack

In Desktop, **Settings → Ask notifications** configures Discord and Slack independently, and both can be enabled at the same time. Both are off by default. Cockpit makes outbound connections to the Discord Gateway or Slack Socket Mode.

1. For Discord, create an app in the Developer Portal, paste its token, and invite it to the server. For Slack, create an app from the manifest copied from Settings, then paste its access token (`xoxb-`) and an app-level token (`xapp-`) with `connections:write`.
2. Choose the destination channel and one **Who can answer** user. The relay does not start without an allowed user, and Cockpit refuses interactions from other server or workspace members.
3. Optionally choose whether to send Ask images and videos and whether files posted in the channel by the allowed user can be attached to the answer.
4. Send a **Test Ask**, answer it from the selected service, and confirm that a round-trip time appears before enabling the relay.

Buttons, select menus, and free-input forms can answer an Ask. Long choices appear as numbered text in the message with matching numbered controls, so read the text before choosing. Service message limits still apply: Discord offers the first 25 choices and Slack the first 100; use Cockpit when a choice is unavailable or text exceeds the service's limits. Selected answers are marked in the message.

For an Ask with two or more questions, **📝 Reply to the whole ask** opens a form with one multiline field (up to 4,000 characters on Discord and 3,000 on Slack). Submitting sends that reply together with answers already selected; questions left blank remain unanswered. Staged files attach to the whole-Ask reply. **📤 Submit** alone still requires an answer to every question. Crew Ask DMs offer the same whole-Ask form to their owner.

**Close without answering** closes the Ask and leaves its task waiting. Answering or closing from Desktop, the PWA, CLI, Discord, or Slack updates the relayed message to **Answered** or **Closed**. Successful answers do not add a separate reply visible only to you; check the updated Ask message for the result.

After a temporary Discord disconnect, Cockpit resumes the same Gateway session when possible and receives events delivered during the gap. Cockpit still applies an Ask answer when Discord cannot acknowledge the button interaction, including when Discord's three-second response window has expired. Discord may show that the interaction failed; use the Ask message's answered state and Cockpit's state as the result.

When the token cannot be read from the OS keychain or keyring, for example because it is locked or does not answer, the relay stops and `cockpit ask relay status` reports `errorCode` `credentials_unreadable`. Cockpit reads the token again on its own 30 seconds later, then after 1, 2, 4, 8, and 15 minutes, and connects once it can be read. It reads again on its own 6 times in all. Pressing **Disable** and then **Enable**, or changing a setting, reads it once more, after a read already under way has answered, without starting the 6 over; several changes in a row read it once, for the latest; restarting Cockpit starts them over. When no token is saved (`token_missing`), Cockpit does not read it again on its own.

The CLI can inspect connection state and run the same round-trip test:

```bash
cockpit ask relay status --verbose
cockpit ask relay test discord
cockpit ask relay test slack
```

## Constraints

When delegating to a child task, tell it to request parent decisions through `cockpit ask`. A question inside a result report does not create an Ask. This also applies when a Crew delegates work.

- A task can hold up to ten open Asks at a time. Each is answered or closed on its own, and an eleventh is refused with `ask_limit_reached` and the IDs of the open Asks.
- A completed task cannot create an Ask.
- Ask is available to resumable AI-agent tasks, not Terminal tasks.
- After creating an Ask, the agent waits and does not continue work that depends on the answer.
- A question can attach up to eight files, with a limit of 512 MB per file and 1 GB in total.
- Answer attachments have the same eight-file, 512 MB per-file, and 1 GB total limits. A JSON file is limited to 25 MB.
- Archives and executable formats are rejected. Cockpit validates the extension, MIME type, actual size, and content, and stores the upload under a randomized name rather than its original file name.
- Cockpit does not expand attachment contents into the prompt automatically. The agent receives a local path and metadata for the name, MIME type, and size.

## Create an Ask from the CLI

```bash
cockpit ask \
  --summary "The production release is ready. All tests passed and only documentation changed. Publish it?" \
  --priority high \
  --choice "Publish" \
  --choice-description "Commit, push, and deploy to production" \
  --choice "Revise" \
  --choice-description "Do not publish and wait for another instruction"

cat summary.md | cockpit ask --stdin --choice "Publish" --choice "Revise"
cockpit ask --summary-file summary.md --questions-file questions.json
```

Pass a multiline summary or text that the shell could interpret with `--stdin` or `--summary-file`. A multi-question JSON array can also come from `--questions-stdin` or `--questions-file`. Only one value can consume standard input, so use a file for one part when both the summary and questions need external input. Do not combine command-line, standard-input, and file sources for the same value.

In a questions JSON array, write each question's text in `summary`. Every question is checked before the Ask is sent: a question without text, or an item that is not an object, creates no Ask and exits with `question_summary_missing`, naming the question by its position.

When JSON is passed through `--summary`, `--summary-file`, or `--stdin`, Cockpit recovers a structured Ask only from a strict supported shape. It accepts a Cockpit Ask object with `summary` and `choices`, or a Claude Code `AskUserQuestion` object or bare `questions` array, including fenced JSON. JSON whose types or structure cannot recover choices, descriptions, and single- or multi-select mode remains visible as the summary instead of being converted. Prefer explicit `--choice` or `--questions-stdin` input for ordinary use.

When the command succeeds, it returns an Ask ID. The agent ends its turn at that point and does not poll for the answer.

Use `--priority low|medium|high|xhigh` to set the priority. `cockpit ask list` returns `priority` for each Ask. An unsupported value prevents creation.

## Operate open Asks from the CLI

Starting with v4.39.0, the CLI can list, answer, or close open Asks in addition to creating them.

```bash
cockpit ask list
cockpit ask list --task <task-id>
cockpit ask answer <ask-id> --choice "Publish"
cockpit ask answer <ask-id> --choice "Publish" --input "Ask me again before changing production data"
cockpit ask answer <ask-id> --question approach --choice "Plan A" --question environment --input "Staging first" --whole-answer "Finish before Friday"
cockpit ask answer <ask-id> --input "Review the image" --attachment ./screenshot.png
cockpit ask close <ask-id>
```

Add `--host <host-or-alias>` to `list`, `get`, `answer`, or `close` to operate an Ask on another Cockpit with Remote Access enabled. `list`, `get`, and `close` still allow same-owner Tailscale peers without a token. `answer` always requires a paired token, including from loopback and same-owner Tailscale peers; unauthenticated answers return `ask_answer_authentication_required`. Tailscale-only network restrictions also apply. Ask creation and relay settings remain local-only; attachment paths refer to the target computer.

Run `cockpit ask pair --host <host-or-alias> --sign-in`. In the browser confirmation page, verify the target PC name and address, then sign in with the same AGI Lab account used on that PC. Keep the returned `data.token` private and set it as `AGI_COCKPIT_TASK_REMOTE_TOKEN`. The target PC itself uses the same sign-in flow; its own addresses do not grant owner authority. Existing tokens remain usable. Sign-in starts share a per-address limit with the PWA: after three starts, wait 30 seconds. See [Remote access](https://agi-labo.com/en/tools/cockpit/docs/remote-access) and the [Ask reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/ask) for storage, revocation, and recovery. The previous code-input options are no longer used.

Local CLI answers require a running task credential from the issuing Cockpit; current launchers send it automatically. Older scripts that send only a shared Ask token or task ID, task-external CLIs, and Hooks cannot answer that way. A task cannot answer its own Ask, and its answers remain attributed to the task. Paired PWA and remote CLI answers have owner identity, so giving a task a pairing token grants owner authority.

`list` inspects the question, choices, and attached-media metadata. `answer` acts on the user's behalf and resumes the task that created the Ask. For one question, combine `--choice` or `--choice-index` with `--input` to send a selection and supplementary text together. For several questions, group answers under `--question <id>` and add `--whole-answer` when one reply should apply to the Ask as a whole. `--attachment` imports a local file into the originating task's managed uploads and delivers it in the same format as a UI answer attachment. In a multi-question answer, place the attachment after its target `--question`; an attachment before the first group belongs to the whole-Ask reply.

`answer` answers the version of the Ask it read. If the Ask was updated before the answer arrives, nothing is recorded and it exits with `ask_updated`; run `list` again and answer the current question.

Use proxy answering only when the answering agent has both the context and the authority to relay the decision, such as a voice agent conveying an explicit answer from the user. Do not answer an Ask with media until the user or proxy has actually inspected that media.

`close` removes an unanswered Ask without resuming its originating task. Use it to clear a stale Ask, not to bypass a decision that still needs an answer.

## Inspect answered or closed Asks

```bash
cockpit ask get <ask-id>
cockpit ask get <ask-id> --host <host-or-alias>
```

`get` returns `pending`, `answered`, or `closed`, with the resolution time, responder, and a short answer summary when available. For answered Asks, `delivery` is `queued`, `failed` (being retried), or `delivered`; an answer does not by itself prove delivery. Finished Asks are retained for 30 days, up to the latest 500. Unknown or expired IDs return `ask_not_found` and exit 1. `list` continues to show open Asks.

On Desktop and the PWA, native chat keeps an Ask card showing its answer or closed state; a terminal task has no card. Crew and child-task Asks appear in the Crew conversation. **Close Ask** dismisses an unanswered Ask without resuming the task; the PWA asks for confirmation first.

Discord profile and channel links opened from Desktop use the installed Discord app when available, otherwise the HTTPS URL.

## Enlarge images and videos

Enlarge an Ask image and move to the previous or next image without closing the viewer. Enlarging or shrinking a video keeps its playback position and avoids playing it twice. Scroll tall HTML attached to a choice to read to the end. Inspecting media does not submit an answer.

## Open an answered card

On Desktop and the PWA, select an answered Ask card in the conversation to review its questions and submitted answers, including selected choices, free text, a whole-Ask reply, and attachment names. This is read-only: opening or closing it does not answer again or resume the task. If the saved record is unavailable, Cockpit says so; if loading fails, use **Retry**. Older cards may have no detailed record. The question's attached images, videos, and HTML stay where they were, read-only; on the PWA only the owner can open them. External resources inside the HTML are not loaded, and answer attachments are shown by name only. Terminal tasks have no native Ask card.

## Related pages

- [Task details](https://agi-labo.com/en/tools/cockpit/docs/task-details)
- [Autorun](https://agi-labo.com/en/tools/cockpit/docs/autorun)
