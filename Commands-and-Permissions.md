# Commands

| Command                        | Description                                  | Permission            |
|:-------------------------------|:---------------------------------------------|:----------------------|
| `/lives [<player>]`            | View the number of lives a player has        | `limitedlives.get`    |
| `/lifereload`                  | Reloads the config, messages, and data files | `limitedlives.reload` |
| `/setlives [<int>] [<player>]` | Sets a player's current number of lives      | `limitedlives.set`    |

# Permissions

| Permission            | Description                            | Default |
|:----------------------|:---------------------------------------|:--------|
| `limitedlives.get`    | Allows the player to use `/lives`      | `op`    |
| `limitedlives.reload` | Allows the player to use `/lifereload` | `op`    |
| `limitedlives.set`    | Allows the player to use `/setlives`   | `op`    |