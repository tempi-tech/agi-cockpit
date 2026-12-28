<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# Task list

Understand projects, task grouping and movement, the task list, Overview, search, states, completion, and deletion.

> Verified with AGI Cockpit 5.7.3 on 2026-12-28. [View the official documentation](https://agi-labo.com/en/tools/cockpit/docs/tasks)

The task list is where you choose which piece of work to inspect next. Use [Task details](https://agi-labo.com/en/tools/cockpit/docs/task-details) for its conversation and follow-up input.

## Desktop columns and Overview

Desktop places the task list, the selected task's work area, and a contextual panel side by side. The task list can be resized or collapsed, and closing the panel gives the work area more room.

The task-list toggle stays in the same position in the Desktop header whether the list is open or collapsed. When collapsed, hover over that button to preview the list. Moving over the rest of the collapsed strip does not open it. The preview stays open while the pointer is inside the list and closes when the pointer leaves; click the toggle to keep the list open.

The top of the left panel stacks **Create new**, **Search**, **Ask**, and **Autorun tasks**. **Ask** shows how many Asks are unanswered, and **Autorun tasks** shows how many are enabled. Use the **Tasks** heading below them to sort, filter, or open the Overview. By default, Command/Ctrl+T also opens **Create new**.

| Area | Primary role |
| --- | --- |
| Task list | Shows active work and sorts it by priority, status, creation time, or update time |
| Work area | Shows the selected task's conversation, progress, confirmation requests, and composer |
| Contextual panel | Shows files, diffs, the browser, App Surface, terminals, and other supporting surfaces |

Overview searches across tasks, projects, and agents, including completed work. Select the **Running**, **Waiting**, **Completed**, or **Error** status badge at the top to move matching tasks ahead of the others while preserving their project sections. This prioritizes rather than filters: tasks in other states remain below them. Select the active badge again to restore the usual order.

The header's Back and Forward buttons remain available while Overview is open. Navigating to a task from that history closes Overview and opens the task. In the task list, filter by agent and pin a task or project. Switching the selected task does not stop the other agents; each continues independently.

The Desktop sidebar also shows pinned projects with no tasks. Empty projects are not added while search or a type or agent filter narrows the list.

Choose **Ask** in the task list to open pending Asks across all tasks. Hover over a task or Crew session row to inspect and answer its questions in place. See [Ask](https://agi-labo.com/en/tools/cockpit/docs/ask) for search, filters, and expanding or collapsing the list together.

The hover question card is on by default. In **Settings → Display**, turn off **Show question cards when hovering over the agent list** to hide it, or run `cockpit settings set appearance.showTaskListAskOnHover false`. This also applies to nested tasks and Crew session rows. Crew session-list previews, Ask marks, notifications, and the Ask screen remain available.

### Open and operate tasks on another PC

The **Device** filter in the Desktop task list shows only **This device** by default. Choose **All devices** or one device to inspect task summaries from another PC that uses the same Tailscale account and has Remote Access enabled. Cockpit must also be running on the other PC.

Remote rows show the task name, instruction preview, state, pending Ask, agent, working folder, and time, and follow the current search, sort order, and agent filter. Select a row to open that device's PWA task detail in the Desktop work area. Confirm the displayed device name before reading the conversation, sending a message, answering an Ask, or stopping or completing the task. The remote row itself has no action menu.

Tasks under each remote device are always grouped by that device's project, falling back to their folder when no project is supplied. Active Crew children appear under their Crew when searching or when **Show Crew child tasks** is on; completed tasks remain in the device's single **Completed** section. Collapsing a remote group is temporary. Older devices that cannot share Crews show an update notice; update Cockpit on that device to include them.

Remote lists also include Crews. Crew rows show their avatar and state; hover for chat-connection status and the number of running child tasks. An unanswered Ask in a child also marks its Crew. The **Type** filter applies to remote rows too, and child tasks shown beneath their parent offer **Show more** and **Collapse** when needed.

An open remote task follows navigation to another task on the same device and Desktop Back and Forward history. If synchronization drops briefly, Cockpit keeps the loaded view for a short reconnection period before replacing it with the offline state. Separate states and recovery actions identify an offline or missing device, a removed task, and an unresponsive destination. A device that rejects the connection because it runs an older version or has a different Tailscale owner is shown as unavailable.

Switch back to **This device** to close an open remote task, stop discovering and connecting to other PCs, and show only local tasks. This feature requires an AGI Lab membership and Tailscale. See [Security and data](https://agi-labo.com/en/tools/cockpit/docs/security-and-data#protect-remote-access) for the difference between the list and task-control connections, and [Remote access](https://agi-labo.com/en/tools/cockpit/docs/remote-access) for setup.

## Filter tasks and Crews

On Desktop or in the PWA task list, open **Filter** and choose **Type → All**, **Crews**, **Tasks**, or **Fleet**. Under **Agent**, select several agents together; a row matches any selected agent. Combine the type and agent choices with search. **Clear** resets the agent selection; **Clear filters** resets the type and agent filters.

The list hides a Crew's child tasks by default. Turn on **Filter → Show Crew child tasks** to list them under their Crew. The option is available when Type is **All** or **Crews**. It shows the child tasks the Crew handed off directly, not the tasks beneath them. On Desktop it also applies to active child tasks in the lists of other devices. You can also turn it on with `cockpit settings set taskList.showCrewChildTasks true`. **Clear filters** leaves this choice unchanged.

The PWA saves the type and agent filters and **Show Crew child tasks** in that browser separately for each connected host and restores them after returning from task details or reloading. These choices do not sync to other devices.

With Type set to **All**, Crews appear inside their project when one is assigned. Even with **Show Crew child tasks** off, you can pin a child task on this device to keep it visible, or search to find matching children. Active remote Crew children appear while searching. With **Crews**, only Crew rows appear, including on remote devices. When **Show Crew child tasks** is on, the child tasks each Crew handed off directly also appear under it. Fleets the Crews started stay hidden either way. **Tasks** shows tasks that belong to neither a Crew nor a Fleet, and **Fleet** shows only Fleet runs, including those a Crew started. With **Fleet**, or with **Crews** while **Show Crew child tasks** is off, child tasks stay hidden even beneath pinned rows. Older remote hosts that do not identify Fleet tasks show them under **Tasks** instead. Select the Crew to open its conversation and settings. Crew actions use its own menu, rather than the ordinary task completion and deletion workflow. See [Crews (beta)](https://agi-labo.com/en/tools/cockpit/docs#crews-beta).

To inspect a Crew’s active child tasks, open its **Child tasks** tab in the right side panel. Selecting a child shows its details there. Crew settings remain available in their own tab; opening a Crew still selects its settings by default.

### Turn a task into a Crew

Choose **Turn into a Crew** from a task’s menu, or use `cockpit crew create --from-task <task-id>`. This preserves the conversation and agent session, agent settings, folder, and project. Child tasks move to the Crew, Autoruns targeting the task are redirected to it, and the task leaves its parent if it had one. Cockpit asks the Crew to propose instructions from that history before saving them.

To create a new Crew instead, see [Create your first Crew](https://agi-labo.com/en/tools/cockpit/docs/crew-first).

Conversion is available to supported Native UI agent tasks and Cockpit Agent tasks after work, tool approvals, questions, and pending agent switches have ended. Terminal, Master Agent, Fleet nodes, Creative Studio, and tasks already owned by a Crew are ineligible. Conversion cannot be undone; removing the Crew removes the converted task too. See the [Crew reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/crew) for exact eligibility and session handling.

## Search, sort, and use menus

On Desktop, select **Search** in the left panel or press Command/Ctrl+K to open the search palette. To filter the left panel's list by text, open the **Overview** and type in its search field. Closing the Overview clears the text filter.

With an empty query, the palette shows up to five **Recent searches** at the top; while typing, only history entries that start with the query remain. A query is saved when you press Enter or open a task or destination from the search results, and a repeated query moves to the front as a single entry. Select an entry, or press the up arrow and Enter, to search for it again; the palette stays open. **Remove from history** deletes that entry. History is stored in this Desktop app, including searches saved from the earlier search field, and is not synchronized with the PWA or other devices.

For tasks on this device, task-list search partially matches displayed task and project names. A task ID becomes searchable after at least four characters. It does not inspect a local task's instruction, working directory, or internal metadata. When another device is visible, search also partially matches the task name, instruction preview, and working folder received from that device, but not its remote task ID.

On Desktop and the PWA, a task or Crew menu offers **Pin to top** and **Pin to top of project**. The first places it in the top **Pinned** section; the second keeps it at the start of its project, folder, or **No project** group. An existing pin can be moved with **Move to top of project** or **Move to top**, or removed with **Unpin**. Earlier pins stay in the top section. Placement syncs between Desktop and the PWA. A pinned child under a pinned parent stays beneath that parent, while retaining its own placement for when it appears independently.

The **Pinned** heading on Desktop and the PWA counts unfinished pins in the top section; project pins are counted in their own groups. When search or the agent filter narrows the list, it shows **visible / total**; without filtering, it shows the total. The total remains visible when the group is collapsed or no pinned task matches the filter.

In the PWA, select a project heading to collapse or expand that project's tasks. A collapsed heading keeps the task count and running or unread indicators visible. The choice is stored in that browser for each project and survives a reload, but it does not sync to other devices. Search can hide groups that do not match without changing their saved collapsed state. A new or reintroduced project starts expanded; completed-only sections and the Pinned group keep their existing behavior.

In Desktop and PWA task lists, a yellow **?** marker labelled **Waiting for an Ask answer** appears while that task has an unanswered Ask. It follows the actual open Ask rather than inferring from `waitingReason: question`, so it clears after the Ask is answered or closed. Selecting the row opens the task; answer the Ask directly in its chat or from **Inbox**. A session-unrecoverable warning or usage-limit warning takes display priority over the Ask marker because it identifies a separate recovery blocker.

When a task or Crew is working and has an unanswered Ask, its row shows the spinner and the waiting marker together.

The search palette covers all projects. In addition to task names, first instruction lines, and project names, it searches app destinations such as **New task**, **Settings**, **Agent settings**, **Ask notifications**, **Hooks**, **Display**, **Remote access**, **Autorun tasks**, **History**, **Fleet list**, **Official documentation**, and **Updates**. Results include completed tasks. Use the arrow keys to select, Enter to open, and Escape to close. With an empty query, the palette shows tasks in the same order as the left panel, followed by primary destinations. The default key can be changed in Shortcut settings.

The palette also searches individual settings by their labels, descriptions, option names, CLI setting keys, and settings screen names such as **Shortcuts** and **Crews**. Crew defaults are included in the results. Select a setting to open its settings screen and reveal the matching row. If it is hidden by a condition such as the operating system, sign-in state, or selected model, Cockpit explains that condition. Settings results appear under **All** when you enter a query. Select **Settings** to show only settings; this filter also lists settings when the query is empty.

When you type a query, the palette also finds the projects and folders in the left panel's list by name. Up to five matches appear at the top under **Projects**. Select one to move the left panel's list to that project's heading; a collapsed list or heading opens. Project results appear only under **All** and follow the list's type, agent, and device filters.

The palette also searches Crews. Choose **All**, **Unread**, **Crews**, **Tasks**, or **Settings** to narrow its results. Only **All** includes app destinations. **Unread**, **Crews**, and **Tasks** show matching task or Crew entries; **Settings** shows individual settings. Closing and reopening the palette resets the filter to **All**.

The **…** menu on Desktop task rows and child-task entries, and on PWA task rows, supports rename, pin or unpin, move to another project, complete, copy task ID, and delete. A long press on a PWA task row opens the same menu. Moving a task also moves its child tasks. Master Agent and Creative Studio tasks cannot be moved into projects. A child can also be detached from its parent. Confirm a name with Enter or **Save**, and cancel with Escape or **Cancel**. An empty name is not saved, and the limit is 50 characters. While the PWA list refreshes, an open dialog keeps its draft.

The project-heading menu can complete that project's unfinished tasks or delete all of its tasks in one operation. Bulk completion includes running tasks and Fleet tasks awaiting confirmation; the native confirmation lists these counts before you proceed. Bulk deletion removes every task in the project, including running tasks, not only completed ones. The confirmation names how many running tasks will be stopped and how many associated Fleet runs will be stopped if they are active. This cannot be undone.

Automatic sorting does not move rows while the pointer is over the list or while a menu, rename, or deletion confirmation is active. The current order is applied after the interaction ends.

Groups with many tasks initially show a limited count. **Show more** reveals additional entries in steps; after the first expansion, **Collapse** returns to the initial count on both Desktop and PWA.

In the Desktop sidebar, after you select a parent task that has children, selecting that same parent again reveals all of its children; selecting it once more returns to the initial count. When another task is open, the first selection only navigates to the parent.

### Continue a search in the PWA

PWA task search saves the current query in the device's browser separately for each connected host. Returning from task details or reopening the screen restores the query and its filtering.

Select the search field to open **Recent searches**, with up to five entries you can reuse. While typing, history is filtered by prefix. Confirming with Enter or the keyboard's search key, or opening a task from the results, adds that query to history.

**Clear search** removes only the current query. Use **Remove from history** for one entry or **Clear history** for all entries; neither changes the current query. Storage is local to that browser and does not sync to other devices. If browser storage is unavailable, search still works within the screen, but cannot be restored after reopening.

## Continue recent Claude Code and Codex sessions

When the task board is empty, select **Continue where you left off** to scan up to 200 Claude Code and Codex sessions from the last 30 days. Sessions are grouped by workspace and sorted by recent activity. Select sessions individually or by workspace, then import them together. Imported tasks resume in Terminal UI; the original session files are not changed and importing does not start an agent.

## Create and manage projects

A project has a name and one or more folders. The first folder is primary: new tasks start there unless you select another folder in the project. A folder can belong to more than one project, and projects can share a name. Create and edit projects from **Settings → Projects**, **Project details** in a project menu or New task picker, **Manage projects** in the PWA, or `cockpit project`.

The same project **…** menu is available in task-list headings, **Settings → Projects**, and the PWA project list. Pin projects there, including projects without tasks, or use `cockpit project pin <id|name>` and `cockpit project unpin <id|name>`. Settings and the PWA project list place pinned projects first, sorting each group by name. Pinned Crews also appear before unpinned Crews in Crew lists. Pins are shared between Desktop and the PWA.

Project details can rename the project, add or remove folders, reorder them, and change the primary folder. Changes save immediately. A running agent receives the current folder set when its next session starts; reconnect a supported Native UI task when it must pick up the change now. Deleting a project removes only the grouping: its folders remain and its tasks move to **No project**.

Projects group their tasks in Desktop, Overview, and the PWA. Tasks created in Cockpit-managed temporary or persistent folders remain grouped by folder until a project is explicitly selected or a persistent folder group is converted with **Make it a project**. Master Agent and Creative Studio tasks keep their own groups and do not belong to projects.

Desktop's sidebar and overview board, and the PWA project list, show a project-specific icon when one is available. Cockpit detects local project icons such as favicons; otherwise it uses the default folder appearance.

Use `cockpit project icon get --project <id|name>` to inspect the effective icon, `cockpit project icon set <image-path> --project <id|name>` to choose a local image, and `cockpit project icon reset --project <id|name>` to return to automatic detection. Icon changes also synchronize to connected PWA clients. No image is downloaded from the network. See [project reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/project) for folder rules, formats, and size limits.

## Task entry points and workspaces

A regular new task starts with **No project**, using a new persistent folder under `~/.agi-tools/workspaces`. You can select a project folder or a Git Worktree; an explicitly supplied project or folder is still used. The Desktop and PWA workspace menu no longer offers a new temporary folder or the master folder. Existing temporary tasks and temporary workspaces created through the CLI or Smart Routing retain their behavior: a temporary folder is deleted on completion after no unfinished task still uses it. Existing master tasks and those created through the CLI or Autorun remain available. A Worktree task remains assigned to the project of its source folder, and only that source folder is replaced by the Worktree.

If the PWA cannot create a new work folder, it shows the reason: the save location is not a folder, Cockpit lacks write permission, the host is out of disk space, or an unspecified creation failure. Correct the problem on the computer running Cockpit, then retry in the same creation form. Retrying the same request reuses a folder or task already created for it.

Quick Task opens a compact creation window from a global shortcut without leaving the current app. After creation, supervise it through the regular task list and task details.

On Linux Wayland, the global Quick Task shortcut is unassigned by default to avoid requesting shortcut permission on every launch. Set a key explicitly in **Settings → Shortcuts** or with `cockpit settings set shortcuts.quickTask Control+Shift+T` if you want to use it. An existing saved key is retained; the desktop environment may request permission when it is registered.

A Git worktree isolates changes in another checkout, but the same branch cannot be checked out in multiple worktrees. Completing from Desktop preserves the worktree. `cockpit task complete <id>` deletes it by default and preserves it only with `--keep-worktree`.

From v4.127.0, removal is limited to folders verified as linked worktrees registered with Git. The main repository and unregistered folders are not removed. If Git removal fails and Cockpit cannot verify that a fallback deletion is safe, it leaves the folder and reports an error. Save needed changes before completion, and use `--keep-worktree` to retain the folder.

From v4.128.0, Cockpit also retains a worktree when another worktree from the same repository is nested inside it or its identity differs from the one recorded at creation, including one recreated at the same path. Older tasks without recorded identity check only for nested worktrees. Task completion or deletion still proceeds, and the main-process log records why cleanup was skipped. Review the retained folder before cleaning it up manually.

## Read task states

| State | Meaning | What to check next |
| --- | --- | --- |
| Running (`running`) | An agent or command is processing | Read progress and interrupt only when needed |
| Awaiting confirmation (`waiting_confirmation`) | A response ended, a question is open, or permission is needed | Read the waiting reason and answer or decide |
| Completed (`completed`) | A person marked the whole task complete | Confirm required output was saved |
| Error (`error`) | Startup or execution could not begin | Read the reason in task details |

Awaiting confirmation distinguishes `turn_complete`, `permission`, `question`, `terminal_prompt`, `runtime_error`, `usage_limit`, `idle_timeout`, and `unknown`. `turn_complete` means one response ended; it does not mean the whole task is complete.

Desktop and PWA task and child-task lists use compact rows with names and status indicators. Open a task to inspect its waiting or stop reason; the Desktop child-task detail also shows a stop-reason label. A session ID alone does not prove that a turn ended. Resolving the last approval request clears approval waiting; other pending requests remain. An unanswered Ask is tracked separately from approval waiting.

`needsResume` is not another state. It means an unfinished task lost its runtime process and must reconnect to a saved session.

## Resume a task stopped by the memory guard

From v4.131.0, macOS offers Off, Notify only, and Notify and stop under Settings → Harnesses → Common → Memory guard. The default is Notify and stop. It stops one runaway at a time only when memory pressure persists, Cockpit accounts for most of the growth, and exact measurements confirm sustained growth. It does not run on Linux or Windows.

When a test runner or dev server started by a task is responsible, the guard stops that process and its eligible children while the task keeps running. It stops the task when the agent itself is responsible, or another stop is needed for the same task within 30 minutes after a successful stop. It requests termination, then forcibly ends remaining targets after five seconds, interrupting their work. It never stops Terminal tasks, excluded tasks, Cockpit itself, the in-app browser, or shared servers. Use Exclude from memory guard in a task's menu for work intended to use substantial memory.

A stopped task keeps its conversation and session and never resumes automatically. Autoruns, Fleet prompts, and queued messages wait for resumption. Check that the same work will not exhaust memory again, then select Resume in the stop notice. Sending a message also resumes a Native UI or Cockpit Agent task. An agent or Hook must obtain user confirmation before passing `--confirm-memory-guard` to resume it. Resumption is refused until stopping has finished.

Use `cockpit doctor --memory` to inspect memory use and stop records. See the [task reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/task) and [settings reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/settings) for detailed conditions and CLI operations.

## Distinguish Fleet Runs

A titled Fleet Run shows its title in the task-list Fleet group and Fleet details. Each node task is named **Run title / node name**, so the Run title is searchable like an ordinary task name.

The Fleet group's running indicator and status sort follow the state of the Run as a whole. Even when no agent task is temporarily running, a Run evaluating a command or human gate remains shown as running in Desktop and the PWA.

**Delete Run** removes saved Run history but leaves related tasks. **Delete Run and all tasks** also removes every related task shown in the confirmation. The latter cannot be undone, so preserve required output first.

When the Run and all its tasks are completed, its Fleet group moves to **Completed** in Desktop and PWA task lists. A completed Run stays in the ordinary list while any of its tasks remains open. This change of placement preserves Run and task history.

## Complete and delete

Complete moves a task from active work to completed work. Delete removes the task record from Cockpit. They are separate operations.

On this device, expand **Completed** in the Desktop task list, Overview, or PWA to see tasks grouped under project headings. Cockpit-managed folders, Master, and **No project** use the same grouping as active tasks. Each project group starts collapsed. Select its heading to expand it; Cockpit remembers which completed groups you expand. Each heading can be collapsed independently and shows its count. Search and filters still apply. With the default order, groups with the most recently completed tasks appear first; selecting another sort order also changes the headings' order. The outer **Completed** section keeps its total count and existing bulk actions. Remote-device lists keep one flat **Completed** section per device.

When someone else completes a task, its conversation and completion notification identify who completed it. The CLI exposes this as `completedBy` in `cockpit task get`. To continue a completed task, send a message in its conversation or use `cockpit task send`; `resume` refuses completed tasks with `task_completed`.

When saved tasks exist, AGI Cockpit does not overwrite them with an empty list unless you explicitly delete the final task. If `state.json` cannot be read at startup, Cockpit stops before writing and shows recovery steps using the data folder and adjacent `backups` directory.

## Inspect the list and state from the CLI

```bash
cockpit task list
cockpit task get <id>
cockpit task pin <id> --where project
cockpit task complete <id> --keep-worktree
```

`task pin <id>` defaults to the top Pinned section; `--where project` pins within the current group. `task unpin <id>` removes either pin. `task get` reports `isPinned` and `pinPlacement` (`top`, `project`, or `null`). See the [task reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/task) for Crew IDs and list behavior.

`task get` returns `status`, `waitingReason`, `readyForNextPrompt`, and `needsResume`, together with the latest conversation and terminal output.

## Bulk-delete completed tasks safely

From Desktop's completed list or Overview, or the PWA's completed group, confirm **Delete all completed tasks** once to remove the selected completed task records. Deletion cannot be undone. Cockpit saves the removal before cleaning related files in the background and shows progress and a final result. If saving fails, tasks remain. File-cleanup failures identify affected tasks and offer **Delete again** for that cleanup; check the result before retrying after a lost connection. A saved cleanup resumes after restart.

Bulk deletion preserves Git worktree folders, their Git registrations, and their uncommitted and untracked files, including when using the PWA while the desktop window is closed. The confirmation and result show how many worktrees are kept. Task records, conversation history, and other task files are still removed. PWA bulk deletion also removes eligible temporary workspaces; Desktop bulk deletion leaves temporary workspaces in place. This is different from single-task CLI `cockpit task remove <id>`, which removes its worktree under the normal cleanup safety checks.

Kept worktrees are not removed automatically later. Before manual cleanup on the PC that owns them, inspect `git worktree list`, the folder contents, and `git status --short` in each folder. Check `cockpit task list --all --directory <worktree-path>` and follow every `page.nextCursor` while `page.hasMore` is true to find other tasks using it. Remove only worktrees you have explicitly chosen after saving needed work; do not infer that a folder is unused from one page of results.

## Related pages

- [Task details](https://agi-labo.com/en/tools/cockpit/docs/task-details)
- [Results and tools](https://agi-labo.com/en/tools/cockpit/docs/results-and-tools)
- [Fleet](https://agi-labo.com/en/tools/cockpit/docs/fleet)
- [cockpit browser](https://agi-labo.com/en/tools/cockpit/docs/browser)
- [Security and data](https://agi-labo.com/en/tools/cockpit/docs/security-and-data)

Long-press a Fleet group in the PWA to access its run actions, including removal; review whether the chosen action removes only the run history or its tasks as well. Completed-task bulk deletion follows the separate rules above.
