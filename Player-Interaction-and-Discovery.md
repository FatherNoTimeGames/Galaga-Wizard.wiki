# Player interaction and discovery

## Confirmed

### Live combat

The player manually positions their character and selects targets. Basic casting is automatic.

The design centers on exploiting relationships within enemy formations through spell interactions. Precise movement rules, target selection controls, and automatic casting behavior remain open.

### Encyclopedia and inspection pause

Opening the encyclopedia pauses combat completely. The player cannot issue gameplay commands while paused. Target selection, movement, and spell changes cannot be queued or executed through this pause.

The encyclopedia holds information about seen enemies and interactions. Most information depends on discovery rather than being available from the beginning.

### Persistent knowledge

Discovered knowledge persists between runs. Enemy entries unlock on sight; interaction explanations unlock when the player witnesses the interaction.

## Open

- Battlefield layout and movement boundaries.
- How target selection works, including behavior when a selected target becomes unavailable.
- What automatic basic casting does when no valid target is selected.
- Whether players have additional live combat actions, such as spell switching or deliberate spell activation.
- When spell editing and reward choices occur within the encounter loop.
- Which information is available initially, how much an enemy sighting reveals, and how witnessed interactions are explained.
- Whether the encyclopedia is the only way to pause combat.

No numerical balance, input scheme, platform, engine, or spell construction architecture is established by these decisions.

## Dependencies

Formation behavior must provide readable opportunities for positioning and target selection. Spellcrafting must support useful automatic casting without requiring continuous manual cast input. Discovery presentation must help players connect observed outcomes to consistent interaction rules. These are design requirements to develop further, not a settled implementation.

See [Home](Home) for project direction and [Design maintenance](Design-Maintenance) for documentation rules.
