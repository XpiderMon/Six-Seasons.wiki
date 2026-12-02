# ⌨️ Commands and Permissions

Main command: `/sixseason`
Aliases: `/ss`, `/sixseasons`, `/season`

## Commands

| Command | Description | Permission |
| --- | --- | --- |
| `/sixseason` | Current season, day, days left and a tip | `sixseason.use` |
| `/sixseason almanac` | Open the Almanac GUI | `sixseason.almanac` |
| `/sixseason give` | Get the Almanac book | `sixseason.almanac` |
| `/sixseason lang <en\|bn>` | Switch your language | `sixseason.use` |
| `/sixseason set <season>` | Force the active season | `sixseason.admin` |
| `/sixseason skip [days]` | Advance the calendar | `sixseason.admin` |
| `/sixseason event <start\|stop> <event>` | Start or stop an event | `sixseason.admin` |
| `/sixseason reload` | Reload config, messages and recipes | `sixseason.admin` |

## Permission Nodes

| Permission | Grants |
| --- | --- |
| `sixseason.use` | Check the season and switch language |
| `sixseason.almanac` | Open the Almanac and get the Almanac book |
| `sixseason.admin` | Set seasons, skip days, control events, reload |

## Examples

```
/ss                    # see the current season
/ss lang bn            # switch to Bangla
/ss set monsoon        # force Monsoon (admin)
/ss skip 5             # advance five days (admin)
/ss event start <event>
/ss reload
```
