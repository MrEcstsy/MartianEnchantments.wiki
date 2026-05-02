# Effects

Enchant behavior is defined under each enchant’s **`levels.<level>.effects`** list in `enchantments.yml`. Each row is one **effect type** plus its fields.

Effect **`type`** strings are matched **case-insensitively** (YAML often uses `ADD_POTION`; internally they resolve to the same handlers).

## Registered effect types

These map to `EffectManager` (plugin handlers):

| `type` (YAML examples) | Purpose |
|--------------------------|---------|
| `use_soul` / `USE_SOUL` | Spend souls from an **active Soul Gem channel** before other effects run |
| `message` / `MESSAGE` | Chat line to attacker or victim (`text`, `target`) |
| `action_bar` / `ACTION_BAR` | Action bar text (`text`, `target`) |
| `add_potion` / `ADD_POTION` | Vanilla potion effect (`potion`, `amplifier`, `duration`, `target`) — tracked/cleared when gear changes |
| `add_air`, `add_food`, `add_health` | Restore air / food / health |
| `blood`, `burn` | Combat flair / fire |
| `disable_activation` | Blocks further activations (disable pipeline) |
| `steal_health` | Drain health between entities |

Placeholders like `{attacker}` / `{victim}` work in **`message`** text (see `MessageEffect`).

## Order matters: soul costs and chains

Effects run **top to bottom**. **`USE_SOUL` should be listed first** when an enchant both costs souls and does something else: if paying souls fails, the **effect chain aborts** and later effects (e.g. `MESSAGE`) are skipped for that proc (`EffectChainState`).

## Special cases (not the simple list above)

Some entries are **not** generic `EffectManager` rows:

- **`CANCEL_EVENT`** — Used with environmental triggers (e.g. fall / fire / explosion) to cancel damage after chance + conditions (`EnchantmentListener`).
- **`DECREASE_DAMAGE` / `INCREASE_DAMAGE`** — Parsed via older grouped damage tuning paths on armor/weapons (see same listener).

Prefer the documented effect types for new enchants unless you are intentionally using those legacy blocks.

## Cooldowns & chance

Per level you can set **`chance`** (supports expressions — see `NumericExpr`) and **`cooldown`** (seconds). One roll can gate the whole effect list for that proc; cooldowns use the enchant name as key.

---

**See also:** [Soul Gem system](Soul-Gem-system), [Triggers & conditions](Triggers-and-conditions).