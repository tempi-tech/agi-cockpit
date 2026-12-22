<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# Home and memory

Learn which files are in a Crew's home folder, who changes what, what happens when something is deleted, and how to ask a Crew to remember things.

> Verified with AGI Cockpit 5.3.0 on 2026-12-10. [View the official documentation](https://agi-labo.com/en/tools/cockpit/docs/crew-home)

Each Crew has its own home folder. Its role, memory, work records, and Missions are kept there. Even after its session starts over, the Crew reads its home and continues.

To open the home, choose **Open home folder** in the Crew's row menu, or **Open folder** under **Home** in the Crew's settings. The home is on the computer running Cockpit.

## Browse the home inside Cockpit

On Desktop, the **…** button beside the name in Crew details opens the same Crew menu as the list. It includes renaming, opening the home folder, changing projects, and deleting the Crew. Deleting a Crew is different from completing a regular task; check the target in the confirmation dialog. For folding intermediate conversation work, see [Task details](https://agi-labo.com/en/tools/cockpit/docs/task-details).

On Desktop and the PWA, open the Crew panel and select **Folder** to browse its home files. The button that opens the Crew panel shows that Crew’s icon. The folder view omits the internal-ID root row and shows the home’s contents directly.

For child and grandchild tasks whose Crew membership can be confirmed, open **Crew home** in the task’s right side panel on Desktop, or in **Task panel** in the PWA. The home remains available even when the task works in a project elsewhere. Browse the tree, search, show hidden files, and select a file to preview it. Links to home files in the conversation can open the matching file there.

If the home is missing or the task’s Crew cannot be confirmed, Cockpit shows an error. Use **Retry** after resolving the problem. Opening this tab does not create a missing home or substitute another folder.

## What is in the home

| Location | Contents | Who changes it | Git history |
| --- | --- | --- | --- |
| `CREW.md` | The role: role and rules (up to 12,000 characters) | The owner in the app. The Crew when asked | Yes |
| `AGENTS.md` | A guide Cockpit writes. It points to `CREW.md` for the role. `CLAUDE.md` and `GEMINI.md` link to this guide (copies on Windows) | Cockpit | Yes |
| `HEARTBEAT.md` | What to check during periodic checks | The owner or the Crew | Yes |
| `memory/` | What it has learned (decisions, feedback, preferences, deadlines) | Mainly the Crew | The Crew commits |
| `.agents/skills/` | The Crew's skills | The owner or the Crew | The Crew commits |
| `missions/` | Each Mission's goal, stages, and decisions, plus a log of activity | Mainly the Crew | The Crew commits `README.md` |
| `work/` | Work and records for each piece of work | Mainly the Crew and child tasks | No |
| `archive/` | Finished work | Mainly the Crew | No |

Besides these files, Cockpit gives the Crew its "Crew standard" in every session. It is the foundation for how the Crew talks and when it confirms things. The owner cannot change it.

## Role (CREW.md)

`CREW.md` holds the Crew's role and rules. At first it has four headings: role, how to reply, what it may do on its own, and actions that need confirmation. Cockpit gives the role to the Crew's own sessions, in its home and in a project. Child tasks do not get it.

The home's `AGENTS.md` is a guide that Cockpit writes, not the role. For a Crew made with an earlier Cockpit, its next session moves the role in `AGENTS.md` to `CREW.md` without changing it, commits once in the home's Git, and shows **The role moved to a new file** in the conversation. Text added to `AGENTS.md` after the move goes to the end of `CREW.md`, and the conversation says so. If the role cannot be moved, the conversation says why, and the Crew keeps working as before.

**There are two ways to change it.**

- **Change it by talking.** Ask, for example, "Add to your role that weekly reports are written in English." For a clearly requested change, the Crew rewrites it as asked. When it wants to change something on its own judgment, it shows the diff and the reason and asks for your agreement
- **Change it in the app.** Edit **Role (CREW.md)** in the Crew's settings and press **Save**. After saving, **Saved and committed** appears

When the Crew changes it, **The Crew changed its role (CREW.md)** appears in the conversation.

If the Crew changes the same file while you are editing it, the app shows the current content. Choose **Restore my changes** or **Discard my changes**.

Content over 12,000 characters cannot be saved. Ask the Crew to move long procedures into a skill or memory. Above 10,000 characters, the Crew is instructed to propose a shorter version to the owner.

When the owner gives a lasting rule such as “from now on,” “always,” or “never,” the Crew is instructed to record it in the relevant section of `CREW.md`, one rule per line, and commit it. It updates a matching rule instead of duplicating it, reports replaced rules, and says what it recorded. If unsure whether a request is a lasting rule, it asks the owner with an Ask before writing it. Facts, background, and time-limited decisions belong in memory instead.

For a rule from someone other than the owner, the Crew is instructed to record the request in `work/` and ask the owner through an Ask. These are agent instructions, not a guarantee that every response follows them.

### Preventing changes requested by people who may talk to it

`CREW.md` and the Crew's settings also change on requests from people who may talk to it. To limit this to the owner, set **Changes asked for in chat** in the Crew's settings to **Only the owner**. The default is **The owner and allowed people**.

Whichever you choose, changes that loosen the approval mode or greatly widen who may talk to it always wait for the owner's approval in Cockpit.

## Memory

The Crew writes facts, background, preferences, time-limited decisions, and lessons from its own mistakes to `memory/`. Lasting rules from the owner go in `CREW.md` as described above. You can also ask:

- "Remember this: invoices go out at the end of every month"
- "Cancel the deadline I mentioned before. Fix your memory too"
- "Tell me what you remember about me"

`memory/MEMORY.md` is the index, and each memory is one file. Memories with a time limit get an expiry date, and the Crew clears them once it passes. At startup the Crew reads only the index and opens the contents when needed.

**Memory is not permission.** Even if a memory says "this was allowed before," that does not permit the current action.

**Memory is not separated by person.** Something learned from a request by one person who may talk to it can be used for another person's request. Do not have it remember secrets. The Crew is instructed to hide secrets in its memory and work results, but this is not guaranteed either.

## Work records

The Crew creates `work/<work>/README.md` for each piece of work. It writes who asked, the goal, the status, the next step, replies it is waiting for, and promises, and updates them as the work moves forward.

The Crew treats work as done when it has returned the result to the person who asked. Just making something or just checking it is not done.

The Crew moves finished work to `archive/`. **The Crew does not delete work. The owner does the deleting.**

### Next check and evidence

Work records also include `Next check` and `Evidence`. For the next check, write an absolute date and time such as `2026-11-30T10:00+09:00`. A numeric offset is supported; without one, Cockpit uses the host computer's local time. A date alone, “tomorrow,” or a timezone name such as `JST` is not a valid check time. Write `none` when there is nothing to wait for. Evidence identifies the source message (place and message IDs), Issue, or file supporting the status or promise; the Crew should read that source before recording it.

```markdown
- Next check: 2026-11-30T10:00+09:00
- Evidence: work/report/source.md
```

`cockpit crew check` reads the first 40 lines of each open work README and returns `nextCheck`, `evidence`, and `problems`. Problems identify a missing or empty next check (`next_check_missing`), an invalid time (`next_check_invalid`), a time that has arrived (`next_check_due`), or missing, empty, or “none” evidence (`evidence_missing`). Older records without these fields are flagged too. An explicit `none` next check is accepted.

## Mission records

When you give the Crew a Mission, it puts `README.md` and `log.md` in `missions/<mission>/`.

- `README.md`: the goal, the criteria for achieving it, the stages, what it may do without asking, and decisions
- `log.md`: a record of decisions, actions, and findings. It is only ever added to

The list of Missions (title, status, due date, now, next step, and so on) is kept inside Cockpit, not in the home. Even if files in the home break, the list does not. You can see its contents in the **Missions** tab of the Crew's settings. For details, see [Missions](https://agi-labo.com/en/tools/cockpit/docs/crew-missions).

## What happens when something is deleted

| Deleted item | What happens |
| --- | --- |
| `CREW.md` | When Cockpit tidies up the home, it restores the last version from Git. If it cannot, it creates the initial template |
| `AGENTS.md` | When Cockpit tidies up the home, it writes the guide again |
| `HEARTBEAT.md`, `memory/MEMORY.md` | When Cockpit tidies up the home, it creates the initial template |
| Individual memories in `memory/`, files in `missions/` | Can be restored if they remain in the Git history |
| `work/`, `archive/` | Not in Git, so Git cannot restore them |
| The Crew | Deletes its settings, conversation, reports, uploads, HTML views, and list of Missions, and moves the home to the Trash. If the home cannot be moved, Cockpit tells you where it is. **For a Crew created from a task, the original task is deleted too.** To keep the conversation and home, use **Archive** instead of deleting |

## Having it work in a project

At first, the Crew works in its home. You can choose a project under **Works in** in the Crew's settings, or with **Change project…** in the row menu.

- The Crew works in the project's folder
- The home remains the place for `CREW.md` and memory, and is given to the Crew as an extra folder
- The home's skills stay available. Claude Code finds them in the home. Other agents get a list of them, in the Crew's own session only. On Codex they do not appear in Codex's own skill list, and Codex does not pick them by itself
- Child tasks belong to that project
- Changing it starts a new session. The conversation carries over

If you set the place it works to somewhere inside a Crew's home, Cockpit warns you, because it would mix with other Crews' instructions and memory. **Move back to its home** returns it to its home.

**The home is not a sandbox.** There is no guarantee that the Crew will not touch files outside its home. For details, see [Safety and treating people differently](https://agi-labo.com/en/tools/cockpit/docs/crew-safety).

## Read and tidy memory in settings

The Crew's **Memory** settings tab shows its index, memory files, shared notes, and tidy results. This view is read-only; ask the Crew to change or remove a memory.

For Crews and their child tasks, Cockpit disables automatic loading and generation of Claude Code auto memory and Codex memories, keeping memory in the Crew's home. This does not prevent explicitly requested saves through ordinary file tools. User and ancestor `CLAUDE.md` files and the user's `~/.codex/AGENTS.md` still apply.

**Memory tidy** is off by default. Crews using Claude can choose nightly or weekly. It runs between 3 and 8 a.m. on this computer after new conversation activity, only while all Crew sessions and child tasks are idle. A missed night is caught up after waking. Weekly runs require at least seven days since the last tidy.

It uses the Crew's own Claude and model without tools for up to ten minutes to tidy duplicate or expired memories. It adds no new memories, rules, or permissions. Preview without changes or run a tidy now from the tab. Changes are committed separately in the home's Git and announced only inside Cockpit. They are not sent to connected chats. New messages or setting changes cancel proposals that have not been applied. Three consecutive failed normal runs turn tidying off and leave the reason visible.

**Undo** reverts the most recent recorded tidy. If later changes conflict, it identifies the files without overwriting them. See the [Crew memory reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/crew-memory) for CLI details.

## Related pages

- [How a Crew works](https://agi-labo.com/en/tools/cockpit/docs/crew-work)
- [Periodic checks and Autoruns](https://agi-labo.com/en/tools/cockpit/docs/crew-schedule)
- [Missions](https://agi-labo.com/en/tools/cockpit/docs/crew-missions)
