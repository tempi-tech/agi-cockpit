<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# Update AGI Cockpit

Check and apply AGI Cockpit updates on Windows, macOS, or Linux, then inspect update state and diagnostic logs if an update fails.

> Verified with AGI Cockpit 5.7.7 on 2027-01-01. [View the official documentation](https://agi-labo.com/en/tools/cockpit/docs/updates)

The update method depends on how AGI Cockpit is distributed. This guide identifies the method for your environment and verifies the result after updating.

AGI Cockpit and the external agent CLIs are updated separately. Under **Settings → Updates**, open **Agent CLIs** to compare installed and latest versions for Claude, Codex, Antigravity, Cursor, Qoder, Grok Build, and Muse Code. **Check** refreshes one agent's status. When Cockpit knows an update command, **Update CLI** runs it in the background on the host; it does not update the Cockpit app. Use **View output** to inspect progress or provide input; closing the viewer leaves the job running. **Stop** cancels it. See [Agents and models](https://agi-labo.com/en/tools/cockpit/docs/agents-and-models#check-agent-cli-versions-and-update-status) for CLI job commands and queue behavior. The read-only equivalent is `cockpit setup agent status <agent>`.

## 1. Check the update method

Open the update notice in the lower-left corner or select **Updates** from the app menu. From the CLI, inspect the current update capability and state with:

```bash
cockpit update status
```

| Environment | Update method |
| --- | --- |
| Packaged macOS build | Cockpit checks, downloads, and installs the update |
| Packaged Linux build | Cockpit checks for the update; you replace the AppImage or `.deb` manually |
| Windows Store build | Update through Microsoft Store |
| Development or unsupported build | Find the appropriate package on the distribution page |

## 2. Apply the update

On macOS, use the on-screen action to restart and install after the download finishes. From the CLI, wait for the download, confirm that running tasks can end, then install:

```bash
cockpit update check --wait-download
cockpit update install --confirm
```

A successful `cockpit update install --confirm` restarts AGI Cockpit, terminates every running task, and stops active or queued agent CLI installation/update jobs.

By default, if the update interrupts a Crew’s work, Cockpit asks it to continue once after startup. Work awaiting approval or an answer is excluded. See [how Crews work](https://agi-labo.com/en/tools/cockpit/docs/crew-work) for conditions and settings.

On a packaged macOS build with a downloaded update, select **Install when idle** to start installation when no task or Fleet Run is running and no agent CLI installation/update job is active or queued. The CLI equivalents are:

```bash
cockpit update install-when-idle
cockpit update cancel-install-when-idle
```

The schedule exists only for the current app session and is cleared by an AGI Cockpit restart. If no task or Fleet Run is running and no agent CLI job is active or queued, installation can begin immediately after arming. A task awaiting input or an Ask, and a paused Fleet Run, do not block it. When installation begins, every task ends, including waiting tasks. Inspect the count and armed state under `scheduledInstall` in `cockpit update status`; cancel it on screen or with `cancel-install-when-idle` before installation starts. This schedule is available only on packaged macOS builds that support automatic installation.

On Linux, open the language-matched download page from **Update manually** or the update notice, then replace the AppImage or `.deb` with the package for the current CPU architecture. For the Windows Store edition, the update-check guidance can open the Microsoft Store app. Update AGI Cockpit from the Store library.

The Windows Store edition registers with Windows so it can be restarted after an update. Windows controls the relaunch; if Cockpit does not reopen, start it from the Start menu and check the installed version. This does not restore every running task process.

### Update from a phone

With an active AGI Lab membership and an authenticated PWA connection, open the connection target in the header and select **Host updates**. You can check the host version, release notes as a bulleted list, and download progress. Automatic installation is available for packaged macOS hosts after the download completes. **Update now** requires a separate confirmation because it restarts the host, terminates every running task, and stops active or queued agent CLI jobs.

After the download completes, **Install when idle** arms installation for the point when no task or Fleet Run is running and no agent CLI installation/update job is active or queued. The PWA shows the current blocking count and lets you cancel the schedule before installation starts. The schedule is session-only; a host restart clears it. Tasks waiting for input or an Ask and paused Fleet Runs do not block installation, and every task ends once installation begins.

The PWA attempts to reconnect automatically after restart. Linux hosts require manual installation on the host, and Windows Store hosts update through Microsoft Store. See [Remote access](https://agi-labo.com/en/tools/cockpit/docs/remote-access) for the full procedure and connection requirements.

### If the Terms of Use screen appears after restart

v5.0.0 introduced agreement to the Terms of Use revised November 26, 2026. A later release that requires a new Terms version asks again. Normal operation waits until agreement is saved. First-time installations require agreement in the main AGI Cockpit window on the PC.

If the PC has accepted an older version, is waiting for a new version (`new_version`), and previously had Remote Access enabled, an already paired device signed in as the owner can read the Japanese or English terms and explicitly agree in the PWA. The temporary consent page uses the saved access scope, port and HTTPS settings; Connect is not supported. It offers no new pairing, sign-in, normal APIs or WebSockets. After agreement on the PC or paired device, the temporary listener closes, normal startup resumes and the PWA reconnects. If owner verification or the saved connection settings are unavailable, use the PC's screen. The CLI cannot accept terms. An older installed CLI may report exit 7 or lack `terms status`; a connection error alone does not prove that agreement is required.

If the record cannot be read or saved, check file access and choose **Load again**. If agreement was saved but startup failed, quit and reopen AGI Cockpit. See the [Terms status reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/terms).

## 3. Verify the update

After restart, open **Updates** or run `cockpit update status` to inspect the current state and last install result. See [Release history](https://agi-labo.com/en/tools/cockpit/docs/releases) for the published changes.

## If the update fails

Cockpit retries an update check once after a temporary network or server failure. If it still fails, select **Try again** or **Update manually**. Cockpit does not continue with automatic installation when it cannot validate the update data.

On macOS, if the app has not quit within five minutes after an install request, Cockpit records the stalled handoff and retries the install request once. Diagnostic events for update checks, downloads, verification, installation, and restart are stored in `~/.agi-tools/data/cockpit/logs/updater.jsonl`.

Use `cockpit update status` to inspect the last error and install result. If the problem remains, follow the reporting guidance in [Reference and support](https://agi-labo.com/en/tools/cockpit/docs/reference-and-support).

## Related pages

- [`cockpit update` reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/update)
- [Reference and support](https://agi-labo.com/en/tools/cockpit/docs/reference-and-support)
- [Release history](https://agi-labo.com/en/tools/cockpit/docs/releases)
- [Install AGI Cockpit](https://agi-labo.com/en/tools/cockpit/docs/getting-started)
