<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# Agents and models

Compare ten agents, native and terminal UI, models, reasoning levels, accounts, approvals, resume behavior, and usage reporting.

> Verified with AGI Cockpit 5.7.8 on 2027-01-02. [View the official documentation](https://agi-labo.com/en/tools/cockpit/docs/agents-and-models)

AGI Cockpit lets you choose from ten agents on the same task creation surface. Their support for UI modes, models, reasoning levels, accounts, approvals, and resume behavior is not identical. Only settings displayed for the selected agent and execution mode are currently available.

## Choose an agent

| Agent | Choose it when you need |
| --- | --- |
| Claude Code | Claude native conversation, terminal mode, system prompts, and external session import |
| Codex | Codex native conversation, terminal mode, service tier, Goals, and external session import |
| Antigravity | Antigravity models and multiple profiles |
| Cursor | Cursor native conversation and terminal mode with dynamically retrieved models |
| Qoder | Qoder native conversation and terminal mode, system prompts, and turn-limited Goals |
| Grok Build | Grok Build native conversation and terminal mode with resume of active workflows |
| Muse Code | Meta's Muse Code native conversation and terminal mode on macOS and Linux, with models and reasoning levels retrieved from Muse Code |
| GitHub Copilot | GitHub Copilot CLI native conversation on Desktop for macOS |
| Terminal | An arbitrary shell command in a terminal |
| Cockpit | Supported OpenRouter, OpenCode Go, OpenCode Zen, and LM Studio models in Cockpit's native UI |

Agent types that depend on an external CLI appear on the creation screen only when Cockpit can detect that CLI. Cockpit and Terminal do not require external agent CLI detection. GitHub Copilot appears only in **New task** on Desktop for macOS; when it is not installed, it still appears with installation guidance, but you cannot send.

## Choose the default harness

Open **Settings → Harnesses → Common** and choose **Default harness** from the dropdown. This is the agent initially selected when creating a new task; it does not change an existing task's agent. Shared agent settings are grouped under Common, while provider-specific model and account settings remain under each agent.

## Limit the harnesses in use

Open **Settings → Harnesses → Common → Harnesses in use** to turn each of the ten agents on or off. A turned-off agent is removed from new-chat choices on Desktop, Quick Task, and Remote Access, as well as Smart Routing, chat branching, and the agent-switch menu of an open chat. Cockpit does not start that agent's CLI for model discovery or refresh its saved model list in the background.

Chats that already use the agent continue to run and show it as their current agent. At least one installed agent must stay on. If you turn off the default agent, the first installed agent that is still on becomes the new default.

The same setting is available from the CLI as `agents.enabled.<agent>`. It controls creation choices and model discovery; it does not revoke permission to run that agent. An explicit `cockpit task create --agent-type <agent>` can still start a turned-off agent. GitHub Copilot cannot be created from the CLI, even when it is on.

```bash
cockpit settings set agents.enabled.qoder false
cockpit settings get agents.enabled.qoder
cockpit settings reset agents.enabled.qoder
```

## Choose with Smart routing

Smart routing is for AGI Lab members. If you select it from Desktop **New task** or Quick Task while signed out, Cockpit explains the feature and offers **View membership plans** and **Sign in with a member account**. After signing in as a member and enabling it, Cockpit chooses a valid combination from the instruction, configured agents, discovered models and reasoning levels, recent and active project workspaces, the Master workspace, and temporary or persistent workspaces. External agents use Native UI; Antigravity stays on the fixed default account while other supported agents use Auto. Supported candidates are Claude Code, Codex, Antigravity, Cursor, Qoder, Grok Build, Muse Code, and Cockpit. Terminal, GitHub Copilot, and Creative Studio are not routed automatically.

Use **Routing policy** for free-form preferences, such as prioritizing Codex for implementation and Claude for research or writing. The policy and on/off state are stored in Cockpit's local data area for each signed-in AGI account, and the new-task screen and local CLI use the same values. They do not sync to another device. Manually selecting a workspace fixes only the workspace. Turn off Smart routing when you want to choose the agent or model directly.

The CLI can read and write `smartRouting.enabled` and `smartRouting.policy`. Pass a multiline policy through `--stdin` or `--file`; the limit is 8,000 characters. While signed out, reads return the defaults and writes or resets return `sign_in_required`. `smartRouting.enabled` controls only the switch on the new-task screen. `cockpit task create|run --smart-routing` routes with the registered policy regardless of that switch.

```bash
cockpit settings list --section smartRouting
cat routing-policy.md | cockpit settings set smartRouting.policy --stdin
cockpit settings set smartRouting.enabled true
cockpit task run --instruction-file instruction.md --smart-routing
```

Candidates are limited to current CLI detection, model discovery, and configured Cockpit Agent providers. If a requested candidate is unavailable, check the provider and API key or revise the policy. Smart routing does not silently substitute an unconfigured agent or model.

Smart routing considers at most 255 workspaces. It reserves space for the Master, temporary, and persistent workspaces, then includes project workspaces in candidate order in the remaining slots. If your project is outside that set, select its workspace manually.

If the service cannot accept a request (`invalid_routing_request` in the CLI), update Cockpit or contact support. If you reach the per-minute limit, wait a minute and retry. For connection or service failures, retry or turn off Smart routing and choose manually.

## Native UI and terminal UI

Native UI lets Cockpit display conversation, tool execution, usage, model, and approval state as structured data. Terminal UI operates the selected CLI directly in a PTY. Their internal and CLI values are `visual` and `terminal`.

Claude Code, Codex, Antigravity, Cursor, Qoder, Grok Build, and Muse Code support both modes. Terminal supports terminal mode only, and Cockpit and GitHub Copilot support native UI only. Changing defaults does not migrate the mode of an existing task.

A Claude Code or Codex task in the terminal can switch to the native UI and keep the same conversation. The switch goes one way, from the terminal to the native UI; the task cannot go back to the terminal. To work in the terminal, create a new task. Antigravity, Cursor, Qoder, Grok Build, and Muse Code cannot switch, because their terminal and native UI cannot be confirmed to continue the same conversation. See [Task details](https://agi-labo.com/en/tools/cockpit/docs/task-details#switch-a-terminal-task-to-the-native-ui) for where to switch, the conditions, and how the approval mode is set.

On Windows, the Antigravity and Grok Build launch-command fields under **Agents** accept a full executable path that contains spaces. Cockpit accepts the path quoted, prefixed with PowerShell's `&`, or unquoted when that executable exists. Working and additional project folders passed to Antigravity also remain one argument each when their paths contain spaces. Launch behavior on macOS and Linux is unchanged.

Antigravity Native UI supports task execution with the default account and command approval before execution in Supervised mode. Real-service verification for v4.138.0 covered two turns in the same conversation and allowing one command only after approval, on macOS with the default account. Additional-account sign-in, Windows/Linux execution, denial, steering remain unverified. The capabilities described below do not extend that verification scope.

Antigravity Native UI uses official `agy acp` through the shared ACP runtime. It explicitly applies approval modes at start and resume; running-turn steer sends a native prompt without canceling or restarting the turn.

After you interrupt an Antigravity Native UI turn, a delayed result from that interrupted turn does not complete or change the next turn.

## Use GitHub Copilot

GitHub Copilot runs GitHub Copilot CLI in the native UI on Desktop for macOS. It is not available on Windows or Linux. New GitHub Copilot tasks can be created only from **New task** on Desktop for macOS. The PWA, `cockpit task create`, `cockpit task run`, Autoruns, Crews, and Smart routing cannot create them; the CLI answers `agent_type_unsupported`. You can still open and continue an existing GitHub Copilot task in the PWA.

Install the CLI with `npm install -g @github/copilot`, and sign in by running `copilot login` in a terminal. Cockpit starts the CLI with automatic updates turned off and does not include it in **Agent CLIs** under **Settings → Updates**.

On macOS, **Settings → Harnesses → GitHub Copilot** shows whether the CLI is found, its version, the signed-in GitHub account, and the default approval mode. You can change the default approval mode; the default model is fixed to **Auto**. The CLI reads and writes these as `agents.approvalMode.copilot` and `agents.model.copilot`, and the latter accepts only `auto`. The page does not appear on Windows or Linux, where changing these keys from the CLI returns `platform_unsupported`.

When you choose a working folder in **New task**, Cockpit checks which GitHub account GitHub Copilot actually uses in that folder, shows it, and saves it with the task. If the account cannot be confirmed, is signed out, or the CLI is not installed, you cannot send; follow the guidance and choose **Check again**. Cockpit also checks the account before a session starts and before every message. If it differs from the task's account, Cockpit sends nothing, stops the session, and keeps your message. The task screen shows both accounts; choose **Continue with (account name)** to continue with the new one. GitHub Copilot has no named profiles and no Auto account switching.

At first the model list shows only **Auto**; after a session starts, you can choose the models GitHub Copilot offers. Reasoning levels, service tiers, custom system prompts, Goals, chat branching, agent switching, and external session import are not supported. The Cockpit skill and HTML Mode are not installed into GitHub Copilot. Image attachments are passed natively.

Approval modes are **Supervised**, **Auto-accept edits**, and **Full access**; `auto` (Auto review) is not available. Cockpit always runs GitHub Copilot in Agent mode and keeps its allow-all setting off. Each approval is granted once only; a request that could only be allowed permanently ("Always allow") is declined with a visible reason. A message sent with `cockpit task send` during a turn waits in the task's Queue and arrives in order after the current turn ends. A saved session resumes without replaying its history.

Usage shows only what GitHub Copilot reports while it answers. The composer and the Usage panel show **Plan AI credits** and the AI credits of the last send for each GitHub account. These values are kept in memory only, so after Cockpit restarts they appear again only when GitHub Copilot next answers. A value that was not reported is shown as unknown, never as zero.

## Use folders across a project

Every task starts in one working folder. When the task belongs to a project with more folders, Cockpit passes the current folder list to the agent each time its session starts or resumes. Direct multi-folder access depends on the agent and UI mode: supported Native UI and terminal UI combinations receive access arguments or runtime permissions, while some combinations receive only a note containing the paths. Terminal tasks do not receive project-folder access. Codex terminal UI in full-access mode is not given the other paths.

Muse Code Native UI receives current additional workspace roots on every turn, so folder changes apply from the next message; its terminal UI receives no extra folders. For other agents, adding or removing a project folder does not silently change a session that is already running. Check the task header for the folder set that session received, then reconnect or resume when the new set must apply. See the [project CLI reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/project#folders-a-task-can-use) for the current agent-by-agent behavior.

## Models and reasoning settings

Codex Native UI includes **GPT-6.3 Astra** (`gpt-6.3-astra`) among its built-in candidates, with `low` as its built-in default reasoning level. **Persistent** (`persistent`) is offered only when the selected model advertises support; it is not offered for unknown capabilities. A supported saved level is retained, otherwise Cockpit uses the model's supported default. Persistent continues extended reasoning and autonomous execution. Model availability still depends on the selected account and installed Codex.

Models, reasoning levels, service tiers, and system prompts are displayed within the support reported by the capability registry and runtime discovery. The model picker groups candidates under agent tabs and opens on the agent currently used by the task. In task details, choosing a model under another supported agent schedules an agent switch for the next message. Even before a Native UI conversation has any messages, the picker shows candidates for that task's agent. If runtime candidates arrive later, Cockpit does not revert a valid model selected in the meantime to the default. Validation depends on the agent; Muse Code also accepts unlisted model IDs as described below.

Antigravity model discovery uses the selected fixed account and configured command. Model IDs and thinking levels come from ACP configuration, including model-specific levels when available. A separate effort is rejected only when that model explicitly advertises none. Unknown metadata is validated by the runtime instead of being guessed. Changing the command or executable refreshes the catalog.

Antigravity Native UI keeps the reasoning level selected for that task after a turn completes and after switching tasks. For example, the next follow-up after a `high` turn remains `high` even when the refreshed candidate list defaults to `low`. Cockpit moves to the current supported default only when the refreshed candidates no longer offer the saved level.

Claude Native UI supplements runtime discovery with built-in candidates that the runtime did not return. The built-in candidates include **Claude Fable 5.1**, with `low`, `medium`, `high`, `xhigh`, `max`, and `ultracode` reasoning levels and `high` as its default. In the picker, **Default** follows later changes to Claude's default, while a named model row fixes the choice to that model. In a task that uses Default, the label becomes **Default (model name)** once Claude Code reports the model it actually used. Until then, and in a new task, it shows only **Default**. Adding a candidate does not change the selected model of an existing task.

In Claude Native UI, **Default** keeps the model Claude Code selected from its settings at startup for follow-up messages. Switching back to **Default** restores that initial model.

Claude's **Ultracode** reasoning level runs Claude Code's ultracode mode: `xhigh` reasoning plus multi-agent workflows on every substantial task, which uses much more of your allowance. The picker offers it on models that support `xhigh` when the installed Claude Code reports ultracode as available, and hides it when dynamic workflows are turned off in Claude Code. Like other Claude reasoning changes, switching an existing task to Ultracode takes effect when its session next starts. To use multi-agent workflows for a single turn instead, include the word `ultracode` in a message you type in Cockpit, as in Claude Code.

For Codex Native UI, **Codex default** leaves the model choice to Codex instead of fixing a Cockpit model ID. It is available in agent settings, new tasks, and Autoruns. When no model is specified, Cockpit uses the default Codex reports for that account. An explicitly chosen model remains fixed. For Autoruns, `--model default` clears the saved model; supported reasoning levels and speed tiers are checked against the default Codex reports.

Codex model choices, whether built in or discovered at runtime, put newer GPT generations and versions first, then place the standard model before purpose-specific variants of the same version. This makes capability and intended use easier to compare from the top of the list instead of treating model ids alphabetically. Sorting alone never changes the currently selected valid model.

Codex Native UI uses the model catalog discovered from the selected account across the default settings under **Agents**, new tasks, Autoruns, and running tasks. A new task can start with its current valid selection without waiting for discovery to finish. Cockpit shows the last successful list for that account immediately across app restarts and refreshes it in the background. A failed or empty refresh keeps the previous list. Changing a pinned account discards only that profile's previous list before loading the new account, and a late result from the previous account cannot overwrite it. Token expiration or a cancelled sign-in does not by itself discard the list for the same profile. Before that account has any authoritative list, a screen may show built-in candidates or a fetched default-account list as an unconfirmed fallback. It does not treat that fallback as the selected account's result or promise that the account can run it. Newly available models become selectable after the background update, with the reasoning levels and `fast` support advertised by discovery.

For an existing Codex task, if discovery fails or reaches its 20-second deadline, Cockpit also adds the model saved with that task to the fallback candidates and preserves the saved reasoning level and service tier. The picker marks availability as unconfirmed, so these candidates are not a promise that the account can run them. **Reload models** retries with that task's account. A result that arrives after the deadline still replaces the unconfirmed candidates with the discovered catalog and capabilities.

Codex supports `standard`, `fast`, and `ultrafast` service tiers. The picker shows `fast` or **Ultrafast** only when the selected model's discovered capabilities advertise that tier; unsupported explicit values are rejected. Cockpit never takes the default speed from `service_tier` in Codex's `config.toml`, including `service_tier = "priority"` and `service_tier = "fast"`, so Codex tasks, Crews, and Autoruns run at standard speed until you choose Fast in Cockpit; the terminal UI keeps Codex's own setting. System prompts are available in native UI for Claude, Codex, Qoder, and Cockpit. `append` preserves Cockpit's standard instructions. `replace` replaces them, leaving Cockpit CLI knowledge available only through an installed skill.

Cockpit Agent model IDs use `openrouter/<id>` for OpenRouter, `opencode-go/<id>` for OpenCode Go, `opencode/<id>` for OpenCode Zen, and `lmstudio/<id>` for LM Studio. OpenCode Go and OpenCode Zen are separate providers, and their **OpenCode Go API Key** and **OpenCode Zen API Key** settings are not interchangeable. Models and tasks for a provider remain unavailable until its key is configured.

The bundled OpenCode runtime supports free models included in OpenCode Zen's live model catalog. Free models still require an OpenCode Zen API key, and the models, terms, and allowances shown depend on Zen's current offering.

In Cockpit Agent settings, **Reload models** appears beside the default model when an LM Studio model is selected and beside the LM Studio URL even when another provider is selected. Settings uses the currently edited URL, including an unsaved value. The CLI command `cockpit settings refresh-models lmstudio` retrieves a fresh list from the saved URL. This operation only lists models: it does not start, stop, or reload a model, and it does not interrupt a running task. Cockpit keeps the current selection instead of silently replacing it. If a successful response no longer includes that model, Settings warns and blocks Save; a connection failure keeps the selection and shows retry guidance.

Cockpit owns the local OpenCode servers that it starts for OpenCode Go or OpenCode Zen. Normal task cleanup stops task-scoped resources, and quitting Cockpit also stops any owned servers that remain. An OpenCode server started independently outside Cockpit is not part of this shutdown.

From the CLI, choose the Cockpit Agent provider with `cockpit settings set agents.provider.cockpit <provider>`, using `openrouter`, `opencode-go`, `opencode`, or `lmstudio`. Save an API key to encrypted storage with `cockpit settings set agents.credential.<name> --stdin` or `--key-file`, and remove it with `settings reset agents.credential.<name>`. A provider that requires a key cannot be selected until its corresponding credential is present.

Cockpit Agent applies each model's capabilities from the connected provider to new tasks in Desktop and the PWA, the task creation API, and Autoruns. When a valid model is already resolved, a new task can start while its catalog is still loading. Only a first use with no resolved selection waits for usable candidates; if discovery does not settle, known candidates become usable after five seconds. Reasoning uses the model's advertised list first and keeps a saved value while it remains valid. Otherwise Cockpit chooses `medium`, then the first supported value, and leaves reasoning unset for a model that does not support it. The built-in model-id rules are used only when live capability metadata is unavailable.

Register a custom system prompt with `cockpit system-prompt add`; it then appears for new tasks and Autoruns in Desktop and the PWA.

```bash
cockpit system-prompt add reviewer --prompt "Review changes for correctness and clarity."
cockpit system-prompt list
```

Custom prompts are stored as user-owned Markdown in the AGI Tools data area. Their content is sent to the selected agent, so do not include credentials or secrets. Cursor, Grok Build, Muse Code, Antigravity, GitHub Copilot, Terminal, and terminal UI modes do not accept them.

### Check agent CLI versions and update status

Under **Settings → Updates**, **Agent CLIs** shows the installed version, latest version Cockpit could check, and update status for Claude, Codex, Antigravity, Cursor, Qoder, Grok Build, and Muse Code. **Check** fetches the current status instead of reusing the saved result. When an update can be run, **Update CLI** starts that CLI's update command in the background on the host computer, so you can keep using Cockpit. Cockpit omits the update action when the installed CLI is already current and reports the state as unknown when it cannot obtain or compare the versions.

When you install or update Codex from Cockpit, Cockpit skips the official installer’s launch confirmation prompt. Signing in to Codex remains a separate step.

Antigravity updates use its dedicated `agy update` command on macOS, Linux, and Windows. A configured custom executable is used in place of `agy`. On Windows, Cockpit runs the update through PowerShell.

From the CLI, `cockpit setup agent status <agent>` reads the command, installed version, available latest version, `updateAvailable`, and changelog URL. `updateAvailable` is `true` when an update exists, `false` when the installed version is current or newer, and `null` when the versions cannot be compared. This command is read-only and never updates the agent CLI. It also returns the current or latest installation/update `job`, including its state, versions before and after, and failure reason when available.

Use `cockpit setup agent install <agent>` or `cockpit setup agent update <agent>` to start a background job; these return immediately. Only one CLI job runs at a time, with others queued in order. A second request for the same agent shares its active job. Use `cockpit setup agent cancel <agent>` or **Stop** to stop it.

In the PWA **New task** dialog, expand **Install an agent CLI** to install a missing agent that is enabled for use. The installation runs on the connected host computer.

On Desktop and the authenticated PWA, **View output** opens the host terminal output and lets you provide input. Closing the viewer does not stop the job. A prompt followed by 20 seconds without output can show **waiting for input**; five minutes without output shows a stall warning. Neither cancels the job. Quitting or restarting Cockpit stops active and queued jobs. Output and input are not written to logs. Agent sign-in and provider plans remain separate from CLI installation.

In **Settings → Updates → Agent CLIs**, **Update all** queues every installed CLI with a confirmed newer version. Missing, current, and unknown-version CLIs are skipped. Jobs run one at a time; a failed update does not stop the rest. A job waiting for input holds the queue: choose **Answer** to open its output, or **Stop and continue** to stop it and start the next job. **Stop all** stops the running job and removes queued jobs. Results count updated, failed, and stopped jobs.

The matching CLI commands are `cockpit setup agent update --all` and `cockpit setup agent cancel --all`. Both return immediately with `jobs`; inspect each agent with `cockpit setup agent status <agent>`. Cancelling one agent lets the next job run.

### Check and reload the model list

Model controls in agent settings, new tasks, and Autoruns show where the list came from, retrieval status, and when it was fetched. After a failed or timed-out CLI lookup, use **Show reason** when available, then **Reload models** to try again. Built-in candidates or another fetched list may appear as an unconfirmed fallback, but that does not guarantee that your installed CLI or selected account can use them. Codex keeps authoritative catalogs separated by account and never treats fallback candidates as fetched for the selected account. An existing task also adds its saved selection to the fallback.

Cockpit has no built-in Muse Code model list. It retrieves the catalog with `model/list` through a connection that opens no session and disables writes and shell commands. Models and reasoning levels appear after authentication. Muse Code's server reads a cached catalog. After sign-in, when you reload models, or when the catalog is built-in or older than 12 hours, Cockpit briefly starts Muse Code's terminal app hidden in an empty temporary folder to refresh it. No prompt is sent and no model is called. A failed refresh keeps Muse Code's available list and retries after 10 minutes.

Contributor models are hidden from model menus by default. Enable **Settings → Harnesses → Muse Code → Show Contributor models**, or run `cockpit settings set agents.museContributorModelsEnabled true`, to show them. This setting does not change the selected model. Without a chosen model, Native UI uses the catalog's non-contributor default. Native UI enables Contributor mode for a session only when you explicitly select a Contributor model. Wait for Muse Code to finish its current work before switching between standard and Contributor models, including any background checks after a reply. Conversations and code may be used for training under Muse Code's terms; a one-line data-use notice appears in the conversation when the model takes effect.

`cockpit task create --agent-type muse --ui-mode visual --model <id>` and `cockpit task model <id> --model <model-id>` accept an unlisted Muse Code model ID. Cockpit passes it through and posts a notice; Muse Code reports an error on the next message if it cannot serve it. Unlisted models use Muse Code's default reasoning level and `task model` rejects an explicit `--effort` for them. For a listed model, an unsupported level falls back to that model's default; a model without levels runs without an effort. Muse Code has no service-tier selector, custom system-prompt selector, Goal, or external-session import.

In the Grok Build Native UI, **Grok 4.7** is the default if you haven’t chosen a model. The built-in list also includes **Grok 4.7 Fast**. Check the model list for the options available to your account.

When **Grok 5 Beta** appears in your model list, select it and choose **Max**, **High**, **Medium**, or **Low** reasoning. For a new Grok setup, choose Grok Build. The Cursor option is for the legacy Cursor CLI (`cursor-agent`) and existing plans.

Grok Build CLI 2.x is supported for sign-in, usage display, model discovery, and Native UI tasks. Its model list supplies each model’s supported reasoning levels and default; CLI 1.x keeps its existing defaults. After changing CLI versions or accounts, reload the models for the current account before choosing one.

For Antigravity, a saved model that is no longer in the current model list falls back to the current default so the session can start. Review the model shown in the conversation.

When discovering Grok Build models, Cockpit does not start the Grok Build CLI or open a sign-in page if discovery would require interactive authentication. While signed out, it shows built-in candidates and guidance to sign in from Settings for the current catalog. If an expired access token has a usable refresh token, model discovery also uses known or built-in candidates instead of starting a refresh. The Grok Build CLI refreshes the token when an actual task starts.

If a model is missing or the CLI is outdated, review the installed and available CLI versions in the notice. Desktop and the authenticated PWA offer **Update CLI**, which starts that agent’s update in the background on the host. Use **View output** to inspect progress or provide input. After a successful update, reload the models. Except for unlisted Codex and Muse Code models, if the CLI is already current, choose another available model. If its latest version is unknown, check whether a newer CLI release adds the model.

When switching agents, the model-list status uses previously retrieved information for the selected agent and account when available. In the PWA task creation dialog, look below the agent and model controls for the model-list source, retrieval status, and related notices.

For CLI agents, Cockpit saves the last successfully retrieved model list per account, shows it immediately when a screen opens or the app restarts, and refreshes it in the background. A failed or empty refresh keeps the previous list, and repeated failures back off before another automatic attempt. Cockpit does not launch an agent process merely to discover models when that CLI is not installed. It discards only the profile whose account actually changed. Select **Reload models** when the list is outdated. If a custom catalog is active, check the catalog configuration below as well as the CLI version.

### Custom Codex catalogs and unlisted models

When a Codex account uses `model_catalog_json` in `config.toml`, the model list shows that it uses a custom catalog and displays its path. **Copy catalog path** identifies the file. To add missing models, edit that catalog or remove `model_catalog_json` from the configuration, then select **Reload models**. Cockpit does not modify the catalog file itself.

A named Codex account keeps an isolated configuration and a newly created account does not inherit `model_catalog_json` from the default account. When Cockpit provisions an existing named account, it removes an absolute catalog setting that points inside the default Codex home from that account's `config.toml` and saves the original once as `config.toml.before-model-catalog-migration`. Relative paths, catalogs outside the default home, and the default account's configuration remain unchanged. Reconnect an already running session to apply the change; a new session uses the isolated configuration when it starts.

For a Codex model missing from the retrieved list whose capabilities are unknown, the reasoning picker offers `low`, `medium`, `high`, `xhigh`, `max`, and `ultra`. This does not guarantee that the model supports every level; Codex determines availability at runtime. Models with known capabilities use their advertised choices.

## Accounts and Auto

Claude named profiles can choose subscription sign-in or a dedicated Anthropic API key for Native UI. Dedicated-key profiles require explicit selection and are excluded from Native UI Auto; Terminal UI keeps using Claude Code sign-in. See [Claude profile authentication](https://agi-labo.com/en/tools/cockpit/docs/accounts#choose-authentication-for-a-claude-profile) for billing, key status, and inherited settings.

Claude, Codex, Cursor, Qoder, and Grok Build support Auto account selection and usage-limit rotation. Antigravity uses a fixed default or manually selected account; additional profiles are available only on macOS. GitHub Copilot confirms the GitHub account for each task and never switches it automatically (see [Use GitHub Copilot](#use-github-copilot)).

When you choose Auto or a fixed account at task creation, Cockpit saves that selection and the current runtime account with the task, then uses the same state for its display and next runtime. A fixed account does not switch automatically. Switching an active Claude, Codex, Antigravity, Cursor, Qoder, or Grok Build task stops its current runtime and carries the saved conversation into the selected profile before resuming. A missing, busy, unreadable, or ambiguous source fails safely; different target history is archived before replacement. Exhausted Claude usage credits and Codex workspace credits are treated as usage limits.

An invalid credential appears as **Session expired** and `authState: expired`; Auto and the Fleet pre-run check exclude it. An expired Grok Build access token with a refresh token remains selectable with `authState: ok` and is renewed when the next task starts. Signing in again clears the cached verdict and refreshes authentication and usage state.

Muse Code has no named profiles. Muse Code keeps one login per computer — on macOS in a single Keychain item — so separate configuration folders cannot keep two Muse Code logins apart, and Cockpit does not offer Auto or account switching for it. Choose the sign-in method under **Settings → Harnesses → Muse Code**: **Muse Code login** (the default) uses the account signed in with `muse login`, which the settings page can open in a terminal; **Meta API key** passes a key that Cockpit stores encrypted (`agents.credential.meta`). With Muse Code login, Cockpit does not pass a `META_API_KEY` inherited from its own environment to the native UI. The terminal UI runs inside your login shell, so a `META_API_KEY` exported by shell startup files can still reach Muse Code there.

Antigravity login is delegated to `agy acp --login`. Cockpit retains macOS profile Keychain isolation checks and noncredential shared settings, without reading or reinjecting provider credentials. Windows and Linux use the default account only. See [Accounts and Auto](https://agi-labo.com/en/tools/cockpit/docs/accounts) for migration and platform limits.

## Approval modes

`supervised` asks for approval when a tool action requires it, `accept-edits` permits supported editing operations, and `full-access` permits a broader range of actions. Exact support depends on the agent and UI mode.

When Claude asks to read a web page (`WebFetch`), check the host and URL on the Desktop or PWA approval card before deciding.

`auto` (Auto) is available in Native UI for Claude, Codex, Grok Build, and Antigravity. The agent’s own reviewer evaluates commands and edits, allows routine actions, and blocks risky actions or sends them for human approval. It never answers questions or Asks. Other agents reject `auto`. Changes apply immediately for Claude and from the next turn for Codex. Grok Build restarts its idle session while preserving the conversation; changes are rejected while work or a pending request remains. If model, account, or organization restrictions prevent Claude or Codex from using Auto, Cockpit displays the effective mode and posts a chat notice. Grok Build’s runtime mode cannot be read back, so that check does not cover Grok Build. Cockpit never automatically falls back to full access.

In Codex native UI, `supervised`, `accept-edits`, and `auto` run inside Codex's sandbox. The sandbox allows writes to the working folder and the project's additional folders (and, on macOS and Linux, temporary directories) and blocks network access. As a result, even in `supervised`, file edits inside the working folder and commands that stay inside the sandbox proceed without asking. Codex asks for approval when it needs to run outside the sandbox, such as writing outside the working folder or accessing the network. `accept-edits` automatically approves the file-edit requests among these. `full-access` does not use the sandbox and does not ask for approval.

Muse Code native UI offers only `accept-edits` (the default) and `full-access`. Muse Code never asks before editing files inside the workspace, so Cockpit does not present a `supervised` mode it could not enforce. With `accept-edits`, Muse Code asks you — not an AI reviewer — before commands and other actions its rules do not already allow; **Deny** rejects that call and Muse Code continues the turn. `full-access` additionally turns off Muse Code's shell sandbox and approves its remaining prompts.

Antigravity Auto combines `agy acp --sandbox` with ACP mode `auto`. Cockpit confirms the switch to `auto` before sending a prompt. If Auto is unavailable, rejected, or unconfirmed, it warns and uses `default` / Supervised. Startup stops if the required `default` mode cannot be confirmed either. Permission requests received in Auto still go to a person instead of being automatically approved. Leaving Auto requires confirmation of `default`; if confirmation fails within the default 10-second deadline, the session stops. When the launch conditions needed for Auto change, Cockpit restarts an idle session before sending the next prompt.

Other modes keep the official ACP session in `default` and apply Cockpit’s approval policy. Supervised asks for permission; Auto-accept edits approves only known edit requests; Full access approves every permission request, whatever its kind. Automatic replies allow each request once. If only an always-allow choice is offered, Cockpit asks for an explicit decision or denies it. Increased access starts with the next new turn; restrictions apply immediately. Steering continues the current turn without increasing access. A message that fails or is cancelled before acceptance does not save increased access. Account Auto is separate: Antigravity does not rotate accounts.

Real Auto checks were limited to harmless operations with `agy 1.5.30` on macOS in an isolated synthetic workspace. Workspace reads and writes proceeded without permission requests. An out-of-workspace file write and a synthetic POST requesting a sandbox bypass raised permission requests, and denial stopped them before execution. Mid-session switching with real `agy`, the `cockpit` CLI under `--sandbox`, Windows hardware, and visual inspection of the running Electron UI remain unverified.

## Resume, usage, and Goals

Supported native UI agents can resume a saved session. A Terminal task cannot restore its former shell process and instead opens a new shell in the same directory. Cursor, Qoder, Grok Build, and Muse Code also restore the connected provider's saved conversation, and an in-progress Grok Build workflow returns as in progress. Muse Code terminal tasks record the session they start and reopen it with `muse resume`. Antigravity uses native ACP resume without replaying history. Legacy print-mode conversations move to a new ACP session with retained context and explicit gap disclosure; unreadable required history blocks migration.

Provider quota usage and limits appear only when the runtime reports current values. Muse Code has no remaining-quota query; it reports its five-hour and weekly usage only while it answers. Cockpit shows the newest report from a Muse Code native-UI conversation with the time it was received, marks it stale after 15 minutes, and does not show a window once its reset time has passed. A report is shown only while Muse Code uses the account or API key it came from. A pay-as-you-go Muse Code account has no such windows, so none appear. Conversations in Muse Code's terminal app or in a terminal-mode task are not counted. Do not treat an authentication requirement, retrieval failure, or stale update as zero remaining usage.

Codex usage checks use the Codex command configured under **Settings → Harnesses**. Check that setting when using a custom executable or wrapper.

For Claude, Desktop and the CLI can show the unused limit-reset count and expiration dates. Desktop, the PWA, and the CLI can show this month's extra-usage spend and monthly limit. Both appear only when Claude reports them and are separate from regular quota windows. See [Accounts and Auto](https://agi-labo.com/en/tools/cockpit/docs/accounts#check-remaining-quotas) for omission rules and CLI fields.

The Desktop and PWA new-task screens also follow the selected Claude Code, Codex, Antigravity, Cursor, Qoder, Grok Build, Muse Code, or Cockpit agent when showing supported allowances. A fixed account shows that profile; Auto shows the account selected by the same logic used for task creation. Changing the agent or account changes the preview. Terminal has no provider-usage display.

Context usage follows a separate display contract. If Cursor Native UI does not report token usage, Cockpit estimates the current context from the locally retained conversation and prefixes the value with `~`. The maximum comes from the runtime when available, then from maintained metadata for the selected Cursor model. When neither source has a context length, the maximum is shown as unavailable and no percentage is calculated. If the retained history exceeds the model window, Cockpit caps the displayed active-context estimate at that window and leaves the meter neutral because runtime compaction or history truncation may have reduced the actual active context. These estimates are not provider quota or billing values.

Supported agents use `/goal` to set an objective. Codex can apply a token budget, Qoder can apply a turn limit, and Claude, Codex, Qoder, and Grok Build expose persisted goal state. When a visual task reports `goalCommandAvailable: true`, `cockpit task goal start <id> --objective "..."` or `--objective-file` starts the same Goal. In Codex Native UI, starting a Goal updates the goal state, remains in history as a user message, and starts an actual turn that works toward the objective. Antigravity and Cursor provide a runtime goal-setting operation without a persisted-state display contract. The CLI cannot stop or clear a Goal.

## Attachments, skills, and external sessions

Every agent has an attachment entry point when created from Desktop, the PWA, or CLI. Whether an image, PDF, Office document, or another file is interpreted natively or passed as a local path depends on the agent, UI mode, and model.

Antigravity Native UI accepts images from Desktop and PWA as native ACP image blocks. Explicitly attached images are encoded and sent to the agent; Cockpit no longer stages external images inside the project. The agent must advertise image support for carried-over images.

The Cockpit skill and HTML Mode are installed into supported external agent CLIs. Terminal and Cockpit Agent do not use that skill contract. Claude Code and Codex are the only agents whose external sessions can be imported. The import appears at the end of onboarding and as **Continue where you left off** on an empty task board; imported tasks resume in Terminal UI.

## Current capability comparison

The tables below are generated from the same typed capability registry used by task creation and runtime validation. They therefore show current support without maintaining a separate handwritten matrix.

See [Your first task](https://agi-labo.com/en/tools/cockpit/docs/first-task) for task creation, [Reference and support](https://agi-labo.com/en/tools/cockpit/docs/reference-and-support) for configuration and recovery, and [Security and data](https://agi-labo.com/en/tools/cockpit/docs/security-and-data) for data boundaries.
