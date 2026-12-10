The **Achievements** section (left navigation) replaces the former dashboard. It is a port of the
[VPX Achievement Watcher](https://github.com/Mizzlsolti/vpx-achievement-watcher) and tracks achievements for every
table whose ROM has an NVRAM map ([pinmame-nvram-maps](https://github.com/tomlogic/pinmame-nvram-maps)).

The achievements of a table come with VPin Studio: every release contains the achievement rules for all ROMs with an
NVRAM map, so all cabinets have the same achievements for a table. Updates of the NVRAM maps never change existing
achievements; tables whose map was added after the release get their achievements generated on the cabinet.

Achievements are stored with the [VPin Mania](https://github.com/syd711/vpin-studio/wiki/Mania) account of the player.
Players without a VPin Mania account are tracked locally.

## How it works

- When a table is launched (from the frontend or from VPin Studio), VPin Studio reads the audits of the table's `.nv` file.
  When the table is exited (and the game lasted at least 60 seconds), the audits are read again and the
  achievement rules are evaluated.
- Every game is credited to the **[active player](https://github.com/syd711/vpin-studio/wiki/Players#active-player)**,
  if "Track achievements" is enabled for this player (player settings, or VPin Studio preferences > Achievements).
  Otherwise the game is not recorded. Switch the active player before (or during) the game. Games with more than one player only count for the global achievements
  (see [Multiplayer games](https://github.com/syd711/vpin-studio/wiki/Achievements#multiplayer-games)).
- Per-table achievements are created the first time the `.nv` file of a ROM can be read (same rules as the
  Achievement Watcher). There are also 122 global achievements (totals, manufacturers, played tables).
- Players get levels (10 levels, prestige stars every 2,000 achievements) and 33 badges. The playtime badges use the
  play time of the frontend statistics.
- Achievement, badge and level-up notifications are shown on the cabinet (can be switched off).

## Live tracking (VPX 10.8.1+)

VPin Studio preferences > Achievements > **Enable live tracking** (off by default, Windows and 64 bit
VPX only). VPin Studio then installs two VPX plugins and enables them in `VPinballX.ini`:

- the [score-server](https://github.com/superhac/score-server) plugin by superhac, which reports players, balls,
  scores and the live NVRAM while a table is played
- the PinMAME plugin of VPX with an additional interface the score-server needs. The original PinMAME plugin is
  backed up (`plugin-pinmame64.dll.studio-original`) and restored when the live tracking is switched off.

With the plugins:

- every pinball game is evaluated on its own when it ends, not the whole table session
- achievements unlock during the game (single player games, from ball 2 on, checked every 2 seconds)
- multiplayer games are detected by the plugin (more reliable than the NVRAM maps); per-table achievements are not
  evaluated for them
- the **Played games** dialog shows the best ball (Power highlight) and the scores of all players

### Live tracking and the active player

Live achievements are credited to the player who is active when they unlock: they are stored right away and the
notification on the cabinet shows that player. Switching the active player during the game still moves the game to
the new player:

- the achievements already unlocked in this game are moved to the new active player
- an achievement is dropped instead if the new player already has it or does not track achievements
- the evaluation at the end of the game (tallies, remaining achievements) is credited to the player active then

So the player who is active when the game ends gets the whole game, no matter who was active at its start. The
notifications shown before the switch still named the previous player.

The plugins are built for one VPX version (`.github/workflows/build-vpx-plugins.yml`, released as
`vpx-plugins-*` pre-releases of the VPin Studio repository). Nothing is changed while VPX is running; the installation
is done after VPX was closed. When a VPX update replaces the PinMAME plugin with a newer official one, the live
tracking stays off until a plugin build for that version is released. A VPX update into the same folder (e.g. 10.8.1 to
10.9) leaves the old score-server plugin in place, which crashes the new VPX on every table start: VPin Studio checks
this on startup and uninstalls a plugin that was built for another VPX version. Without the plugins (or when they are not
connected), tables are tracked as described above.

## Multiplayer games

The NVRAM audits are totals of the whole machine, they cannot tell which player did what. So games with more than
one player are handled differently:

| | Single player game | Multiplayer game |
|---|---|---|
| Global achievements (totals, play time, played tables, manufacturers, …) | ✅ | ✅ |
| Per-table achievements | ✅ | ❌ not evaluated |
| Best values per table (progress towards per-table achievements) | ✅ | ❌ not updated |
| Achievements during the game (live tracking) | ✅ from ball 2 on | ❌ |

Live achievements start with ball 2 because another player can still join during ball 1; whether the game was a
multiplayer game is checked again when it ends.

How the number of players is detected:

- **With live tracking:** reported by the score-server plugin (the highest player number reported, or the highest
  player who scored any points).
- **Without live tracking:** the `player_count` of the NVRAM map, read from the `.nv` file when the table is exited.
  If the map of the ROM has no player count, the game counts as a single player game. As the whole table session is
  evaluated, only the player count of the last game is known: a 2 player game followed by a single player game in the
  same session counts as a single player game (including the audits of the 2 player game).

A multiplayer game is credited to the active player only: the global achievements are counted, the per-table
achievements are not. The scores of all players are stored with the game and shown in the **Played games** dialog
(live tracking only).

Unlike the Achievement Watcher, VPin Studio does not evaluate per-table achievements for multiplayer games.

## Views

The views show the achievements of the [active player](https://github.com/syd711/vpin-studio/wiki/Players#active-player),
switch the player in the window header to see the achievements of another player.

| Tab | Content |
|---|---|
| Overview | Level, unlocked achievements, cloud rank, recent unlocks, latest scores, cabinet/cloud ranking, badges, closest to unlock |
| Tables | Progress per table (filters: in progress, completed, not started, no NVRAM map), achievements of a table with rarity, cloud top 5. **Played games** lists the tracked games of the table with highlights (Power/Precision/Fun, derived from the audit changes like in the Watcher), the achievements unlocked in that game and all audit changes |
| Badges | Level table, prestige, all badges with progress; choose the badge shown next to your name on the leaderboards |
| Leaderboards | Global top 50 (different achievements) and top 25 per table (VPin Mania) |

## Pause menu

The pause menu has an **Achievements** entry (Preferences > Pause Menu > "Show achievements of the table", on by
default). It shows the progress of the table, the highlights and unlocks of the last tracked game and the next
achievements. It shows the active player and is hidden if the active player does not track achievements.
The running game is evaluated when the table is exited, so it is not part of the view yet. There is no overlay after
the table exit; the existing notifications show new unlocks.

## VPin Mania

Achievements of players linked to a VPin Mania account are uploaded after every game (and with *Sync with cloud*).
VPin Mania computes the rarity of every achievement and the leaderboards. Players without a VPin Mania account are
tracked locally only.

### Reinstalling VPin Studio (e.g. after a broken cabinet)

The achievements of linked players are stored with their VPin Mania account, so a reinstallation does not lose them.
To get them back:

1. Register the new installation with the **same VPin Mania user** and select your **existing cabinet** in the
   registration dialog ("Existing Cabinets"). Do not register a new cabinet: a new cabinet gets new, empty accounts.
2. Create your players again with **exactly the same initials** and make them VPin Mania players. VPin Studio links
   them to the existing accounts of the cabinet (the initials are what identifies the account).
3. With the first synchronization, VPin Studio restores the unlocks from VPin Mania (with their original unlock
   dates), the earned badges and the selected badge.

Only unlocks and badges are restored. The local game history and the progress counters (achievements that count
something, e.g. "play 100 games") start from zero again, because they only count what happened since tracking
started on the cabinet.

Do **not** delete the old cabinet or its players before you reinstall: this deletes the achievements on VPin Mania
(see below).

### Deleting a player

Deleting a player that is linked to VPin Mania deletes the VPin Mania account together with its highscores and all
its achievements. The achievement data of the player in VPin Studio is deleted as well. This cannot be undone: a
player that is created again starts with a new, empty account. Unchecking "VPin Mania player" in the player dialog
deletes the account and its achievements the same way.

If the player was merged with other VPin Mania players, the other players keep their own achievements.

## Migration from the Achievement Watcher

If you used the VPX Achievement Watcher before, you can import its data into VPin Studio once: your achievements,
badges, played tables and progress. You don't lose anything you unlocked with the Watcher.

<img src="https://github.com/syd711/vpin-studio/blob/main/documentation/achievements/migration.png?raw=true" alt="Migrate from VPX Achievement Watcher dialog">

### Before you start

- Make sure the player who should get the data exists in VPin Studio
  ([Players](https://github.com/syd711/vpin-studio/wiki/Players)).
- If the data should be uploaded to VPin Mania, the player must be linked to a VPin Mania account. Players that are
  not linked are shown as *"not linked to VPin Mania"* in the dialog. Their data is only imported locally.
- Look up your **Player ID** (4 letters/digits, e.g. `ab12`) and your **Recovery Key**. Both are shown in the
  Achievement Watcher under **System > General** and are also contained in the Watcher's backup ZIP.

### Open the migration dialog

Open the preferences, go to **VPin Studio Preferences > Achievements** and click **Migrate Achievement Watcher data…** in the
**VPX Achievement Watcher** section.

### Step 1: choose the player

Select the VPin Studio player that should receive the Watcher data.

### Step 2: choose the source

| Source | When to use it | What you need |
|---|---|---|
| **Achievement Watcher cloud** | Your Watcher data was uploaded to the Watcher's cloud. | Player ID and Recovery Key |
| **Local Achievement Watcher installation** | The Watcher is (or was) installed on the cabinet. | The Watcher folder. Player ID and Recovery Key are optional. |

For the local installation, the **Watcher folder** is pre-filled when the Watcher is found in one of its default
locations (e.g. `C:\vPinball\VPX Achievement Watcher`). The folder must exist on the **cabinet**, where the VPin Studio
Server runs, not on the computer running the Studio client.

### Step 3: preview

Click **Preview**. VPin Studio reads the Watcher data without changing anything and shows a summary:

- the Watcher player name and Player ID
- the level, the number of achievements, played tables and badges
- whether the data **will be uploaded to VPin Mania** or **only imported locally**
- warnings, e.g. when the local achievements file was modified outside the Watcher

### Step 4: import

If the preview looks right, click **Import**. The button is only enabled after a successful preview. The result shows
how many achievements were imported and how many already existed.

### What happens during the import

- **Ownership check:** with a Player ID and a Recovery Key, VPin Studio proves once to the Watcher cloud that the
  Player ID is yours (the Watcher's "claim"). This is the only thing written to the Watcher cloud.
  **After that, the Achievement Watcher can no longer upload for this Player ID.**
- **Cloud source:** the import only works if the ownership check succeeds. Otherwise check the Recovery Key.
- **Local source:** the data is always imported locally. It is uploaded to VPin Mania only if the ownership check
  succeeds (Player ID and Recovery Key are read from the installation or taken from the dialog). Otherwise the
  achievements stay on this cabinet.
- Achievements the player already has in VPin Studio are skipped, nothing is duplicated. Badges, played tables and
  progress are merged.
- Per-table achievement rules of the local Watcher installation are imported as well.

### Limitations

- Each Watcher Player ID can only be migrated **once** for a player, and only be imported **once into VPin Mania**.
- If the player is not linked to VPin Mania during the import, the data is only imported locally.

### Troubleshooting

| Message | Solution |
|---|---|
| *The Player ID must have 4 characters (letters and digits).* | Check the Player ID in the Watcher under System > General. |
| *No Achievement Watcher cloud data found for Player ID …* | The Player ID has no cloud data. Try the local installation instead. |
| *The recovery key does not match the Player ID.* | Check the Recovery Key (System > General or the backup ZIP). |
| *The Achievement Watcher cloud could not be reached.* | Check the internet connection of the cabinet and try again. |
| *The Achievement Watcher folder does not exist.* / *No achievements_state.json found in …* | Select the Watcher installation folder on the cabinet. |
| *The Achievement Watcher Player ID … has already been migrated for this player.* | The data has already been imported, nothing to do. |
