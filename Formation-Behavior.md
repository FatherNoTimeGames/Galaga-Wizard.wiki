# Formation behavior

## Confirmed

### Domain context

The chosen [summoning domain](Narrative-and-Domains) determines the available enemy pool, formations, and creature properties for a run. Domain diversity must preserve recognizable authored types and reusable underlying behaviors. It does not approve procedural behavior generation or expand the four-type testing roster into a finalized catalog for every domain. Initial combat is deliberately summoned by the protagonist; the later external threat is a narrative development whose combat integration remains open.

### Distinct waves

Encounters use distinct waves that must be cleared before the next wave begins, rather than continuous formation arrivals. This supports readable formation relationships and evaluation of each encounter.

Offscreen returning enemies remain living members of the current wave and count toward its completion. Leaving the screen does not clear an enemy or allow the next wave to begin.

### Gaps and regrouping

Survivors preserve gaps by default. Removing enemies therefore creates lasting openings that the player can exploit with horizontal alignment and upward fire.

Particular formations may regroup, with clearly telegraphed movement. Immediate universal gap closing is not the default. Regrouping must remain readable and give the player an opportunity to respond.

### Authored enemy types and consistent properties

The initial design uses a small roster of authored enemy types with recognizable default behavior, rather than procedurally generated behavior combinations. Underlying behaviors remain reusable; this does not prescribe a technical architecture.

Each type begins with consistent equipment and properties rather than randomly rolled loadouts. Systemic depth should primarily come from spell interactions with enemies, equipment, and their properties. The [interaction foundation](Properties-and-Interactions) separates body and equipment properties; specific properties and detailed mechanics remain open.

### Attack timing terminology

Waiting time before advancing toward the player's end of the screen is distinct from advancement speed. A fast enemy can create pressure by waiting less, without necessarily traveling faster. Exact timer start points and repeat timing remain open; coordination follows the rule below. This is a design distinction, not a verified claim about all enemies in the Galaga series.

### Repeating attacks and coordinated launches

Surviving attackers return to formation and can attack again. Attacks therefore temporarily change formation occupancy rather than permanently removing surviving attackers from the encounter.

Individual enemies become ready according to their attack delay. The formation coordinates launches among ready enemies, allowing deliberate pairs or sequences while retaining type-specific readiness. Readiness does not automatically force an immediate independent launch. Exact coordination rules and simultaneous attacker limits remain open.

### State retained during return

Returning enemies retain damage, equipment changes, and applied status effects. Returning does not heal them or restore equipment.

Timed effects pause only while the enemy is offscreen. Their remaining durations and periodic effect progression, including damage over time, resume when the enemy is back onscreen. Offscreen travel does not consume those durations or accumulate missed damage ticks for a catch-up burst. The intent is that an enemy dying from continuous damage does so visibly onscreen.

This is a pause of timed effects on the offscreen enemy, not a pause of its return movement or of combat overall. Rules for new external hits, offscreen projectiles, and other untimed interactions remain open.

### Base shield

The bulky enemy's shield physically intercepts shots, protecting the bearer and any allies behind its coverage. The base shield absorbs and takes damage from any shot that hits it; it does not grant nearby allies a defense bonus. The shield is visibly front-facing and oriented down the screen toward the player's end, rather than swiveling to track the player's horizontal position. Exact coverage and collision geometry remain open.

While the bulky enemy holds formation, its shield acts as a breakable frontal barrier. When it leaves its position to attack, it opens a firing lane to enemies behind it. Players can therefore break the obstacle immediately or exploit its departure. Specialized spells must not be mandatory just to overcome the base shield; ordinary shots can damage and break it.

This protection is intended to create formation and timing decisions, not to assume flanking that the horizontal-movement baseline cannot support. Whether the bearer itself needs an exposed phase during its attack remains open for testing.

Breaking the shield permanently removes its protection for the encounter. Shield destruction alone leaves the bulky enemy alive and otherwise functional; it does not require a second movement pattern. The shield does not regenerate or return when the enemy cycles offscreen.

When a shot is absorbed, its attached spell effects apply to the shield itself according to the shield's properties. The projectile is still absorbed; its effects are not simply discarded or automatically transferred to the bearer. Specific material properties, status rules, explosions, and future modifier interactions remain open; no bypass or immunity exception has been approved.

## Open

- Initial formation entry and assembly, return paths, timer start/reset points, and launch coordination details.
- Whether and how particular authored enemy types exploit gaps. The player raised this possibility; no specific gap-seeking behavior has been approved.
- What triggers regrouping and how it is telegraphed.
- How support and protection depend on enemy positions or equipment.
- Detailed movement, attack timing, durability, equipment, and properties for the four-type testing roster.
- Exact shield coverage, durability, material properties, orientation during attacks, and whether its bearer needs an exposed phase; specific effect outcomes and area-effect handling. The base shield-breaking impact is resolved in the [spell worked example](Spellcrafting).
- Remaining shield details include cleanup of active effects and presentation. [Spellcrafting](Spellcrafting) defines pending attachment cancellation on host destruction, no direct damage overflow in the worked base case, and equipment-break attribution; specific trigger upgrades remain open.
- Wave-clear accounting for enemies produced by splitting, combining, or summoning.
- Whether new external hits or untimed interactions can affect an offscreen returning enemy, and how visibility is determined at screen edges.
- Which slot a returning enemy uses if its original position has been occupied or the formation has regrouped.
- Limits on spawning, combining, and reaction chains so waves remain clearable and simulation stays bounded.

### Candidate behavior repertoire

The earlier list remains a source of possibilities for authored enemies, equipment, and spell interactions. It no longer establishes procedural enemy generation or commits every item to production. It was supplied as an inspiration list; its Galaga provenance has not been verified.

1. Move directly toward the player.
2. Move in a weaving or zigzag pattern.
3. Fire projectiles toward the player.
4. Fire multiple projectiles in a spread.
5. Protect nearby allies from attacks.
6. Take multiple hits to defeat.
7. Split into smaller enemies when destroyed.
8. Combine with another enemy to become stronger.
9. Explode when destroyed, damaging nearby enemies.
10. Change movement or attack behavior when damaged.
11. Buff nearby allies' attack speed, defense, or movement speed.
12. Reposition to protect vulnerable allies.
13. Charge a powerful attack that can be interrupted.
14. Apply status effects such as burning, freezing, or corrosion.
15. Periodically summon additional enemies.

## Testing baseline

For comparing regular enemies and early attackers (previously called “fast”), use a shorter wait before advancing as the early attacker's distinguishing feature. Higher travel speed is not implied. Numerical timing remains open; the initial testing roster is defined below.

For returning attacks, use an exit below the player's side of the screen followed by reentry from the top and return to formation. This captures the player's proposed Galaga-like loop; exact paths and timings remain to be tested. It is not a claim that every Galaga attack uses this route.

### Initial enemy roster

The selected testing roster consists of four authored types. These are functional labels rather than finalized fiction or visual designs.

| Type | Defining behavior | Design purpose |
| --- | --- | --- |
| Regular | Standard wait followed by a straightforward dive | Establish the combat rhythm |
| Early attacker | Shorter wait before diving; higher travel speed is not implied | Apply earlier pressure |
| Bulky | Durable body with a destructible shield | Test sustained fire, formation obstruction, and equipment interactions |
| Shooter | Fires projectiles while holding formation | Apply pressure without vacating its position |

The base shield rules above apply to the bulky enemy. Exact coverage, durability, material properties, and specific spell interaction outcomes remain open. Corrosion is part of the [initial interaction testing set](Properties-and-Interactions), but its shield mechanics and any bypass effects remain open. Whether shooters also dive remains open.

Weaving, continuously moving, and spawning enemies remain candidates for later roster expansion rather than requirements for the initial testing set.

## Deferred

Bubble shields that surround an enemy may be explored later; the base shield remains front-facing.

Procedurally generated enemy behavior combinations and randomly rolled equipment/property variants are deferred.

An endless mode may be considered after the main game reaches a 1.0 baseline. It is not part of the current scope or a committed post-release feature.

## Dependencies

The initial [player interaction baseline](Player-Interaction-and-Discovery) uses horizontal movement at the bottom of the screen and automatic upward fire. Formation layouts and movement must create exploitable firing lanes without requiring flanking or manual targeting. Spell interactions should offer different ways to dismantle the same formation; the [shared interaction foundation](Properties-and-Interactions) is established, while detailed mechanics remain open.

Returning attackers must be reconciled with persistent gaps and any exceptional regrouping. Protection and repositioning behaviors must respect persistent gaps as the default; exceptions require readable telegraphing. Spawn and transformation behavior must be reconciled with distinct, clearable waves. Timed-effect rules must preserve visible damage-over-time deaths across return travel. Equipment-derived behavior and status effects must remain consistent with the eventual spell interaction rules and discovery system.
