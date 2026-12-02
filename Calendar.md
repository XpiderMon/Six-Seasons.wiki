# 📅 The Calendar

SixSeasons runs a real calendar instead of one endless weather pattern.

## Features

- Progress by **real days** or **Minecraft days**
- Persistent calendar that **survives restarts**
- Smooth **transition days** between seasons
- Season titles, sounds, **BossBar** and **ActionBar**
- **English by default**, optional Bangla, switchable per player with `/ss lang <en|bn>`

## Season Order

| # | Season |
| --- | --- |
| 1 | ☀️ Summer |
| 2 | 🌧️ Monsoon |
| 3 | 🌾 Autumn |
| 4 | 🍂 Late Autumn |
| 5 | ❄️ Winter |
| 6 | 🌸 Spring |

Use `%sixseason_season_bn%` to show the current season name in Bangla (see [PlaceholderAPI](PlaceholderAPI)).

## Checking the Calendar

- `/sixseason` shows the current season, day, days left and a tip.
- `%sixseason_day%`, `%sixseason_days_left%`, `%sixseason_year%` and `%sixseason_next_season%` expose the same data to other plugins.

## Admin Controls

| Command | Effect |
| --- | --- |
| `/sixseason set <season>` | Force the active season |
| `/sixseason skip [days]` | Advance the calendar |

Calendar, language, worlds and display options live in `config.yml` (see [Configuration](Configuration)).

## Language

English is the default. Bangla is optional and each player can choose their own with `/sixseason lang <en|bn>`. Messages are stored in `messages.yml` using MiniMessage. For Bangla to render correctly, start the server with `-Dfile.encoding=UTF-8`.
