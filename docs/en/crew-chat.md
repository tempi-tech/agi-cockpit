<!-- Generated from tempi-tech/AGICockpit — do not edit directly. -->

# Connect a chat

Connect a Crew to Discord, Slack, Chatwork, LINE, or LINE WORKS, and switch an existing Google Chat connection to the new method. All but Discord and Slack require membership.

> Verified with AGI Cockpit 5.7.4 on 2026-12-29. [View the official documentation](https://agi-labo.com/en/tools/cockpit/docs/crew-chat)

Connect a Crew to Discord, Slack, Chatwork, Google Chat, LINE, or LINE WORKS to talk to it there. Chatwork, Google Chat, LINE, and LINE WORKS require AGI Lab membership. Even without a chat connection, you can talk to the Crew inside Cockpit. One Crew can be connected to all six.

You connect it in the **Connection** tab of the Crew's settings. Choose **Open settings** from the menu on the Crew's row, then pick the chat under **Connection**. If it is not connected yet, **Start setup** appears.

Each configured chat tab shows a connection-state dot. Hover over it to read the state and, when available, the connection error. A chat with no connection configured has no dot. The indicator describes that chat’s connection, not whether the Crew is answering a message.

While you go through the steps, **Connection setup** on screen shows which step you are on (for example, 2/3). Go back to a finished step with **Redo**. To stop, press **Cancel**. This deletes the settings and credentials entered so far.

## Before you start

| | Discord | Slack | Chatwork | LINE |
| --- | --- | --- | --- | --- |
| Number of steps | 3 (app and token, server invitation, owner) | 2 (app, owner) | 3 (account and API token, webhook, owner) | 3 (official account and channel ID and secret, webhook, owner) |
| What you need | A Discord account and permission to manage the server the Crew will join | A Slack account. Some workspaces need an admin's approval | An AGI Lab member account and a Chatwork account just for the Crew | An AGI Lab member account and a LINE Official Account just for the Crew (a personal LINE account cannot be used) |
| Rough time needed | About 3 minutes | About 1 minute | About 10 minutes (including making the Crew's account) | About 10 minutes (including making the account) |

**One Discord or Slack app can be used either for one Crew or for Ask notifications, not both.** If you use the same app as Ask notifications, you see "This app is used for Ask relay. Use a token from a different app for the Crew." Create a separate app for each Crew. Chatwork works the same way: one Chatwork account can be used by only one Crew. Likewise, give each Crew its own LINE Official Account.

## Connect to Discord

In the **Discord** tab, press **Start setup**.

### 1. Create an app and paste its token

A person does this part in Discord's screens.

1. Open Discord's Developer Portal with **Open Developer Portal**
2. Create an app with New Application. This becomes the Crew's Discord account
3. In the app's settings, press Reset Token and copy the token that appears
4. Go back to Cockpit and paste it into the **Discord token** field. Cockpit checks it as soon as you paste it

If it is correct, "Verified as (app name)" appears and you move to the next step.

**You do not have to turn on Message Content Intent yourself.** Cockpit turns it on automatically when it checks the token. However, an app used in 100 or more servers needs Discord's review, so Cockpit cannot turn it on. In that case, turn it on yourself on the same Developer Portal screen, save, and press **Verify** again.

### 2. Invite it to a server

1. Press **Open invite link**. Discord opens in your browser
2. Choose the server the Crew should join and press "Authorize"

Once the Crew joins the server, you move to the next step automatically.

**Only people who can manage a server can add an app to it.** Neither Cockpit nor the Crew can do this for you. If you are not an admin, give the invite link to an admin with **Copy link** and ask them to add it.

### 3. Send the Crew a DM

Last, the person who will be the owner sends a DM to the Crew from their own Discord account. Open the Crew's profile with **Open (name) in Discord**, then send it from "Message". For the rest, see [Choose an owner](#choose-an-owner).

### Change the Discord icon

Choose an icon in the Crew's settings, or use `cockpit crew update <crewId> --icon <image-path>`. PNG, GIF, JPEG, and WebP files must be readable and no larger than 30 MB and 40 megapixels. A square image up to 10 MB (10,485,760 bytes) is sent to Discord with its animation frames; other images use a still square crop of the center. Cockpit and other chats use the still icon, taking the first frame of animated GIF or WebP files. Discord can reject an image or limit changes; a rejected icon leaves Cockpit and other chats unchanged.

For PNG and JPEG uploads, Cockpit removes metadata where it can safely do so while preserving appearance. An icon it cannot safely strip falls back to the still crop; a banner can retain its original metadata. GIF and WebP uploads retain their metadata. Check files for private information before sending them. The original icon file is used only for the update and is not stored in Crew settings. See the [Crew reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/crew) for validation and metadata details.

### Change the Discord profile banner

In the Crew's settings, **Discord banner** appears when it has a Discord account connected. Select **Choose image** to set the cover image at the top of its Discord profile, or **Remove** to remove it. Use a PNG, GIF, JPEG, or WebP up to 30 MB and 40 megapixels. The file is sent without cropping or changing its proportions, preserving animation frames. Cockpit shows a still preview; whether Discord accepts and animates it is controlled by Discord. Discord may reject an image or limit how often it can change; check the displayed reason before retrying.

From the CLI, use `cockpit crew update <crewId> --banner <image-path>` or `--banner none`. This requires a Discord connection. When the Crew's own session changes a banner, the file must be inside that session's own Crew home. With several changes in one update, an icon is applied first, then the banner, then the remaining settings; a later failure can leave an earlier image change in place.

### Tags and closing Discord forum posts

You can ask a Crew to read a forum post's available and applied tags, add or remove tags, or close (archive) and reopen the post. It can also choose tags when creating a post. These actions work only in Discord forums and within the places the Crew may use.

A post can have up to five tags. In a forum that requires a tag, the last tag cannot be removed. Changing tags on a closed post reopens it; ask the Crew to close it afterwards if needed. Other tags stay as they are. Changing another person's post, using moderator-only tags, or reopening a locked post requires Discord's **Manage Threads** permission in that forum. The normal invite link does not request this permission; a server administrator must grant it when needed. Reading tags follows the same access rules as reading history. See [CLI entry points](https://agi-labo.com/en/tools/cockpit/docs/crew-cli#chat-actions) for the commands.

## Connect to Slack

In the **Slack** tab, press **Start setup**. There are two ways to connect Slack. Normally, let Cockpit create the app.

### Connect with one line and a code

Cockpit installs the official Slack CLI in a dedicated folder and creates a Slack app for this Crew. The app's keys go into this computer's secure storage. No one handles a token.

1. If needed, enter a **Slack handle (letters and numbers)**. This is the name used to mention it in Slack, and it may contain only letters and numbers. The Crew's name appears as the app's name
2. Press **Connect to Slack**
3. **Copy** the line shown on screen, paste it anywhere in Slack (your own DM is fine), and send it
4. On the screen Slack shows, press "Allow". A short code appears
5. Paste that code into the **Code from Slack** field in Cockpit and press **Confirm**

Cockpit creates the app and adds it to the workspace. When "Connected to Slack." appears, you move to the next step. The new Crew's app sends a DM to the person who set it up.

**The line expires in about a minute.** Paste it into Slack right away. If it expires, Slack shows an error and no code appears. In that case, press **Slack showed an error? Get a new line**.

Paste the code instead of typing it. Some characters, such as I and l, are hard to tell apart.

Each Crew setup requires a fresh sign-in; a completed setup does not keep its Slack CLI sign-in for the next Crew.

After setup or a profile change, Cockpit removes its dedicated Slack CLI sign-in, including after failure or cancellation. Changing the name, icon, Slack handle, or profile description can therefore require signing in again on Desktop. Complete the displayed Slack line-and-code flow to save the pending change; cancelling leaves your entered values available. This removes the setup CLI sign-in, not the Crew's bot tokens or your ordinary Slack CLI sign-in. If cleanup fails, the connection settings show a warning and Cockpit retries after the next operation or startup. The PWA cannot complete this sign-in.

### Create the app by hand

When the Slack CLI cannot run, for example because of company restrictions, use **Paste tokens by hand instead** to create the app yourself and connect it.

1. Press **Create the app with these settings**. Slack's app creation screen opens with Cockpit's settings filled in. When the settings are long, the button copies them before opening Slack, so choose "From a manifest", choose JSON, and paste them
2. Install the app you created in the workspace
3. From **Open "Install App"**, copy the OAuth token (starting with `xoxb-`) and paste it into the **OAuth token (xoxb-…)** field
4. From **Open "Basic Information"**, create an App-Level Token (starting with `xapp-`) with the `connections:write` scope, copy it, and paste it into the **App-Level token (xapp-…)** field
5. Press **Verify**

The two tokens must come from the same app, or the connection fails.

### Workspaces that need admin approval

Some workspaces need an admin's approval to add an app. If "Your workspace needs an admin to approve this app." appears, ask your admin and then try again, or create the app by hand.

### Invite the Crew to a channel

A Slack Crew joins the workspace when you connect it. There is no invite link like in Discord.

**To talk in a channel, you need to invite the Crew to that channel.** Send `/invite @(Slack handle)` in the channel. Use the name set in **Slack handle (letters and numbers)**, not the display name.

Messages that mentioned the Crew in that channel within the 10 minutes before you invited it reach the Crew once when you invite it. You do not need to write them again after inviting it.

## Connect to Chatwork

**Chatwork is an AGI Lab member feature.** First, sign in to Cockpit with your AGI Lab member account. If you are not a member, a message starting with "Chatwork for Crews is an AGI Lab member feature." appears when you paste the API token, and it does not connect.

**The Crew needs a Chatwork account just for the Crew.** You do not use your own account. The Crew talks in Chatwork as that dedicated account.

In the **Chatwork** tab, press **Start setup**. At the start of the steps, "An AGI Lab member feature. Takes about 10 minutes, including making the Crew's account." appears.

### 1. Make the Crew's Chatwork account and paste its API token

A person does this part in Chatwork's screens.

1. Open the sign-up page with **Open Chatwork sign-up** and register an account just for the Crew with an email address, a name, and a password
2. Do the "I'm not a robot" check, the phone check (a call from a phone line in Japan), and the link in the email yourself. Neither the Crew nor Cockpit can do these for you
3. Still signed in as the Crew's account, open API Token in Chatwork's integration settings with **Open API Token page**, and copy the token
4. Go back to Cockpit and paste it into the **Chatwork API token** field. Cockpit checks it as soon as you paste it

If it is correct, "Verified as (name)" appears and you move to the next step.

Tips for making the account:

- With Gmail, you can sign up with an alias that has a "+", such as `you+crew@gmail.com`. Its mail arrives in your usual inbox
- The free plan works. However, it allows up to 20 contacts outside your organization, and you can read only the last 40 days of messages
- On a company plan, an admin can add the Crew as a member instead

### 2. Create a webhook in Chatwork

Chatwork's notices reach Cockpit through AGI Lab. In this step, you paste that receiving address into a Chatwork webhook.

After "Preparing the receiving address…", the steps appear.

1. Still signed in as the Crew's account, open Chatwork's Webhook page with **Open Webhook page** and start creating a new webhook
2. For the event, choose "Account event"
3. In Cockpit, press **Show address**, **Copy** the address that appears, and paste it into the Webhook URL field in Chatwork
4. When you create it in Chatwork, a token appears. Copy it, paste it into the **Webhook token** field in Cockpit, and press **Save**

After "Handing the token to AGI Lab…" appears, you move to the next step. The finished step shows "Waiting for the first notice…" until the first notice arrives, and "Connected" once it does.

**Only the person creating the webhook should handle the receiving address.** Do not leave it in a chat or a note.

In the PWA, the receiving address and the webhook token can be exchanged only when you are connected over HTTPS or Tailscale. Otherwise, "The receiving address and the webhook token can be exchanged only over HTTPS or Tailscale. …" appears, so continue in the desktop app.

### 3. Add it as a contact yourself

The screen says **Send the Crew a contact request to make yourself its owner**.

Last, the person who will be the owner sends a contact request to the Crew's account from their own Chatwork account. You can find the Crew's account by the email address used to sign it up. Chatwork has no invitation step.

During this step, Cockpit checks for requests that reached the Crew's account every 15 seconds. When a request arrives, "🔔 (name) sent a contact request. Is this you?" appears. For the rest, see [Choose an owner](#choose-an-owner).

### What reaches the Crew in Chatwork

These messages reach the Crew. As in the other chats, whether they reach it depends on **people who may talk to it** and **Where it responds**.

- DMs to the Crew's account
- Messages that address the Crew with TO
- Replies to the Crew's messages
- Files attached to messages (up to 100 MB each)

TO ALL alone does not count as a mention of the Crew.

Messages sent while Cockpit was closed also reach the Crew once, the next time Cockpit runs. However, messages older than the newest 100 in a room do not arrive. Anything that did not arrive appears in a notice to the Crew. When notices are lost at AGI Lab, the owner gets a DM saying "(count) Chatwork notices did not arrive, so recent messages were read again. Some may not have been recovered."

Messages deleted before they arrive, and messages in rooms the Crew has left, do not arrive. Messages edited before they arrive arrive with the edited text. **Edits and deletions after a message has arrived do not reach the Crew.** To change or cancel a request, write a new message.

### How the Crew replies in Chatwork

- The Crew sends its replies as Chatwork replies. The other person gets a notification
- Tables and charts appear as images, up to 4 per post. Cards appear inside a Chatwork frame
- Formatting such as bold is removed. Code appears in a Chatwork code frame
- When it asks you to choose, a numbered list appears at the end of the post. Reply to that post with a number to choose. Once you choose, the list changes to "✅ (your choice)", and you can choose only once per post
- There are no threads, reactions, or typing indicator

You also answer Ask DMs by replying with a number. For details, see [Asks and Crews](https://agi-labo.com/en/tools/cockpit/docs/crew-ask).

## Connect to LINE

**LINE is an AGI Lab member feature.** First, sign in to Cockpit with your AGI Lab member account. If you are not a member, a message starting with "LINE for Crews is an AGI Lab member feature." appears when you paste the channel secret, and it does not connect.

**The Crew needs a LINE Official Account just for the Crew.** A personal LINE account cannot be used. The Crew talks in LINE as that official account, through LINE's Messaging API.

**Messages the Crew sends can count toward the account's monthly message limit.** See [How the Crew replies in LINE](#how-the-crew-replies-in-line).

In the **LINE** tab, press **Start setup**. At the start of the steps, "Needs a LINE Official Account for the Crew; a personal LINE account cannot be used. An AGI Lab member feature. Takes about 10 minutes, including making the account." appears.

Pressing **Start setup** opens LINE Official Account Manager in your default browser, and so do the buttons on the screen for LINE’s pages. When a task starts the connection with `cockpit crew setup begin <crew> --platform line`, it opens in the task’s built-in browser; `cockpit crew setup line <crew> --console` / `--manager` from a task use the same browser. The agent can continue ordinary settings steps there, pausing for the owner’s sign-in, MFA, and consent. Give the channel secret through secure input; never read it into a page dump or chat. On a phone, continue in Cockpit on the PC. If restoring the previous webhook cannot be confirmed, disconnect fails and receiving and sending stay stopped, with credentials and recovery information retained. Retry the same disconnect command.

### 1. Make the Crew's LINE Official Account and paste its channel ID and secret

Continue in your default browser. Sign in to LINE, complete MFA, and give consent to create the account yourself.

1. Open LINE Official Account Manager with **Open LINE Official Account Manager** and create a LINE Official Account for the Crew
2. In the account's settings, turn on Messaging API. This makes the account's Messaging API channel. The provider you choose here cannot be changed later
3. Open LINE Developers Console with **Open LINE Developers Console**, open that channel, and copy the **Channel ID** and **Channel secret** under **Basic settings**
4. Go back to Cockpit, enter the channel ID in **Channel ID** first, then paste the channel secret into **Channel secret**. Cockpit checks them as soon as you paste the secret

If they are correct, "Verified as (name)" appears and you move to the next step. Cockpit keeps the channel ID and secret in this computer's secure storage and gets the channel access token from them itself, so you do not issue a token in the console.

### 2. Let LINE reach the Crew

LINE's messages reach Cockpit through AGI Lab. AGI Lab checks LINE's signature with the channel secret, and passes the messages on encrypted so that only this computer can read them.

Cockpit does this step itself: it sets the channel's webhook URL, has LINE test it, and waits until AGI Lab has received a message signed with this channel's secret. Meanwhile, "Setting the webhook and checking it with LINE…" appears. LINE can take up to a minute to start using a new webhook URL; then "LINE is applying the new webhook, which can take up to a minute. Cockpit checks again by itself…" appears. When everything is in place, "Connected" appears.

**If the channel's webhook already sends to another service,** Cockpit asks first with "This channel's webhook already sends to another service ((address)). …". While the Crew is connected, that service gets none of this account's messages. Press **Replace the webhook** only if that is fine. When you disconnect LINE from the Crew, Cockpit puts the previous webhook URL back unless it was changed in the meantime.

Some settings are available only on LINE’s pages. The buttons open them in your default browser:

- **Use webhook**: on, in the **Messaging API** tab of the channel in LINE Developers Console. While it is off, "The webhook is set, but Use webhook is off. …" appears; turn it on and press **Check again**
- **Greeting messages** and **Auto-reply messages**: off, in LINE Official Account Manager, so the account does not answer besides the Crew
- To use the Crew in group chats, **Allow bot to join group chats**: on, in the same Messaging API tab. It is off at first

### 3. Add it as a friend yourself

The screen says **Talk to it yourself**.

Last, the person who will be the owner presses **Add (name) as a friend**, adds the Crew as a friend in LINE, and sends it a message from their own LINE account. On a computer, scan the QR code that appears with your phone. For the rest, see [Choose an owner](#choose-an-owner).

### What reaches the Crew in LINE

These messages reach the Crew. As in the other chats, whether they reach it depends on **people who may talk to it** and **Where it responds**.

- Messages in a 1:1 chat with the Crew's account
- In group chats and multi-person chats, messages that mention the Crew or quote one of its messages (every message, in a group set to **Everything**)
- Images, videos, audio, and files on messages

In group chats and multi-person chats, LINE tells Cockpit who sent a message only when it was sent from LINE on iOS or Android. A message without a sender does not reach the Crew. Only one LINE Official Account can be in a group chat at a time, so only one Crew can be in it.

Messages sent while Cockpit was closed reach the Crew the next time Cockpit runs, as long as AGI Lab still holds them. LINE does not let the Crew read past messages, so nothing else can be read again. **Edits and unsent messages do not reach the Crew.** To change or cancel a request, write a new message.

### How the Crew replies in LINE

- The Crew answers with LINE's reply, which is free. LINE takes a reply only shortly after the message, usually within about a minute
- After that, and when the Crew posts on its own, it sends a push message. **Push messages count toward the account's monthly message limit, once for each person in the chat.** A push message into a group chat of 10 people counts as 10
- When the month's messages are used up, push messages are refused with "This LINE Official Account has used up the messages it can send this month, …". Replies to new messages still go out
- When LINE does not answer whether a message was sent, Cockpit does not send it again, so it is never sent twice
- In group chats, the reply quotes the message it answers. In 1:1 chats, LINE shows a loading animation while the Crew works
- Text is sent as it is; LINE does not show formatting such as bold
- In 1:1, group, and multi-person chats, the Crew can also send cards and buttons. Cards that follow one another appear side by side, up to 12, and you swipe through them. Tables and charts appear as images, up to 4 per post. A set of buttons has up to 25, with labels of up to 40 characters
- When you press a button, its label appears in the chat as your message. As with messages, whether the press reaches the Crew depends on **people who may talk to it** and **Where it responds**. A press by someone the button is not for, or one whose sender LINE does not tell, does not reach the Crew either. LINE does not let the Crew take buttons off later, so they stay, and each press by someone who may press them reaches the Crew
- In 1:1, group, and multi-person chats, the Crew can send JPEG and PNG images, with text or alone. An image can be up to 10 MB and 40 million pixels. One send carries up to 5 messages, counting each image, each run of cards side by side, each set of buttons, and each 5,000 characters of text as one; over that, nothing is sent. These 5 are not the monthly message count: a push message counts once for each person in the chat, however many images or cards it carries. In group and multi-person chats, a reply quotes the message it answers with the first part of its text; LINE cannot quote with an image, so a reply of images alone has no quote. AGI Lab holds the images, also those on cards, for 24 hours so that LINE can load them. Files other than JPEG and PNG images are not sent
- There are no threads or reactions, and the Crew cannot edit or delete what it sent. Ask DMs are not sent in LINE; answer Asks in Cockpit

### Verification scope for LINE images

Image delivery in 1:1 and group chats and the 24-hour image expiry have been verified. Multi-person chat image delivery has automated mock coverage only; it has not been verified in a real LINE chat.

The monthly message limit depends on the account's plan (prices before tax, as of December 2026; check LINE's own pages for the latest):

| Plan | Monthly fee | Messages included | More messages |
| --- | --- | --- | --- |
| Communication plan | Free | 200 | Cannot be sent |
| Light plan | ¥5,000 | 5,000 | Cannot be sent |
| Standard plan | ¥15,000 | 30,000 | Up to about ¥3 each |

Replies, chats in LINE Official Account Manager, and greeting and auto-reply messages are not counted. A new account starts on the Communication plan.

## Google Chat: switch an existing connection

Google Chat is an AGI Lab member feature. Each Crew has its own Chat app and service account in its own Google Cloud project. For initial setup, follow the [Google Chat reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/crew#on-google-chat). The setup walkthroughs and comparison tables elsewhere on this page cover Discord, Slack, and Chatwork.

As of v5.0.0, Google Chat self-registration is unavailable: the AGI Backend self-registration endpoint remains closed. A switch that needs it stops as unavailable/off (`wif_unavailable`); installing this release does not enable it. Real Google Chat verification remains pending.

An existing Google Chat connection continues using the owner's Google sign-in until you explicitly switch it. Under **Connection → Google Chat**, open the credentials step and choose **Switch to the new method**, then confirm. The CLI equivalent is `cockpit crew setup googlechat <crew> --migrate`.

The operator-registered path uses your AGI Lab sign-in and requires AGI Lab to register and approve that connection. It stops until approval is complete. After switching, periodic Google re-sign-in is no longer needed, and Cockpit never automatically returns to the original method, even if the new one fails. Restarting preserves the choice. The existing project, Chat app, service account, people, places, and messages remain.

Use **Check again** (`cockpit crew setup googlechat <crew> --check`) to review the connection's method, last check, and stop reason. Sign in to AGI Lab again if requested; for pending approval or a registration update, contact AGI Lab; for Google permission errors, ask your Google administrator to check the service account. Once the cause is fixed and the check succeeds, press **Reconnect** or run `cockpit crew start <crew>`.

Cockpit requests a short-lived, Chat-only Google token for the Crew's service account. The account's actual permissions are controlled at Google. Revoking registration at AGI Lab stops new proofs, but already issued Google tokens remain valid until they expire. Keep the computer's clock automatic. The [Google Chat reference](https://agi-labo.com/en/tools/cockpit/docs/cockpit-cli/reference/crew#on-google-chat) describes the security boundary and recovery details.

## Connect to LINE WORKS

**LINE WORKS is an AGI Lab member feature.** First, sign in to Cockpit with your AGI Lab member account. If you are not a member, a message starting with "LINE WORKS for Crews is an AGI Lab member feature." appears when you paste the values, and it does not connect.

**You need an administrator of your company's LINE WORKS.** The Crew talks in LINE WORKS as a bot made for it, and only an administrator can make the app and the bot and add the bot to the company. Bots work on every LINE WORKS plan, including the free plan. A company can register up to 300 bots.

**The Crew cannot talk in talk rooms that include LINE users or people of other companies.** LINE WORKS does not let bots into such talk rooms (with external LINE WORKS users). It works in 1:1 talks and in talk rooms of your own company.

In the **LINE WORKS** tab, press **Start setup**. At the start of the steps, "Needs a LINE WORKS administrator account. An AGI Lab member feature. Takes about 15 minutes." appears. There are three steps: the app and bot values, the Callback URL, and the owner.

### Ask the Crew to set up LINE WORKS

In the first step, press **Ask (Crew name) to connect**. The Crew makes the app and the bot in its own built-in browser and goes on to set the Callback URL. Asking "Connect yourself to LINE WORKS" as the owner in the Crew's conversation does the same. Follow along in the conversation.

You do these four things:

1. In the Developer Console tab the Crew opens, sign in to LINE WORKS as an administrator. If terms appear, read and accept them. The Crew never receives your sign-in
2. Answer the one Ask the Crew sends before it makes the app and the bot
3. From your own LINE WORKS account, send the bot one message in a 1:1 talk
4. Press **Yes, it's me** in Cockpit

If the owner is not an administrator, have an administrator make the app and the bot, and paste the values with the steps below. The Crew never reissues the private key of an existing app. Use the steps below too for an app whose key was already issued, or when the values cannot be read from the page.

Cockpit itself reads the values from that Developer Console tab. For how the values are handled and when the private key file stays on your computer, see [Security and data](https://agi-labo.com/en/tools/cockpit/docs/security-and-data#read-line-works-values-from-the-crews-browser).

To do it yourself, start from step 1 below.

### 1. Make the Crew's app and “Bot” and paste their values

An administrator of your LINE WORKS does this part in LINE WORKS's screens.

1. Open the Developer Console with **Open LINE WORKS Developer Console**. Under **API › ClientApp**, press **Add app** and make an app for the Crew. Add the OAuth scopes `bot` and `user.read`, and copy the **Client ID** and **Client Secret**. Issue a **Service Account** and download its **Private Key** (a `.key` file)
2. In the Developer Console, under **Bot**, press **Register**. Enter the bot's name and description and choose its administrator. To use it in talk rooms with several people, allow inviting it to talk rooms under **Bot policy**. Leave **Callback URL** off for now; Cockpit gives the address in the next step. Save, then copy the **Bot ID** and **Bot Secret**
3. Open the Admin console with **Open LINE WORKS Admin console**. Under **Service › Bot**, press **Add bot** and add the bot to your company. Under **Usage permission**, choose who can talk to it. Then open the added bot's **Edit** and set **Public setting** to **Public**. While it is private, members cannot talk to it
4. Go back to Cockpit and fill in the six fields: **Client ID**, **Client Secret**, **Service Account**, **Private key**, **Bot ID**, and **Bot Secret**. Paste the whole private key, including the BEGIN and END lines, or choose the `.key` file with **Choose the key file**. Press **Verify**

If they are correct, "Verified as (name)" appears and you move to the next step. Cockpit keeps the values in this computer's secure storage and gets the access token from LINE WORKS with the Service Account itself, renewing it as needed, so nobody signs in for the Crew.

In the PWA, the values can be sent only when you are connected over HTTPS or Tailscale. Otherwise, continue in the desktop app.

### 2. Let LINE WORKS reach the Crew

LINE WORKS's messages reach Cockpit through AGI Lab. AGI Lab checks each message's signature with the Bot Secret, and passes it on encrypted so that only this computer can read it. In this step, you set the bot's Callback URL to that receiving address.

After "Preparing the receiving address and checking the Crew's “Bot” with LINE WORKS…", the steps appear.

1. In the Developer Console, under **Bot**, choose the Crew's bot and press **Edit**
2. Turn **Callback URL** on. In Cockpit, press **Show the address**, **Copy** the address that appears, and paste it
3. Under the message types members can send, choose at least **Text**. Choose **Image** and **File** too if the Crew should receive them
4. Save. Cockpit checks again every 15 seconds by itself. To check now, press **Check again**

When the Callback URL is right, "The Callback URL is set. In LINE WORKS, send the Crew a message in a 1:1 talk; the setup finishes once AGI Lab receives it…" appears. Send the Crew a message, and "Connected" appears once AGI Lab has received it.

**Only the person setting the Callback URL should handle the receiving address.** Do not leave it in a chat or a note. In the PWA, the address can be shown only over HTTPS or Tailscale.

If the Callback URL points to another service's address, Cockpit says so with its host. Replacing it with the Crew's address means that service no longer gets this bot's messages.

### 3. Talk to it yourself

The screen says **Make yourself the owner**.

Last, the person who will be the owner opens a 1:1 talk with the bot from their own LINE WORKS account and sends it a message. LINE WORKS has no invitation link; if you cannot find the bot, check that an administrator added it and that you may use it. As with a DM in the other chats, the first person to send one becomes the candidate. For the rest, see [Choose an owner](#choose-an-owner).

### What reaches the Crew in LINE WORKS

These messages reach the Crew. As in the other chats, whether they reach it depends on **people who may talk to it** and **Where it responds**.

- Messages in a 1:1 talk with the bot
- In talk rooms the bot was invited to, messages that mention it with @ and its name (every message, in a talk room set to **Everything**)
- Images and files on messages

Stamps and other kinds of messages do not reach the Crew. Messages sent while Cockpit was closed reach the Crew the next time Cockpit runs, as long as AGI Lab still holds them. LINE WORKS does not let a bot read past messages, so nothing else can be read again.

### How the Crew replies in LINE WORKS

- The Crew posts its replies as normal messages in the same 1:1 talk or talk room
- A message holds up to 2,000 characters. Text is sent as it is; formatting such as bold is not shown
- Files, tables, charts, cards, and buttons are not sent
- There are no threads or reactions, and the Crew cannot edit or delete what it sent
- Ask DMs are not sent in LINE WORKS; answer Asks in Cockpit. A person waiting for approval gets no ⏳
- When LINE WORKS does not answer whether a message was sent, Cockpit does not send it again, so it is never sent twice
- LINE WORKS limits each API to 60 requests a minute on the free plan and 240 on the Standard and Advanced plans. Past that, LINE WORKS refuses the Crew's requests for a short while

### When LINE WORKS does not connect

| Message | What to do |
| --- | --- |
| "LINE WORKS did not accept these values. …" | Copy the Client ID, Client Secret, Service Account, and private key again from the Crew's app, and check that the app has the `bot` and `user.read` scopes |
| "The Crew's app lacks the OAuth scope “bot” or “user.read”. …" | Add both scopes to the app in the Developer Console, then try again |
| "LINE WORKS has no “Bot” with this “Bot ID” that the Crew's app can use. …" | Check the Bot ID in the Developer Console, and connect LINE WORKS again |
| "The Callback URL is off or empty. …" | Set the Callback URL to the address Cockpit shows |
| "The Callback URL is filled in but turned off. …" | Turn Callback URL on and save |
| "Members cannot send the Crew text messages yet. …" | Choose **Text** under the message types members can send, and save |
| "AGI Lab turned away a callback from LINE WORKS because its signature did not match the “Bot Secret”. …" | The Bot Secret may have been issued again. Connect LINE WORKS again with the current one |
| "The receiving address is gone from AGI Lab. …" | Retry to make a new address, and change the bot's Callback URL to it |

### Points to watch in LINE WORKS

- **Each Crew needs its own bot.** A bot already used by another Crew is refused with "This LINE WORKS bot is already used by another Crew."
- **When you connect it yourself, set the Callback URL by hand.** When you ask the Crew, it sets the URL in its own built-in browser. If the bot already has another Callback URL, the Crew leaves it as it is and asks the owner. To replace it, the owner pastes the address in the Developer Console
- When you disconnect LINE WORKS, the receiving address at AGI Lab is deleted, and the Callback URL stops working. The app, Service Account, and bot stay; turn off the Callback URL or delete the bot in the Developer Console when you no longer need them
- Cockpit does not change the bot's name, picture, or description. Change them in the Developer Console

## Choose an owner

For both Discord and Slack, in the last step, the person who will be the owner sends a DM to the Crew from their own account. Only that person can do this. In Slack, reply to the DM the Crew sent, or find the Crew by name and send it a message.

When the DM arrives, Cockpit shows "🔔 A DM arrived from (name). Is this you?"

- If it is you, press **Yes, it's me**. That person becomes the owner, and the connection is complete
- If it is someone else, press **Someone else** and wait for the next DM
- To go on without choosing an owner, press **Continue without an owner**

**Before pressing Yes, it's me, check that the ID next to the name is yours.** Anyone can change their name.

Only people who send the Crew a DM during this step can become the owner. Just mentioning it in a channel does not make someone a candidate. You can add or remove owners later. For details, see [People and places](https://agi-labo.com/en/tools/cockpit/docs/crew-people).

**In Chatwork, the owner is chosen by a contact request instead of a DM.** While waiting, "Waiting for a contact request…" appears. The first person to send a request becomes the candidate. When you press **Yes, it's me**, that person becomes the owner and Cockpit approves the request. Requests from other people go to **Waiting for approval**.

**In LINE, the owner is chosen by a message in a 1:1 chat.** Add the Crew as a friend with **Add (name) as a friend** and send it a message. As with a DM, the first person to send one becomes the candidate.

## Ask the Crew to connect

You can also ask the Crew to "connect to Discord." However, a person still does the parts only a person can do.

| Step | Who does it |
| --- | --- |
| Create the app and get the token | A person. The Crew walks them through it |
| Hand over the token | A person. The Crew shows a secure input field, and the person pastes the token there |
| The Slack line and code | A person, in Cockpit's settings screen |
| Make the Crew's LINE WORKS app and bot | The Crew, in its own built-in browser. The owner, as an administrator, signs in and confirms before anything is made. If the owner is not an administrator, an administrator makes them |
| Hand over the LINE WORKS values | Cockpit reads them from the Developer Console in the Crew's browser. If it cannot, the Crew shows a secure input field with the six values, and a person pastes them there |
| The LINE WORKS Callback URL | The Crew sets it when it connected from its own browser. Otherwise, or to replace another address, the owner sets the address Cockpit shows in the Developer Console |
| Make the Crew's Chatwork account | A person. Only a person can complete the identity checks when signing up |
| Hand over the Chatwork API token | A person. The Crew shows a secure input field, and the person pastes the token there |
| The Chatwork webhook | The owner, in Cockpit's settings screen. The Crew cannot do it |
| Make the Crew's LINE Official Account | A person, signed in to LINE as themselves |
| Hand over the LINE channel ID and channel secret | A person. The Crew shows a secure input field with both, and the person pastes them there |
| The LINE webhook | Cockpit sets it. It replaces a webhook another service uses only when the owner presses **Replace the webhook** or asks for it |
| Settings on LINE’s pages (Use webhook, greeting and auto-reply messages, group chats) | Opened in the default browser from the screen, or in the built-in browser from a task. The owner signs in, completes MFA, and gives consent |
| Invite it to a server | A person who can manage the server. The Crew can hand over the invite link |
| Choose an owner | The person who will be the owner sends a DM themselves (in Chatwork, a contact request; in LINE, a message after adding the Crew as a friend) and presses **Yes, it's me** in Cockpit |

The secure input field appears in the same places as Asks: on Desktop, in its dedicated window and the Ask tab of the right side panel; in the PWA, in **Inbox**. You can paste in the PWA only when connected over HTTPS. When you paste the token and press **Connect with this token**, Cockpit checks the token and stores it in this computer's secure storage.

**The token never reaches the Crew.** The Crew is told only whether it connected or where it failed. Do not write a token in a chat or in your conversation with the Crew.

The Crew can show the input field only when an owner asked for it.

## After connecting

After you connect, the **Connection** tab shows these rows.

| Row | What you can do |
| --- | --- |
| State | Shows **Connected**, **Reconnecting**, **Error**, **Stopped**, and so on, with an explanation of any error |
| **Servers** (in Slack, **Workspace**; in Chatwork, **Organization**) | Where the Crew is. In Discord, **Copy invite link** lets you invite it to other servers too |
| Credentials | **Change** lets you paste a new token. The people who may talk to it and the places it responds stay as they are |
| **Disconnect** | Deletes the credentials and the settings for people and places. The Discord or Slack app and the Crew's Chatwork account stay |

When you disconnect Chatwork, the receiving address at AGI Lab is also deleted and the webhook stops working. Delete the Chatwork webhook on the Chatwork side too.

Cockpit does not change the name, icon, or profile of the Crew's Chatwork account. Change them in Chatwork.

In LINE, **Copy friend link** gives the link that adds the Crew as a friend. When you disconnect LINE, Cockpit puts back the webhook URL it replaced (unless it was changed in the meantime), deletes the receiving address at AGI Lab, and revokes its channel access token. The LINE Official Account stays. Cockpit does not change its name, icon, or profile; change them in LINE Official Account Manager.

In Discord, to let the Crew notify @everyone, @here, and roles, give the Crew's role the "Mention @everyone, @here, and All Roles" permission in the server settings, or invite it again with the invite link.

## When it does not connect

Tell the cause from what the **Connection** tab shows.

| Message | What to do |
| --- | --- |
| "The token is invalid. Paste a new one with Change under the credentials." | Issue the token again with Reset Token in Discord, or on the "Install App" page in Slack, and paste it |
| "Paste a token reissued with Reset Token in the Developer Portal." | The token you pasted is old or wrong. Issue it again with Reset Token |
| "Cockpit could not turn on Message Content Intent. …" | Turn it on yourself in the Developer Portal, save, and press **Verify** again |
| "Message Content Intent is off. …" | Likewise, turn it on, save, and press **Reconnect** |
| "Discord refused the connection. …" | Check the token and the Developer Portal settings, then press **Reconnect** |
| "This app is used for Ask relay. …" or "This app is used by the Crew "(name)". …" | Create a different app and use its token |
| "The connection to Discord dropped. Reconnecting…" (in Slack, "The connection to Slack…") | Cockpit reconnects by itself. Wait |
| The state is **Stopped** | The Crew is stopped. Press **Start and reconnect** |
| "Not in any server yet" | Add the Crew to a server with the invite link |
| "Slack did not accept that code. …" | Paste the code again instead of typing it. If the line expired, get a new line |
| "The Slack CLI could not run on this computer. …" or "Cockpit could not download the Slack CLI. …" | Check the network and try again, or create the app by hand |
| "Your workspace needs an admin to approve this app. …" | Ask your admin, or create the app by hand |
| "The App-Level token (xapp-) and the OAuth token (xoxb-) are not from the same Slack app, so the Crew stopped listening. …" | Copy both from the same app and paste them again |
| "Socket Mode is off for this Slack app. …" | Turn on Socket Mode in the Slack app's settings and press **Reconnect** |
| "This Slack app was removed from the workspace. …" | Set up the connection again |
| "The Crew has not joined this channel" | Send `/invite @(Slack handle)` in that channel |
| "Chatwork did not accept this API token. …" | Copy it again from API Token in the integration settings of the Crew's account and paste it |
| "Receiving from Chatwork is an AGI Lab member feature. …" | Become an AGI Lab member, then try again |
| "You are signed out of AGI Lab. …" | Sign in to AGI Lab in Cockpit, then try again |
| "AGI Lab did not accept this token. …" | Copy the token shown on the webhook's screen in Chatwork as it is, and paste it again |
| "The receiving address is gone from AGI Lab. …" | Retry to make a new address. Change the URL of the Chatwork webhook to the new address. In LINE, Cockpit points the webhook to the new address itself |
| "LINE did not accept this channel ID and channel secret. …" | Copy both again from **Basic settings** of the Crew's Messaging API channel and paste them |
| "LINE for Crews is an AGI Lab member feature. …" or "Receiving from LINE is an AGI Lab member feature. …" | Become an AGI Lab member, then try again |
| "This channel's webhook already sends to another service (…). …" | Press **Replace the webhook** only if that service may stop getting this account's messages |
| "The webhook is set, but Use webhook is off. …" | Turn on **Use webhook** in the Messaging API tab of the channel and press **Check again** |
| "LINE's test reached AGI Lab, but AGI Lab has not yet confirmed a webhook signed with this channel secret. …" or "AGI Lab turned away a webhook from LINE because its signature did not match the channel secret. …" | The channel secret may have been issued again. Connect LINE again with the current one |
| "This LINE Official Account has used up the messages it can send this month, …" | Replies to new messages still go out. To send push messages, change the plan or wait until next month |

When the token of a Slack app Cockpit created stops working, **Connect the Slack app again** appears. Press it and Cockpit gets a new token. If the app no longer exists in Slack, Cockpit creates a new app. **A new app has a different Slack ID, so you need to invite it to your channels again with `/invite`.** The channels to invite it to again are shown on screen.

For how to fix missing channel permissions, see [People and places](https://agi-labo.com/en/tools/cockpit/docs/crew-people). For anything else, see [Troubleshooting](https://agi-labo.com/en/tools/cockpit/docs/crew-trouble).

## How the chats differ

| | Discord | Slack | Chatwork |
| --- | --- | --- | --- |
| Who can use it | Anyone | Anyone | AGI Lab members |
| The Crew's account | A person creates an app in the Developer Portal and pastes the token | Cockpit creates the app (you can also create it by hand) | A person makes an account just for the Crew and pastes its API token |
| Joining a server or workspace | With the invite link. Needs permission to manage the server | Joins when connected. There is no invite link | No invitation step. You create a webhook instead |
| Talking in a channel or room | The Crew only needs permissions in the channel | Invite it with `/invite` in the channel | The Crew's account only needs to be a member of the room (read-only does not work) |
| Replies to mentions | Replies in a new thread | Replies in the thread of that message (the same in DMs) | Replies with a Chatwork reply. There are no threads |
| Threads in channels set to **Everything** | At first, threads the Crew created use **Read the room** (members only; works as mention-only otherwise), and threads it joined later need a mention | Arrive without a mention | There are no threads |
| Replies to the Crew's messages | Treated the same as a mention | Not treated as a mention | Treated the same as a mention |
| Notifying many people at once from the Crew | @everyone, @here, roles | @channel, @here, user groups | TO ALL |
| While working | Shows the typing indicator | Shows one line in the thread with the kind of work it is doing now | Nothing |
| Name used for mentions | The Crew's name | **Slack handle (letters and numbers)** | Choose the Crew's account as the TO recipient |
| When it asks you to choose | Buttons | Buttons | Reply with a number from the numbered list |

In Discord, mentions of the Crew's own role also reach the Crew as a mention of it. To add many people who may talk to it at once, use roles and everyone in the server (@everyone) in Discord, and user groups and everyone in the workspace (not including guests and external people) in Slack.

Slack also differs in these ways.

- Editing or deleting a message does not reach the Crew. To change or cancel a request, write a new message
- In group DMs, only messages that mention the Crew reach it
- Go through the Slack connection steps on the computer where Cockpit is running. In the PWA, you can only see the progress

How Chatwork differs is summarized in [What reaches the Crew in Chatwork](#what-reaches-the-crew-in-chatwork) and [How the Crew replies in Chatwork](#how-the-crew-replies-in-chatwork). How LINE differs is summarized in [What reaches the Crew in LINE](#what-reaches-the-crew-in-line) and [How the Crew replies in LINE](#how-the-crew-replies-in-line).

## Common pitfalls

- **In Slack, the Crew appears online even when Cockpit is not running.** Slack's settings only make it look that way. It can reply only while Cockpit is running
- **Nothing reaches the Crew from a Slack channel until you invite it with `/invite`.** Adding the channel to **Where it responds** is not enough until you invite it
- **Adding the Crew to a Discord server needs permission to manage the server.** If you are not an admin, give the invite link to an admin
- **An app used for Ask notifications cannot be used for a Crew.** The reverse is also true
- Disconnecting leaves the Discord or Slack app in place. If you no longer need it, delete it on the Discord or Slack side
- **Chatwork needs an account just for the Crew.** The Crew talks as the account whose API token you pasted. Do not paste the token of your own account
- **The Chatwork webhook event is "Account event".** Stay signed in as the Crew's account when you create it
- When you disconnect Chatwork, delete the Chatwork webhook too
- **LINE needs a LINE Official Account just for the Crew.** A personal LINE account cannot be used
- **In LINE, push messages count toward the monthly message limit.** A reply shortly after a message is free, while a push message into a group chat counts once for each person in it
- **The Crew cannot join LINE group chats until Allow bot to join group chats is on.** It is off at first
- Turn off greeting and auto-reply messages in LINE Official Account Manager, or the account answers besides the Crew

## Choose an existing Chatwork contact as owner

At the owner step of initial setup, choose yourself from **Existing contacts** if you are already a contact of the Crew's account. No new contact request or DM is needed. Otherwise, use the request procedure above. Appearing in the list does not itself grant permission.

Slack threads inside a DM use the same Crew session as the DM itself. When Discord refuses a DM, `dm_closed` includes Discord's reason code, such as 50007, separately from a connection-wide permission failure.

## Related pages

- [People and places](https://agi-labo.com/en/tools/cockpit/docs/crew-people)
- [Asks and Crews](https://agi-labo.com/en/tools/cockpit/docs/crew-ask)
- [Create your first Crew](https://agi-labo.com/en/tools/cockpit/docs/crew-first)
- [Troubleshooting](https://agi-labo.com/en/tools/cockpit/docs/crew-trouble)
- [Ask](https://agi-labo.com/en/tools/cockpit/docs/ask)
