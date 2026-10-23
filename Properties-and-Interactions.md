# Properties and interactions

## Confirmed

### Domain diversity

Earth, Water, Fire, and Air [domains](Narrative-and-Domains) have distinct ecologies, creatures, and material properties. Specific property assignments remain open. Domain labels do not replace the shared property rules with blanket elemental bonuses, resistances, or spell restrictions.

### Shared interaction model

Interactions follow shared rules across spells, bodies, and equipment rather than individually authored spell/enemy combinations or conventional elemental damage bonuses alone.

| Term | Meaning | Illustrative examples |
| --- | --- | --- |
| Property | What an object can do or respond to | Conductive, flammable, corrodible |
| State | Its current condition | Burning, frozen, damaged |
| Effect | An action that operates on properties or states | Heat ignites susceptible equipment; corrosion degrades susceptible protection |

Examples explain the distinctions, not a finalized property catalog or approved fire/frost mechanics.

### Applicability across targets

Every effect should interact with applicable enemies and equipment according to their properties. Effects are not restricted to equipment or bodies solely because of which category the target belongs to. Applicability still matters: this does not make every effect work identically on every material or automatically transfer effects between equipment and its bearer.

Specific outcomes for corrosion, conduction, force, and future effects remain to be designed. Earlier equipment-focused illustrations do not exclude applicable bodies.

### Separate bodies and equipment

Bodies and equipment have their own properties. A conductive shield does not automatically make its bearer conductive. An effect applied to equipment does not automatically apply to the body; any transfer requires an explicit interaction rule.

Breaking equipment removes its function. Any further consequences follow shared interaction rules rather than assuming a bespoke outcome for every combination.

### Propagation

A reaction can spread through an explicit relationship, such as contact, proximity, or a visible connection. Membership in the same formation alone does not establish a propagation path. The appropriate relationship for each effect remains open.

## Testing baseline

Initially limit an enemy to one meaningful equipment piece. Enemy types have consistent properties and equipment, as established in [Formation behavior](Formation-Behavior).

Explore three interaction families first:

| Family | Intended contribution |
| --- | --- |
| Corrosion | Change protection over time |
| Conduction | Reward recognizing connections between targets |
| Force | Change positions, disrupt connections, and expose firing lanes |

This selects a testing set, not detailed mechanics, numerical balance, or required properties for every enemy. Fire, frost, and volatile equipment are possible later extensions, not requirements of the first set.

## Open

- Exact properties of the initial bodies and equipment, including the base shield material.
- Corrosion application, duration, stacking, and equipment damage rules.
- Conduction connectivity, target eligibility, propagation order, and limits.
- Force direction, resistance, how moving equipment affects its bearer, and return to formation after displacement.
- Detailed effect ordering, simultaneous destruction, and secondary reaction limits within the [spell composition contract](Spellcrafting).
- How interaction results and discovered rules are presented.

## Dependencies

The [base shield](Formation-Behavior) absorbs shots and receives their effects according to its own properties. The [spell worked baseline](Spellcrafting) resolves the shield-breaking impact without direct damage overflow to the body. Shield bypass and area-effect behavior remain open.

[Player interaction and discovery](Player-Interaction-and-Discovery) establishes automatic upward fire, direct level-up spell modifications, and persistent learned knowledge. Interactions must work within that control baseline and eventually support discoverable spell combinations without requiring manual component arrangement during a run. Pre-run hub configuration is a separate design question.

Timed effects pause on offscreen returning enemies, as defined in [Formation behavior](Formation-Behavior); specific equipment effect rules must remain consistent with that policy. The selected [event-based spell composition model](Spellcrafting) will use these rules; its detailed mechanics and implementation architecture remain open. No engine or platform is selected.
