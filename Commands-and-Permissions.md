# Commands

| Command                                    | Description                                       | Permission            |
|:-------------------------------------------|:--------------------------------------------------|:----------------------|
| `/lifereload`                              | Reloads the config, messages, and data files      | `limitedlives.reload` |
| `/lives get [player]`                      | View the number of lives a player has             |                       |
| `/lives <set/add/remove> <lives> [player]` | Sets/adds/removes the specified lives of a player |                       |

# Permissions

| Permission                  | Description                                               | Default |
|:----------------------------|:----------------------------------------------------------|:--------|
| `limitedlives.reload`       | Allows the player to use `/lifereload`                    | `op`    |
| `limitedlives.get.self`     | Allows the player to use `/lives get`                     | `op`    |
| `limitedlives.get.other`    | Allows the player to use `/lives get <player>`            | `op`    |
| `limitedlives.set.self`     | Allows the player to use `/lives set <lives>`             | `op`    |
| `limitedlives.set.other`    | Allows the player to use `/lives set <lives> <player>`    | `op`    |
| `limitedlives.add.self`     | Allows the player to use `/lives add <lives>`             | `op`    |
| `limitedlives.add.other`    | Allows the player to use `/lives add <lives> <player>`    | `op`    |
| `limitedlives.remove.self`  | Allows the player to use `/lives remove <lives>`          | `op`    |
| `limitedlives.remove.other` | Allows the player to use `/lives remove <lives> <player>` | `op`    |