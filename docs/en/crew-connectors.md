<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# Connectors

Give a Crew's Claude session Google's official Gmail and Drive MCP servers, read only, with your own OAuth client, add other MCP servers, and learn what removing them deletes.

> Verified with AGI Cockpit 5.2.4 on 2026-12-03. [View the official documentation](https://agi-labo.com/en/tools/cockpit/docs/crew-connectors)

Connectors give a Crew's Claude session tools for outside services. You can use the official Gmail and Google Drive MCP servers that Google provides, read only. Set them up in the Connectors tab of the Crew's settings. They are separate from the Connection tab for chat and from the agent's account.

## When connectors work

- **Claude Code Crews only.** For a Crew with another agent the tab shows "Not available for this agent", and its sessions are unchanged
- **Crews only the owner can talk to.** Connectors work when the only person who can talk to the Crew in its connections, channels, and DMs is the owner, with no groups, other Crews, or everyone. When others can talk to it, Google services and added MCP servers cannot be turned on and calls are refused, because what a session read stays in its conversation, where others could ask about it. Adding people deletes nothing: what was read before stays in the conversation, the Crew's Google notes, and anything it wrote down. Before adding people, remove Google from the Crew. Change who can talk to it in the Connection tab
- **Only in turns the owner asked for.** Periodic checks and turns started by others are refused. The Crew's child tasks do not get the tools

## Prepare your own OAuth client

Cockpit signs in to Google with an OAuth client for an AI agent that the owner makes in their own Google Cloud project. Google describes the setup in [Configure the Google Workspace MCP servers](https://developers.google.com/workspace/guides/configure-mcp-servers).

For your own Google account, Google's personal mode is the quickest way:

1. In the Google Cloud console, open [personal mode setup for a Desktop app](https://console.cloud.google.com/auth/overview/personal?apis=ws,wsmcp,tasksmcp&clientType=desktop&isAgent=true). The client it makes works only for your own Google account and needs no app verification or separate consent screen setup
2. Choose or create a project, enter a name for the client, and check that **Use this client for an AI-powered agent** is selected. The console enables Google Workspace's APIs and MCP services, Gmail and Google Drive among them, and creates the client
3. In the Connectors tab of the Crew's settings, open "OAuth client (your own)", paste the client ID and client secret, and press "Add"

To set it up yourself instead, for example to enable only Gmail and Google Drive:

1. In the project, enable the MCP services, the Gmail MCP API and the Google Drive MCP API, and also the product APIs, the Gmail API and the Google Drive API
2. Set up the OAuth consent screen in Google Auth Platform. If you add scopes on its Data Access page, add only `https://www.googleapis.com/auth/gmail.readonly` and `https://www.googleapis.com/auth/drive.readonly`. Cockpit asks for nothing more than these, `openid`, and `email`. Google's example there also lists scopes that write, which Cockpit does not use
3. In Google Auth Platform > Clients, [create a client](https://console.cloud.google.com/auth/clients/create) of the type "Desktop app" and select **Use this client for an AI-powered agent**. For a client you already have, select it there; if you cannot, create a new client
4. Add it in the Connectors tab as in step 3 above

Google's consent screen shows the project's name. The secret goes to the operating system's secure storage and is not shown again. This client is separate from the clients for Google Chat, gcloud, and AGI Lab sign-in.

## Sign in to Google and choose services

1. Press "Sign in to Google". Google's page opens in this computer's browser and comes back to Cockpit when you finish
2. On Google's page, allow the services you will use. A service you did not allow shows "Not granted by Google"; sign in again to allow it
3. In "Google account", choose the account, choose Gmail and Google Drive under "Services", and press "Save". Saving starts a new session for the Crew

Cockpit asks only for reading the chosen services (`gmail.readonly`, `drive.readonly`) and for `openid` and `email` to confirm the account. When you choose an account another Crew uses, a box asks whether to share it. After you change the account or the services, calls from the earlier session do not complete.

When Google ends the sign-in, because it expired or was revoked in your Google Account, the Crew shows "Sign-in expired". Cockpit then does what removing Google does, below, for the Crews that use it, but they keep the account chosen. Sign in to it again to use it.

## Read-only tools and approvals

Cockpit relays only the read tools it lists for each service: for Gmail `search_threads`, `get_thread`, `get_message`, and `list_labels`, and for Google Drive `search_files`, `read_file_content`, `get_file_metadata`, and `list_recent_files`. Any other tool is refused, even when its name sounds like a read. Cockpit checks the arguments, limits the size of the answer, and marks it as data before returning it to the session. Text in a mail or a file does not give the Crew new permissions.

When Google asks for an approval before running a tool, it becomes an Ask that only the owner answers in Cockpit. It is not sent to the chat, and tasks cannot answer it. If the owner declines, closes it, or does not answer within 5 minutes, nothing runs.

## Google notes

A Crew with Google gets a folder for what it keeps from Gmail and Google Drive: `work/.google-connector/` in the Crew's home holds one folder for each Crew and Google account. Cockpit makes it with a `.gitignore`, so git leaves it out, and tells the session to write what it keeps from Google only there and to put paths instead of contents in its memory. This is an instruction to the Crew: Cockpit cannot see or follow what the Crew writes elsewhere.

Cockpit itself keeps no copy of what the Crew read. It records only when a Crew first read from a service, with the task, service, and account, and keeps that record small.

## Remove Google from a Crew

In "Google account", press "Remove Google from this Crew" and confirm. Choosing another account asks for the same confirmation. Either way, calls from the Crew's current session are refused at once, Cockpit deletes the folder it set aside for the Crew's Google notes, and the session starts again after its current turn. Anything left in conversations or memory is not deleted. Other Crews that use the same account keep it, and nothing is signed out.

Cockpit deletes only folders it made for Google notes. It does not follow a link that leads out of the Crew's home, and leaves other files, folders you made under `work/.google-connector`, the conversation, memory, and git history alone. If the earlier session writes to the folder after it was deleted, Cockpit deletes it again when the Crew's next session starts or Cockpit starts. When a folder could not be deleted, the tab shows its path.

Turning every service off keeps the account and the notes.

## Remove a Google account from this computer

"Google accounts on this computer" lists each account and the Crews that use it.

- **Remove from this computer** removes the account from every Crew that uses it, deletes their Google notes, and deletes the sign-in from the secure storage. The confirmation names those Crews. Google keeps the access it granted
- **Also revoke at Google** does the same after asking Google to revoke the access. Google may revoke everything this account granted to that Google Cloud project, which also ends its sign-ins through any OAuth client of the same project, such as on other computers. It can take a while to take effect

If Google could not be reached, the account shows "being removed" and cannot be chosen. Its sign-in stays only in the secure storage, so you can revoke again, or remove it from this computer only. You can also end the access at any time in your Google Account settings.

## Remove a client or a server

An OAuth client can be removed when no account uses it; otherwise the tab names the accounts to remove first. Its secret is deleted too. Removing an added MCP server deletes its stored header value. Changing the header name or turning the header off also deletes the stored value.

## Other MCP servers

Under "Other MCP servers (for Claude)", you can add an MCP server over HTTPS or a server on this computer's `localhost`. Cockpit has not checked what such a server does. Its tools pass through as they are, including ones that change things, so add only servers you trust.

The value of an auth header goes to the operating system's secure storage. Put a key in the header value, not in the URL: the URL shows in the settings and to the Crew's session.

## This computer's MCP servers

When "Also use the MCP servers set up for Claude on this computer" is off, the Crew's session gets only Cockpit's connectors. Crews made before connectors start with it on; new Crews start with it off. Changing it starts a new session.

## Where the secrets are

OAuth client secrets, refresh tokens, and header values stay in the operating system's secure storage, and access tokens in Cockpit's memory. They are not given to the Crew's session, its conversation, or logs. The connector servers run inside Cockpit, and Cockpit itself sends the requests to Google or the MCP server.

This keeps secrets away from instructions hidden in conversations and data. It is not a security boundary against programs that run as the same OS user, such as shell commands the Crew runs. See also [Safety and treating people differently](https://agi-labo.com/en/tools/cockpit/docs/crew-safety).

## From a phone

The Connectors tab also opens in the PWA. Signing in to Google, entering the OAuth client secret, and removing an OAuth client happen on the computer where Cockpit runs. Header values can be entered only over HTTPS or Tailscale.

## Commands

`cockpit crew connector` does the same. Pass secrets on standard input with `--client-secret-stdin` or `--header-value-stdin`, never as command arguments. `google --account none` removes Google from a Crew, `mcp-remove` removes a server, `client-remove` a client, and `account-remove` an account; `account-remove` changes nothing until you add `--confirm`, and first answers with the Crews that would lose Google. Signing in, entering secrets, and removing clients and accounts are for the owner on this computer. See the [Crew reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/crew#connectors).
