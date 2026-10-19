# Formation behavior

## Confirmed

### Distinct waves

Encounters use distinct waves that must be cleared before the next wave begins, rather than continuous formation arrivals. This supports readable formation relationships and evaluation of each encounter.

### Gaps and regrouping

Survivors preserve gaps by default. Removing enemies therefore creates lasting openings that the player can exploit with horizontal alignment and upward fire.

Particular formations may regroup, with clearly telegraphed movement. Immediate universal gap closing is not the default. Regrouping must remain readable and give the player an opportunity to respond.

### Modular enemy behaviors

Behaviors are modular and combinable, rather than permanently tied to specific enemy types. An individual enemy can possess multiple behaviors. Equipment or modifiers can add or alter behaviors, supporting procedural variety and interactions with spellcrafting.

The agreed design repertoire is:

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

This establishes a repertoire and composition principle, not a requirement to implement all behaviors in the first prototype. Individual mechanics, compatibility rules, and prototype selection remain open. Modularity does not establish a particular technical architecture.

## Open

- Formation entry and assembly, and when movement or attack behaviors activate, including dives.
- Whether and how particular behavior combinations exploit gaps. The player raised this possibility; no specific gap-seeking behavior has been approved.
- What triggers regrouping and how it is telegraphed.
- How support and protection depend on enemy positions or equipment.
- How conflicting movement behaviors are resolved and how combinations remain readable.
- How protection works: physical interception, support effects, or a mixture.
- Exact wave-clear rules, including temporarily offscreen enemies and enemies produced by splitting, combining, or summoning.
- Limits on spawning, combining, and reaction chains so waves remain clearable and simulation stays bounded.

## Deferred

An endless mode may be considered after the main game reaches a 1.0 baseline. It is not part of the current scope or a committed post-release feature.

## Dependencies

The initial [player interaction baseline](Player-Interaction-and-Discovery) uses horizontal movement at the bottom of the screen and automatic upward fire. Formation layouts and movement must create exploitable firing lanes without requiring flanking or manual targeting. Spell interactions should offer different ways to dismantle the same formation; specific interaction rules remain undecided.

Protection and repositioning behaviors must respect persistent gaps as the default; exceptions require readable telegraphing. Spawn and transformation behavior must be reconciled with distinct, clearable waves. Equipment-derived behavior and status effects must remain consistent with the eventual spell interaction rules and discovery system.
