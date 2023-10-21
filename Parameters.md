# Exported parameters
- **Max health** *(its maximum achievable health)*
- **Health overflow percentage** *(health percentage that can be surpassed when life-enhancing methods such as healing or shielding are used)*
- **Current Health** *(the actual health of the node)*
- **Health regen per second** *(The amount of health regenerated each second)*
- **Is Invulnerable** *(the invulnerability flag, when is true no damage is received but can be healed)*
- **Invulnerability time** *(how long the invulnerability will last, set this value as zero to be an indefinite period)*

# Accessible normal variables
- **max_health_overflow**
- **enum TYPES {HEALTH, REGEN, DAMAGE}**
- **invulnerability_timer**
- **health_regen_timer**

The `max_health_overflow` is a computed variable that represents the sum of the maximum health and the applied health overflow percentage.

Example: `max_health of 120 and health overflow percentage of 15% = 138`
You have a maximum normal health of 120 but can be surpassed a 15% so our new limit is 138. This can be useful to implement shield mechanics where you need to separate this type of health.
