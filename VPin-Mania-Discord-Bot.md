<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/mania/mania.png?raw=true" width="100">

The **VPin Mania Discord Bot** is a community bot that is hosted by [VPin Mania](https://github.com/syd711/vpin-studio/wiki/Mania).
Unlike the [VPin Studio Discord bot](https://github.com/syd711/vpin-studio/wiki/Discord-Integration), you don't have to
create your own Discord application or bot token: a Discord server admin adds the bot once, and every member with a
linked VPin Mania account can use it.

The bot offers three features:

- **Now Playing** - when a member starts a table on their cabinet, the bot posts the table into a configured channel.
  When the table is exited, the message is updated with the play duration.
- **Challenges** - the server admin creates a challenge for a table, with an end date or open-ended. Every linked member
  who plays the table during the challenge automatically takes part and the leaderboard in Discord is updated with every
  new score.
- **Subscriptions** - the server admin posts a permanent leaderboard of a table into a channel. It shows the top places
  of the regular VPin Mania highscores and is updated whenever they change.

## How It Works

```
VPin Studio (cabinet)            VPin Mania (app.vpin-mania.net)          Discord server
─────────────────────            ───────────────────────────────          ──────────────
table started         ───────►   active table + start time       ───────► "Now Playing" message
table exited          ───────►   play duration                   ───────► message updated
new highscore         ───────►   score matches a challenge?      ───────► challenge leaderboard updated
                                 top places of the table changed? ──────► subscription leaderboard updated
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

A server has one "Now Playing" channel: running `/nowplaying setup` in another channel moves the posts there.
To stop the "Now Playing" posts on your server, run:

```
/nowplaying disable
```

If the channel is deleted or the bot is removed from the server, the setup is removed automatically. Run
`/nowplaying setup` again in a new channel to continue.

### Creating a Challenge

Challenges are table competitions that start immediately and run until their end date, or until an admin finishes
them. Only members with the **Manage Server** permission can create, finish or cancel challenges.

Go into the channel where the challenge should be announced and run:

```
/challenge create table:<table> version:<version> end:<end date>
```

| Option | Description |
|---|---|
| `table` | The table to play. Start typing and select the table from the autocomplete list (based on the [Virtual Pinball Spreadsheet](https://virtualpinballspreadsheet.github.io/)). |
| `version` | The table version. Select it from the autocomplete list after you have selected the table, or select **Any version** to accept scores of all versions. Scores of different table versions and ROMs are often not comparable, so all players should play the same version. |
| `end` | The last day of the challenge. Select a date from the suggestions, or type a date (`YYYY-MM-DD` or `DD.MM.YYYY`) or a number of days, up to 90 days ahead. The challenge ends at the end of that day. Select **No end date** for an open-ended challenge (see below). |

The bot posts an announcement together with an (empty) leaderboard. Every time a participant achieves a new highscore
on the challenge table, the leaderboard message is updated. Three days before the end date, the bot posts a reminder (only for challenges that have been running for more than
three days already).
When the challenge has expired, the bot posts the final results and closes the challenge.

#### Open-ended Challenges

A challenge created with **No end date** runs until an admin finishes it, e.g. for a permanent "table of the month"
leaderboard. Its leaderboard shows _Open-ended, runs until it is finished_, and no reminder is posted. To close it and
announce the winner, run:

```
/challenge finish id:<challenge id>
```

`/challenge finish` also works for challenges with an end date, to end them early.

#### Further Commands

| Command | Who | Description |
|---|---|---|
| `/challenge list` | everyone | Lists the active challenges of this server with their end date. |
| `/challenge leaderboard` | everyone | Shows the current leaderboard of a challenge. This is a snapshot that is not updated. |
| `/challenge finish` | admins | Finishes a running challenge now and posts the final results. |
| `/challenge cancel` | admins | Cancels a running challenge. No final results are posted. |
| `/challenge move` | admins | Moves the leaderboard of a running challenge into another channel, see below. |

#### Moving a Challenge into Another Channel

Only the leaderboard message the bot posted itself is updated. A forwarded or copied leaderboard, or the output of
`/challenge leaderboard`, is not updated. To show a running challenge in another channel, move it:

```
/challenge move id:<challenge id> channel:<channel>
```

Without `channel`, the challenge is moved into the channel where you run the command. The bot posts a new leaderboard
into the new channel and deletes the old leaderboard message. The scores are kept. From then on, the reminder and the
final results are posted into the new channel. [Channel opt-outs](#opting-out-of-challenges) of the new channel apply
to new scores. The bot needs the **Send Messages** and **Embed Links** permissions in the new channel, otherwise the
challenge stays where it is.

#### Deleted Channels and Servers

If the channel of a running challenge is deleted, the challenge is canceled automatically. The same happens to all
running challenges of a server when the server is deleted or the bot is removed from it. This is detected within about
an hour, or right away when the bot fails to update the leaderboard. The scores are kept, so players still find the
challenge in their history on vpin-mania.net.

If only the leaderboard message is deleted, the challenge keeps running and the final results are still posted into the
channel. The leaderboard itself is gone though, use `/challenge leaderboard` to see the current standings.

#### Notifications and Announcement Channels

A challenge doesn't flood your members with notifications. New scores only **edit** the existing leaderboard message,
and Discord never notifies about edits. The players mentioned on the leaderboard are not pinged either.
Only three new messages are posted per challenge:

1. the announcement with the leaderboard when the challenge is created,
2. the reminder three days before the end (if any),
3. the final results, which ping only the winner.

Whether members get a notification for these messages depends only on their notification settings for the channel,
taking part in the challenge doesn't change this.

Challenges can also be created in an **announcement channel**. Note that:

- The bot needs the **Send Messages** and **Embed Links** permissions in that channel, which are usually restricted to
  moderators.
- The bot doesn't publish its messages, so servers that follow the channel don't receive them. Publishing the
  leaderboard manually doesn't help either: the copy on the following servers doesn't receive the leaderboard updates.

### Creating a Subscription

A subscription monitors the VPin Mania highscores of a table. Unlike a challenge, it has no duration and no own
scores: it shows the regular VPin Mania leaderboard of the table, the same one you see on https://app.vpin-mania.net/.
Every score that is submitted to VPin Mania counts, no matter when it was achieved and whether the player is a member of
your Discord server. Only members with the **Manage Server** permission can create or delete subscriptions.

Go into the channel where the leaderboard should be posted and run:

```
/subscription create table:<table> version:<version> places:<number of places>
```

| Option | Description |
|---|---|
| `table` | The table to monitor. Start typing and select the table from the autocomplete list. |
| `version` | The table version. Select it from the autocomplete list after you have selected the table, or select **Any version** to combine the scores of all versions. With **Any version**, every player is listed once with their best score of all versions. |
| `places` | Optional, the number of places shown on the leaderboard, from 3 to 25. The default is 10. |

The bot posts the leaderboard with the current top places. Whenever they change (a new score makes it into the top
places, a player improves or a score is removed), the bot edits the message. The footer shows when the top places last
changed. Like challenge leaderboards, the updates only edit the message, so nobody gets notified and nobody is pinged.
Players are listed with their VPin Mania player name, linking a Discord account is not needed.

Only scores that are also visible on the VPin Mania website are shown: scores of hidden or blocked players and denied
scores don't show up.

If a cabinet owner enabled **Merge players with the same initials on my cabinets** in the VPin Mania settings, the
player is listed only once, with their best score from all of the owner's cabinets.

A server can have up to 25 subscriptions, and a channel can only have one subscription per table and version.

| Command | Who | Description |
|---|---|---|
| `/subscription list` | everyone | Lists the subscriptions of this server with their channel. |
| `/subscription delete` | admins | Stops a subscription. The leaderboard message is kept, but marked as stopped and no longer updated. |

If the leaderboard message or its channel is deleted, the subscription is stopped automatically. The same happens to all
subscriptions of a server when the server is deleted or the bot is removed from it. A stopped subscription no longer
counts towards the limit of 25. If the bot can't post the leaderboard when you create a subscription (e.g. because it
is missing permissions in the channel), no subscription is created.

### Tips for Fair Challenges

- **Announce the table version.** Players should install exactly the VPS table version that was selected for the
  challenge.
- **Reset highscores.** Only scores that make it onto the table's local highscore list (often only the top 4 plus the
  Grand Champion) can be detected. Ask your players to back up and reset the highscores of the challenge table before
  they start, see [Highscore Reset and Backup](https://github.com/syd711/vpin-studio/wiki/Highscores#highscore-reset-and-backup).
- **Only new scores count.** Scores achieved before the challenge start are ignored.
- **Table settings can't be verified.** Balls per game, difficulty etc. are trust-based. Mention the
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

To unlink your account, click **Disconnect Discord** in the same settings. This removes the challenge scores of all
players that take part with your Discord account, players with an own Discord account (see below) keep theirs.

### Several Players on One Cabinet

The Discord account you link in your settings belongs to your VPin Mania login, i.e. to the cabinet owner. **All
highscores of all players of your cabinet(s) are posted into Discord challenges under your Discord account**, until an
additional player has linked their own Discord account. When that player wins, you are pinged.

On challenge leaderboards, every entry shows the VPin Mania player first, followed by the Discord account the score
counts with:

```
🥇 1,341,514,140 BAKER (@metalgearcol)
🥈   479,483,380 Tuttiweb1 (@tuttiweb1)
🥉   358,244,190 PPervers (via @GerhardK)
4.   329,222,160 McKrillRoy (via @GerhardK)
```

- `Player (@account)` - the player linked their own Discord account with an invite link.
- `Player (via @owner)` - the player has no Discord account of their own, so the score counts with the Discord
  account of the cabinet owner. In the example, PPervers and McKrillRoy are two different players on @GerhardK's
  cabinet. VPin Mania doesn't know which of your players is "you", so your own player is shown with `via` too.
- `Player` - no Discord account at all, e.g. after the Discord account was unlinked.

The winner announcement at the end of a challenge uses the same format.

Additional players need to link their Discord account separately. They don't need an own VPin Mania login for this:

1. Log in at https://app.vpin-mania.net/ and open **My Cabinet**.
2. Select the player in the **Player Settings**.
3. In the **Discord** section, click **Create Invite Link** and copy the link.
4. Send the link to the player (e.g. as a Discord direct message).
5. The player opens the link, clicks **Link with Discord** and authorizes VPin Mania with **their own** Discord
   account.

> Open the invite link on the player's own device, or log out of Discord in the browser first. If the browser is
> logged in to Discord with your account, Discord shows your account in the authorization dialog. The link refuses
> the cabinet owner's Discord account, so nothing is linked by mistake, and the player can simply try again.

An invite link is valid for 7 days and can be used once. Creating a new link makes the previous one invalid. The
**Discord** section of the player shows the linked Discord account, a pending invite link (to copy it again), and
**Remove Discord Account** / **Cancel Invite**. A Discord account can only be linked to one player of a cabinet.

From then on, the scores of that player count with the player's Discord account:

- The player must be a member of the Discord server of the challenge, your membership doesn't matter for this player.
- The leaderboards of running challenges are updated right away and mention the player's account instead of yours.
  Scores the player already achieved in running challenges are kept.
- The player can check the link with `/mania status`.
- **Participate in Discord challenges** in your settings still turns challenges off for all players of your cabinets.
  Your [server and channel opt-outs](#opting-out-of-challenges) only apply to the players that use your Discord
  account.

#### Only Posting the Scores of Your Own Player

If other people play on your cabinet but don't want to link a Discord account, you can make sure their highscores are
not posted under your Discord name: select the player in **My Cabinet** and uncheck **Post the highscores of this
player into Discord challenges under my Discord account** in the **Discord** section. Do this for every player except
your own main player.

- New highscores of that player are not posted into challenges any more.
- The player's scores already posted under your Discord account are removed from running challenges, the leaderboards
  are updated right away. Finished challenges are not changed.
- If the player links an own Discord account later, their scores count with that account as described above. The
  option only applies while the player has no own Discord account.

If you remove the Discord account of a player, the player takes part with your Discord account again (unless you
unchecked the option above) and keeps their challenge scores. Deleting the player removes the link and the player's challenge scores.

"Now Playing" posts are made per cabinet and always mention the Discord account of the cabinet owner.

### Sharing Your Activity ("Now Playing")

Sharing your activity is **disabled by default**. To enable it, open the VPin Studio, click the **VPin Mania** button in
the header toolbar and select **Data & Privacy Settings**. In the section **Discord Settings**, enable
**Share my activity**.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/mania/discord-privacy.png?raw=true" width="700" />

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
- The player who achieved the score must be a registered VPin Mania player of your cabinet. The score is posted under
  the player's own Discord account if one is linked, otherwise under yours (see
  [Several Players on One Cabinet](#several-players-on-one-cabinet)).
- You should play the table version that was selected for the challenge.
- Use `/challenge list` and `/challenge leaderboard` on the Discord server to see the active challenges and your
  current position.

#### Opting Out of Challenges

You can choose where you take part in challenges in your **Settings** on https://app.vpin-mania.net/ (only shown while
your Discord account is linked):

- **Participate in Discord challenges** - turns challenges off completely, on all Discord servers.
- **Challenge Servers & Channels** - lists the Discord servers with the VPin Mania bot that you are a member of, together
  with the channels that have challenges and how many challenges are running there. Turn off **All challenges** of a
  server, or the switch of a single channel, to stop taking part there.

When you opt out of a server or channel, your scores in its **running** challenges are removed from the leaderboards.
Results of finished challenges are kept. If you turn a server or channel back on, only the scores you achieve from then
on count. Your opt-outs are kept when you disconnect and reconnect your Discord account.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| The slash commands don't show up. | Wait a few minutes after adding the bot and restart your Discord client. Check that the bot is still a member of the server. |
| "Now Playing" isn't posted. | Check that **Share my activity** is enabled in the Studio, that your Discord account is linked on vpin-mania.net, that `/nowplaying setup` has been run in the channel and that the bot is allowed to post there. |
| The posted table has no image or a wrong name. | Check the VPS mapping of the table in the [Table Sidebar](https://github.com/syd711/vpin-studio/wiki/Table-Sidebar#virtual-pinball-spreadsheet). |
| The challenge leaderboard in another channel isn't updated. | Only the leaderboard message the bot posted is updated, forwarded or copied leaderboards and `/challenge leaderboard` are snapshots. Use [`/challenge move`](#moving-a-challenge-into-another-channel) to move the challenge into the other channel. |
| My score doesn't show up in the challenge leaderboard. | Check that **Submit All Highscores** is enabled, that the score made it onto the local highscore list of the table and that it was achieved after the challenge start. Also check in your [settings](#opting-out-of-challenges) that you haven't opted out of the challenges of that server or channel. You can trigger a sync for the table in the highscores section of the [Table Sidebar](https://github.com/syd711/vpin-studio/wiki/Table-Sidebar#highscores). |
| The scores of another player of my cabinet show up under my Discord account. | That's the default: all players use the Discord account of the cabinet owner. Send the player an [invite link](#several-players-on-one-cabinet), or [stop posting that player's scores](#only-posting-the-scores-of-your-own-player). |
| The scores of a player of my cabinet don't show up in a challenge at all. | Check in **My Cabinet** that **Post the highscores of this player into Discord challenges under my Discord account** is checked for that player. |
| The invite link says "This is the Discord account of the cabinet owner". | The browser is logged in to Discord with the owner's account. Open the link on the player's own device or log out of Discord first, then click **Link with Discord** again. |
| The invite link is invalid or has expired. | Invite links are valid for 7 days and can be used once. Create a new one in **My Cabinet**. |
| The scores of a player with an own Discord account don't show up in a challenge. | The player's Discord account must be a member of the challenge's Discord server. |
| A Discord server is missing in **Challenge Servers & Channels**. | Only servers that have the VPin Mania bot installed and that your linked Discord account is a member of are listed. A channel only shows up once a challenge has been created in it. Deleted channels are only listed while you have opted out of them. |
| `/challenge create`, `finish` or `cancel` is rejected. | You need the **Manage Server** permission on the Discord server. |
| A subscription leaderboard doesn't show a score. | The leaderboard shows the regular VPin Mania highscores: check that the score is listed on the table page at https://app.vpin-mania.net/ and that the subscription is for the version the score was achieved with. Removed scores and blocked players can take up to five minutes to disappear from the leaderboard. |
| `/subscription create` or `delete` is rejected. | You need the **Manage Server** permission on the Discord server. |
| A challenge or subscription is gone from `/challenge list` or `/subscription list`. | Its channel was deleted or the bot was removed from the server, see [Deleted Channels and Servers](#deleted-channels-and-servers). |
| An open-ended challenge never ends. | That's intended. Run `/challenge finish id:<challenge id>` to close it and post the results. |
