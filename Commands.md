The main plugin command name can be changed in the `config.yml`. By default it's `excellentjobs` or `jobs`.

**[]** - Optional, **<>** - Required

Flag **-s** will make silent command execution (target player won't be notified).

* `/jobs [help]` - List of all plugin commands.
* `/jobs reload` - Reload the plugin.
* `/jobs stats <player>` - View [player's] overall job stats.
* `/jobs objectives <job>` - View job objectives.
* `/jobs top <job>` - View job level leaderboard.
* `/jobs reset <job> [player]` - Reset job progress.
* `/jobs menu` - Open jobs GUI.
* `/jobs level <job> <action> <amount> [player] [-s]` - Manage [player's] job levels.
* `/jobs xp <job> <action> <amount> [player] [-s]` - Manage [player's] job XP.
* `/jobs booster [help]` - List of all **booster** sub-commands.
    * `/jobs booster create <player> <booster> <duration> [-s]` - Give personal preconfigured booster to a player.
    * `/jobs booster clear <player> [job] [-s]` - Clear player's personal booster(s).