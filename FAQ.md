# ❓ FAQ

### Bangla text shows as broken characters
Start the server with UTF-8: `-Dfile.encoding=UTF-8`. See [Installation](Installation).

### Which versions are supported?
Paper 1.20 – 26.3 or Folia, on Java 21. Spigot, Purpur and Bukkit are also supported.

### Are the world changes permanent?
No. Every block change is tracked and fully reverted. See [Safety and Performance](Safety-and-Performance).

### Will it break player builds or protected areas?
A structure-guard radius protects builds and WorldGuard regions are respected.

### Will it lag my server?
It only works on chunks near online players and is capped by `chunks-per-tick` and `blocks-per-tick`.

### Can I change the season manually?
Yes: `/sixseason set <season>` or `/sixseason skip [days]` (needs `sixseason.admin`).

### Can players use Bangla?
Yes. Each player can switch with `/sixseason lang bn`. English is the default.

### Does winter freezing water?
Surface freezing is optional and **off by default**.

### How do I get the Almanac?
Craft it with Book + Wheat + Sunflower, or use `/sixseason give` (needs `sixseason.almanac`).

### How do I show the season on a scoreboard?
Use PlaceholderAPI. See [PlaceholderAPI](PlaceholderAPI).

### Do I need PlaceholderAPI or WorldGuard?
No, both are optional.
