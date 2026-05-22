# Commands

See https://github.com/srnyx/annoying-api/wiki/Commands for what `<selector: X>` means!

| Command | Description | Permission |
|:--------|:------------|:-----------|
| `/lifereload` | Reloads the config, messages, and data files | `limitedlives.reload` |
| `/lives convert hardcorelivesplugin` | Converts data from [Hardcore Lives Plugin](https://spigotmc.org/resources/79254) to Limited Lives | `limitedlives.convert` |
| `/lives get` | Get your own amount of lives left | `limitedlives.get.self` |
| `/lives get <selector: players>` | Get another player's amount of lives left | `limitedlives.get.other` |
| `/lives set <lives>` | Set your own lives | `limitedlives.set.self` |
| `/lives set <lives> <selector: players>` | Set someone else's lives | `limitedlives.set.other` |
| `/lives add <lives>` | Add lives to yourself | `limitedlives.add.self` |
| `/lives add <lives> <selector: players>` | Add lives to someone else | `limitedlives.add.other` |
| `/lives remove <lives>` | Remove lives from yourself | `limitedlives.remove.self` |
| `/lives remove <lives> <selector: players>` | Remove lives from someone else | `limitedlives.remove.other` |
| `/lives withdraw <lives>` | Withdraw lives from yourself as items | `limitedlives.withdraw.self` |
| `/lives withdraw <lives> <selector: players>` | Withdraw someone else's lives as items | `limitedlives.withdraw.other` |
| `/lives give <lives> <selector: players>` | Transfer X lives from yourself to someone else | `limitedlives.give` |

# Permissions

| Permission                    | Description                                              | Default |
|:------------------------------|:---------------------------------------------------------|:--------|
| `limitedlives.bypass`         | Player will bypass the lives system (i.e. infinite lives) | `false` |
| `limitedlives.max.#`          | Gives the player their own specific max lives            | `false` |
| `limitedlives.reload`         | Allows the player to use `/lifereload`                   | `op`    |
| `limitedlives.convert`        | Allows the player to use `/lives convert`                | `op`    |
| `limitedlives.get.self`       | Allows the player to use `/lives get` on themselves      | `op`    |
| `limitedlives.get.other`      | Allows the player to use `/lives get` on others          | `op`    |
| `limitedlives.set.self`       | Allows the player to use `/lives set` on themselves      | `op`    |
| `limitedlives.set.other`      | Allows the player to use `/lives set` on others          | `op`    |
| `limitedlives.add.self`       | Allows the player to use `/lives add` on themselves      | `op`    |
| `limitedlives.add.other`      | Allows the player to use `/lives add` on others          | `op`    |
| `limitedlives.remove.self`    | Allows the player to use `/lives remove` on themselves   | `op`    |
| `limitedlives.remove.other`   | Allows the player to use `/lives remove` on others       | `op`    |
| `limitedlives.withdraw.self`  | Allows the player to use `/lives withdraw` on themselves | `op`    |
| `limitedlives.withdraw.other` | Allows the player to use `/lives withdraw` on others     | `op`    |
| `limitedlives.give`           | Allows the player to use `/lives give`                   | `op`    |