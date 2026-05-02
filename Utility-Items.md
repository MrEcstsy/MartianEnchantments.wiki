# Utility items

## Giving items (operators)

Use **`/me giveitem`** with permission **`martianenchantments.giveitem`**.

**Available `item` keywords:**  
`slotincreaser`, `whitescroll`, `mystery`, `secret`, `magic`, `blackscroll`, `randomizer`, `renametag`, `blocktrak`, `stattrak`, `soultracker`, `mobtrak`, `soulgem`, `transmog`, `holywhitescroll`, **`orb`**

### Orbs

`orb` needs three extras: **`orbType`**, **`max`**, **`success`** (see subcommand usage in-game). Orb types align with config paths like `items.orb.weapon|armor|tool`.

### Soul Gem extras

Soul gems may take optional parameters when created through scroll/give pipelines (group / soul count) — see `ScrollHandler` + `MartianItems`.

## Configuration

Most items are styled under **`config.yml`** using paths registered in **`MartianItemRegistry`** (e.g. `items.soulgem`, `items.white-scroll`, orbs, dusts, slot increaser, traks, etc.).

## Applying / combining

When **`settings.utility-item-drag`** is enabled, many utilities use **drag-and-drop** onto books or gear (two-slot actions). Combining chances, slot caps, and destroy-on-fail live under **`settings.combining`**, **`settings.slots`**, **`settings.applying`**.

---

**See also:** [Soul Gem system](Soul-Gem-system).