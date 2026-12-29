<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# Autorun

Learn how Autorun starts a new task or sends an instruction to an existing task or Crew from a one-time, interval, or cron schedule.

> Verified with AGI Cockpit 5.7.4 on 2026-12-29. [View the official documentation](https://agi-labo.com/en/tools/cockpit/docs/autorun)

Autorun starts a new task or sends an instruction to an existing task or Crew at a specified time, interval, or cron schedule. It does not coordinate several agents inside one run. It is an independent way to start or continue the same kind of work when it is needed.

Use [Hooks](https://agi-labo.com/en/tools/cockpit/docs/hooks) to react to events such as task completion or an Ask, rather than a time or interval.

## Requirements

Autorun requires an AGI Lab membership. Cockpit verifies membership not only at the Desktop entry point, but also in the PWA, `cockpit autorun`, the local API, and each scheduled execution. Authentication that needs renewal, an inactive membership, and a temporary verification failure produce distinct errors during an operation. Cockpit rejects an operation safely when a network or API failure prevents verification, but it does not cache that failure and block a member after service recovers. Existing members can use the CLI while signed in to AGI Lab in Desktop.

People who are not members and try Autorun see that it is a member feature, with links to membership plans and member sign-in. If AGI Lab reports an approaching sign-in expiry, Cockpit notifies you three days before it and shows a **Sign in** action. An expired or revoked sign-in produces separate renewal guidance; scheduled work waits for authentication as described below.

Schedules run inside the AGI Cockpit app process. Closing every window on macOS does not stop the scheduler. The operating-system scheduler does not launch Cockpit after the process exits, but Cockpit performs one catch-up per Autorun when it restarts or resumes within 24 hours of an unhandled scheduled time. Older occurrences are recorded as missed instead of silently starting stale work.

For a new Antigravity task, you can also set `--approval-mode auto`. Antigravity Auto uses `agy acp --sandbox` and ACP mode `auto`. If unavailable, rejected, or unconfirmed, it warns and falls back to Supervised without granting Full access. Permission requests go to a person. See [Agents and models](https://agi-labo.com/en/tools/cockpit/docs/agents-and-models) for the real-test scope and unverified cases.

## Schedule types

| Type | Setting | Behavior |
| --- | --- | --- |
| Once (`once`) | Date and time | Starts once, then disables itself |
| Interval (`interval`) | Minutes, hours, or days | Starts after the selected interval from the previous scheduling pass |
| Scheduled (`cron`) | `minute hour day month weekday` | Starts at the next time that matches the cron expression |

In the cron weekday field, `0` means Sunday. For example, `0 9 * * 1-5` runs at 9:00 a.m. on weekdays.

### Configure a recurring schedule in Desktop or the PWA

When **Scheduled** is selected, the simple setup offers **Daily**, **Weekly**, and **Monthly** patterns plus a time. Weekly schedules can include several weekdays. Monthly schedules select a day from 1 through 31; a month without that day is skipped. Cockpit shows a plain-language summary, the next run, and the clock and time zone used by the computer running Cockpit. In the PWA, the next run waits for the host time zone instead of guessing from the phone's clock.

Expand **Edit the cron expression** to enter or review the five-field expression directly. A valid expression that the simple setup cannot represent remains authoritative and is saved as written. An invalid expression blocks saving. **Use the simple setup** replaces an unsupported or invalid expression with the default daily schedule, so review the resulting time before saving. This editor changes only how the schedule is entered; stored schedules and `cockpit autorun --expression` continue to use the same five-field cron format.

## Create an Autorun

1. Select **Autorun tasks** above the task list in Desktop.
2. Select **New Autorun**.
3. Enter a name and the instruction to send when the task starts.
4. Under **Execution target**, choose **New task**, **Existing task**, or **Crew**.
5. For a new task, choose the working directory and agent, then review any shown UI mode, account, model, reasoning effort, service tier, system prompt, and approval mode. Cockpit uses the Master's working location for Master Agent runs, and **Auto** is the default for agents with account selection.
6. For an existing task, choose **Target task**. Cockpit creates no new runtime; it uses the target's existing agent, conversation, working directory, and runtime settings.
7. Choose **Once**, **Interval**, or **Scheduled** and configure the timing. For Scheduled, use the daily, weekly, or monthly setup, or expand the raw expression for an advanced schedule.
8. Save the Autorun and confirm that the list shows its next run time.

In Desktop and the PWA, open **Target task** and search by task name, project, instruction text, or task ID. Review the name, status, project, and shortened ID in the results, then select the target. A unique ID prefix resolves to the full task ID; when several tasks match, select the intended result. Arrow keys move through the results, Enter selects, and Escape closes the picker.

Wait for the task list to finish loading before checking an unknown ID. If Cockpit offers **Use the ID … anyway**, review the warning before selecting it. Saving an unknown ID is allowed, but the Autorun is disabled if the task is missing when execution starts.

When creating or updating an Autorun in the PWA, the dialog stays open and disables its controls until a save result arrives. A failed save preserves the entered values, keeps the dialog open, and displays the reason returned by the server. A membership failure links to plan selection, while a disconnected result says that nothing was saved. A timeout means the result is unknown: close the dialog and inspect the list before retrying so you do not create a duplicate.

An Autorun that creates a new task keeps its runtime settings from the time it is saved as a snapshot. Changing global settings later does not silently change its model, reasoning effort, service tier, system prompt, approval mode, account-selection method, or UI mode. If a pinned model or account becomes unavailable, Cockpit does not substitute another setting. It disables that Autorun and marks it as needing attention.

A new-task Autorun also keeps its Browser Identity assignment and passes it to every task the schedule creates. An Autorun without an explicit assignment uses the Default Identity. In v4.43.0, assign or change an Autorun's Identity from the CLI. Create, rename, recolor, clear, or remove the Identity itself from **Browser Identity** in the lower-left app menu or from the CLI. An existing-task Autorun does not change the Browser Identity already assigned to its target.

For a new task, Desktop and the PWA show only settings supported by the selected agent and UI mode. The CLI and API use the same capability data and reject unsupported combinations with an explicit error before saving.

Before saving a new-task Autorun, Cockpit checks the selected model and reasoning effort against the available catalog. If a value is unavailable, saving is blocked and the affected setting is shown; select a supported value or reload the list after updating the agent CLI. A failed lookup can show built-in fallback candidates, so inspect the list’s source and retrieval status. Unlisted Codex models follow the exception described below; reasoning values are still validated. These checks do not change the runtime of an existing-task Autorun.

For Codex Native UI, selecting a pinned account loads the latest model catalog available to that account and lets the Autorun store its supported reasoning level and service tier. The service tier can be `standard`, `fast`, or `ultrafast`; `fast` and `ultrafast` are available only when that model advertises them. While editing, Auto uses the default account's catalog; at execution, Cockpit revalidates the stored values against the catalog of the account that Auto selects. Saving waits while discovery is in progress, and a failed discovery falls back to the built-in candidates. Cockpit Agent likewise reflects models from the connected OpenRouter, OpenCode Go, OpenCode Zen, or LM Studio provider and exposes only the reasoning levels advertised for the selected model.

**Codex default** leaves the model to Codex; `--model default` selects it from the CLI. Supported reasoning levels and service tiers are checked against the default reported by Codex. For Native UI, `service_tier = "priority"` or `service_tier = "fast"` in Codex's `config.toml` does not enable Fast: choose Fast in Cockpit to use it. A model left to Codex follows its default rather than pinning today's resolved model.

Codex can retain a saved model as **not in list** when it is absent from the retrieved catalog. If capabilities are unknown, the picker offers `low`, `medium`, `high`, `xhigh`, `max`, and `ultra`. Absence alone does not block saving; Codex decides actual availability at runtime. See [Agents and models](https://agi-labo.com/en/tools/cockpit/docs/agents-and-models) to check a custom catalog.

Cursor Autoruns can use **Native UI** or **Terminal**. Native UI exposes Cursor's available model, model-specific reasoning effort, approval mode, and account profiles in Desktop, the PWA, and CLI-backed creation. Cursor does not expose service-tier or system-prompt settings.

Qoder Autoruns can also use **Native UI** or **Terminal**. Native UI exposes Qoder's available model, model-specific reasoning effort, system prompt, approval mode, and account profiles in Desktop, the PWA, and CLI-backed creation. Qoder does not expose service-tier settings.

Claude, Codex, Grok Build, Cursor, and Qoder Autoruns store either **Auto** or a pinned account. Auto is the default for new Autoruns. It is stored as a selection method rather than as one concrete profile, so every execution chooses again from the usage state of signed-in accounts. If the created task reaches a usage limit or returns a plan-restriction response, Cockpit also switches to another available account and continues processing. Use `--account <name|id|default>` to pin an account from the CLI and `--account auto` to select Auto. Antigravity uses a fixed default or manually selected account; legacy Auto selectors resolve to default without rotation.

## Send a scheduled request to a Crew

In Desktop or the PWA, choose **Crew** as the execution target and select the Crew. If it has active subsessions, choose **Session**; **Main session (default)** is used otherwise. The instruction joins that Crew's Queue and uses its settings at delivery. It waits while the Crew is stopped. A run recorded as `delivered` means the request reached the Queue, not that the work finished. Review the Crew's conversation for the result.

For when to use a Crew's periodic check instead, see [Periodic checks and Autoruns](https://agi-labo.com/en/tools/cockpit/docs/crew-schedule).

```bash
cockpit autorun create --name "Morning review" --instruction "Review today's work" --target-crew <crew> --type cron --expression "0 9 * * *"
```

`--target-crew` accepts a Crew ID or name and cannot be combined with `--target-task`. Add `--target-crew-session <session>` to deliver to a specific active subsession of that Crew (omitting it or passing `main` delivers to the Crew's main session). A Crew's internal task cannot be an existing-task target. If the Crew is removed, the Autorun is disabled and marked `target-crew-unavailable`; if a targeted subsession is archived or deleted, the Autorun is disabled and marked `target-crew-session-unavailable` instead of delivering to another session. Select an existing Crew or active session (or `main`) before enabling it again. `cockpit autorun get` exposes `executionTarget`, `targetCrewId`, and `targetCrewSessionId`.

An Autorun created by a Crew or its child task retains that provenance. When created during an authenticated owner-request turn, it carries the owner-request mark and its runs count as the owner's requests. Without that mark, its requests to a Crew are task messages and created tasks retain the creating Crew's limits. A non-owner-request update removes the mark; later owner edits do not add it. Removing the creating Crew disables it with `creator-crew-unavailable`; owner re-enablement clears that provenance. See the [Autorun reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/autorun).

For a Crew target created by a Crew, Desktop and the PWA show **Arrives as the owner's request** or **Arrives as made by the Crew**. To obtain owner-request delivery for an unmarked schedule, create it again yourself or ask the Crew to create it again in your request turn. Editing its text does not grant owner authority.

### Link a check-in to a Mission

A Crew can associate work with its active Mission using `--mission <id>` on `cockpit autorun create` or `update`. It can link its own Autoruns addressed to itself, or ones it created without another Crew as the target. Write the Mission ID in the instruction too. The Mission tab lists linked check-ins under **Scheduled**. Pausing or ending the Mission stops linked Autoruns; moving an Autorun to another Crew removes it from the former Mission, whose later pause or end no longer stops that Autorun. See [Missions](https://agi-labo.com/en/tools/cockpit/docs#missions) for the owner controls and non-member check-ins.

## Review a run

When a new-task Autorun fires, it creates a task in the same form as any regular task. Select it from the task list, then use task details to review its conversation, confirmation requests, errors, and results. The new task keeps a reference to the Autorun ID that created it.

A new-task Autorun can also complete the task it created once that run finishes. The option is off by default; turn it on per Autorun with **Complete when finished** on Desktop or the PWA, or with `--complete-on-finish true`. Cockpit treats an uninterrupted `turn_complete` with no Ask, no permission prompt, no usage limit, and no message still waiting for delivery as the end of the run, and does not depend on the agent running `cockpit task complete`.

A task stopped by an Ask, a permission prompt, a usage limit, a process error, an interrupted turn (for example, when you send a message or stop the turn), or any other state that waits for user input stays open. Undelivered messages remain in the queue instead of being cancelled. A later uninterrupted turn completes the task once the queue and the other waiting conditions are clear.

Existing-task Autoruns never complete their target, and Terminal Autoruns do not offer the option because a terminal task never reports `turn_complete`.

An existing-task Autorun sends its text as that task's next instruction. If the target can accept input, delivery happens immediately. If it is running or stopped by a usage limit, Cockpit stores the instruction in a persistent main-process queue until the task becomes ready. An unanswered Cockpit Ask does not block delivery after the current turn ends, even while `readyForNextPrompt` remains `false`. A running turn, a permission prompt, or a question from the agent still holds delivery. If another message starts a turn first and the agent refuses delivery as busy, the instruction stays queued; other send failures are recorded as failed and are not resent automatically. The queue has no timeout, and completed or errored targets are resumed automatically when possible. Delivery fails, disables the Autorun, and marks it as needing attention if the target is deleted, cannot be resumed, or is a Windows Terminal task whose foreground process cannot be verified safely.

Desktop and the PWA show the current reason for a queued delivery in the collapsed run-history line. Expand the record to inspect wait periods and their release times, acceptance, outcome, and diagnostics. Waiting to send and waiting for a response after acceptance are separate states; acceptance does not mean the work is complete.

The Autorun manager supports:

- enable and disable
- edit
- delete
- **Run Now**
- previous and next run times
- the latest run status and the created or target task ID

Every scheduled occurrence records one of `created`, `queued`, `delivered`, `skipped-membership`, `skipped-lock`, `skipped-period`, `missed`, or `failed`. `queued` means an existing-task instruction is waiting; `delivered` means it was sent. Authentication or membership skips, missed runs, and startup or delivery failures are marked as needing attention in Desktop and the PWA and produce a desktop notification. Overlap and period-dedup skips remain informational. `cockpit autorun list` and `cockpit autorun get` expose the same `lastRunStatus`, `lastRunScheduledAt`, `lastRunDetail`, and `lastTaskId` fields, plus `executionTarget` and `targetTaskId`. `nextRunAt` is the next attempt time, while `nextRunScheduledAt` preserves the original occurrence during retries. Cockpit also appends one JSON line per occurrence to `data/cockpit/logs/autorun-executions.jsonl` under the AGI Tools data directory. A queued occurrence receives a later delivery or failure record. Repeated retries with the same outcome are recorded once; the log rotates at 5 MB and keeps two archives.

For a new-task Autorun, Cockpit skips a scheduled run only while another launch is still starting. The lock covers the launch itself and never waits for the created task to finish, so the next occurrence creates a new task even while the previous one is still running or waiting for confirmation. A 24-hour expiry is the final safeguard against a launch that never settles. Existing-task delivery releases the lock the same way once the occurrence is queued or delivered; pending instructions are processed in order for each target task.

## Working directory and failures

For a new task, the Desktop form requires a directory unless the Autorun runs as the Master Agent. If the CLI omits the directory, Cockpit creates an `agi-cockpit` directory inside the operating-system temporary folder. Existing-task delivery uses the target's working directory and does not take a separate Autorun directory.

If the agent fails to start, the task remains in the task list with an **Error** state. A one-time Autorun still becomes disabled; an interval or cron Autorun remains enabled and calculates its next run. Open the created task details to inspect the cause.

If Cockpit confirms that the account is not a member or has an inactive membership when a run is due, a one-time Autorun does not start and becomes disabled. An interval or cron Autorun remains enabled and checks again at its next scheduled time. If the sign-in session needs renewal or a temporary network or API failure prevents membership verification, Cockpit does not start the run and checks again one minute later. It keeps a one-time Autorun enabled and persists the retry time, so authentication renewal or a temporary outage does not consume its only run.

Directory paths selected in Desktop or the PWA, or passed through `--directory`, preserve trailing spaces. Use the exact folder name; do not trim its path when scripting.

## Choose when to notify the parent Crew

For a **Terminal** Autorun created by a Crew or its child task that creates a new task on each run, Desktop and the PWA show **Notify parent Crew**. **Every run** is the default. Choose **Unless it ends normally** to omit the parent Crew's notice only when the command exits with code 0.

Nonzero or unknown exit codes, errors, usage limits, memory-guard stops, questions, and task completion still notify the Crew. Run records and task reports remain available; this setting does not complete or delete the task.

From the CLI, use `cockpit autorun update <id> --crew-notify failure --agent-type terminal`, or `--crew-notify always --agent-type terminal` to restore every-run notices. The option is also available on creation by an eligible Crew. It does not apply to schedules created by the owner, agents merely using Terminal UI, or existing-task and Crew targets. It is saved per Autorun, with no global default. See the [Autorun reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/autorun).

## Clean up finished Crew schedules

In a Crew's **Schedule** settings on Desktop or the PWA, expand **Finished (count)** to review completed one-time schedules, their run times, and failures. **Delete all** asks for confirmation and deletes only finished one-time schedules for that Crew. Upcoming, paused-before-running, recurring, queued, and still-running schedules are excluded. Cockpit rechecks the selected schedules before deleting them. Schedules that finish while the confirmation is open are kept. If you move a finished one-time schedule to a future date or time and leave it paused, **Delete all** keeps it.

Use `cockpit autorun delete --finished-once --target-crew <crew>` for the same scope from the CLI. Omitting `--target-crew` includes all targets and requires `--confirm`. Deletion removes schedule records; preserve any schedule information you need first.

## Create from the CLI

```bash
cockpit autorun create \
  --name "Weekday progress review" \
  --instruction "Review the unfinished work in this project and summarize it in priority order." \
  --directory /path/to/project \
  --agent-type codex \
  --account auto \
  --ui-mode visual \
  --model gpt-5.4 \
  --effort high \
  --service-tier fast \
  --approval-mode accept-edits \
  --browser-identity work \
  --type cron \
  --expression "0 9 * * 1-5"
```

```bash
cockpit autorun list
cockpit autorun get <id>
cockpit autorun run <id>
cockpit autorun toggle <id>
cockpit autorun update <id> --browser-identity default
```

For multiline instructions, shell-sensitive text, or text beginning with `--`, use a file or stdin on `create` and `update`:

```bash
cockpit autorun create --name "Daily review" --instruction-file review.md --directory /path/to/project --type cron --expression "0 9 * * *"
cat review.md | cockpit autorun update <id> --stdin
```

Give exactly one of `--instruction`, `--instruction-file`, or `--stdin`. Conflicting or repeated sources return `input_source_conflict`; `--stdin` without piped text returns `stdin_no_input`. One leading byte order mark is removed and NUL characters are dropped; Autorun trims leading and trailing instruction whitespace. Directory whitespace is preserved separately.

To send to an existing task, specify the execution target and task ID:

```bash
cockpit autorun create \
  --name "Continue review" \
  --instruction "Check progress and continue with the next step." \
  --execution-target existing-task \
  --target-task <task-id> \
  --type interval \
  --minutes 30
```

## Related pages

- [Task list](https://agi-labo.com/en/tools/cockpit/docs/tasks)
- [Task details](https://agi-labo.com/en/tools/cockpit/docs/task-details)
- [Ask](https://agi-labo.com/en/tools/cockpit/docs/ask)
