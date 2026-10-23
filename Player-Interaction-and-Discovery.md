# Player interaction and discovery

## Confirmed

### Pre-run domain selection

Before each run, choose which [domain](Narrative-and-Domains) to summon enemies from. The selected source determines the available enemy pool, formations, creature properties, and potential resource drops. This is initially the protagonist's deliberate summoning activity, not a defensive response to invasion. There is no prescribed fixed domain completion order.

### Live combat

The player manually positions their character. Basic casting is automatic. The initial upward-fire baseline below supersedes the earlier manual target-selection direction.

The design centers on exploiting relationships within enemy formations through spell interactions. If targeting behavior is introduced later, it must be a base capability rather than something unlocked through particular wands or upgrades. Whether to introduce targeting remains undecided.

### Run upgrades and wands

During a run, leveling up presents three upgrade options. This is the chosen cadence for spell changes, inspired by Vampire Survivors. Level-up choices directly apply structural spell modifications rather than awarding components for manual arrangement. Choices should visibly develop spell behavior, rather than consist mostly of damage and cooldown bonuses. Freeform spell editing between waves within a run has not been adopted; this does not prohibit proposed pre-run hub crafting.

Each run starts with one selected wand. Additional wand types unlock persistently for selection in future runs. Wands have different base behaviors, which in-combat upgrades modify. The initial prototype uses one wand per run rather than multiple active wands.

### Hub preparation and run upgrade persistence

The hub holds pre-run loadout configuration, including any exclusive choices not already fixed by the selected wand. The exact crafting interface and what it can configure remain open. The saved configuration supplies the starting setup for future runs; it is distinct from temporary run upgrades.

Combat upgrades persist across all waves within a run and reset when the run ends. They accumulate rather than compete for exclusive behavior slots, with no fixed upgrade-slot count or arbitrary maximum upgrade rank. Repeated upgrades must continue contributing under explicit stacking and compatibility rules, which remain to be defined.

Unlimited build growth does not mean an infinitely executing spell. Each cast and reaction chain must remain finite under the [composition safeguards](Spellcrafting). Numerical stacking, branching limits, and performance behavior remain open.

For these rules, a wave is an encounter within a run. “Stage” is not yet a separate progression unit; a wave transition does not reset the build.

Level-up selection pauses combat. During this pause, the player may choose an upgrade but cannot move or issue other combat commands. This is a distinct interface from encyclopedia inspection, which allows no gameplay commands.

### Encyclopedia and inspection pause

Opening the encyclopedia pauses combat completely. The player cannot issue gameplay commands while paused. Target selection, movement, and spell changes cannot be queued or executed through this pause.

The encyclopedia holds information about seen enemies and interactions. Most information depends on discovery rather than being available from the beginning.

### Persistent knowledge

Discovered knowledge persists between runs. Enemy entries unlock on sight; interaction explanations unlock when the player witnesses the interaction.

## Testing baseline

Keep the initial gameplay loop close to Galaga: the player moves left and right at the bottom of the screen. Manual positioning therefore means horizontal movement for this baseline. Basic casting fires upward; there is no target selection in the initial baseline.

End-of-run rewards are the provisional direction for unlocking additional wand types. The player described this as likely; exact reward conditions and timing are not confirmed.

## Deferred

Vertical player movement is reserved for later testing. Targeting behavior is outside the initial baseline; any later introduction must follow the base-capability requirement above.

## Open

- How the bottom movement band and enemy diving paths interact.
- Whether players have additional live combat actions, such as deliberate spell activation.
- How structural upgrades combine, which are compatible with each wand, and how the resulting spell is explained to the player.
- Wand unlock criteria, the starting-wand selection interface, and whether any later design should allow replacing the wand during a run.
- Which information is available initially, how much an enemy sighting reveals, and how witnessed interactions are explained.
- Whether any pause interfaces beyond encyclopedia inspection and level-up selection are needed.

No numerical balance, input scheme, platform, or engine is established by these decisions. [Spellcrafting](Spellcrafting) selects event-based composition; its detailed rules and implementation architecture remain open.

## Agreed loop outline

Choose a summoning domain and select a starting wand from unlocked types (exact selection order remains open) → fight distinct, clearable [formation waves](Formation-Behavior) using horizontal movement and automatic upward fire → on leveling, pause and choose one of three direct spell upgrades → resume combat. Encyclopedia inspection is available as a separate full pause, with knowledge retained between runs. Run-ending conditions and reward details remain open. Domain choice determines potential resource drops; resource uses and domain-development representation are not yet mechanics. See [Narrative and domains](Narrative-and-Domains).

## Dependencies

[Formation behavior](Formation-Behavior) must provide readable opportunities for horizontal firing-lane alignment and exploitable openings; the initial design cannot rely on free movement around formations or flanking. Level-up choices must provide meaningful spell development within the wand base behaviors, without assuming a particular component architecture. Spellcrafting must support useful automatic casting without requiring continuous manual cast input. The [shared interaction foundation](Properties-and-Interactions) supplies the rules that spell upgrades will operate on. Discovery presentation must help players connect observed outcomes to consistent interaction rules. These are design requirements to develop further, not a settled implementation.

See [Home](Home) for project direction and [Design maintenance](Design-Maintenance) for documentation rules.
