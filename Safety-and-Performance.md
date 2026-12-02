# 🔒 Safety and Performance

## Safe by Design

- Every block change is **tracked and fully reverted**
- Fires a cancellable **`SeasonBlockModifyEvent`** so other plugins can veto changes
- Respects **WorldGuard** regions
- A structure-guard radius protects player builds

Reversible changes include summer water evaporation, Monsoon river floods (opt-in), Autumn reed flower fields and Spring blooming flowers.

## For Developers

Listen for `SeasonBlockModifyEvent` and cancel it to stop SixSeasons from changing a block.

## ⚡ Built for Performance

- Never scans whole worlds, only chunks near online players
- Capped by `chunks-per-tick` and `blocks-per-tick`
- **Folia supported**

Tune these limits in `config.yml` (see [Configuration](Configuration)).
