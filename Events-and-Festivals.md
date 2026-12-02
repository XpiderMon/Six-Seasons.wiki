# 🎉 Events and Festivals

Random seasonal storms and community festivals add variety to Autumn, Winter and Spring. All of them are configurable in `events.yml`.

## Overview

| Season | Event | Highlights |
| --- | --- | --- |
| ☀️ Summer | **Nor'wester storms** | Random seasonal storms |
| 🌾 Autumn | **Autumn Festival** | XP boost, fireworks, shop discount hook |
| 🍂 Late Autumn | **Community Harvest Goal** | Server-wide goal for everyone to work toward |
| ❄️ Winter | **Winter Cake Festival** | Craftable Winter Rice Cake |
| 🌸 Spring | **Spring Festival** | Particles, XP, Flower Crown |

## Admin Control

Start or stop events manually:

```
/sixseason event start <event>
/sixseason event stop <event>
```

Requires `sixseason.admin`.

## Shop Discounts

The Autumn Festival provides a shop discount hook. Use the `%sixseason_discount%` placeholder to read the active discount percentage (see [PlaceholderAPI](PlaceholderAPI)). The current event is available as `%sixseason_event%`.
