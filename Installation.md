# 📥 Installation

## Requirements

| Requirement | Version |
| --- | --- |
| Server software | Paper 1.20 – 26.3, or Folia (Spigot, Purpur and Bukkit also supported) |
| Java | 21 |

## Optional Integrations

- **PlaceholderAPI**: enables the [placeholders](PlaceholderAPI).
- **WorldGuard**: SixSeasons respects WorldGuard regions (see [Safety and Performance](Safety-and-Performance)).

## Steps

1. Download `SixSeasons-1.0.0.jar` into your server's `plugins/` folder.
2. *(Optional)* Install **PlaceholderAPI** and **WorldGuard**.
3. Start the server once to generate the config files.
4. Run the server with UTF-8 (`-Dfile.encoding=UTF-8`) so Bangla text renders correctly.

Example start flag:

```bash
java -Dfile.encoding=UTF-8 -jar paper.jar
```

## After Installing

- Edit the files described on the [Configuration](Configuration) page.
- Apply changes without a restart using `/sixseason reload`.
- Players can switch language with `/sixseason lang <en|bn>`.

> Stuck? See the [FAQ](FAQ).
