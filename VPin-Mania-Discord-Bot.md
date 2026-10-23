<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/mania/mania.png?raw=true" width="100">

The **VPin Mania Discord Bot** is a community bot that is hosted by [VPin Mania](https://github.com/syd711/vpin-studio/wiki/Mania).
Unlike the [VPin Studio Discord bot](https://github.com/syd711/vpin-studio/wiki/Discord-Integration), you don't have to
create your own Discord application or bot token: a Discord server admin adds the bot once, and every member with a
linked VPin Mania account can use it.

The bot offers two features:

- **Now Playing** - when a member starts a table on their cabinet, the bot posts the table into a configured channel.
  When the table is exited, the message is updated with the play duration.
- **Challenges** - the server admin creates a challenge for a table and a duration. Every linked member who plays the
  table during the challenge automatically takes part and the leaderboard in Discord is updated with every new score.

## How It Works

```
VPin Studio (cabinet)            VPin Mania (app.vpin-mania.net)          Discord server
─────────────────────            ───────────────────────────────          ──────────────
table started         ───────►   active table + start time       ───────► "Now Playing" message
table exited          ───────►   play duration                   ───────► message updated
new highscore         ───────►   score matches a challenge?      ───────► challenge leaderboard updated
```

The VPin Studio only talks to VPin Mania, using the same authentication as your registered cabinet. The bot token is
kept on the VPin Mania server, there is nothing to configure on your cabinet besides the privacy settings below.

---

## For Discord Server Admins

### Adding the Bot to Your Server

1. Open the invite link: **https://discord.com/oauth2/authorize?client_id=1562837168144253042**
2. Select your Discord server from the dropdown. You need the **Manage Server** permission on that server to see it in
   the list.
3. Confirm the requested permissions and click **Authorize**.

The bot only uses slash commands and channel messages, it does not need administrator rights. Make sure the bot can
**View Channel**, **Send Messages**, **Embed Links** and **Read Message History** in every channel it should post to.
If a channel has permission overwrites (e.g. a read-only announcement channel), add the bot role to that channel.

> Slash commands can take a few minutes to show up after the bot has been added. If they don't appear, restart your
> Discord client.

### Setting up "Now Playing"

Go into the channel where the "Now Playing" messages should appear and run:

```
/nowplaying setup
```

From now on, the bot posts a message into this channel whenever a member of your server starts a table on their
cabinet (provided they have [linked their account and enabled sharing](#for-players)). The message shows the table name,
the wheel or VPS image and a live "started X minutes ago" timestamp. When the table is exited, the message is updated
with the final play duration.

To stop the "Now Playing" posts in a channel, run in that channel:

```
/nowplaying disable
```

You can configure more than one channel, e.g. one per server category.

### Creating a Challenge

Challenges are table competitions that run for a fixed number of days. Only members with the **Manage Server**
permission can create or cancel challenges.

Go into the channel where the challenge should be announced and run:

```
/challenge create table:<table> days:<n> version:<version>
```

| Option | Description |
|---|---|
| `table` | The table to play. Start typing and select the table from the autocomplete list (based on the [Virtual Pinball Spreadsheet](https://virtualpinballspreadsheet.github.io/)). |
| `days` | The duration of the challenge in days. The challenge starts immediately. |
| `version` | The table version. Select it from the autocomplete list after you have selected the table. Scores of different table versions and ROMs are often not comparable, so all players should play the same version. |

The bot posts an announcement together with an (empty) leaderboard. Every time a participant achieves a new highscore
on the challenge table, the leaderboard message is updated. When the challenge has expired, the bot posts the final
results and closes the challenge.

Further commands:

| Command | Who | Description |
|---|---|---|
| `/challenge list` | everyone | Lists the active challenges of this server. |
| `/challenge leaderboard` | everyone | Shows the current leaderboard of a challenge. |
| `/challenge cancel` | admins | Cancels a running challenge. No final results are posted. |

### Tips for Fair Challenges

- **Announce the table version.** Players should install exactly the VPS table version that was selected for the
  challenge.
- **Reset highscores.** Only scores that make it onto the table's local highscore list (often only the top 4 plus the
  Grand Champion) can be detected. Ask your players to back up and reset the highscores of the challenge table before
  they start, see [Highscore Reset and Backup](https://github.com/syd711/vpin-studio/wiki/Highscores#highscore-reset-and-backup).
- **Only new scores count.** Scores achieved before the challenge start are ignored.
- **Table settings can't be verified.** Balls per game, difficulty etc. are trust-based, just like with the
  [Discord Competitions](https://github.com/syd711/vpin-studio/wiki/Competitions#discord-competitions). Mention the
  expected settings in your announcement.

---

## For Players

To show up in "Now Playing" posts and to take part in challenges, you need:

1. a cabinet that is [registered at VPin Mania](https://github.com/syd711/vpin-studio/wiki/Mania#registering-your-cabinet),
2. your VPin Mania account linked to your Discord account,
3. membership on a Discord server that has the bot installed.

### Linking Your Discord Account

1. Log in at https://app.vpin-mania.net/ and open your **Settings**.
2. Click **Connect Discord** and authorize VPin Mania in the Discord dialog.

VPin Mania only requests the `identify` scope, i.e. it only stores your Discord user id and user name. It can't read
your messages or servers. A Discord account can only be linked to one VPin Mania account.

To unlink your account, click **Disconnect Discord** in the same settings.

### Sharing Your Activity ("Now Playing")

Sharing your activity is **disabled by default**. To enable it, open the VPin Studio, click the **VPin Mania** button in
the header toolbar and select **Data & Privacy Settings**. In the section **Discord Settings**, enable
**Share my activity**.

<img src="screenshots/vpin-mania-privacy-settings.png" width="600" />

_Mania Privacy Settings_

When enabled, the table you are currently playing (name, VPS table id and version id) is sent to VPin Mania on every
table start, and the bot posts it on all Discord servers you are a member of that have "Now Playing" configured.
When you exit the table, or your cabinet goes offline, the active table is cleared again.

The table needs to be mapped to a [Virtual Pinball Spreadsheet](https://github.com/syd711/vpin-studio/wiki/Table-Sidebar#virtual-pinball-spreadsheet)
entry, otherwise it can't be identified by VPin Mania.

> **Share my activity** is independent of **Share Activity Status**. The latter only controls whether your VPin Mania
> friends can see the table you are playing, it does not post anything to Discord.

### Taking Part in Challenges

You don't have to register for a challenge. Every linked member of the Discord server takes part automatically as
soon as they play the challenge table. For this to work:

- **Submit All Highscores** must be enabled in the [Mania Privacy Settings](https://github.com/syd711/vpin-studio/wiki/Mania#data-submission),
  because the challenge leaderboard is built from the scores your cabinet submits to VPin Mania.
- The player who achieved the score must be a registered VPin Mania player of your cabinet.
- You should play the table version that was selected for the challenge.
- Use `/challenge list` and `/challenge leaderboard` on the Discord server to see the active challenges and your
  current position.

If you don't want to take part in Discord challenges automatically, disable the corresponding option in your settings
on https://app.vpin-mania.net/.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| The slash commands don't show up. | Wait a few minutes after adding the bot and restart your Discord client. Check that the bot is still a member of the server. |
| "Now Playing" isn't posted. | Check that **Share my activity** is enabled in the Studio, that your Discord account is linked on vpin-mania.net, that `/nowplaying setup` has been run in the channel and that the bot is allowed to post there. |
| The posted table has no image or a wrong name. | Check the VPS mapping of the table in the [Table Sidebar](https://github.com/syd711/vpin-studio/wiki/Table-Sidebar#virtual-pinball-spreadsheet). |
| My score doesn't show up in the challenge leaderboard. | Check that **Submit All Highscores** is enabled, that the score made it onto the local highscore list of the table and that it was achieved after the challenge start. You can trigger a sync for the table in the highscores section of the [Table Sidebar](https://github.com/syd711/vpin-studio/wiki/Table-Sidebar#highscores). |
| `/challenge create` is rejected. | You need the **Manage Server** permission on the Discord server. |
