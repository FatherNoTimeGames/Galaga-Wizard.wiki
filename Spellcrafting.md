# Spellcrafting

## Confirmed

### Event-based composition

Event-based composition is the selected spell design direction. Spell behavior is built through reusable effects and modifiers responding to events, supporting emergent combinations rather than individually authored spells for every combination.

This is a gameplay composition model, not a choice of engine, framework, or implementation architecture. The composition contract below establishes responsibilities and resolution principles; detailed tie rules, compatibility, and numerical limits remain open.

Spellcrafting is a primary source of the game's depth and appeal. The system must support meaningful combinations while remaining understandable, maintainable, and bounded in execution.

### Player workflow

[Player interaction](Player-Interaction-and-Discovery) establishes one starting wand, automatic upward basic casting, and direct structural spell modifications selected from three level-up options. Event-based composition must support that workflow without requiring a manual component editor.

### World interactions

Effects operate through the shared [properties and interaction rules](Properties-and-Interactions). Applicable bodies and equipment can participate. A status effect can be a payload; attachment does not inherently exclude corrosion or other statuses.

### Composition responsibilities

| Part | Responsibility |
| --- | --- |
| Delivery | Reaches a location or target, such as a projectile, beam, or burst |
| Modifier | Changes a specified behavior, such as piercing a projectile or attaching a payload |
| Event | Reports an occurrence, such as impact, elapsed timer, or equipment break |
| Condition | Tests whether an event qualifies |
| Action | Responds, such as applying corrosion, exerting force, discharging electricity, or creating another delivery |

Rules connect these parts: when an event occurs, eligible conditions allow actions to execute. These are design responsibilities, not a fixed implementation schema or approved content catalog.

### Scope and event meanings

Upgrades explicitly identify what they modify. Modifications do not silently apply to every descendant. Events are local by default: an impact rule refers to the specified delivery, rather than every impact in the battlefield. Broader event listening requires an explicit capability.

Impact, attachment, damage, equipment break, and death are distinct events. Applying a status does not fabricate a projectile impact. A status can retain source attribution for later effects.

For equipment-break activation, the initial rule listens to equipment destroyed by the originating spell's damage or statuses. A broader “whenever any equipment breaks” capability must be explicit. Exact source identity, shared-contribution credit, and attribution across multiple casts remain open.

### Resolution principles

Identify the object hit, resolve immediate effects, finalize resulting state changes and destruction, then process resulting events in stable order. Detailed phases and simultaneous-action tie rules remain open. A concrete resolution walkthrough must verify that impact context survives destruction without allowing effects to act on a nonexistent host.

Repetition requires a lifetime or activation count; branching requires explicit limits. Secondary effects cannot automatically restart their entire ancestry. Limits must be predictable rules rather than behavior silently changing under simulation load. Exact budgets and failure behavior remain open.

Attached delays and intervals follow the existing offscreen timed-effect pause policy, without accumulating missed activations. This timing constraint does not settle attachment lifetime or host-destruction behavior.

### Player understanding

Upgrade inspection must explain changes to the player's spell before selection. Combat feedback must connect activations to outcomes. Explaining the player's own upgrade does not automatically reveal undiscovered enemy properties or world interaction results.

## Open

- Exact modifier binding, event vocabulary, ordering phases, and simultaneous-action tie rules.
- Whether source identity means an individual cast, a persistent spell version, or another explicit scope; credit when several effects contribute to a break.
- Attachment and delay mechanics, including host destruction and pending payload location.
- Status payloads, interval activation, branching, multistage effects, their costs, and numerical limits.
- Inheritance across splitting, equipment destruction, target death, and offscreen travel.
- Concrete player-facing descriptions and feedback.
- Validation rules for rejecting or bounding recursive event combinations.

The earlier single-activation restriction is not an approved ceiling. Detailed attachment/delay and corrosion/conduction/force packages remain unapproved. Worked examples illustrate desired expressiveness, not approved individual spells.

## Dependencies

[Formation behavior](Formation-Behavior) establishes shield absorption, effect application to the object hit, retained enemy/equipment damage, and paused timed effects during offscreen return travel. Composition rules must preserve those decisions. Shield bypass, overflow damage, and the fate of a pending attachment when its host breaks remain open. Equipment-break events and source-local listening are established above; the specific upgrade content and detailed attribution remain open.
