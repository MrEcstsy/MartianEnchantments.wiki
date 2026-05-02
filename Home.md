# MartianEnchantments

Highly configurable **custom enchantments**, **utility items** (scrolls, orbs, trackers), **armor sets**, and a **Soul Gem** system for **PocketMine-MP** API **5.3.0**.

**Author:** dvrkarts (formerly ecstsylove)
**Repository:** [MrEcstsy/MartianEnchantments](https://github.com/MrEcstsy/MartianEnchantments)

---

## Requirements

- **PocketMine-MP** API **5.3.0**
- Optional soft dependency: **DummyItemBlocks** (custom items / visuals where applicable)

---

## Commands (overview)

Main command: **`/me`** (aliases: **`/mes`**, **`/martianenchantments`**).

| Subcommand | Purpose |
|------------|---------|
| `giveitem` | Give Martian utility items (books, scrolls, soul gem, trackers, etc.) |
| `givebook` / `givercbook` | Give enchantment books |
| `givearmorset` | Give armor-set pieces by set id and piece |
| `enchant` / `unenchant` | Apply or remove custom enchants |
| `list` / `info` | List or inspect enchants |
| `reload` | Reload configs |
| `about` | Plugin info |

Configured standalone commands (names depend on `resources/config.yml`): **enchanter**, **tinkerer**, **alchemist**, **withdrawsouls**, **apply** (reapply worn armor set effects).

**Permissions (examples):** `martianenchantments.giveitem`, `martianenchantments.asets`, `martianenchantments.asets-give`, `martianenchantments.reload` — see `plugin.yml` for the full list.

---

## Custom armor sets

Armor sets are **YAML-defined** under `resources/armorSets/`. Each file defines:

- **`id`** — internal set id (e.g. `phantom`)
- **`pieces`** — helmet, chestplate, leggings, boots (`id`, name, lore, optional vanilla enchants)
- **`weapons`** — optional weapons keyed by id (e.g. `phantom_sword`)
- **`effects`** — bonuses when conditions are met:
  - **`attacker-full-set`** — e.g. `outgoing_damage_bonus` when **all four armor pieces** match the set
  - **`defender-full-set`** — incoming damage reduction entries
  - **`weapon-bonuses.<weapon-key>`** — extra bonuses when that weapon is used with the set

Tiers support **`material-tier`** (leather → netherite), **`leather-dye`**, **`unbreakable`**, etc. Comments at the top of `phantom.yml` describe the schema.

**Runtime behavior:** the plugin tags Martian armor NBT and checks that all four slots are the correct pieces for the same set (`ArmorSetManager`). Worlds can disable specific sets via `settings.disable-armorsets` in `config.yml`.

---

## Soul Gem system

Souls are tracked globally with optional **Soul Tracker** items (`settings.souls` in `config.yml`).

**Soul Gems** store pooled souls. Players **activate a channel** on a gem (see `SoulGemSessionManager` — use **one gem per stack**, hold gem in main hand). While active, enchants that use the **`USE_SOUL`** effect (`UseSoulEffect`) **consume souls** from that channel when they trigger.

Important settings:

- **`settings.souls.enabled`** — master toggle for soul-related effects
- **`settings.soulsgem.activate-particle`** — particle when opening a channel
- **`settings.soulsgem.require-matching-book-group`** — optional strict matching between gem pool and enchant book group (default **false**)

In YAML, put **`USE_SOUL` first** in the enchant’s `effects:` list when that enchant requires souls (documented in `UseSoulEffect.php`).

---

## Enchantment items & applying

Utility items are centralized in config paths mapped by **`MartianItemRegistry`** (examples):

- Enchantment / **enchanter** books  
- **Soul tracker**, **Soul Gem**, **white / black / randomization** scrolls, **dust** types  
- **Slot increaser**, **StatTrak / MobTrak / BlockTrak**, **transmog**, **item name tag**, **Holy White** scroll  
- **Orbs** (weapon / armor / tool)

Many interactions use **drag-and-drop** onto books or gear when **`settings.utility-item-drag`** is enabled. Combining, slot limits, destroy-on-fail, and cosmetics are under **`settings.combining`**, **`settings.slots`**, **`settings.applying`**, etc.

---

## Enchantment effect flow

Effect execution goes through the **effect chain** (`EffectTracker`, `EnchantEffectManager`, `EnchantApplyGate`, slot-aware **`AddPotionEffect`**, **`CooldownManager::clearEntityCooldowns`**, etc.). This keeps triggers, cooldowns, and multi-step effects consistent end-to-end.

---

## Economy features

**Economy integration has been removed** from this plugin — progression uses souls, items, and enchant mechanics instead of a currency bridge.

---

## Configuration & locale

| Path | Role |
|------|------|
| `resources/config.yml` | Main settings (commands, souls, applying, slots, …) |
| `resources/armorSets/*.yml` | Armor set definitions |
| `resources/groups.yml` | Enchant groups / book tiers |
| `resources/locale/en-us.yml` | Strings (including Soul Gem messages) |
| `plugin_data/.../enchantments.yml` | Server copy of enchant definitions (after install / reload) |

After editing plugin resources, use **`/me reload`** or restart the server as appropriate.

---

## Wiki roadmap (optional next pages)

- **Enchant YAML reference** — triggers, conditions, effects (`USE_SOUL`, `MESSAGE`, …)
- **Armor set YAML cookbook** — copy-paste templates
- **Permissions & commands** — full tables from `plugin.yml` + locale
