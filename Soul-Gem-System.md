# Soul Gem system

Souls are a **currency** for enchants that declare the **`USE_SOUL`** / `use_soul` effect. They are stored on **Soul Gems** and can be tracked globally with **Soul Trackers** (`config.yml` → `settings.souls`).

## Player flow

1. **Earn / hold souls** — Typically via Soul Tracker on weapons (kills) and related mechanics; gems hold a **pooled count** in NBT (`count`).
2. **Prepare a Soul Gem** — Must be a **valid Martian Soul Gem** (`/me giveitem … soulgem`).  
3. **Single stack only** — Split to **one gem per stack** before channeling (server enforces this).
4. **Main hand** — Hold **one** Soul Gem in your **main hand** and **use** / interact (right-click use) to **toggle** the soul channel.
5. **Channel on** — You get feedback (particles/sounds/messages from `locale/en-us.yml` under `items.soulgem.*`). One **active channel per player**.
6. **Using enchants** — When an enchant runs and **`USE_SOUL`** is first in its effect list, souls are **consumed** from the active gem pool. Wrong state → enchant aborts (and dependent effects may not run).
7. **Channel off** — Use the gem again **in the same hotbar slot** while still holding that gem, or disconnect / reload handling may close sessions.

### Gem group vs enchant group

Gems store a **`group`** string (book rarity group).  

`settings.soulsgem.require-matching-book-group`:

- **`false` (default)** — Any active gem can pay for any `USE_SOUL` enchant; cost is YAML `amount` vs pool balance.
- **`true`** — Only gems whose group matches the enchant’s book group can pay.

## Operator config (`config.yml`)

| Key | Role |
|-----|------|
| `settings.souls.enabled` | Master switch — if off, soul effects abort / gems won’t channel |
| `settings.souls.*` | Soul tracker item cosmetics |
| `settings.soulsgem.activate-particle` | Particle when opening a channel |
| `settings.soulsgem.require-matching-book-group` | Strict gem ↔ enchant group matching |

Reload clears cached gem settings: **`/me reload`**.

---

**See also:** [Effects](Effects) (`USE_SOUL` ordering), [Utility items](Utility-items) (giving gems).