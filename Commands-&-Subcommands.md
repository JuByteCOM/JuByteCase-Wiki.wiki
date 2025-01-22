**Note:**
- Required arguments are marked with angle brackets - e.g. `<required>`.
- Optional arguments are marked with square brackets - e.g. `[optional]`.

| Command | Description | Permission | Required arguments | Optional arguments |
|---------|-------------|------------|--------------------|--------------------|
| [/case](https://github.com/JuByteCOM/JuByteCase-Wiki/wiki/Commands-&-Subcommands#case) | Shows information about all subcommands | case.use | - | - |
| [/case setcaseblock](https://github.com/JuByteCOM/JuByteCase-Wiki/wiki/Commands-&-Subcommands#case-setcaseblock) | Sets the case block at your player position, the chest faces the direction you are looking | case.setblock | - | - |
| [/case reload](https://github.com/JuByteCOM/JuByteCase-Wiki/wiki/Commands-&-Subcommands#case-reload) | Reloads all configs and database | case.reload | - | - |
| [/case add](https://github.com/JuByteCOM/JuByteCase-Wiki/wiki/Commands-&-Subcommands#case-add-player-case-amount) | Adds a certain number of cases to a player | case.addcase | `<player>`, `<case>`, `<amount>` | - |
| [/case remove](https://github.com/JuByteCOM/JuByteCase-Wiki/wiki/Commands-&-Subcommands#case-remove-player-case-amount) | Removes a certain number of cases from a player | case.removecase | `<player>`, `<case>`, `<amount>` | - |
| [/case set](https://github.com/JuByteCOM/JuByteCase-Wiki/wiki/Commands-&-Subcommands#case-set-player-case-amount) | Sets a certain number of cases for a player | case.setcase | `<player>`, `<case>`, `<amount>` | - |
| [/case get](https://github.com/JuByteCOM/JuByteCase-Wiki/wiki/Commands-&-Subcommands#case-get-player-case) | Checks the amount of a certain case for a player | case.getcase | `<player>`, `<case>` | - |
| [/case log](https://github.com/JuByteCOM/JuByteCase-Wiki/wiki/Commands-&-Subcommands#case-log) | Shows information about all /log subcommands | case.log| - | - |
| [/case log player](https://github.com/JuByteCOM/JuByteCase-Wiki/wiki/Commands-&-Subcommands#case-log-player-page) | Get case log from a player | case.log | `<player>` | [page] |
| [/case log player](https://github.com/JuByteCOM/JuByteCase-Wiki/wiki/Commands-&-Subcommands#case-log-player-case-page) | Get case log of case from a player | case.log| `<player>` `<case>` | [page] |
| [/case log opened](https://github.com/JuByteCOM/JuByteCase-Wiki/wiki/Commands-&-Subcommands#case-log-total) | Get information about how many cases have already been opened | case.log| `total` | - |
| [/case log opened](https://github.com/JuByteCOM/JuByteCase-Wiki/wiki/Commands-&-Subcommands#case-log-case) | Get information about how many cases of a case type have already been opened | case.log| `<case>` | - |

***

## `/case`

Displays information about all subcommands.

**Permission:** `case.use`


## `/case setcaseblock`

Sets the CaseBlock at the player's position, with the chest facing the direction in which the player is looking.

**Permission:** `case.setblock`


## `/case reload`

Reloads all configs and the database.

**Permission:** `case.reload`


## `/case add <player> <case> <amount>`

Adds a certain number of cases to a player.

**Required arguments:** 
- `<player>`: The name of the player to add the cases to.
- `<case>`: The name of the case to add.
- `<amount>`: The number of cases to add.

**Permission:** `case.addcase`


## `/case remove <player> <case> <amount>`

Removes a certain number of cases from a player.

**Required arguments:**
- `<player>`: The name of the player to remove the cases from.
- `<case>`: The name of the case to remove.
- `<amount>`: The number of cases to remove.

**Permission:** `case.removecase`

## `/case set <player> <case> <amount>`

Sets a certain number of cases for a player.

**Required arguments:**
- `<player>`: The name of the player to set the cases for.
- `<case>`: The name of the case to set.
- `<amount>`: The number of cases to set.

**Permission:** `case.setcase`

## `/case get <player> <case>`

Checks the number of a specific case that a player has.

**Required arguments:**
- `<player>`: The name of the player to check the case for.
- `<case>`: The name of the case to check.

**Permission:** `case.getcase`

## `/case log`

Shows information about all /log subcommands

**Permission:** `case.log`

## `/case log player <player> [page]`

Get case log from a player

**Required arguments:**
- `<player>`: The name of the player to check the log for.

**Optional arguments**
- `[page]`: Enter a number of pages for the log.

**Permission:** `case.log`

## `/case log player <player> <case> [page]`

Get case log of case from a player

**Required arguments:**
- `<player>`: The name of the player to check the log for.
- `<case>`: The name of the case to check.

**Permission:** `case.log`#

**Optional arguments**
- `[page]`: Enter a number of pages for the log.

## `/case log opened total`

Get information about how many cases have already been opened

**Required arguments:**
- `total`: To get the total number of all open cases.

**Permission:** `case.log`

## `/case log opened <case>`

Get information about how many cases of a case type have already been opened

**Required arguments:**
- `<case>`: The type of case to determine the total open cases.

**Permission:** `case.log`