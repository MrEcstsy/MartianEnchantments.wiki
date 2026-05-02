# Triggers & conditions

## Triggers (`type` list on the enchant)

Each enchant has a top-level **`type:`** array listing **when** it may run. Examples from the listener code:

| Trigger | When it fires |
|---------|----------------|
| `HELD` | While held in hand — potion-style sync via `EnchantEffectManager` + `HeldTrigger` |
| `EFFECT_STATIC` | While worn on armor — static buff sync (`EffectStaticTrigger` / armor refresh) |
| `ATTACK` | Player melee hits another living entity |
| `ATTACK_MOB` | Player hits a mob |
| `DEFENSE` | Victim wearing the enchant is hit |
| `DEFENSE_MOB` | Mob hits the player |
| `DEFENSE_PROJECTILE` | Projectile damage to victim |
| `ARROW_HIT` | Arrow hits (bow + victim armor checked) |
| `EAT` | Eating food |
| `DEATH` | Entity death (killer / victim flows) |
| `FALL_DAMAGE` | Fall damage taken (armor enchants) |
| `FIRE` | Fire / fire tick |
| `EXPLOSION` | Block or entity explosion damage |

`GenericTrigger` **skips** enchants whose only types are `HELD` or `EFFECT_STATIC` — those use dedicated handlers instead.

## Conditions

Under **`levels.<n>.conditions`**, each entry references a **`type`** registered in code:

- **`IS_SNEAKING`**
- **`IS_HOLDING`**
- **`BLOCK_BELOW`**

### `condition_mode`

Each condition supports **`condition_mode`**:

- **`allow`** — If the check fails, the enchant does not proc (default behavior).
- **`force`** — If true, forces success.
- **`stop`** — If true, blocks the proc.
- **`continue`** — Always continue.
- **`chance`** — Adjusts rolled chance when the check passes (`chance` delta on the condition row).

`target` on a condition selects **attacker** vs **victim** where applicable.

---

**See also:** [Effects](Effects).