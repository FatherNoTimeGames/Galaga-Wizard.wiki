# Player interaction and discovery

## Confirmed

### Live combat

The player manually positions their character. Basic casting is automatic. The initial upward-fire baseline below supersedes the earlier manual target-selection direction.

The design centers on exploiting relationships within enemy formations through spell interactions. If targeting behavior is introduced later, it must be a base capability rather than something unlocked through particular wands or upgrades. Whether to introduce targeting remains undecided.

### Run upgrades and wands

During a run, leveling up presents three upgrade options. This is the chosen cadence for spell changes, inspired by Vampire Survivors. Level-up choices directly apply structural spell modifications rather than awarding components for manual arrangement. Choices should visibly develop spell behavior, rather than consist mostly of damage and cooldown bonuses. Freeform spell editing between encounters has not been adopted.

Players unlock wands with different base behaviors throughout the game. In-combat upgrades modify those behaviors. The scope of wand unlock persistence, acquisition and switching rules, upgrade compatibility and composition, and whether upgrade selection pauses combat remain open.

### Encyclopedia and inspection pause

Opening the encyclopedia pauses combat completely. The player cannot issue gameplay commands while paused. Target selection, movement, and spell changes cannot be queued or executed through this pause.

The encyclopedia holds information about seen enemies and interactions. Most information depends on discovery rather than being available from the beginning.

### Persistent knowledge

Discovered knowledge persists between runs. Enemy entries unlock on sight; interaction explanations unlock when the player witnesses the interaction.

## Testing baseline

Keep the initial gameplay loop close to Galaga: the player moves left and right at the bottom of the screen. Manual positioning therefore means horizontal movement for this baseline. Basic casting fires upward; there is no target selection in the initial baseline.

## Deferred

Vertical player movement is reserved for later testing. Targeting behavior is outside the initial baseline; any later introduction must follow the base-capability requirement above.

## Open

- How the bottom movement band and enemy diving paths interact.
- Whether players have additional live combat actions, such as spell switching or deliberate spell activation.
- How structural upgrades combine, which are compatible with each wand, and how the resulting spell is explained to the player.
- Whether level-up selection pauses combat; this is distinct from encyclopedia inspection.
- Whether wand unlocks persist between runs, and how wands are acquired, equipped, or switched.
- Which information is available initially, how much an enemy sighting reveals, and how witnessed interactions are explained.
- Whether the encyclopedia is the only way to pause combat.

No numerical balance, input scheme, platform, engine, or spell construction architecture is established by these decisions.

## Dependencies

Formation behavior must provide readable opportunities for horizontal firing-lane alignment and exploitable openings; the initial design cannot rely on free movement around formations or flanking. Level-up choices must provide meaningful spell development within the wand base behaviors, without assuming a particular component architecture. Spellcrafting must support useful automatic casting without requiring continuous manual cast input. Discovery presentation must help players connect observed outcomes to consistent interaction rules. These are design requirements to develop further, not a settled implementation.

See [Home](Home) for project direction and [Design maintenance](Design-Maintenance) for documentation rules.
